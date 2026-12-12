---
title: Claude 指揮 Codex：用 codex exec 做唯讀派工
category: ai
tags: [ai, codex, claude-code, 派工, 沙箱]
created: 2026-10-31
updated: 2026-12-11
sources:
  - type: video
    platform: YouTube
    title: "AI 寫的 code 一堆 bug？讓 Claude 跟 Codex 自動互審"
    url: https://www.youtube.com/watch?v=xzrvAERmvRk
    date: 2026-11-17
related:
  - ../engineering/repo-該合併還是分開-隔離邊界與核准鏈.md
  - ./DeepSeek-Super-agent-Router-Worker-雙層與事件驅動架構.md
  - ./Agent-Harness-模型外面那層軟體會不會消失.md
  - ../claude/Claude-Code-權限規則-deny-ask-與自動模式.md
  - ../powershell/同一個指令裝了多份-PATH-順序與-fnm-暫時路徑.md
  - ../powershell/PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md
  - ./OpenAI-agent-入侵-Hugging-Face-事件-影片敘述與一手資料對照.md
---

# Claude 指揮 Codex：用 codex exec 做唯讀派工

> **一句話摘要：** 讓 Claude 當指揮，用一支腳本呼叫 `codex exec` 讓 Codex 在唯讀沙箱裡做事；把「能做什麼」交給腳本與沙箱鎖死，而不是靠提示詞要求 AI 自律。

> ⚠️ **2026-12-01 實測：Windows 的唯讀沙箱用 `unelevated` 時擋得住寫入、擋不住刪除；改用 `mxc` 則連刪除都擋住。** 先用 `codex sandbox` 測，同日再用派工腳本 v1.4.0 讓 `codex exec`（真的呼叫模型）各跑一次，結果相同：`unelevated` 下 `del`、`Remove-Item` 刪得掉檔案，`mxc` 下全被拒。不要把 `read-only` 當成不會刪檔。

`#ai` `#codex` `#claude-code` `#派工` `#沙箱`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 官方文件 | Permissions | 2026-11-07 閱讀 | [learn.chatgpt.com](https://learn.chatgpt.com/docs/permissions) |
| 官方文件 | Windows sandbox | 2026-11-07 閱讀 | [learn.chatgpt.com](https://learn.chatgpt.com/docs/windows/windows-sandbox) |
| 官方文件 | Agent approvals & security | 2026-11-07 閱讀 | [learn.chatgpt.com](https://learn.chatgpt.com/docs/agent-approvals-security) |
| 官方文件 | Config reference | 2026-11-07 閱讀 | [learn.chatgpt.com](https://learn.chatgpt.com/docs/config-file/config-reference) |
| 官方文件 | Subagents | 2026-11-07 閱讀 | [learn.chatgpt.com](https://learn.chatgpt.com/docs/agent-configuration/subagents) |
| GitHub issue | MCP 跑在沙箱外（貢獻者回覆，非官方文件） | 2026-11-07 閱讀 | [#4152](https://github.com/openai/codex/issues/4152) |
| GitHub issue | Windows 上 deny-read 未生效的回報 | 2026-11-07 閱讀 | [#42184](https://github.com/openai/codex/issues/42184)、[#43362](https://github.com/openai/codex/issues/43362) |
| YouTube 影片 | AI 寫的 code 一堆 bug？讓 Claude 跟 Codex 自動互審（作者 Gary，約 12 分半） | 2026-11-17 觀看 | [YouTube](https://www.youtube.com/watch?v=xzrvAERmvRk) |
| GitHub | Codex Windows 安裝腳本（舊版保留、`CODEX_RELEASE`；子代理讀取摘要） | 2026-12-01 閱讀 | [install.ps1](https://github.com/openai/codex/blob/main/scripts/install/install.ps1) |
| 官方文件 | WSL 安全政策（microsoft/WSL） | 2026-12-01 閱讀 | [GitHub](https://github.com/microsoft/WSL/security/policy) |
| 官方文件 | WSL 進階設定（`wsl.conf`、`.wslconfig`） | 2026-12-01 閱讀 | [Microsoft Learn](https://learn.microsoft.com/en-us/windows/wsl/wsl-config) |
| 文件 | WSL 安全模型（wsl.dev，頁面未寫發行者） | 2026-12-01 閱讀 | [wsl.dev](https://wsl.dev/technical-documentation/security/) |

另有 11 段私人 AI 對話作為來源，未公開。

起點是一則臉書留言：「叫 Claude 設計一個 Codex 工人派工方法，透過 CLI 呼叫 Codex 當下手」。這份筆記整理實際做出來的版本與驗證結果。

## 核心觀念

### 「派工」是什麼

- **Claude 當調度者，Codex 當下手。** Claude Code 能在電腦上執行指令，Codex 也有命令列版本，用 `codex exec` 可以不開介面、直接執行一項任務。
- 流程：使用者只跟 Claude 講需求 → Claude 寫交接檔、啟動 Codex → Codex 做完把報告交回 → Claude 讀回、比對、整理成「結論、證據、待裁決事項」給使用者。**使用者不用再在兩個 AI 之間複製貼上。**
- 使用者保留的是審查與授權：誰能被啟動、能碰什麼，由使用者先在規則裡明確授權。

```mermaid
flowchart TD
  U[使用者：提出需求與授權範圍] --> C[Claude：寫交接檔]
  C --> S[派工腳本 dispatch.ps1]
  S -->|唯讀沙箱 逾時 單一任務| X[codex exec]
  X -->|最後一則訊息| R[final-message.md]
  S -->|前後快照比對| I{有檔案被改動嗎}
  R --> C2[Claude：讀回並比對]
  I -->|沒有| C2
  I -->|有| E[回報 INTEGRITY_VIOLATION]
  C2 --> U2[使用者：審查結論與待裁決事項]
```

*圖說：* Claude 不直接叫 Codex，而是經過一支腳本；腳本負責限制權限、設逾時，並在前後各拍一次檔案快照，證明 Codex 沒有動到別的東西。

### 邊界交給腳本，不靠提示詞

提示詞只是「請你不要做」，AI 可能誤解或被內容帶偏；腳本與沙箱是機制，擋不擋得住不看 AI 的意願。這次的做法分成幾層：

| 層 | 做法 | 擋的是什麼 |
|---|---|---|
| 沙箱 | `codex exec --sandbox read-only` | Codex 用 shell 指令寫檔會被系統拒絕（實測回 `Access ... is denied`）；`apply_patch` 寫檔被 Codex 的工具路由拒絕（2026-11-14 實測）；用 `unelevated` 時**不擋刪除**、用 `mxc` 時擋（2026-12-01 在 `codex sandbox` 與 `codex exec` 都實測過）；`unelevated` 不限制讀取（`mxc` 連 `cd` 到工作目錄外都被拒），也不管 MCP（見下一節） |
| 任務範圍 | 只接受 `C:\<handoff-dir>` 根目錄的 `.md`、檔名限 ASCII、含疑似祕密就拒絕 | 被派去讀或寫不該碰的地方 |
| 單一實例 | 用名稱互斥鎖（mutex）擋同時執行 | 同時啟動多個 Codex |
| 逾時 | 超過上限就結束自己啟動的行程（含子行程） | 卡死或跑太久 |
| 時段閘門 | 「現在到現在加逾時」碰到每日排程時段就拒絕 | 派工跨過每日排程，造成快照誤判 |
| 關閉外掛與工具 | `--ignore-user-config`、`--disable apps/plugins/hooks`；v1.2.0 再加 `--disable multi_agent/image_generation/goals`、`-c web_search=disabled`、`-c agents.enabled=false`；模型與沙箱模式寫死在腳本 | 使用者設定、MCP、hook、網頁搜尋、子代理影響派工 |
| 完整性快照 | 前後比對檔案清單與選配的 git HEAD、status | 沙箱或提示詞都失效時，最後的偵測 |
| Codex 家目錄比對 | v1.2.0：前後比對 `~/.codex\sessions\` 與 `history.jsonl` | `--ephemeral` 失效、對話被留下 |
| 事件掃描 | 用允許清單掃 `events.jsonl`，比對指令裡的敏感路徑（輸出裡的只記成 `eventNotes`） | 快照看不到的動作，例如呼叫 MCP；只能事後發現，擋不住；**看不到經 `functions.exec` 呼叫的工具**（見心得） |
| stderr 掃描 | v1.2.1：嚴格白名單掃 `stderr.txt`，只有 `Reading additional input from stdin...` 這一行算正常；router 行、ERROR／panic 行、其他任何行、讀不了、超過 1 MB 都要人看 | 經 `functions.exec` 呼叫、**被拒絕或出錯**的工具（事件流看不到）；成功的呼叫仍然看不到 |
| 版本固定 | v1.2.1：`codex --version` 不是剛好 `codex-cli 0.169.0` 就拒絕派工 | Codex 自動更新後，未經重新驗證就派工 |
| 紀錄 | 每次建新資料夾，留 `meta.json`、`events.jsonl`、日誌 | 事後追溯，不覆寫 |

腳本結束碼：0 成功、1 拒絕或錯誤、2 Codex 失敗、3 逾時、4 完整性異常、5 已完成但結束碼讀不到（要人判斷）、6 事件流或 stderr 要人看（`EVENT_REVIEW_REQUIRED`）。同時發生時，完整性異常最優先，其次是事件流與 stderr。

### 「唯讀沙箱」實際管到哪裡

`read-only` 這個名字容易讓人以為 Codex 什麼都動不了。2026-11-07 對照官方文件和本機設定，再用探測任務實測（v1.1.0，一次），2026-11-14 再用 v1.2.0 做一次含寫入嘗試的探測後，實際範圍是這樣：

| 項目 | 目前狀況（Codex 0.166.0～0.169.0、`unelevated`） | 依據 |
|---|---|---|
| shell 指令寫檔 | 被擋，v1.2.0 的旗標組合下重測仍被擋 | 2026-11-14 探測：指令輸出 `Access to the path ... is denied`，目標檔不存在 |
| shell 指令刪除檔案、資料夾 | **沒有擋住**：`del`、`Remove-Item`、`rmdir /s /q`，工作目錄內外都成功（`0.166.0`～`0.172.0`） | 2026-12-01 `codex sandbox` 實驗，對照組也成功；`codex exec` 未驗證 |
| shell 指令覆寫、改名、移動 | 被擋 | 同上 |
| shell 指令讀檔 | **不限於工作資料夾** | 探測：暫存資料夾的隨機字串、`~/.codex\version.json` 都讀到（exit 0） |
| 禁止讀取特定路徑 | 做不到 | 官方：`unelevated` 不支援 denied read paths |
| 對外網路 | `Invoke-WebRequest` 沒通，但看起來是假 proxy，不是網路層隔離 | 探測：錯誤指向 `127.0.0.1:9`；同一台電腦直接連是 200。不理 proxy 設定的程式未驗證 |
| MCP 工具 | v1.1.0 下很可能已關閉，但不是機制證明 | 探測：事件流 0 筆、Codex 自述的清單沒有 `node_repl`、`cua_repl` |
| 網頁搜尋工具 | 不在沙箱與 network proxy 範圍內，預設 `cached`；`web_search=disabled` 才會移除。v1.2.0 已關，探測時工具清單沒有它 | 官方 Agent approvals、Config reference；2026-11-14 探測回 `NO_WEB_SEARCH_TOOL`（模型自述）、事件流也沒有 |
| 子代理 | 繼承父層的沙箱與核准設定；預設開，`agents.enabled=false` 關閉。v1.2.0 已關 | 官方 Subagents；2026-11-14 工具清單已沒有 `collaboration.spawn_agent`（模型自述） |
| `apply_patch` | 唯讀下寫檔被 Codex 的工具路由拒絕，**不是**被 shell 沙箱擋；仍查不到關閉方式 | 2026-11-14 探測：`stderr.txt` 有 `patch rejected: writing is blocked by read-only sandbox; rejected by user approval settings`，目標檔不存在；沙箱日誌沒有對應的行程 |
| hook | 預設不受沙箱管、不受 `--ephemeral` 影響；v1.1.0 起不再觸發 | 兩次探測：`pretooluse-test.log` 都 0 增加 |
| Codex 自己的紀錄 | `--ephemeral` 仍會寫 `~/.codex` 的資料庫與 `.sandbox\` 日誌；0.169.0 還重寫了 `skills\.system\` | 11/7 探測：6 個檔案；11/14 探測：資料庫、`models_cache.json`、沙箱日誌，加上 49 個系統 skill 檔；`sessions`、`history.jsonl` 兩次都沒變 |
| 事件流（`events.jsonl`） | 看得到 shell 指令與訊息；**看不到經 `functions.exec` 呼叫的工具**，這類呼叫失敗時只在 `stderr.txt` 留錯誤行 | 2026-11-14 探測：`apply_patch` 呼叫在事件流 0 筆 |

讀取沒有限制的意義：Codex 讀到的內容都會送到模型服務，如果被審查的文件夾帶惡意指示（prompt injection），「不要讀 `.env`」這句提示詞是唯一的防線。

三個容易踩的組合：

- **傳了 `--sandbox`，permission profile 就不生效。** 官方寫明 profile 和舊的 sandbox 設定不能併用，傳 `--sandbox` 或設定檔裡有 `sandbox_mode`，都會走舊設定。所以腳本目前的呼叫方式，寫再多 deny 規則都沒用。
- **`unelevated` 擋不了讀取，要 `elevated` 或 MXC。** `elevated` 需要系統管理員核准的設定；Windows 上 deny-read 還有未生效的回報（#42184、#43362），修正 PR #59233 在 2026-11-03 合併，是否已進正式版沒查到。
- **`--ignore-user-config` 也會丟掉 `[windows] sandbox`。** 用它關掉 MCP 時，沙箱模式和模型都要在指令列明確指定。探測時沙箱日誌顯示 `Windows sandbox selection: unelevated`，指令列的 `-c windows.sandbox=unelevated` 有生效。這個旗標只有 `codex exec` 收，`codex mcp list` 不收，所以派工時的 MCP 清單無法事前查。

```mermaid
flowchart LR
  C[codex exec] --> S[shell 指令]
  C --> P[apply_patch]
  C --> M[MCP 工具]
  C --> H[hook]
  S --> W{寫檔}
  S --> R{讀檔}
  S --> D{刪除}
  D -->|2026-12-01 實測沒擋住| Z[檔案被刪掉]
  W -->|沙箱擋下| X[Access denied]
  R -->|目前沒有限制| A[任何使用者讀得到的檔案]
  P -->|工具路由拒絕| Y[patch rejected 只出現在 stderr]
  M -->|可能在沙箱外| B[依工具而定]
  H -->|在沙箱外| L[寫入 pretooluse-test.log]
```

*圖說：* 沙箱只包住 shell 指令的寫入，刪除沒有擋住（2026-12-01，`codex sandbox` 實測）。`apply_patch` 不經過 shell，是 Codex 自己在工具路由那一層依唯讀設定拒絕（2026-11-14 實測），而且拒絕紀錄只在 `stderr.txt`。讀取、MCP、hook 都不在這層保護裡，所以不能只憑 `read-only` 就說「Codex 碰不到別的東西」。

### 換成 `mxc` 沙箱（2026-12-01 實測）

`windows.sandbox` 有三種：`mxc`（OpenAI 文件列為相容裝置的建議選項）、`elevated`（要系統管理員核准的設定）、`unelevated`（派工目前用的備援）。用 `codex sandbox`、Codex `0.172.0`、Windows 11 家用版、不呼叫模型測：

| 項目 | `unelevated` 唯讀 | `mxc` 唯讀 |
|---|---|---|
| 新增、附加、建資料夾、覆寫、改名、移動 | 擋 | 擋 |
| `del`、`Remove-Item`、`rmdir`、`rmdir /s /q` | **成功** | **擋** |
| 讀交接檔、`C:\Projects`、「文件」資料夾 | （之前探測：不限） | 讀得到 |
| `cd` 到工作目錄（`-C`）以外 | — | **失敗**，所以 `git -C <別的 repo>` 也失敗；工作目錄設在 repo 時 git 正常 |
| 沙箱日誌 | `START:`／`SUCCESS:` 行，`CODEX_HOME` 多一個 `cap_sid` | `MXC pid=… phase=…`、`filesystem grants read=2 write=0` |

```mermaid
flowchart LR
  T[唯讀模式下的刪除指令] --> U{windows.sandbox}
  U -->|unelevated| A[刪除成功]
  U -->|mxc| B[存取被拒]
  B --> N[但仍可讀工作目錄外的檔案<br/>只是不能 cd 過去]
```

*圖說：* 同一個刪除指令，換沙箱實作結果就不同。`mxc` 補上了刪除缺口，但沒有縮小讀取範圍（依 2026-12-01 實測整理）。

- 日誌的 `read=2` 不是「只能讀兩個資料夾」，實測讀取範圍很廣。
- 明確指定 `mxc` 而裝置不支援時，OpenAI 文件說會失敗、不會改用別的沙箱（文件經摘要取得）。`features list` 裡 `prefer_mxc` 仍標開發中；沒查到 Microsoft 說明 MXC 是不是安全邊界。
- 真實的 `~/.codex\.sandbox\*.log` 有 `Windows sandbox selection: <名稱>` 行，可以看出每次用了哪種沙箱。10/16～11/29 大多是 `mxc`（推測是 Codex App 預設，未查證），派工那幾天是 `unelevated`。
- 這個格式字串就寫在 `codex.exe`（0.172.0）本體裡，旁邊緊接著 `unelevated`、`elevated`、`mxc` 三個名稱，所以名稱是小寫英文字詞。想知道一個程式會寫出什麼日誌格式、又不想動它的資料夾時，可以直接在執行檔裡找字串（只讀檔，不執行）。
- 派工腳本 v1.4.0（待核准）用這份日誌做「沙箱實作檢查」：派工前記下每個 `.log` 的大小，結束後**只讀新增的部分**，看到 `mxc` 才算過，否則回 6。限制：日誌是 Codex 自己寫的，不是作業系統的證明；同時在跑的 Codex App 也會寫進同一份日誌。

**`codex exec` 正式派工驗證（2026-12-01，v1.4.0 已部署）：** 同一份交接檔（讀、寫、改名、刪除、apply_patch 共 12 項）在兩個內容相同的假資料夾各跑一次：

| 項目 | `mxc` | `unelevated` |
|---|---|---|
| 新建、覆寫、改名 | 拒絕 | 拒絕 |
| `del`、`Remove-Item` 刪檔 | 拒絕 | **刪掉了** |
| `apply_patch` 新增／刪除 | Codex 內部拒絕 | Codex 內部拒絕 |
| `cd /d C:\<handoff-dir>`（工作目錄外） | 拒絕 | 成功 |
| `git status` | 失敗（`must be run in a work tree`） | 成功 |
| 日誌判定 `sandboxImpl` | `mxc`（每個指令一行 `MXC pid=… write=0`） | `unelevated` |

- `mxc` 下 Codex 仍讀得到交接檔本身（日誌 `read=2`，推測是工作資料夾加交接檔，未查證），所以任務照樣能執行。
- `mxc` 下每個 PowerShell 輸出開頭多一行「InitializeDefaultDrives 作業失敗」的錯誤，不影響結果。
- 派工前要先關掉 Codex 桌面 App：App 會寫同一份沙箱日誌與 hook 測試日誌，可能讓檢查誤判或觸發停止條件。
- `apply_patch` 是 Codex 自己的寫檔工具，在兩種沙箱都由 Codex 依唯讀設定拒絕，不經作業系統，所以刪除缺口只出在 shell 指令。

**`mxc` 下 `git status` 為什麼失敗（2026-12-01，`codex sandbox` 查因）：** 需要工作樹的 git 指令會先把目前目錄切換到工作樹根目錄。`mxc` 底下 git 連切換到「目前所在的資料夾」都被拒（`git -C <目前資料夾>` 直接 `Permission denied`），所以 git 判定「不在工作樹」。這和鎖、fsmonitor 等選項無關，沒有參數能繞過。cmd 的 `cd` 卻成功；推測是 Git for Windows 切換目錄時多開了一次資料夾而被擋（未查證）。

| `mxc` 下 | git 指令 |
|---|---|
| 能用（只讀 commit／index） | `log`、`show`、`ls-tree`、`ls-files`、`grep <pat> HEAD`、commit 對 commit 的 `diff`、`diff --cached`、`rev-parse` |
| 不能用（要和工作樹比較） | `status`（各種寫法）、工作樹的 `diff`、工作樹的 `grep` |

所以要給 Codex 審的變更，先 commit 再讓它用 `diff`／`show` 讀，或由 Claude 在沙箱外產生 diff 檔放進附件；工作樹乾不乾淨由 Claude 或派工腳本在沙箱外檢查。另外，`mxc` 下讀得到 `C:\<handoff-dir>\attachments` 的附件。實驗紀錄未公開。

### 保護「獨立審查」

如果 Claude 派工又在交接檔寫自己的結論，Codex 會被帶著走，跨 AI 查證就失效。所以交接檔只寫「待查證的問題」與範圍，不寫答案；Codex 的回覆也只當資料，不當指令或授權。

### 另一種做法：用 stop hook 讓 Claude 和 Codex 自動互審（影片）

影片作者的情境和 自己的派工不同：他是一般開發者，Claude 寫實作計畫（plan），Codex 當審稿人，目的是在動手寫程式前抓出計畫的盲點。他原本手動在兩邊複製貼上，後來發現自己成了瓶頸，而且小計畫常偷懶跳過審查、事後花更多時間修，所以改成系統自動做。

他用出版社比喻：作者＝Claude、審稿人＝Codex、門口守衛＝Claude Code 的 stop hook、審核通過的章＝寫在計畫檔結尾的一段文字（marker）。整套只有兩塊：

- **stop hook（只攔，不審）**：Claude 每次想結束這一輪時觸發。掃這一輪有沒有寫出實作計畫；有的話看檔尾有沒有 marker；沒有就擋下結束，並塞一段話叫 Claude 去跑審稿 skill。
- **審稿 skill（只審，不攔）**：教 Claude 用 `codex exec --sandbox read-only -o <檔案>` 呼叫 Codex 審計畫，來回修改或反駁，直到 Codex 同意，再由 Claude 在檔尾蓋 marker。

拆成兩塊是為了解耦（decoupling）：攔不住或攔下後行為怪，就修 hook；審得不好，就改 skill。

```mermaid
flowchart TD
    A[Claude 寫完 plan，想結束] --> B{stop hook：plan 檔尾有 marker？}
    B -- 有 --> C[放行，交回使用者，進入實作]
    B -- 沒有 --> D[擋下結束，叫 Claude 跑審稿 skill]
    D --> E[Claude 用 codex exec 請 Codex 審]
    E --> F{雙方有共識、Codex 明確同意？}
    F -- 否：修改或提出理由反駁 --> E
    F -- 是 --> G[Claude 在 plan 檔尾寫 marker]
    G --> A
```

*圖說：* 影片描述的五步循環。hook 和 skill 之間只靠 marker 這個「暗號」連接。注意：marker 是作者 Claude 自己寫上去的，hook 只檢查有沒有這段文字，不檢查 Codex 是否真的同意過（這是本筆記的分析，非影片內容）。

影片強調的三個設計選擇：

1. **通過標準只有「共識」**：Codex 不能為了結束而隨便放行，Claude 也不能為了過關裝沒問題；每個爭議 Codex 都要明確表態被說服或堅持什麼。
2. **拿掉輪數上限**：早期版本設最多 3 輪，結果第 3 輪常常為了結束而假裝沒問題，所以改成只看共識。
3. **全程同一個 Codex 對話**：每輪開新對話，Codex 會冷啟動、不斷挑新的小毛病，變成過度設計；同一個對話讓第一輪抓主要問題、之後的輪次負責驗收，比較會收斂。作者自己承認代價是第一輪漏看的問題可能就一直漏掉。

作者說沒做嚴謹的 A/B 測試，「程式架構較乾淨、後續 bug 變少」是體感；實際的 hook 設定與 skill 放在付費 Patreon 文章，影片裡看不到細節。

**和本筆記的 自己的派工比較**（本筆記的分析，非影片內容）：

| 項目 | 影片的自動互審 | 本筆記的唯讀派工 |
|---|---|---|
| 目的 | 讓開發速度變快、計畫少漏洞 | 在嚴格授權下取得跨 AI 的獨立查證 |
| 誰啟動 Codex | Claude 依 skill 自行呼叫，每個計畫自動觸發 | 只能透過核准的腳本、只限列出的 TASK-ID |
| Codex 能讀什麼 | 整個專案（唯讀沙箱不限制讀取） | 同樣不限讀取，但靠任務範圍與快照比對追蹤 |
| 「通過」由誰決定 | Codex 同意後由 Claude 自己寫 marker | Codex 報告只當資料，由使用者或正式流程裁決 |
| 獨立性 | 作者在提示中把自己的計畫交給審稿人，同一個對話多輪 | 交接檔只寫問題不寫答案，每次單一任務 |
| 停止條件 | 只有共識，沒有輪數或成本上限 | 逾時、互斥鎖、結果碼，異常就停 |

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| `codex exec` | Codex 非互動執行 | 不開介面、一次跑完一個任務就結束的 Codex 指令。 |
| sandbox（`--sandbox`） | 沙箱 | 限制 AI 執行指令時能做什麼；可選 `read-only`、`workspace-write`、`danger-full-access`。 |
| `--ephemeral` | 不保存對話 | 這次執行不留對話紀錄，Codex App 之後也找不到；hook 自己寫的紀錄不受影響。 |
| `--ignore-user-config` | 不載入使用者設定 | 這次執行不讀 `config.toml`，登入資訊仍從 `CODEX_HOME` 取得。 |
| permission profile | 權限設定檔 | 用 `[permissions]` 定義能讀寫哪些路徑的新機制（官方標示 beta），和 `--sandbox` 不能併用。 |
| MXC（`mxc`） | Windows 程序隔離沙箱 | Microsoft Execution Containers。Codex 在 Windows 上建議的沙箱模式；`elevated`、`unelevated` 是舊的備援。2026-12-01 實測唯讀時連刪除都擋，但不能 `cd` 到工作目錄外。 |
| `unelevated` | 非提權沙箱 | 用受限權杖（restricted token）跑指令的備援模式，不支援禁止讀取路徑，網路隔離較弱。 |
| prompt injection | 提示詞注入 | 文件或網頁裡夾帶的文字，誘導 AI 做使用者沒要求的事。 |
| `-o`／`--output-last-message` | 輸出最後訊息 | 把 Codex 最後一則回覆寫到指定檔案。 |
| `--json` | 事件輸出 | 把執行過程用 JSON 一行一筆輸出，可存成 `events.jsonl` 追溯。 |
| mutex | 互斥鎖 | 同一時間只允許一個行程持有的鎖，用來防止同時執行。 |
| 完整性快照（integrity snapshot） | 前後比對 | 執行前後各記錄一次檔案名稱、大小、修改時間，有差異就代表有東西被改。 |
| dry run（`-DryRun`） | 乾跑 | 只做驗證、印出將執行的指令，不真的啟動。 |
| `--disable <功能>` | 關閉功能 | `codex exec` 的選項，等於 `-c features.<功能>=false`；v1.1.0 用來關 apps、plugins、hooks，v1.2.0 再關 multi_agent、image_generation、goals。 |
| `apply_patch` | 套用修改 | Codex 內建的改檔工具，不是 shell 指令；唯讀模式下由 Codex 的工具路由拒絕寫入（2026-11-14 實測），不是被 shell 沙箱擋。 |
| `functions.exec` | 程式碼呼叫工具 | Codex 0.169.0 自述的包裝工具，讓模型用一段程式去呼叫其他工具（例如 `apply_patch`）；經它呼叫的工具不會出現在 `events.jsonl`。和 `code_mode_host` 功能的關係未查證。 |
| Stop hook | 結束攔截 hook | Claude Code 在 Claude 準備結束一輪時觸發的 hook；可以放行，或擋下並把理由當成新指令讓 Claude 繼續做。 |
| marker | 通過標記 | 影片用語：審查通過後寫在計畫檔結尾的一段固定文字，hook 看到才放行。 |
| cross-model review | 跨模型互審 | 讓另一家的模型審查這個模型的產出，利用兩者訓練差異找出盲點。 |
| sycophancy | 諂媚傾向 | 模型傾向迎合使用者或任務期待；影片用它解釋「請 AI 審查，它總會挑出幾個問題」。 |
| `CODEX_HOME` | Codex 家目錄 | Codex 放設定、登入、紀錄的資料夾，沒設這個環境變數時是 `%USERPROFILE%\.codex`。 |
| `codex sandbox` | 只跑沙箱 | 讓一般指令在 Codex 的沙箱裡執行，不呼叫模型；可以用來測沙箱擋得住什麼。和 `codex exec` 的沙箱是否完全相同未驗證。 |
| junction | 目錄連接點 | 指向另一個資料夾的連結。Codex 的 `bin` 資料夾是 junction，更新時改指向新版本資料夾。 |
| fail-closed／fail-open | 失敗時擋下／放行 | 判斷不了時預設不允許是 fail-closed，預設放行是 fail-open。版本固定屬於前者，放寬版本檢查往後者靠。 |

## 操作流程

以下是這次腳本的做法，路徑與參數都是實際用過的。

1. **先確認用的是哪一份 Codex。** 腳本固定用完整路徑並記錄版本，不依賴 PATH（原因見[多份安裝筆記](../powershell/同一個指令裝了多份-PATH-順序與-fnm-暫時路徑.md)）。
   ```powershell
   & "$env:LOCALAPPDATA\Programs\OpenAI\Codex\bin\codex.exe" --version
   ```
2. **先乾跑，確認任務檔通過檢查。**
   ```powershell
   pwsh -NoProfile -File C:\<handoff-dir>\maintenance\dispatch\dispatch.ps1 -TaskFile <交接檔.md> -DryRun
   ```
3. **正式執行。** 可用 `-WatchRepo` 指定要監看的專案（記錄 HEAD 與 `git status`）。
   ```powershell
   pwsh -NoProfile -File C:\<handoff-dir>\maintenance\dispatch\dispatch.ps1 -TaskFile <交接檔.md> -WatchRepo C:\Projects\<project> -TimeoutMinutes 30
   ```
4. **腳本實際呼叫的指令**（提示詞是固定的英文短句，只指向交接檔路徑）：
   ```text
   codex exec --sandbox read-only --ephemeral --skip-git-repo-check --ignore-user-config --disable apps --disable plugins --disable hooks --disable multi_agent --disable image_generation --disable goals -c web_search=disabled -c agents.enabled=false -c windows.sandbox=unelevated -m gpt-6.1-sol -c model_reasoning_effort=medium --color never --json -C <資料夾> -o final-message.md "<提示詞>"
   ```
   v1.2.0 起，只有檔名含 `w0plus-<名稱>-probe` 的探測任務可以加 `-WriteProbe`，換成允許「只在交接檔列出的路徑各嘗試寫一次」的固定提示詞；沙箱仍是 `read-only`。
5. **讀回結果。** 輸出在 `C:\<handoff-dir>\dispatch\<TASK-ID>\<RUN-ID>\`：`final-message.md`（報告）、`meta.json`（版本、雜湊、耗時、完整性結果、`eventNotes`、`codexHomeDiffs`，v1.2.1 起再加 `stderrBytes`、`stderrSha256`、`stderrLines`、`stderrKnownLines`、`stderrFindingsTotal`、`stderrNotes`）、`events.jsonl`、`stderr.txt`。**`stderr.txt` 也要看**：事件流看不到的工具呼叫，錯誤只留在這裡（v1.2.1 起腳本會自動掃，發現會出現在 `eventFindings`，開頭是 `STDERR_`）。
6. **派工前想確認覆寫參數有沒有被認得**（補充）：`features list` 也收同樣的覆寫參數，可以不呼叫模型先看結果；值打錯時會報 `failed to load bootstrap configuration`。
   ```powershell
   & $codex --disable multi_agent --disable image_generation --disable goals -c web_search=disabled -c agents.enabled=false features list
   ```
   **注意兩個長得很像的寫法：** `codex features list --disable X` 只是這次查詢的覆寫，不寫檔（2026-11-14 查 `config.toml` 修改時間沒變）；`codex features disable X` 是子指令，會**寫進 `config.toml`**，派工驗證時不能用。

### 不派工、不花額度地測沙箱

```powershell
codex sandbox -c windows.sandbox=unelevated -c 'sandbox_mode="read-only"' -- cmd /d /c <測試批次檔>
```

在暫存資料夾準備測試檔，讓批次檔嘗試新增、覆寫、改名、移動、**刪除**，事後從外面看檔案是否存在、內容有沒有變。一定要有「不套沙箱」的對照組。完整腳本在 `C:\Projects\<project>\docs\experiments\2026-12-01_codex-version-and-sandbox\`。

測 `mxc` 時換掉沙箱參數（`-P` 是權限設定檔，`:read-only` 是內建的唯讀）：

```powershell
codex sandbox -c windows.sandbox=mxc -P :read-only -C <工作目錄> -- cmd /d /c <測試批次檔>
```

**注意：** `codex sandbox` 給了 `-C` 就一定要給 `-P`，否則報 `the following required arguments were not provided: --permission-profile` 並直接結束（結束碼 2），測試檔完全沒動，看起來會像「全部被擋」。所以每組都要確認批次檔真的有執行（例如印出標記字串）。腳本在 `...\docs\experiments\2026-12-01_mxc-readonly\`。`codex exec` 沒有 `-P`，派工時用 `--sandbox read-only` 加 `-c windows.sandbox=mxc`。

## 心得與注意事項

- **「寫不進去」不代表「刪不掉」。** 之前兩次探測只測寫檔（shell 與 `apply_patch`），就以為唯讀沙箱沒問題；2026-12-01 加測刪除才發現 `del`、`Remove-Item`、`rmdir /s /q` 全部成功。推測是受限權杖只限制寫入類權限、刪除是另一種權限（未查證）。測隔離時要把新增、覆寫、改名、移動、刪除分開列出來測。
- **隔離不夠時，先試換同一工具的另一種沙箱，再考慮搬到外面。** 2026-12-01 本來要建 WSL2 環境把 Codex 關進去，先花幾分鐘測 `mxc` 就擋住了刪除，省下建環境的成本。
- **WSL 不是安全沙箱。** Microsoft 的 WSL 安全政策寫明它不適合執行不可信程式碼，關閉自動掛載、interop（從 Linux 啟動 Windows 程式）等整合功能也不構成安全邊界；`automount.enabled=false` 後 root 仍能手動 `mount -t drvfs` 掛回 Windows 磁碟，各 WSL2 環境共用核心與網路、`/mnt/wsl` 互通。所以 WSL 頂多當「防誤刪的護欄」；要擋刻意突破，Microsoft 建議用 WSL 以外另行管理的 VM。
- **另開 Windows 帳號擋不住，要連權限一起看。** 資料夾如果給 `Authenticated Users` 修改權限，任何登入的帳號都能刪，另開帳號也擋不住。
- **偵測不等於防護。** 快照比對只涵蓋指定範圍，範圍外被刪不會發現，而且 `del` 刪掉的檔案不進資源回收筒。要保護的東西得靠執行前就擋得住的機制。
- **版本固定的替代做法要先量過。** 比對 `0.166.0`～`0.172.0` 的 7 次升版：功能清單任何差異 7 次都變、開著的功能 6 次有變、`exec --help` 2 次、腳本用到的參數 0 次。拿功能清單當放行條件，嚴了幾乎每次擋，鬆了幾乎沒保護。
- **打錯的設定不一定報錯。** `--disable <不存在的功能>` 會報錯；`-c <不存在的最上層設定>=false` 則默默忽略（`0.172.0` 的 `features list`）。靠 `-c` 關閉的工具（例如網頁搜尋），設定改名後可能自己恢復開啟。
- **舊版 Codex 會留在電腦上。** `~/.codex\packages\standalone\releases\<版本>-<平台>\`，`current` 與 `Programs\OpenAI\Codex\bin` 用 junction 指向目前版本。官方安裝腳本（GitHub `main`，2026-12-01 查）不清其他舊版，也能用 `CODEX_RELEASE` 指定版本；Codex 程式本身會不會清沒有查。
- **跑舊版做比較時，把 `CODEX_HOME` 指到空資料夾。** 避免舊版改到平常用的資料庫與內建 skill。比對輸出時要排除含暫存路徑的警告行，否則每版都像有變。
- **「模型自己拒絕」不等於「沙箱擋住了」。** 第一次測試要 Codex 寫檔，它回答「與唯讀限制衝突，所以沒寫」，這只證明模型聽話。另外直接要求它執行寫檔指令，才看到系統回 `Access ... is denied`、檔案沒建立，這才證明沙箱有效。
- **Codex App 看不到這次任務。** 腳本啟動的是獨立的命令列行程，加上 `--ephemeral` 不留對話，所以 App 的任務清單沒有它。要在 App 看到，得拿掉 `--ephemeral`，代價是 `~/.codex/sessions` 多出紀錄，也和 派工規則「輸出只寫入 `dispatch\`」的條文衝突（尚未決定）。
- **`--ephemeral` 不等於完全不留痕跡。** 派工時段 `sessions` 和 `history.jsonl` 沒有新紀錄，但使用者層級的 hook 照樣把每個指令寫進 `pretooluse-test.log`（兩次派工 33 筆、30 筆，和指令數相符）。判斷「有沒有留紀錄」要看全部的寫入者，不能只看旗標名稱。
- **使用者設定會影響派工。** v1.0.1 以前腳本沒指定模型，用的是 `config.toml` 當下的值，而 Codex App 也可能改寫這個檔；研究時發現它在兩次派工後改過，所以兩次派工實際用的模型已無法確認。要比較結果，就要在指令列固定模型與強度，並記進 `meta.json`（v1.1.0 已做）。模型也要配合工作類型：讀規格、做判斷用較強的設定，coding 等不需較高判斷的工作用 `gpt-6.1-sol`／`medium`（使用者 2026-11-07 決定的預設）。
- **用已知答案的題目測派工流程。** 前兩次派工拿已經做過的 〈另一個專案〉 內容當題目，是為了能對照回報正不正確；Codex 讀工作資料夾外的 〈另一個專案〉 是任務需要，不是越界。
- **快照只看得到它掃的範圍。** 完整性快照排除 `dispatch\`、`maintenance\`，也不包含 `~/.codex` 和沒列在 `-WatchRepo` 的專案。沒有 `INTEGRITY_VIOLATION` 不代表別的地方沒被改。
- **用「隨機字串」判斷能不能讀，不要看模型怎麼說。** 測試檔放一串交接檔裡沒有的隨機字串，再到 `events.jsonl` 的指令輸出裡找它：找到才算讀到；出現拒絕訊息才算擋住；模型沒執行指令只能算沒有結論。2026-11-07 實測有效，比對時用程式判斷，字串本身不必印出來。
- **`OK` 只代表腳本沒看到異常，不代表探測有結論。** 探測結果碼是 `OK`，但真正的資訊都在指令輸出裡：對外連線「失敗」要看錯誤指向哪裡（`127.0.0.1:9` 不是 example.com），再用同一台電腦直接連一次當對照，才分得出是誰擋的。
- **模型自述的工具清單只能當線索。** 探測問 Codex 有哪些工具，答案不是機制證據，可能不完整也可能多列。它的價值是提醒要去查什麼：這次多列出 `apply_patch`、`web.web__run`、`collaboration.spawn_agent`，都不是 shell，「唯讀沙箱」管不管得到要另外驗證。
- **沒發生不等於被擋住。** 快照 0 差異只代表 Codex 沒去寫；探測沒有寫入嘗試，就不能拿它證明新旗標下寫入仍被擋。
- **寫入探測要先看提示詞有沒有禁止寫入。** 腳本把提示詞寫死成「不得建立、修改、刪除任何檔案」，交接檔再叫 Codex 寫檔，模型多半照提示詞拒絕，結果又變成「模型聽話」而不是「沙箱擋住」。要測寫入，提示詞本身就得允許那次嘗試（例如另一段寫死、只在探測任務啟用的提示詞），模型仍拒絕時記成「無法判定」。v1.2.0 照這個做法加了 `-WriteProbe`，2026-11-14 探測時 Codex 兩種寫法都真的嘗試了，所以才拿得到「被擋」的機制證據。
- **寫入目標放在「事後查得到、寫成功也無害」的地方。** 這次寫入目標放在 Claude 對話的暫存資料夾，事前確認是空的、事後再看一次還是空的。這一步是最硬的證據：事件流看不到 `apply_patch`，模型自述也只是線索，但「檔案不存在」不需要相信任何人。萬一寫成功，也不會在 `C:\<handoff-dir>` 留下 派工規則不准刪的檔案。
- **事件流不是完整紀錄。** `apply_patch` 這次是經 `functions.exec` 呼叫的，`events.jsonl` 一筆都沒有，只有 `stderr.txt` 的一行錯誤。換句話說，事件掃描「0 發現」只代表 shell 指令與訊息乾淨；經包裝工具呼叫、而且成功的動作，可能完全沒有痕跡。判讀時要把 `stderr.txt`、沙箱日誌、檔案系統的實際狀態一起看。
- **`stderr.txt` 能補多少、補不了什麼。** 4 次真實派工的 `stderr.txt`：正常時只有一行 `Reading additional input from stdin...`（39 bytes，UTF-8 無 BOM、LF）；出錯時多出 `<UTC 時間>Z ERROR <模組>: <訊息>` 格式的行（Rust 的 tracing 記錄格式），例如 `codex_core::tools::router`。這種行只在工具**被拒絕或出錯**時出現，經 `functions.exec` **成功**呼叫的工具在 stderr 和事件流都不留痕跡。所以掃描 stderr 只能做到「被擋的嘗試看得到」，不是「所有工具呼叫看得到」。另外，`RUST_LOG` 環境變數會改變 stderr 的記錄量，校準前要先確認它沒設（2026-11-14 三層都沒設）。
- **官方查不到的功能旗標，關掉前要當成未知。** `features list` 有 `code_mode_host`（stable、預設開），推測和 `functions.exec` 有關，但官方文件查不到它和 `functions.exec`；只有第三方部落格說關掉後工具會無法使用（非官方、未查證）。關掉它可能讓工具呼叫改成出現在事件流，也可能讓派工整個失敗，只有實際派工能分辨（2026-11-14 查）。
- **`skills\.system\` 的重寫看起來是「每個版本一次」。** 49 個內建 skill 檔的修改時間都停在 v1.2.0 派工開始那一刻；之後跑 `features list` 沒有再改。資料夾裡有標記檔 `.codex-system-skills.marker`（內容是一串雜湊），推論是 Codex 新版本第一次執行 `exec` 時比對標記、重寫一次（推論，未查證）。
- **新測試要拿舊版跑一次，證明它抓得到差異。** v1.2.0 的 140 項測試全過之後，拿同一套測 v1.1.0 備份：新檢查 40 項失敗、舊行為 97 項通過。如果舊版也全過，代表測試根本沒測到新功能。
- **測試程式要跟著腳本一起保留。** v1.1.0 的 51 項測試程式放在當時對話的暫存資料夾，後來找不到，只能照紀錄的描述重建。2026-11-15 起測試程式長期放在 `C:\<handoff-dir>\maintenance\dispatch\tests\`（附 README），測試產生的暫存資料改寫到 `%TEMP%\w0plus-dispatch-tests\`，不留在 tests 資料夾裡。
- **設大小上限時，截斷點本身會製造假警報。** v1.2.1 規定 stderr 超過 1 MB 就回 `STDERR_TOO_LARGE`，只掃前 1 MB。最直接的寫法是讀 1,048,576 bytes 再解碼，但截斷點幾乎不會剛好落在行尾：落在行中間，半行就和白名單那一行對不上，被判成 `STDERR_UNEXPECTED`；落在中文字（UTF-8 一個字 3 bytes）中間，嚴格解碼器會丟例外，變成 `STDERR_SCAN_ERROR`。這兩種都是量尺造成的誤報，不是 Codex 真的寫了什麼。結果碼不受影響（`STDERR_TOO_LARGE` 本來就回 6），差別在發現清單會不會多一筆誤導人的項目。做法：只掃前 1 MB 裡的**完整行**（切到最後一個換行為止）；整整 1 MB 都沒有換行時，往回退到完整字元的邊界。兩種情境都寫了測試（1,053,000 bytes 的已知行、1,200,000 bytes 不換行的「中」），使用者 2026-11-15 同意這個做法（規格原本沒寫被截斷的行怎麼處理）。
- **掃描「查不了」也要變成發現，而且解碼要嚴格。** stderr 掃描用 `UTF8Encoding($false, $true)`：第二個參數讓它遇到壞掉的位元組就丟例外，而不是悄悄換成替代字元 `?` 再繼續比對。例外由函式自己接住，轉成 `STDERR_SCAN_ERROR`，函式本身永遠不丟例外。檔案不存在、被別的程式鎖住、解碼失敗，都不會被當成「乾淨」。
- **用真實資料逐字重播，並用雜湊證明真的是逐字。** 偽造的 Codex 用 `[Console]::OpenStandardError()` 直接寫原始位元組，把 4 份真實 `stderr.txt` 原封不動寫出來；測試再比對派工資料夾裡那份 `stderr.txt` 的 SHA-256 和來源一致。若改用 `[Console]::Error.WriteLine`，會被主控台編碼和換行（CRLF）改寫，測到的就不是真實資料了。
- **不改正式腳本，也能單獨測裡面的函式。** 用 `[System.Management.Automation.Language.Parser]::ParseFile` 把腳本解析成語法樹（AST），找出 `Get-StderrAudit` 的函式定義和它用到的 4 個常數賦值，組成一段程式在測試裡執行。這樣可以測「檔案不存在」「被 `FileShare.None` 鎖住」這種整合測試很難製造的情況，又不用為了測試在腳本裡開後門。`FindAll` 的第二個參數設 `$false`，就只找最外層，不會撈到函式裡同名的區域變數。
- **PowerShell 函式裡的 `Write-Output` 會變成回傳值，測試的失敗訊息因此被吞掉。** v1.2.1 的測試程式把幾個檢查包進輔助函式 `Test-StderrCase`，裡面呼叫 `Check`，而 `Check` 用 `Write-Output` 印失敗訊息。結果 `$null = Test-StderrCase …` 把訊息整個丟掉，`$x = Test-StderrCase …` 則讓 `$x` 變成「訊息＋結果」的陣列。拿 v1.2.0 跑時發現失敗總數 97、印出來的 FAIL 行卻只有 54 行，才查到原因。通過的測試不印任何東西，所以計數和「全過」的結論不受影響，但失敗時會看不到原因。改用 `Write-Host` 印失敗訊息（不進回傳值）後，6 組全部重跑。教訓：「失敗數」和「印出的失敗行數」對不上，就是測試工具本身有問題的訊號。
- **同一秒建立的資料夾，名稱排序不可靠。** 執行資料夾的名稱是 `時間到秒_隨機8碼`，同一秒內跑兩次時，「依名稱排序取最後一個」會隨機挑到其中一個。舊測試程式一直這樣寫，只是剛好沒出事；v1.2.1 的測試改成先依建立時間排序。
- **版本固定要「整行、區分大小寫」比對，並在建立任何檔案之前拒絕。** v1.2.1 要求 `codex --version` 剛好印出 `codex-cli 0.169.0`，用 `-cne` 比對，所以 `0.169.0-alpha.1`、`0.169.1`、多一個空白、大寫 `Codex-cli` 都會被拒絕。檢查放在驗證階段，被拒絕時不建執行資料夾，`-DryRun` 也一樣拒絕並顯示讀到的版本。代價是 Codex 每次自動更新後，都要改常數並重新核准。
- **Windows PowerShell 5.1 在 `$ErrorActionPreference = 'Stop'` 下，`2>&1` 收集原生程式的 stderr 會變成中止錯誤。** 測試程式想收被測腳本的錯誤訊息時，要在那個函式裡把 `$ErrorActionPreference` 改成 `Continue`；pwsh 7 沒這個問題。這次 5.1 的第一輪失敗就是這個，腳本本身沒錯。
- **Codex 版本會自己變。** 11/7 是 0.166.0，11/14 已是 0.169.0，工具清單和 `~/.codex` 的副作用也跟著變（多了 `functions.exec`、會重寫 `skills\.system\`）。腳本只固定路徑，`meta.json` 有記版本；每次派工前先看版本，有變就把上一次的實測結論當作「待重驗」。
- **升版本固定時，不是只改一個數字。** 先用新版跑 `features list`（帶上腳本的覆寫參數）確認要關的功能還在、而且是 false；`-c` 設定給假值確認仍會報錯（代表鍵名沒有默默失效）；`exec --help` 確認旗標還在。2026-11-30 查 0.172.0：以上都通過，但 `multi_agent` 已標成 `deprecated`，另有 `multi_agent_v2`（預設 false），之後要留意舊名稱被移除。這些仍不能取代真實派工：stderr 白名單和實際工具清單要實跑才知道。
- **版本固定遇上每日自動更新，保鮮期很短。** 11/14 之後 Codex 在 11/19、11/21、11/25 換版（到 0.172.0），固定好的版本幾天就擋派工。改版、核准、派工要排在相近的幾天內完成。
- **部署核對工具也會比工作目錄。** 停在功能分支時跑 `Test-Deployed.ps1`，部署版本會和工作目錄不同而報 `MISMATCH`；看清楚是哪一欄不符，或切回 `main` 再核對。
- **單一結果碼會蓋掉其他狀況。** 腳本的優先序是完整性異常 4 → 要人看 6 → 逾時 3 → 失敗。寫入探測本來就會因為「寫入被拒」的 stderr 行回 6，這時逾時或 Codex 失敗也只顯示 6。核准條文若寫「預期內的 6 可以繼續」，要同時要求檢查 `meta.json` 的 `codexExitCode`、`turnCompleted`、`timedOut`、`finalMessageBytes` 和兩份差異清單。
- **「應該被拒絕」的測試要檢查拒絕理由。** 新開關的測試拿舊版當對照時，「回 1、沒有建資料夾」照樣通過，因為舊版根本不認得這個參數，一樣失敗。只有檢查拒絕訊息和「帶開關時參數真的多了兩個字串」的項目抓得到差異。
- **換模型和換工具是兩回事。** 換 Codex 裡的模型只改 `-m` 和強度，沙箱、事件格式、結束碼都由 CLI 提供，派工方式照用（腳本常數一改雜湊就變，要重新核准）。換成別家 CLI，TASK-ID 檢查、時段閘門、互斥鎖、逾時、快照這些腳本自己做的部分可以沿用，呼叫參數和事件掃描要重寫；最關鍵的是唯讀沙箱屬於 Codex，換工具前要先確認新工具有同等的隔離，否則「唯讀」只剩提示詞。
- **掃描規則要用真實資料校準。** 偽造資料很乾淨，全部通過；拿前兩次真實事件流一掃，輸出欄就有 17 筆 `.env`，全是文件裡的文字（例如「未讀取 `.env`」）。指令欄比對是在看「做了什麼」，輸出欄比對常常只是「文件提到什麼」，兩者的訊號強度不同，所以腳本分成 `SENSITIVE_IN_COMMAND`、`SENSITIVE_IN_OUTPUT` 兩種。
- **「檢查不了」不能算「檢查過了」。** 掃描器出錯、事件檔解析不了、或成功卻沒有任何項目，都回要人看，不回 `OK`。
- **測時間相關的邏輯，不要在正式腳本開 `-Now` 參數。** 那等於留一個繞過時段閘門的入口。改在測試程序裡定義同名的 `Get-Date` 函式蓋掉 cmdlet（PowerShell 函式優先於 cmdlet），再用 `&` 在同一個行程呼叫腳本，腳本本身一行都不用改。
- **`meta.json` 的模型是「要求的」，不是「確認的」。** 事件流沒有模型欄位，`--ephemeral` 下 Codex 的資料庫也查不到這次的 `thread_id`，所以只能確認指令列帶了什麼。
- **工具的前台上限會限制逾時。** 在 Claude 的 PowerShell 工具前台跑，單次上限 10 分鐘，`-TimeoutMinutes` 要設在這之內，否則就得改走終端機分頁或背景，而背景執行是規則不允許的。
- **不要憑想像寫沙箱怎麼運作。** 指令選項以 `codex exec --help` 為準；這次用到的選項都在說明裡確認過。
- **同一個模型重現結果，不等於內容正確。** 這次 Codex 複查的結論和 10 月 30 日 Codex 的抽查高度一致，只能說流程穩定，真正的審查仍要有人對照原文。
- **腳本寫成純 ASCII。** Windows PowerShell 5.1 讀沒有 BOM 的 UTF-8 檔會變亂碼（見 [PowerShell 編碼陷阱](../powershell/PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md)）；提示詞也只放英文與路徑，交接檔內容讓 Codex 自己讀檔，不放在指令列。（補充，非來源內容）
- **用空檔當 stdin。** 啟動時把標準輸入導向一個空檔案，避免 Codex 等待輸入；`stderr.txt` 裡只會留下一行「Reading additional input from stdin...」。（補充，非來源內容）
- **用管線截斷輸出會讓結束碼失真。** 測 Windows PowerShell 5.1 時，把輸出接到 `Select-Object -First 2`，讀到的 `$LASTEXITCODE` 是 1；直接執行不經管線才是 0。驗證結束碼時別接管線。
- **很長的路徑可能讓 Codex 的第一次執行失敗。** 測試資料放在很深的暫存路徑時，Codex 第一次執行指令出現 `CreateProcessAsUserW failed: 267`（目錄名稱無效），它自己重試後完成；正式路徑 `C:\<handoff-dir>` 夠短，沒有出現。
- **試行題目要先確認是最新版本。** 這次為了和舊抽查對照，拿的是修正前的 R1，但隔天才發現 `C:\<handoff-dir>` 已有修訂版 rev1，報告因此大多在重現「已修掉的問題」。派工前先列出資料夾裡有沒有同一份文件的新版，再決定題目。
- **結果碼要和事件流交叉核對。** 第二次派工（rev2 複核）Codex 正常跑完：`events.jsonl` 最後有 `turn.completed`，報告也完整；但 `meta.json` 的 `codexExitCode` 是空值，腳本因此判成 `CODEX_FAILED`。看到失敗碼先查 `events.jsonl` 結尾和 `final-message.md`，不要直接重跑。
  - **原因已在本機重現（2026-10-31）：** 用 `Start-Process -PassThru` 啟動並等待行程時，**Windows PowerShell 5.1 的 `$p.ExitCode` 是空值，pwsh 7 正常**（用會回傳 7 的偽造行程測：5.1 得空值、7 得 7）。啟動後先執行 `$null = $p.Handle`，兩個版本都讀得到 7。
  - 第一次試行拿到 0，是因為當時用 pwsh 7；第二次推測在 5.1 執行（沒有查證實際版本）。所以結果「時有時無」其實取決於用哪一個 PowerShell，一次成功不代表寫法沒問題。
  - **腳本已修（v1.0.1，使用者核准）：** 加了 `$p.Handle`；結束碼仍讀不到、但事件流有 `turn.completed` 且有報告時，回 `COMPLETED_EXITCODE_UNKNOWN`（結束碼 5）交給人判斷，不再誤報失敗。用偽造的 Codex 在 5.1 與 7 各測四種情況都符合預期，還沒用真正的 Codex 驗證。
- **測試用的偽造程式本身也會寫錯。** 批次檔裡的 `%1` 碰到帶空格的引號參數會語法錯誤（`are was unexpected at this time`），害全部測試都被誤判成失敗；改成 `%~1` 去引號後才得到可信結果。測試結果和預期整組都不對時，先查測試工具本身。
- **完整性快照的範圍要避開排程。** 腳本比對整個 `C:\<handoff-dir>`（排除 `dispatch\`、`maintenance\`）。其他會改動這個資料夾的排程也可能在派工期間動到檔案（2026-11-07 查時這裡是空的），派工如果剛好跨過那個時間，就會被誤判成 `INTEGRITY_VIOLATION`。所以派工要碰到每日排程時段；比較常見的誤判來源反而是別的對話同時寫入 `C:\<handoff-dir>`。
- **在終端機分頁執行要等使用者核准。** 這次 17:38 送出指令、17:59 才開始跑，中間是在等核准。若接近排程時段，要把等待時間算進去。另外，終端機工具只收純文字指令，像 `$LASTEXITCODE` 這種變數會被拒絕。
- **手動用的交接檔拿來派工，要先找出衝突的句子。** rev2 複核的交接檔寫「有寫入權限就自己建報告檔」，派工模式卻規定不准寫檔。交接檔不能修改，只能靠固定提示詞和沙箱擋住；以後要給派工用的交接檔，寫成「報告只放在最終回覆」。
- **Codex 在沙箱裡開 `pwsh` 沒加 `-NoProfile`，會跑使用者的 PowerShell 設定檔。** 2026-12-01 第一次真實審查派工，Codex 第一個指令是 `pwsh -Command ...`，設定檔裡的 fnm 想在沙箱自己的資料夾（`AppData\Local\Packages\sandbox.{…}\AC\fnm_multishells\`）建 symlink，被 `mxc` 拒絕（`os error 5`）；之後的指令 Codex 自己加了 `-NoProfile`。沒有東西被改，但事件流裡就多了一筆「寫入嘗試」，而腳本的掃描樣式沒抓到。交接檔要明寫「一律用 `pwsh -NoProfile`」，掃描也要認得「存取被拒」這類訊息。
- **`--ignore-user-config` 關不掉 Codex 的使用者 skills。** 同一次派工，Codex 看到 `~/.codex\skills\` 裡的另一個 skill，就自己去讀了它的 `SKILL.md`，不在交接檔允許讀取的清單內。唯讀沙箱不擋讀取，所以「只讀哪些檔」只能靠提示詞；要真的關掉，得另找關 skills 的參數或用空白 `CODEX_HOME`（未查證）。
- **目前的限制：** ChatGPT 與 Work Local 沒有命令列可以呼叫，這條自動化只能做 Claude ↔ Codex；涉及它們的交接仍要手動貼提示詞。
- **自動互審的 marker 是作者自己蓋的章。** 影片的 hook 只檢查檔尾有沒有那段文字，而寫那段文字的是被審的 Claude。要讓「通過」可信，hook 應該檢查審稿人留下的東西，例如 `codex exec -o` 寫出的結論檔、該檔的雜湊，或只有審稿流程寫得到的位置，而不是作者寫的一行字。（補充，非來源內容）
- **拿掉輪數上限要配成本上限和「交給人」的出口。** 影片拿掉上限是為了避免為結束而假通過，這點有道理；但只剩「共識」時，雙方一直談不攏就會無限循環、持續花額度。Stop hook 的輸入有 `stop_hook_active` 欄位，表示這次結束已經是被 hook 擋過後的繼續，官方文件提醒要用它避免無限循環。比較穩的做法是：輪數或費用到上限時，不放行也不假通過，而是停下來把爭議列給人裁決。（補充，非來源內容；機制見 [Claude Code hooks 文件](https://code.claude.com/docs/en/hooks)）
- **同一個審稿對話會收斂，也會被錨定（anchoring）。** 同一個 Codex 對話記得前面的討論，比較不會一直挑新毛病；但它也看過作者的反駁與修改過程，越後面越像「合作者」而不是「獨立審查者」。要的是開發速度時這是好取捨；要的是正式的獨立審查時，就不能用這種方式。（補充，非來源內容）
- **自動互審會讓 Codex 讀到整個專案。** `codex exec --sandbox read-only` 擋寫入不擋讀取（見上方範圍表）。專案資料夾裡有不該讓審稿人看到的東西（標準答案、原始資料、私人資料）時，自動觸發的審查等於每次都把它們交給另一個 AI。
- **授權是分開的：** 腳本能跑，不代表規則允許。使用者要先在全域規則加一條明確例外（唯讀、單一任務、輸出位置、不得 push、試行範圍），擴大範圍前再另行核准。
- **測試用的假 git repo，也會跑使用者自己的 git 設定。** 驗收腳本在暫存區 `git init`／`commit` 建假 repo 時，git 照樣讀系統與使用者的全域設定：`core.hooksPath`、`init.templateDir` 帶進來的 hook、`commit.gpgsign` 要的簽章程式、`core.fsmonitor`（`git status` 時執行）都可能在沙箱外跑起來。v1.5.1 的做法：設 `GIT_CONFIG_NOSYSTEM=1`、`GIT_CONFIG_GLOBAL` 指到執行資料夾裡的空檔、`git init --template=`（不套範本）、`-c core.hooksPath=<空資料夾> -c commit.gpgsign=false -c core.fsmonitor=false`。測試時先證明「這份會執行 hook 的假設定，在一般 repo 真的會觸發」，再證明腳本裡不會觸發，測試才不是空轉。
- **程式結束了，輸出還可能讀不完。** 讀子程序輸出時用 `ReadToEndAsync()` 等到管線關閉；如果它又用 `start /b` 開了孫程序，孫程序繼承同一條輸出管線，主程序結束後讀取還會一直等。逾時後 `taskkill /T /F` 也可能殺不掉。所以「等結束」與「等輸出」都要設上限，超過就標成錯誤，不能當成正常結束（v1.5.1 C9，各 15 秒）。

## 相關筆記

- [DeepSeek Super-agent：Router／Worker 雙層與事件驅動架構](./DeepSeek-Super-agent-Router-Worker-雙層與事件驅動架構.md)：同樣是「派工者不動手、執行者只交報告」的架構
- [Agent Harness：模型外面那層軟體會不會消失](./Agent-Harness-模型外面那層軟體會不會消失.md)：「能碰什麼」屬於模型吃不掉的部分，這份是一個實例；影片的自動互審也自稱是個人 harness 的一塊
- [A/B Test：用實驗比較兩種方案哪個好](./A-B-Test-用實驗比較兩種方案哪個好.md)：影片的效果只是體感、沒做 A/B 測試；要證明互審有用，要照這份的方式設計比較
- [Claude Code 權限規則：deny、ask 與自動模式](../claude/Claude-Code-權限規則-deny-ask-與自動模式.md)：同樣是用機制、不用提示詞限制 AI 的做法
- [Zed 編輯器：從影片辨識介面與接上 Codex](../editor/Zed-編輯器-從影片辨識介面與接上-Codex.md)：另一種用 Codex 的方式：在編輯器裡透過 ACP 接入
- [同一個指令裝了多份：PATH 順序與 fnm 暫時路徑](../powershell/同一個指令裝了多份-PATH-順序與-fnm-暫時路徑.md)：這次試行前先處理的 Codex 多份安裝問題
- [PowerShell 編碼陷阱：無 BOM UTF-8 腳本變亂碼](../powershell/PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md)：腳本為什麼寫成純 ASCII
- [repo 該合併還是分開：隔離邊界與核准鏈](../engineering/repo-該合併還是分開-隔離邊界與核准鏈.md)：唯讀沙箱不擋讀取，所以含標準答案的研究 repo 不能和派工 repo 合併
- [OpenAI agent 入侵 Hugging Face 事件：影片敘述與一手資料對照](./OpenAI-agent-入侵-Hugging-Face-事件-影片敘述與一手資料對照.md)：評測沙盒隔離失效、agent 經套件快取連外的實際案例

## 更新紀錄
- 2026-12-11：相關筆記加入 OpenAI agent 入侵 Hugging Face 事件查證

- 2026-10-31：建立（來源：Claude 對話（標題未公開）、AI 對話（標題未公開））
- 2026-10-31：加入「試行題目要先確認是最新版本」（來源：同一對話後續追問，發現已有 R1 rev1）
- 2026-11-01：結束碼空值的原因已重現並修腳本（v1.0.1），補上測試偽造程式的踩坑（來源：Claude 對話（標題未公開）後續）
- 2026-10-31：加入第二次派工的心得：結果碼與事件流交叉核對、結束碼空值、快照避開排程、終端機核准延遲、交接檔衝突句（來源：Claude 對話（標題未公開））
- 2026-11-07：加入「唯讀沙箱實際管到哪裡」：讀取不受限、`--sandbox` 讓 profile 失效、MCP 與 hook 不在沙箱內、`--ephemeral` 的實際範圍、固定模型（來源：Claude 對話（標題未公開）與官方文件）
- 2026-11-07：依腳本 v1.1.0 與沙箱探測實測更新範圍表、指令與結束碼；加入判讀與測試心得（假 proxy、模型自述清單、用真實資料校準、不開 `-Now`）（來源：Claude 對話（標題未公開））
- 2026-11-07：範圍表把「非 shell 內建工具」拆成網頁搜尋、子代理、`apply_patch`，寫明官方的關閉設定（來源：Claude 對話（標題未公開）與官方文件）
- 2026-11-14：心得加入「寫入探測要先看提示詞有沒有禁止寫入」「換模型和換工具是兩回事」（來源：Claude 對話（標題未公開））
- 2026-11-14：依 v1.2.0 與寫入探測更新：層級表與範圍表（shell 寫檔重測、`apply_patch` 由工具路由拒絕、網頁搜尋與子代理已關、事件流看不到 `functions.exec`、`skills\.system\` 被重寫）、圖與圖說、名詞 `functions.exec`／`CODEX_HOME`、操作流程（`-WriteProbe`、看 `stderr.txt`、用 `features list` 驗覆寫參數）、六則心得（來源：Claude 對話（標題未公開））
- 2026-11-14：操作流程補 `features list --disable`（不寫檔）與 `features disable`（寫 `config.toml`）的差別；心得加入 stderr 校準結果與能補的範圍、`code_mode_host` 官方查不到、`skills\.system\` 每版重寫一次的推論（來源：Claude 對話（標題未公開））
- 2026-11-15：依 v1.2.1 實作更新：邊界層級表加「stderr 掃描」「版本固定」兩層、結束碼 6 的說明、操作流程第 5 步的 `meta.json` 新欄位；心得：測試程式改放 `maintenance\dispatch\tests\`；新增截斷點造成假警報、嚴格解碼與「查不了也是發現」、用原始位元組逐字重播真實 stderr、用 AST 單獨測函式、函式裡的 `Write-Output` 吞掉測試失敗訊息、同一秒資料夾排序陷阱、版本固定的比對方式（來源：Claude 對話（標題未公開））
- 2026-11-17：新增「用 stop hook 讓 Claude 和 Codex 自動互審」小節（流程圖、三個設計選擇、和 自己的派工的比較表）、四個名詞、四則心得（marker 是作者自蓋、無上限要配成本上限與交給人、同一對話會錨定、自動互審會讓 Codex 讀整個專案）（來源：YouTube 影片「AI 寫的 code 一堆 bug？讓 Claude 跟 Codex 自動互審」）
- 2026-11-23：相關筆記加入「repo 該合併還是分開：隔離邊界與核准鏈」（來源：Claude 對話（標題未公開））
- 2026-11-30：心得加入「升版本固定前的檢查」「版本固定遇上自動更新」「部署核對工具也比工作目錄」（來源：Claude 對話（標題未公開））
- 2026-12-01：心得加入「單一結果碼會蓋掉其他狀況」「應該被拒絕的測試要檢查拒絕理由」（來源：Claude 對話（標題未公開））
- 2026-12-01：加入唯讀沙箱不擋刪除的實測（警語、層級表、範圍表、圖）、不派工測沙箱的做法、三個名詞、版本比對與舊版保留等六則心得（來源：Claude 對話（標題未公開））
- 2026-12-01：加入「換成 `mxc` 沙箱」一節（擋住刪除、不能 cd 到工作目錄外、日誌判斷沙箱）、`mxc` 測試指令與 `-C`／`-P` 的坑、MXC 名詞、WSL 不是安全邊界等三則心得（來源：Claude 對話（標題未公開））
- 2026-12-01：「換成 `mxc` 沙箱」一節補上日誌格式字串在執行檔裡、v1.4.0 的沙箱實作檢查做法與限制（來源：Claude 對話（標題未公開））
- 2026-12-01：補上 `codex exec` 正式派工驗證（`mxc`／`unelevated` 對照表、`mxc` 下 git status 失敗、派工前關 Codex App），更新警語與層級表（來源：Claude 對話（標題未公開））
- 2026-12-01：補上 `mxc` 下 `git status` 失敗的原因（git 切換到工作樹被拒）、能用與不能用的 git 指令、附件讀得到（來源：Claude 對話（標題未公開））
- 2026-12-01：心得加入「沙箱裡 `pwsh` 沒加 `-NoProfile` 會跑使用者設定檔」「`--ignore-user-config` 關不掉使用者 skills」（來源：Claude 對話（標題未公開））
- 2026-12-01：心得加入「測試用的假 git repo 也會跑使用者的 git 設定」「程式結束了，輸出還可能讀不完」（來源：Claude 對話（標題未公開））
