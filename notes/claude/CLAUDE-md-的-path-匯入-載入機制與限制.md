---
title: CLAUDE.md 的 @path 匯入：載入機制與限制
category: claude
tags: [claude-code, CLAUDE.md, AGENTS.md, 匯入, context, cowork]
created: 2026-11-07
updated: 2026-11-26
sources:
  - type: web
    title: "How Claude remembers your project"
    url: https://code.claude.com/docs/en/memory
    date: 2026-11-07
related:
  - Claude-Code-權限規則-deny-ask-與自動模式.md
  - Claude-對話與-Code-的分工-記憶與權限不共用.md
  - learning-notes-Skill-設計紀錄.md
---

# CLAUDE.md 的 @path 匯入：載入機制與限制

> **一句話摘要：** 在 CLAUDE.md 裡寫 `@路徑` 會在啟動時把該檔展開、和 CLAUDE.md 一起放進 context，不靠 AI 自己決定要不要讀；但這只是整理用，**不省 context**，也**不保證 Claude 一定遵守**，而且在桌面 App 的 Cowork 工作階段，使用者層指向工作目錄外的匯入會被略過。

`#claude-code` `#CLAUDE.md` `#匯入` `#context` `#cowork`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | How Claude remembers your project（Claude Code 官方文件） | 2026-11-07 | [原始網址](https://code.claude.com/docs/en/memory) |

另有 1 段私人 AI 對話作為來源，未公開。

> 官方文件我是用網頁讀取工具讀的，這個環境連不到官方網站，所以原句沒有用第二個管道比對過，只確認和讀到的頁面文字一字不差。

## 核心觀念

### 匯入是機械式載入，不是 AI 自己決定要不要讀

CLAUDE.md 可以用 `@path/to/檔案` 匯入其他檔案，**匯入檔會被展開，和 CLAUDE.md 一起在啟動時放進 context**。所以把規則拆到別的檔案、再用 `@` 匯入，Claude 一定看得到；這和只在 CLAUDE.md 寫一句「請去讀某某檔」不同，那種情況要 Claude 自己決定有沒有去開檔。（後半句是官方對 AGENTS.md 的說明，同樣適用這個道理）

### 匯入不省 context，也不保證遵守

- 拆檔**只幫助維護與整理**，匯入檔仍然全部載入，用量沒有減少。
- CLAUDE.md 是 context，不是強制設定。**一定要擋的事，官方建議用 PreToolUse hook**，不要只靠文字規則（權限規則的實例見[權限規則筆記](Claude-Code-權限規則-deny-ask-與自動模式.md)）。
- 越具體、越簡短越容易被遵守。官方建議每個 CLAUDE.md 目標 200 行內；超過會在啟動時和 `/status` 出現警告。每個 CLAUDE.md、規則檔、`@path` 匯入都算一個獨立的檔案；各檔都沒超過，加起來超過合併上限時也會警告。

### 路徑與層數的規則

- 相對路徑、絕對路徑都可以。相對路徑是**相對於寫這行匯入的那個檔案**，不是相對於工作目錄。
- 被匯入的檔案還能再匯入別的檔案，**最多四層**。
- 路徑有空格要在每個空格前加反斜線；用引號包住的路徑**完全不會被匯入**。
- 匯入行如果放在 Markdown 的反引號或程式碼區塊裡**不會被解析**。反過來，在正文寫 `@README`（沒包反引號）就會真的匯入那個檔，所以文字裡要提到某個路徑但不想匯入，要用反引號包起來。
- 區塊層級的 HTML 註解（`<!-- 維護註記 -->`）會在送進 context 前被拿掉，不花 token；放在程式碼區塊裡的註解則會保留。

### 外部匯入：專案層會跳核准視窗，使用者層通常不會

- **專案層**的 CLAUDE.md 如果匯入「工作目錄以外」的檔案，第一次遇到會跳核准視窗，列出那些檔案；拒絕後匯入維持停用，也不再詢問。這是為了防止別人提交進共用專案的檔案偷偷把外面的檔案拉進來。
- **使用者層**（`~/.claude/CLAUDE.md`、`~/.claude/rules/`）是自己寫的，匯入**不會**跳視窗。
- **例外：桌面 App 的 Cowork 工作階段**。官方寫明，在這種工作階段裡，使用者層檔案中指向工作目錄外的匯入會被略過，其餘內容照常載入；另外，本身是符號連結或硬連結的 `~/.claude/CLAUDE.md` 也會被略過。

```mermaid
flowchart TD
  A[啟動 Claude Code] --> B[讀取 CLAUDE.md]
  B --> C{有 @path 匯入?}
  C -->|沒有| Z[只載入這個檔案]
  C -->|有| D{這個 CLAUDE.md 在哪一層?}
  D -->|專案層，路徑在工作目錄外| E[第一次跳核准視窗；拒絕就一直停用]
  D -->|使用者層| F{是桌面 App 的 Cowork 工作階段?}
  F -->|不是| G[直接載入，不跳視窗]
  F -->|是，且路徑在工作目錄外| H[略過這個匯入，其餘照常載入]
  E --> I[展開後和 CLAUDE.md 一起進 context]
  G --> I
  I --> J[用 /context 看 Memory files 清單確認]
```

*圖說：* 一個 `@` 匯入能不能載入，取決於寫在哪一層，以及是不是在 Cowork 工作階段。最後一步的檢查是官方建議的驗證方式。「使用者層→不是 Cowork→直接載入」等判斷來自官方文件對核准視窗與 Cowork 的說明；圖中的畫法是我整理的。

### AGENTS.md：沒有 CLAUDE.md 時才讀（2026-11-08 查證）

- 新版 Claude Code 可以直接讀 `AGENTS.md`，但**預設只在工作目錄和上層都沒有 `CLAUDE.md`（含 `.claude/CLAUDE.md`、`CLAUDE.local.md`）時才讀**；`~/.claude/CLAUDE.md` 不算在這個判斷裡。
- 所以在只有 `AGENTS.md` 的專案**新增 `CLAUDE.md`，會讓 `AGENTS.md` 停止自動載入**。要兩份都讀，在 `CLAUDE.md` 寫一行 `@AGENTS.md` 匯入（官方建議做法；Windows 不要用符號連結），或把「Project instructions」設定改成 `claude-md-and-agents-md`。
- `CLAUDE.md` 裡只用文字寫「請遵守 AGENTS.md」不算載入，要 Claude 自己決定去開檔；官方建議改成 `@AGENTS.md`。
- 要不要把 `AGENTS.md` 內容搬進 `CLAUDE.md`：如果 Codex 等其他工具還要讀 `AGENTS.md`，搬了就變成兩份、容易改一邊漏一邊，用匯入比較好；只有確定不再有別的工具使用時，才值得合併成一份。
- 實例：〈研究專案〉 原本只有 `AGENTS.md`（資料禁區規則），2026-11-08 新增 `CLAUDE.md` 時第一行就放 `@AGENTS.md`；〈學習專案〉 原本只用文字寫「遵守 AGENTS.md」，同日改成匯入。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| `@path` 匯入 | 匯入其他檔案 | 在 CLAUDE.md 寫 `@路徑`，啟動時把該檔展開、和 CLAUDE.md 一起放進 context；最多遞迴四層。 |
| external import | 外部匯入 | 專案層 CLAUDE.md 匯入工作目錄以外的檔案；第一次會跳核准視窗，拒絕就一直停用。使用者層不受此限（Cowork 工作階段例外）。 |
| `/context` | 檢視已載入內容 | Claude Code 的指令；官方建議用它看 **Memory files** 清單，確認該載入的 CLAUDE.md 有沒有載入。 |
| `AGENTS.md` | 跨工具指示檔 | Codex 等 coding agent 共用的指示檔；Claude Code 預設只在沒有 `CLAUDE.md` 時才讀，有 `CLAUDE.md` 時要用 `@AGENTS.md` 匯入。 |
| Cowork | 協作模式 | 桌面 App 裡的一種工作階段；在其中使用者層的外部匯入會被略過。 |
| CLAUDE.md | 指示檔 | Claude Code 每次啟動載入的規則檔，是 context 而不是強制設定。 |

## 操作流程

把規則拆成多個檔案、再從 `~/.claude/CLAUDE.md` 匯入時：

1. 匯入行寫在正文，**不要**放進程式碼區塊或反引號，也不要用引號包路徑。
2. 路徑沒有空格最單純。Windows 磁碟機路徑我們用正斜線，例如 `@C:/Projects/<project>/summary/rules/communication.md`（見下方心得，這點官方沒明說）。
3. 每個被匯入的檔案保持簡短，目標 200 行內。
4. 套用後開新的 Claude Code 對話，執行 `/context`，確認每個規則檔都出現在 **Memory files**。少了哪個就是沒載入，不要猜路徑去改。
5. 如果是在桌面 App 的 Cowork 工作階段，使用者層指向工作目錄外的匯入可能被略過；缺檔時先懷疑這個。
6. 一定不能違反的事（刪檔、push）另外用 hook 或權限規則擋，不要只放在規則檔。

## 心得與注意事項

- **正斜線是推論，不是官方寫的做法（補充，非來源內容）：** 官方只說「路徑有空格要在空格前加反斜線」。因為反斜線在匯入語法裡有這個用途，我們為了保險才把 Windows 路徑寫成 `C:/…`；官方文件沒有針對 Windows 磁碟機路徑講正反斜線，所以一定要用 `/context` 驗證。
- **實際觀察（2026-11-07，補充）：** 一個工作目錄在 App 暫存資料夾的 Code 分頁工作階段，開始時確實載入了 使用者層個人規則檔裡的 `@C:/Projects/<project>/index.md`。套用三層架構後，新工作階段的 `/context` 也列出全部 15 個記憶檔案，包含 CLAUDE.md 直接匯入的 12 個檔案，以及個人規則檔再匯入的 `index.md`、`progress.md`。所以在這台電腦的桌面 App，正斜線絕對路徑可用，使用者層指向專案外的匯入也沒有被略過。換環境仍要用 `/context` 確認。
- **`/context all` 官方沒提（補充）：** 網頁版給的指示要求執行 `/context all`，但我讀到的官方文件只寫了 `/context`（看 Memory files）。`all` 這個參數在文件裡找不到，先用 `/context`。
- **桌面 App 的 Code 分頁算不算 Cowork 工作階段，我沒有查到（補充）：** 官方文件只說「桌面版的 Cowork 工作階段」；如果日常用的 Code 分頁屬於這種，外部匯入就可能被略過。是不是，只能靠實際在那裡跑 `/context` 看結果。
- 合併現有 CLAUDE.md 時，不要把原本就有的匯入（例如先前自動載入 `index.md`、`progress.md` 的設定，見 [learning-notes Skill 設計紀錄](learning-notes-Skill-設計紀錄.md)）擠掉，否則新對話不再自動讀到知識庫目錄。
- 網頁版和手機版的 Claude 看不到電腦上的 CLAUDE.md，它們讀的是偏好設定與記憶，見 [Claude 對話與 Code 的分工](Claude-對話與-Code-的分工-記憶與權限不共用.md)。

## 原文對照

> "Claude treats them as context, not enforced configuration."
> Claude 把它們當成 context，不是強制執行的設定。

> "Imported files can recursively import other files, with a maximum depth of four hops."
> 匯入檔還能再匯入別的檔案，最多四層。

> "Relative paths resolve relative to the file containing the import, not the working directory."
> 相對路徑是相對於寫這行匯入的檔案，不是工作目錄。

## 相關筆記

- [Claude Code 權限規則：deny、ask 與自動模式](Claude-Code-權限規則-deny-ask-與自動模式.md)：一定要擋的事該用 hook 或權限規則，不要只靠 CLAUDE.md
- [Claude 對話與 Code 的分工：記憶與權限為什麼不共用](Claude-對話與-Code-的分工-記憶與權限不共用.md)：網頁版與 Code 讀的設定位置不同
- [learning-notes Skill 設計紀錄](learning-notes-Skill-設計紀錄.md)：全域規則檔自動載入知識庫目錄的做法
- [Claude Code 自動載入的 git 狀態與 includeGitInstructions](Claude-Code-自動載入的-git-狀態與-includeGitInstructions.md)：另一種每個對話自動帶入的內容（git 狀態快照）

## 更新紀錄

- 2026-11-07：建立（來源：Claude Code 官方文件「How Claude remembers your project」；Claude 網頁版對話（標題未公開）的交接重點）
- 2026-11-07：補上 Code 分頁實際載入正斜線絕對路徑匯入的觀察，並以 `/context` 截圖確認（來源：AI 對話（標題未公開））
- 2026-11-08：新增「AGENTS.md：沒有 CLAUDE.md 時才讀」一節與名詞（來源：重新查官方文件 AGENTS.md 段落；處理各專案層 CLAUDE.md 時發現）
- 2026-11-26：相關筆記加上「Claude Code 自動載入的 git 狀態與 includeGitInstructions」
