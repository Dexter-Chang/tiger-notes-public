---
title: asyncio 取消：重複 cancel 會打斷清理流程
category: python
tags: [python, asyncio, 非同步, 取消]
created: 2026-10-28
updated: 2026-10-29
sources: []
related:
  - ../mcp/local-mcp-toolbox-本機-MCP-工具箱實作紀錄.md
---

# asyncio 取消：重複 cancel 會打斷清理流程

> **一句話摘要：** 在 asyncio 裡，「取消」會在下一個 `await` 丟出 `CancelledError`；如果清理程式碼本身也在 `await`，第二次取消就會把清理從中間打斷，資源可能已經被標成「可用」，背後的程序卻還沒確定結束。

`#python` `#asyncio` `#非同步` `#取消`

## 來源

另有 3 段私人 AI 對話作為來源，未公開。

觀念來自 〈另一個專案〉 接手審查中的 F01／F02 兩項 HIGH 發現（Codex 審查、ChatGPT Work 獨立驗收、Claude Code 直接查碼）。下方「實驗」那段程式是 Claude 在這次整理筆記時另外寫、實際執行過的（補充，非來源內容）。

## 核心觀念

### asyncio 是什麼

**asyncio** 是 Python 內建的非同步（asynchronous）模組，讓一個程式在「等待」時（等網路、等子程序回答）先去處理別的事。它**和 git 無關**：git 是版本控制工具。〈另一個專案〉 的 FastAPI 後端就是靠 asyncio，一邊等 KataGo 分析、一邊接新的 HTTP 請求。

### 取消不是「立刻殺掉」，而是「在下一個 await 丟例外」

- `task.cancel()` 只是**送出取消請求**。
- 被取消的 task 會在它**下一個 `await` 的地方**收到 `CancelledError`。
- task 可以用 `try/except` 或 `finally` 接住這個例外，先做清理（關檔案、結束子程序）再結束。

### 陷阱：清理本身也有 await，就可以再被取消一次

清理常常需要等待，例如「送出 terminate，再等程序結束」。這個「等」也是一個 `await`。這時如果有人**再呼叫一次 `cancel()`**，`CancelledError` 會在清理的 `await` 上再丟一次，清理就停在中間：

- 後面的 kill 備援、回收讀取 task 之類的步驟**都不會執行**；
- 外層的 `finally` 照樣跑，把接單槽、鎖之類的資源**釋放**；
- 結果是「資源看起來空了，下一個工作可以進來」，但舊程序**到底有沒有結束是未知的**。

### 〈另一個專案〉 的實際例子（F02）

`katago.py` 的 `_stop()` 簡化後長這樣：

```python
async def _stop(self):
    process, self.process = self.process, None   # ① 先把參照清掉
    process.terminate()                          # ② 送出結束訊號
    try:
        await asyncio.wait_for(process.wait(), 3) # ③ 等它結束 ← 第二次 cancel 打在這裡
    except TimeoutError:
        process.kill()                           # ④ 逾時才強制結束
        await asyncio.wait_for(process.wait(), 3)
    for reader in self._readers:                 # ⑤ 回收讀取 stdout/stderr 的 task
        reader.cancel()
```

第二次取消打在 ③ 時：①已經把 `self.process` 清成 `None`，所以 provider 失去了舊程序的參照；④⑤ 都沒執行；外層 `AnalysisJobs` 的 `finally` 卻已經釋放接單槽。ChatGPT Work 用原型別 `LocalKataGoProvider` 加記憶體替身重現了這個控制流程，但**沒有**在真實 Windows 程序上觀察到孤兒程序。

### 同一類問題：資源比清理先釋放（F01）

`AnalysisJobs.analyze_live()` 在 `finally` 就釋放共用接單槽，但 `GameManager` 之後才開始重啟引擎（recovery）。重啟還沒完成時，Review 分析已經能進來。共同模式是：**「釋放資源」和「清理／恢復真的完成」沒有綁在一起。**

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| asyncio | Python 非同步模組 | Python 內建，用 `async`／`await` 寫「等待時先做別的事」的程式。 |
| coroutine | 協程 | 用 `async def` 定義、可以在 `await` 處暫停的函式。 |
| Task | 任務 | 被排進 asyncio 執行的協程，可以被取消、可以等它結束。 |
| await point | 等待點 | 程式寫 `await` 的地方，也是取消例外會被丟出來的位置。 |
| CancelledError | 取消例外 | task 被取消時，在等待點收到的例外。 |
| asyncio.shield | 取消保護 | 包住一個工作，外面被取消時裡面的工作不會跟著被取消，但外面不會等它。 |
| idempotent | 冪等 | 做一次和做很多次結果一樣，例如重複按「取消」不會造成額外影響。 |
| epoch（generation） | 代數 | 每次重啟引擎程序就加 1 的編號，用來分辨「這是哪一代程序」，避免舊工作的結果或停止動作影響新程序。 |
| characterization test | 特徵測試 | 先把「目前的錯誤行為」寫成會失敗的測試，修好後轉綠，證明測試真的抓得到這個錯。 |
| mutation check | 變異檢查 | 故意把修補還原（或改壞），確認對應的測試會重新失敗；測試沒失敗就代表它其實沒在保護這段程式。 |

## 實驗：有沒有 shield 的差別

（補充，非來源內容；2026-10-28 實際執行過，Python 3.12）

```python
import asyncio
log = []

async def slow_exit():
    await asyncio.sleep(0.5)                 # 假裝等程序結束
    log.append("（背景）程序真的結束了")

async def worker(shielded):
    try:
        await asyncio.sleep(10)              # 假裝在跑分析
    except asyncio.CancelledError:
        log.append("收到第一次取消，開始清理")
        if shielded:
            await asyncio.shield(slow_exit())
        else:
            await slow_exit()
        log.append("清理完成")
        raise

async def main(shielded):
    log.clear()
    t = asyncio.create_task(worker(shielded))
    await asyncio.sleep(0.1); t.cancel()     # 第一次取消
    await asyncio.sleep(0.1); t.cancel()     # 清理中，第二次取消
    await asyncio.gather(t, return_exceptions=True)
    log.append("worker 已結束")
    await asyncio.sleep(0.8)
    print("shield" if shielded else "無保護", log)

asyncio.run(main(False)); asyncio.run(main(True))
```

實際結果：

| 情況 | log 順序 | 代表什麼 |
|---|---|---|
| 無保護 | 開始清理 → worker 已結束 | 清理被打斷，**永遠沒做完**；「清理完成」也沒印出 |
| shield | 開始清理 → worker 已結束 → （背景）程序真的結束了 | 清理在背景跑完了，但 **worker 沒等它**就結束 |

結論：`shield` 只能保證清理不被殺掉，**不能**保證「釋放資源之前清理已經完成」。〈另一個專案〉 的 `analyze_review` 有用 `shield`，但它保護的是「HTTP 請求斷線」那一層；`cancel_review` 是直接對內層 task 呼叫 `cancel()`，所以擋不住。

### 實驗二：兩次 cancel 的時間差

（補充，非來源內容；2026-10-29 實際執行過，Python 3.12）把上面的 worker 改成清理時等 0.2 秒，比較「兩次 cancel 連續呼叫」和「中間隔 0.05 秒」：

| 情況 | 結果 | 代表什麼 |
|---|---|---|
| 連續呼叫兩次 `cancel()`（task 還沒機會執行） | 只收到一次 `CancelledError`，清理**有**做完 | task 還沒跑之前的多次取消會合併成一次 |
| 第一次 cancel 後先讓 task 進入清理，再 cancel 第二次 | 清理被打斷 | 真正危險的是「清理進行中」才來的第二次取消 |

所以問題是否發生，取決於兩次取消之間有沒有讓出執行權（中間有沒有 `await`）。這也是為什麼這類問題很難靠一般測試抓到，必須用可控的時序（例如事件、barrier）刻意製造。

### 陷阱：`await` 已完成的東西不會讓出執行權

（2026-10-29 〈另一個專案〉 C2 實測，Python 3.12.10）直覺上「寫了 `await` 就會讓別的 task 跑一下」，但不一定：

- `await` 一個**已經完成**的 future，會直接拿到結果，不會讓出控制權。
- Python 3.12 的 `asyncio.gather()` 對**已完成**的子項目有同步快速路徑：如果傳進去的 task 都已經做完，回傳的 future 一建立就是完成狀態，`await gather(...)` 不會讓出。

〈另一個專案〉 關機時的 `await asyncio.gather(startup_task)` 就是這種情況（引擎早就啟動好了），所以三次 `cancel()` 之間其實**完全沒有讓出**，三次合併成一次，清理不會被打斷。C1 設計審查推論「這裡至少會讓出一輪」，用追蹤程式實測後被推翻。

## 解法：把清理交給一個 task，被取消的人只負責等

（2026-10-29 已實作在 〈另一個專案〉，簡化版）

```python
async def _finish_cleanup(self, cleanup):
    task = asyncio.create_task(cleanup)        # 清理有自己的 task
    cancelled = False
    while not task.done():
        try:
            await asyncio.shield(task)         # 外面被取消，裡面照跑
        except asyncio.CancelledError:
            cancelled = True                   # 再被取消：記下來，回頭繼續等
    task.result()                              # 清理自己出錯就往外拋
    if cancelled:
        raise asyncio.CancelledError           # 清理完成後才把取消傳出去
```

在 `except CancelledError:` 裡呼叫它時，用 `contextlib.suppress(CancelledError)` 包住、再寫 `raise`，拋出的就是**原本那一個** `CancelledError`。和前面實驗的差別：只用 `shield` 時 worker 不等清理就結束；加上迴圈之後 worker 會一直等到清理真的完成，才讓外層的 `finally` 釋放資源。

配套的三件事：

1. `_stop()` 改成**確認程序結束後**才清掉 `self.process`，萬一還是失敗，`close()` 還找得到程序。
2. 回收 reader、把 status 設成 error 放進 `finally`，連逾時（kill 之後仍等不到結束）也會做。
3. 呼叫端的取消改成冪等：已經取消過的工作，再收到取消只等待、不再 `cancel()`。

```mermaid
sequenceDiagram
  participant C as 呼叫者
  participant W as 分析 worker
  participant K as cleanup task
  participant P as KataGo 程序
  C->>W: 第一次 cancel()
  W->>K: 建立 cleanup task，shield 等待
  K->>P: terminate() 並等待結束
  C->>W: 第二次 cancel()
  Note over W: 只打斷 shield 外層，記下後繼續等
  P-->>K: 程序結束（確認）
  K-->>W: 清理完成
  W->>C: 拋出原本的 CancelledError，之後才釋放接單槽
```

*圖說：* 第二次取消只會打斷 worker 對 `shield` 的等待，不會打斷 cleanup task；worker 回頭繼續等，直到程序確認結束、清理做完，才把取消往外傳。這是 〈另一個專案〉 B2 修補的控制流程，已用真實子程序與真實 KataGo 驗證。

## 圖解

```mermaid
sequenceDiagram
  participant C as 呼叫者（取消請求）
  participant W as 分析 worker
  participant P as KataGo 程序
  participant S as 接單槽
  C->>W: 第一次 cancel()
  W->>P: terminate()
  W->>W: await 等程序結束
  C->>W: 第二次 cancel()
  Note over W: CancelledError 打斷等待<br/>kill 與 reader 回收都沒執行
  W->>S: finally 釋放接單槽
  Note over P: 程序是否結束：未知
  Note over S: 下一個工作已經可以進來
```

*圖說：* 第一次取消讓 worker 開始清理；清理還在等程序結束時，第二次取消把等待打斷。worker 依然走 `finally` 釋放接單槽，但 KataGo 程序有沒有真的結束沒人確認。這是 〈另一個專案〉 F02 的控制流程（Work 用記憶體替身重現，非真實程序）。

## 心得與注意事項

- **「取消」要設計成冪等**：已經在取消中，再收到取消就只等結果，不要再丟一次 `cancel()`。Python 3.11 以後可以用 `task.cancelling()` 看目前有幾個待處理的取消請求（補充）。
- **清理要有唯一擁有者**：把清理交給一個不會被請求者取消的獨立 task，請求者只「等」它，而且等待要有上限（補充）。
- **資源釋放要跟清理結果綁在一起**：清理確認完成才釋放；逾時或結果未知時，要標成「狀態未知」，不能當成正常結束。這正是 〈另一個專案〉 研究的政策方向（安全收斂後才發布最終狀態）。
- **先清參照再等待很危險**：`_stop()` 一開始就 `self.process = None`，一旦後面被打斷，就連「要去殺哪個程序」都不知道了。
- **重複取消不一定來自使用者亂按**：〈另一個專案〉 的一般關機流程會對同一個 worker 發出三次 `cancel()`：`main.py` 的 lifespan 呼叫一次 `begin_shutdown`，`manager.close()` 又呼叫一次，`provider.close()` 再取消一次。C1 設計審查逐行追過之後發現：
  - 第二次和第三次之間沒有任何 `await`，會**合併**成一次。
  - 真正關鍵的是第一次和第二次之間那個 `await gather(startup task)`：只要它讓 worker 先跑到 `_stop()` 的 `await process.wait()`，第二次取消就會打斷清理。
  - 所以要問的不是「呼叫了幾次 cancel」，而是「兩次 cancel 之間，被取消的 task 有沒有機會跑到清理裡的 `await`」。

  **2026-10-29 實測更正**：那個 `await gather(startup task)` 因為 startup task 已經完成而**沒有讓出**（見上方「`await` 已完成的東西不會讓出執行權」），三次取消全部合併，關機時清理沒有被打斷。真正會打斷清理的是 Review 的兩次 DELETE（取消按鈕接著換頁），已用測試重現並修正。教訓：時序推論一定要用可控的測試驗證。
- **重構時把函式拆出來，兩邊都呼叫，就多了一次取消**：查 git 歷史發現，〈另一個專案〉 原本只在 `close()` 裡做一次 invalidate；Batch D 把它抽成 `begin_shutdown()`，lifespan 和 `close()` 各呼叫一次，卻沒有加「已經關閉就直接返回」的防護。拆函式時要問：這個函式重複呼叫安全嗎？
- **停引擎要限定「自己用的那一代」**：每次重啟引擎，generation（代數，也叫 epoch）就加 1。取消時的 `_stop()` 會停掉「目前」的程序，不管它是誰、哪一代啟動的。所以一個還在排隊、從沒用過新引擎的工作被取消，也會停掉別人剛恢復好的引擎。解法方向是記下自己實際使用的代數，取消時只有代數相同才停。
- **修好提早釋放，原本沒作用的晚釋放就變成必經路徑**：〈另一個專案〉 的 live 接單槽原本在 worker 結束時就釋放（太早，這就是 F01），後面還有一行 release，看起來多餘、其實沒作用。把提早釋放改掉之後，後面那行就成了唯一的釋放點；但它位在 finally 裡幾個 `await` 之後，關機逾時取消時會被跳過，接單槽就洩漏了。修 bug 時要檢查「原本被掩蓋的路徑」。
- **作業系統差異會影響後果**：Windows 上 asyncio 子程序的 `terminate()` 會呼叫 `TerminateProcess` 強制結束，所以 〈另一個專案〉 目前在 Windows 上留下孤兒程序的機率低；但在 Linux 上 `terminate()` 只送 SIGTERM，程序可以不理會，這時「kill 備援被跳過」的後果就嚴重得多（補充）。
- **只用假的 provider 測不出來**：FakeProvider 沒有真正的等待時序。〈另一個專案〉 的 Gate 要求用原型別 provider 加受控 OS 子程序做確定性測試，再用真實 KataGo 驗收。
- **控制時序的技巧**：用一個「代理程序物件」包住真實子程序，讓它的 `wait()` 先卡在一個 `asyncio.Event` 上，測試就能精準地在「清理正在等程序結束」的那一刻送出第二次取消；程序有沒有真的結束，再用 Windows API 查 pid（不相信 provider 自己回報的狀態）。
- **縱深防禦會互相遮蔽 mutation 檢查**：〈另一個專案〉 修補有好幾層（受保護的 cleanup、保留程序參照、status 放 finally、呼叫端冪等）。單獨還原其中一層時，其他層還擋著，測試照樣通過，看起來像「這層沒用」。解法是替每一層找它**單獨負責**的情境寫測試（例如 kill 之後仍等不到結束的逾時路徑），或做「同時還原好幾層」的組合 mutation。〈另一個專案〉 最後 13 個 mutation 全部被抓到。
- **〈另一個專案〉 的修補狀態**：2026-10-29 已實作幾項修補並通過測試，尚未 merge。

## 相關筆記

- [Windows 路徑分隔符：用 pathlib 比對檔案清單會誤判](Windows-路徑分隔符-用-pathlib-比對檔案清單會誤判.md)：同屬 python 分類、Windows 專屬陷阱
- [local-mcp-toolbox：本機 MCP 工具箱實作紀錄](../mcp/local-mcp-toolbox-本機-MCP-工具箱實作紀錄.md)：同樣是「取消時要把子程序收乾淨」的問題（取消下載要結束整個程序樹）

## 更新紀錄

- 2026-10-28：建立（來源：Claude 對話（標題未公開）；實驗程式為整理筆記時補充並實際執行）
- 2026-10-29：加入「兩次 cancel 的時間差」實驗、關機流程重複取消的推論、Windows 與 Linux 的 terminate 差異（來源：同一個 Claude 對話的全專案盤點）
- 2026-10-29：補充關機時三次取消的合併分析、重構拆函式造成重複呼叫、停引擎限定代數（epoch）、修好提早釋放後晚釋放變成必經路徑（來源：Claude 對話（標題未公開）的 C1 設計審查）
- 2026-10-29：加入「`await` 已完成的東西不會讓出」、shield 迴圈的實際解法與圖解、控制時序的測試技巧、縱深防禦遮蔽 mutation 檢查；更正關機三次取消的推論（實測不會打斷清理）（來源：Claude 對話（標題未公開））
