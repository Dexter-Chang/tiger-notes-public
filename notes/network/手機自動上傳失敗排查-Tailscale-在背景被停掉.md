---
title: 手機自動上傳失敗排查：Tailscale 在背景被停掉
category: network
tags: [network, tailscale, foldersync, android, 排查]
created: 2026-11-05
updated: 2026-11-05
sources: []
related:
  - Tailscale-設定總覽-電腦與手機.md
  - FolderSync-經-Tailscale-用-SMB-自動上傳到電腦.md
  - Android-私人-DNS-與-Tailscale-DNS-的查詢路徑.md
---

# 手機自動上傳失敗排查：Tailscale 在背景被停掉

> **一句話摘要：** 2026-11-05 清晨錄的語音沒有傳到電腦。電腦整夜開著、沒睡眠；FolderSync 的錯誤訊息顯示連線是從行動網路位址 `10.0.0.23` 發出的，不是手機的 Tailscale 位址，證明當時**手機的 Tailscale 被 Android 省電機制停掉了**。把 Tailscale 電池改成「不受限制」並開「永久開啟 VPN」解決（隔天早上待驗證）。

`#network` `#tailscale` `#foldersync` `#android` `#排查`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

> 圖片出處：使用者自己的 Android 手機 與電腦截圖。使用者每做一步就截圖回報，所以整個過程都有畫面可以對照。

## 核心觀念

### 排查的思路：從兩端往中間找

一條連線斷了，先分清楚是哪一端的問題，不要直接猜：

```mermaid
flowchart TD
  S[症狀：錄音沒有逐字稿] --> Q1{電腦有收到檔案嗎？<br/>看 inbox 與 processed.json}
  Q1 -->|有收到，沒處理| P[查 〈語音處理排程〉 排程]
  Q1 -->|沒收到| Q2{電腦當時開著嗎？<br/>開機時間、睡眠事件}
  Q2 -->|關機或睡眠| PC[電腦端問題]
  Q2 -->|一直開著| Q3{手機那邊失敗原因？<br/>FolderSync 錯誤訊息}
  Q3 -->|來源位址不是 100.x| TS[手機 Tailscale 沒在跑<br/>→ 電池、永久 VPN、休眠名單]
  Q3 -->|來源是 100.x 但被拒絕| SMB[電腦 SMB、防火牆、帳號]
```

*圖說：* 這次實際走過的判斷順序。每一步都有可以查的證據（檔案、事件紀錄、錯誤訊息），而不是推測。這張圖是依對話內容畫的。

### 最關鍵的證據：錯誤訊息裡的來源位址

```
java.net.SocketTimeoutException: failed to connect to /100.64.0.10 (port 445)
from /10.0.0.23 (port 39098) after 5000ms
```

| 片段 | 意思 |
|---|---|
| `SocketTimeoutException` | 等了一段時間都沒有回應，逾時放棄（不是被拒絕） |
| `/100.64.0.10 (port 445)` | 要連的是電腦的 Tailscale 位址、SMB 的 445 埠，目標沒錯 |
| `from /10.0.0.23` | **連線從哪個位址發出**。手機的 Tailscale 位址是 `100.64.0.11`；`10.0.0.23` 是電信業者分給手機的行動網路位址 |
| `after 5000ms` | 每次嘗試等 5 秒 |

連線如果有進入 Tailscale，來源一定是 `100.64.0.11`。來源是行動網路位址，代表手機上**根本沒有 Tailscale 的 VPN**，封包直接往行動網路送，當然找不到 `100.64.0.10`。

### 為什麼打開 App 之後就好了

使用者打開 Tailscale App 做 ping 時，一開始顯示 disconnected，幾秒後變成 connected：這是 App 被叫醒、重新建立連線的過程。之後手動同步只花 4 秒就成功。所以「手動測試都正常」不代表設定沒問題，**要看沒人操作時的結果**。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| SocketTimeoutException | 連線逾時 | Java 的錯誤類型：嘗試連線一段時間都沒回應。和「連線被拒絕」不同，通常代表封包根本到不了對方。 |
| 來源位址（source IP） | 發出連線的位址 | 錯誤訊息裡 `from /…` 的部分，可以看出連線走哪張網卡出去。 |
| 事件 1074 | 有人下令重開機 | Windows 系統紀錄，會寫是哪個程式、哪個使用者下令重新啟動。 |
| 事件 42／107 | 睡眠／喚醒 | Windows 系統紀錄（Kernel-Power），查電腦有沒有睡著。 |
| 背景用量上限 | Samsung 背景限制 | Samsung 電池設定，裡面有「休眠」「深度休眠」兩份名單，名單裡的 App 背景執行受限。 |

## 操作流程（實際經過）

### 第 1 步：使用者發現問題並先自己測試

- 清晨（05:06、05:07）錄的兩段語音沒有產生逐字稿。
- 手機 Tailscale App 對 `mypc` 做 ping：一開始 disconnected，幾秒後 connected。之後手機才能遠端打開資料夾，新的錄音也能自動上傳並產生逐字稿（20:39 那段）。
- 疑問：Tailscale 會斷線嗎？不會自動恢復嗎？還是電腦重開過？

### 第 2 步：查電腦端（排除電腦的問題）

```powershell
(Get-CimInstance Win32_OperatingSystem).LastBootUpTime
Get-WinEvent -FilterHashtable @{LogName='System'; StartTime=(Get-Date).AddDays(-3); Id=1,42,107,506,507,6005,6006,6008,1074,41}
Get-Service Tailscale | Select-Object Status, StartType
tailscale status
Get-ScheduledTask <語音處理排程> | Get-ScheduledTaskInfo
```

| 查到的 | 結果 |
|---|---|
| 開機時間 | 11/5 **13:10**，事件 1074：從開始選單手動重開機。清晨時電腦是開著的 |
| 睡眠／喚醒 | 近 3 天**沒有** |
| Tailscale 服務 | Running、啟動類型自動；`tailscale status` 看到 phone `active; direct` |
| 〈語音處理排程〉 | 執行中；`processed.json` 只有 20:39 那段，清晨的錄音**沒有傳到電腦** |

結論：電腦一直在等，是手機沒送出檔案。電腦上 Tailscale 服務的詳細日誌需要系統管理員權限，一般權限讀不到，所以先從手機端找證據。

### 第 3 步：查手機的省電設定

使用者照建議逐項檢查：

| 檢查項目 | 結果 |
|---|---|
| Tailscale 電池 | 「**最佳化**」 ← 問題所在 |
| FolderSync 電池 | 「不受限制」 |
| 休眠應用程式 | 只有翻譯、Google TV，沒有兩者 |
| 深度休眠應用程式（220 個） | 沒有 Tailscale、FolderSync |
| 永久開啟 VPN | 使用者這時到 VPN 頁開啟（原本是否開著未確認） |

### 第 4 步：看 FolderSync 的歷史與錯誤

- 11/5 05:09、05:11 兩次「即時同步」失敗，各卡約 1 分半；20:39 手動同步 4 秒成功。
- 點開 05:11 的失敗紀錄 →「錯誤」：`SocketTimeoutException … from /10.0.0.23`，證實當時 Tailscale 沒在運作。
- 更早的紀錄：10/26、10/29、10/30 中午 12:00 的「排程」同步也失敗，但圖示是**問號**、10 秒就結束，和這次的逾時不同，原因待查。10/25、10/29 凌晨有成功的紀錄。

### 第 5 步：修正並補傳

1. Tailscale 電池改「**不受限制**」（AI 在截圖中發現還是「最佳化」後提醒修改；改好後的畫面沒有截圖，待確認）。
2. 開「**永久開啟 VPN**」（已開）：設定 → 連接 → 更多連線設定 → VPN → Tailscale 齒輪。
3. FolderSync 按「即時同步」手動補傳：兩段清晨的錄音傳到 `inbox\<sub>`，21:00 已產生逐字稿與摘要，放在 `outbox\<sub>`、`0507`。

### 第 6 步：待驗證

- [ ] 確認 Tailscale 電池已經是「不受限制」。
- [ ] 隔天早上看 FolderSync：無人操作時的同步是綠色，就代表修好了。
- [ ] 點開中午 12:00「問號」失敗的卡片，看錯誤訊息。

## 圖解

### 使用者一開始的測試畫面

這三張也用在 [Tailscale 設定總覽](Tailscale-設定總覽-電腦與手機.md)：

*（截圖未公開：Tailscale 裝置清單）*

*圖說：* 手機 Tailscale App 首頁：Connected，Exit Node 是 None，phone 和 mypc 都是綠點。這是使用者打開 App 之後的狀態；在這之前 App 沒在背景運作。

*（截圖未公開：對 mypc 做 ping）*

*圖說：* ping 電腦的結果：Direct connection，前 4 次 120～146 ms，第 5 次後降到約 40 ms。

### FolderSync 的歷史與錯誤

*（截圖未公開：FolderSync 歷史：清晨兩次失敗、晚上成功）*

*圖說：* FolderSync 的 folderpair「SD CARD > SMB2」歷史紀錄。最上面綠色是 11/5 20:39 成功（已傳送 1、4 秒）；下面紅色驚嘆號是 05:11、05:09 失敗（已傳送 0、各約 1 分半）。

*（截圖未公開：失敗明細）*

*圖說：* 點開 05:11 那次：觸發來源是「即時同步」，已檢查的檔案 0、傳輸 0 B，代表連第一步「列出遠端資料夾」都沒做到。下方「錯誤」可以點開看完整訊息。

*（截圖未公開：錯誤訊息：SocketTimeoutException）*

*圖說：* 完整錯誤：`failed to connect to /100.64.0.10 (port 445) from /10.0.0.23 (port 39098) after 5000ms`。重點是 `from` 後面的來源位址不是 Tailscale 的 `100.x`，這就是破案的證據。下方有「複製到剪貼簿」可以把整段錯誤貼給 AI。

*（截圖未公開：歷史：10/29、10/30）*

*圖說：* 往下滑的較早紀錄：10/30、10/29 中午 12:00 的「排程」同步失敗，圖示是**問號**、10 秒結束；中間 10/29 02:13 即時同步成功（傳送 1 個檔案）。

*（截圖未公開：歷史：10/25、10/26）*

*圖說：* 更早：10/26 中午 12:00 排程同樣是問號失敗；10/25 11:35、06:31 兩次即時同步成功。

### 手機的省電設定

![Tailscale 電池：最佳化](../../assets/手機自動上傳失敗排查-Tailscale-在背景被停掉/06-Tailscale-電池-最佳化.jpg)

*圖說：* Tailscale（版本 1.104.5）的電池設定原本是「**最佳化**」，系統會依使用情況限制它在背景執行。這就是原因，要改成最上面的「不受限制」。

![FolderSync 電池：不受限制](../../assets/手機自動上傳失敗排查-Tailscale-在背景被停掉/07-FolderSync-電池-不受限制.jpg)

*圖說：* 對照：FolderSync 早就設成「不受限制」。只放寬 FolderSync、沒放寬 Tailscale，FolderSync 醒著也連不出去。

![背景用量上限](../../assets/手機自動上傳失敗排查-Tailscale-在背景被停掉/08-背景用量上限.jpg)

*圖說：* Samsung「背景用量上限」頁：「讓未使用的應用程式進入休眠」是關的，休眠應用程式 2 個、深度休眠應用程式 220 個。

*（截圖未公開：休眠應用程式）*

*圖說：* 休眠應用程式只有翻譯和 Google TV，沒有 Tailscale、FolderSync。

*（截圖未公開：深度休眠：F 開頭）*

*圖說：* 深度休眠清單 F 開頭的部分：Files by Google、Fit、Fitbit…，沒有 FolderSync。

*（截圖未公開：深度休眠：S～T 開頭）*

*圖說：* 深度休眠清單 S～T 開頭：Stremio、Tandem、Teams…TikTok，沒有 Tailscale（照字母它會排在 Tandem 附近）。

*（截圖未公開：深度休眠：T～U 開頭）*

*圖說：* 接續 T～U 開頭：（App 名稱略），同樣沒有 Tailscale。

### 補傳後電腦端的結果

*（截圖未公開：電腦 inbox 收到補傳的錄音）*

*圖說：* 手動同步後，電腦的 `C:\<data-dir>\<sub>\inbox\<sub>` 出現 `語音 <日期_時間>.m4a`、`語音 <日期_時間>.m4a`，修改時間是錄音當下的 05:06、05:07。

*（截圖未公開：電腦 outbox 產生逐字稿資料夾）*

*圖說：* 處理完後 `outbox\<sub>\1105` 底下有 `0506`、`0507`、`2039` 三個資料夾，每個裡面是音檔、逐字稿、摘要。補傳的錄音依檔名時間歸到 `0506`、`0507`。

## 心得與注意事項

- **錯誤訊息要整段看**。「failed to connect to 100.64.0.10」只說連不到；後半段的 `from /10.0.0.23` 才說出原因。這種「從哪裡出去」的資訊，在任何連線錯誤裡都值得找。
- **先排除電腦端**：開機時間、睡眠事件、服務狀態、檔案有沒有到，幾個指令就能確定是不是電腦的問題，省得在手機上亂改。
- **兩個 App 都要放寬**：只有 FolderSync 設「不受限制」不夠，負責連線的 Tailscale 也要。Android 預設是「最佳化」，安裝後不會自己改。
- **永久開啟 VPN 是第二道保險**：就算 Tailscale 被停掉，系統也會把它重新啟動。
- **手動測試成功不等於自動化沒問題**：手動時人正在用手機，App 是醒的；自動化的問題常常只在「沒人碰手機」的時段出現。
- **逐步截圖很有用**：使用者每做一步就截圖回報，AI 才能從畫面看出「Tailscale 還是最佳化」「錯誤是逾時不是被拒絕」「來源位址不對」這些關鍵。之後排查別的問題也照這個方式。
- 還沒解決的：中午 12:00 排程的「問號」失敗是另一種錯誤，等看到錯誤訊息再補進這份筆記。

## 相關筆記

- [Tailscale 設定總覽：電腦與手機](Tailscale-設定總覽-電腦與手機.md)：這次修正的設定在總覽裡的位置
- [FolderSync 經 Tailscale 用 SMB 自動上傳到電腦](FolderSync-經-Tailscale-用-SMB-自動上傳到電腦.md)：上傳流程與 FolderSync 設定
- [Android 私人 DNS 與 Tailscale DNS 的查詢路徑](Android-私人-DNS-與-Tailscale-DNS-的查詢路徑.md)：另一個手機端 Tailscale 問題（DNS）

## 更新紀錄

- 2026-11-05：建立（來源：Claude Code 對話 11/05 段落，使用者的 17 張截圖與電腦端查詢結果）
