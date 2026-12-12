---
title: Claude Projects 與 Claude Code 專案開發的差別：共用背景的工作區 vs 能動手的開發環境
category: claude
tags: [claude, claude-projects, claude-code, 求職, 面試]
created: 2026-12-07
updated: 2026-12-07
sources:
  - type: web
    title: "What are projects?（Claude Help Center）"
    url: https://support.claude.com/en/articles/9517075-what-are-projects
    date: 2026-12-07
  - type: web
    title: "Let Claude coordinate ongoing work with Projects（Claude Code Docs）"
    url: https://code.claude.com/docs/en/claude-projects
    date: 2026-12-07
  - type: web
    title: "Use Claude Cowork on web, desktop, and mobile（Claude Help Center）"
    url: https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile
    date: 2026-12-07
  - type: web
    title: "Desktop application（Claude Code Docs）"
    url: https://code.claude.com/docs/en/desktop
    date: 2026-12-07
related:
  - Claude-對話與-Code-的分工-記憶與權限不共用.md
  - Claude-桌面版-11-項更新-session-管理-Artifacts-與-Mods.md
  - CLAUDE-md-的-path-匯入-載入機制與限制.md
  - ../ai/AI-知識庫前處理-轉-Markdown-段落摘要與圖表轉文字.md
---

# Claude Projects 與 Claude Code 專案開發的差別：共用背景的工作區 vs 能動手的開發環境

> **一句話摘要：** Claude Projects 是「把指示和參考資料綁在一起、讓同一主題的多個對話共用背景」的知識工作區；Claude Code 的專案開發是「AI 直接在 repo 裡讀檔、跑指令、測試、commit」的開發環境。前者解決「每次都要重新交代背景」，後者解決「要 AI 真的動手做」。2026 年新版 Projects（beta）開始把兩者接起來。

`#claude` `#claude-projects` `#claude-code` `#面試`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | What are projects?（Claude Help Center） | 2026-12-07 | [原始網址](https://support.claude.com/en/articles/9517075-what-are-projects) |
| 網頁 | Let Claude coordinate ongoing work with Projects（Claude Code Docs） | 2026-12-07 | [原始網址](https://code.claude.com/docs/en/claude-projects) |
| 網頁 | Use Claude Cowork on web, desktop, and mobile（Claude Help Center） | 2026-12-07 | [原始網址](https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile) |
| 網頁 | Desktop application（Claude Code Docs） | 2026-12-07 | [原始網址](https://code.claude.com/docs/en/desktop) |

另有 1 段私人 AI 對話作為來源，未公開。

> 第二個網頁全文約 69k 字元，只逐字讀了前約 40k，後段（部分限制數字）依摘要整理，面試前若要引用數字請自己點連結確認。

## 核心觀念

### 一張表看懂

| | Claude Projects（claude.ai，經典版） | Claude Code 個別專案開發（我平常的做法） |
|---|---|---|
| 本質 | 一個「資料夾式工作區」：指示＋知識檔＋多個對話 | 一個「開發環境」：AI 進到 repo 裡工作 |
| 背景從哪來 | 手動上傳的文件、文字、程式碼（**快照**，改了要重傳） | repo 本身的檔案＋`CLAUDE.md`／規則檔（**永遠是最新版**） |
| 固定指示 | 專案指示（project instructions），只套用在這個 Project 的對話 | `CLAUDE.md`（全域、專案、子資料夾分層） |
| 對話之間 | 共用指示與知識；**對話內容本身不互通**，要放進知識庫才共用 | 每個 session 各自獨立；靠 `CLAUDE.md`、auto memory、交接檔接續 |
| 資料量大時 | 付費方案接近上限時自動啟用 RAG（官方說容量最多擴到約 10 倍） | 依需要用工具搜尋、讀檔，不需要整包塞進 context |
| 能做的事 | 讀資料、回答、寫作、分析（不能在你的電腦上跑程式） | 改檔、跑測試、執行指令、git commit、開 PR |
| 風險與管控 | 低，頂多答案不好 | 高，需要 allow／ask／deny 權限與 hook 把關 |
| 團隊協作 | Team／Enterprise 可分享給同事（可檢視／可編輯） | 透過 git repo 與 PR 協作 |
| 適合 | 固定主題的知識工作：求職文件、客服 SOP、提案、研究資料 | 真的要產出程式、設定、自動化的工作 |

### 為什麼要分兩種

- **Projects 解決的是「重複交代背景」**：同一件事會開很多次對話（例如每次寫求職信），把履歷、職缺偏好、寫作風格放進 Project，每個新對話一開始就知道。這和 RAG 知識庫的想法一樣：先把資料放好，回答時才取用。
- **Claude Code 解決的是「要 AI 真的動手」**：它的背景就是 repo 本身，所以不用上傳；代價是能改檔、能推送，必須設權限和 hook。
- **共同點**：兩者都在處理「怎麼讓 AI 每次開始都帶著正確背景」。Projects 用「上傳的知識＋專案指示」，Code 用「`CLAUDE.md`＋檔案記憶」。概念可以對照：專案指示 ≈ `CLAUDE.md`；專案知識 ≈ repo 裡的文件。

```mermaid
flowchart LR
  subgraph P[Claude Projects 經典版]
    PI[專案指示] --> C1[對話 1]
    PK[專案知識<br/>上傳的檔案] --> C1
    PI --> C2[對話 2]
    PK --> C2
  end
  subgraph K[Claude Code 個別專案]
    CM[CLAUDE.md<br/>規則檔] --> S1[session]
    R[repo 檔案] <-->|讀、改、測、commit| S1
  end
```

*圖說：* 左邊的 Projects 是「同一包背景餵給多個對話」，資料單向流入、對話只能讀；右邊的 Claude Code 是 session 和 repo 雙向互動，AI 讀完還會改回去。

### 各自跑在哪裡：模型、資料、工具分開看

「雲端還是本機」要拆成三件事看，因為**模型本身一律在 Anthropic 的雲端推論**，連本機的 Claude Code 也一樣；真正的差別在資料存哪裡、工具在哪裡執行。

| | 模型 | 資料（指示、知識、對話） | 工具在哪裡執行 |
|---|---|---|---|
| 經典版 Projects | 雲端 | 存在 Anthropic（知識檔是上傳上去的） | 雲端；沒有直接碰你電腦的能力 |
| 新版 Projects（beta） | 雲端 | 存在 Anthropic（專案記憶、檔案） | thread 預設是雲端 session（雲端 VM clone repo）；也可透過 Remote Control 在自己電腦上跑 |
| 本機 Claude Code | 雲端 | 主要在你的電腦（repo、`CLAUDE.md`、記憶檔） | 你的電腦：讀檔、執行指令都在本機 |

### Project 裡能不能用本機 MCP 工具（2026-12-07 查證）

| 情境 | 本機 MCP（桌面 App 設定、`claude_desktop_config.json`） | claude.ai 帳號的連接器（例如 Gmail） |
|---|---|---|
| 經典版 Project 的對話（桌面 App） | **官方文件沒寫**（未查證）；要實測 | 一般可用（帳號層連接器） |
| 新版 Project 的雲端 thread | **不能**：官方說雲端 thread 不會帶入你電腦上的 Claude Code 設定（2026-12-07 實測確認，見下方） | **可以**：用帳號上已連線、且環境網路權限允許的連接器（實測有 Gmail） |
| 新版 Project 在自己電腦上跑的 thread（Remote Control） | 官方說會用「那台電腦上的檔案、工具、MCP server 與 Claude Code 設定」；但有沒有讀 `claude_desktop_config.json` 沒寫（未查證） | — |

- 官方 Cowork 說明只講到：含本機 MCP 的本機連接器與 plugin **只能透過桌面 App** 運作；網頁、手機用不到。
- 桌面 App 文件寫的是 `claude_desktop_config.json` 的 server 會載入「本機 Code 分頁 session」，沒有提到 Project。
- **實測（2026-12-07）**：在桌面 App 打開某個雲端專案（新版 Project），對協調者送唯讀測試提示詞。結果：
  - 沒有任何名稱含 `local-toolbox` 的工具；它自己說工具在「Linux 雲端工作階段」執行，不是由桌面 App 呼叫。
  - 可用的是內建工具（Bash、Read、Write 等，跑在雲端 Linux）與帳號層／平台提供的 MCP：`hearthbot`（專案協調：開討論串、讀專案聊天、`list_devices`、`remote_control_status` 等）、`memory`（專案記憶）、`Gmail`、`claude-code-remote`（排程觸發、session、環境）、`claude-artifacts`、`Claude_Docs`。
  - 對照同一天的「影片下載」：桌面 App 一般對話叫得到 `local-toolbox`。所以同一個 App 裡，**一般對話的工具由桌面 App 在本機呼叫，新版 Project 的協調者在雲端執行**，即使是從桌面 App 打開也一樣。
  - 經典版 Project（Chat 分頁）還沒測。
- 實例：某個雲端專案的雲端 thread 碰不到電腦，所以本機 104 收集結果是改用私有 git repo（〈私人 repo〉）當信箱送過去，由雲端 `git fetch` 讀取並核對 SHA-256，而不是用本機 MCP。

### 2026 新版 Projects（beta）：把兩者接起來

官方在 Claude Code 文件裡描述了新版 Projects，目前是公開 beta、逐步開放：

- **一個 Project ＝ 一個「協調者」對話（Project coordinator）**，由它開出多個 **thread**；每個 thread 是一個 Claude Code 雲端 session（也可以透過 Remote Control 在自己電腦上跑），可以平行進行，關掉筆電也會繼續跑。
- **接 repo**：每個雲端 thread 會 clone 專案設定的 repo、在自己的分支工作、可以開 PR；開始時會帶入專案指示、專案記憶、檔案，以及 repo 裡的 `CLAUDE.md`。
- **總覽頁**把 thread 分成待審、等你回覆、進行中、已解決等狀態。
- **專案記憶**是一組以 `MEMORY.md` 為索引的檔案，和 repo 的 `CLAUDE.md` 分開：repo 專屬規則（例如建置指令）放 `CLAUDE.md`，跨 repo 的專案筆記放專案記憶。
- **可用平台**：claude.ai/code、桌面 App 的 Code 分頁、iOS／Android；**終端機 CLI 和 VS Code、JetBrains 不支援**。
- **方案**：Pro、Max、Ultra、Team、Enterprise；新版 Project 屬於單一使用者，**不能分享**（和經典版 Team 可分享不同）。
- **注意**：雲端 thread 會讀 repo 的 `CLAUDE.md` 與 `.claude/rules/`，但**不會套用** repo 的 `.claude/settings.json` 權限、hook、環境變數與 `.mcp.json`。也就是說，本機靠 hook 做的硬性把關，在雲端 thread 裡不存在。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| Claude Projects | Claude 專案（claude.ai） | 把專案指示、專案知識與多個對話綁在一起的工作區；Team／Enterprise 可分享。 |
| project knowledge | 專案知識 | 上傳到 Project 的文件、文字、程式碼，該 Project 每個對話都會用；付費方案量大時自動改用 RAG。 |
| project instructions | 專案指示 | 只套用在該 Project 對話的固定指示，角色接近 Claude Code 的 `CLAUDE.md`。 |
| Project coordinator | 專案協調者 | 新版 Projects 裡負責拆工作、開 thread 的那個對話。 |
| thread（新版 Projects） | 工作串 | 協調者開出的子工作，每個是一個 Claude Code 雲端 session，可平行執行。 |

## 面試說法：本機 MCP 對照實測（補充，非來源內容）

順序：問題 → 怎麼驗證 → 結果 → 結論怎麼影響設計。面試官要聽的是怎麼判斷邊界、怎麼驗證、驗證完怎麼用，不是工具清單。

### 30 秒版（接在「用過 Claude Project 嗎」之後）

> 「我用 Project 做求職自動化的時候，想確認一件事：雲端的 Project 到底能不能叫我電腦上自己寫的 MCP 工具箱？官方文件只寫了一部分，所以我自己做了對照測試。
>
> 同樣從桌面 App 打開，一般對話可以叫到我的本機工具箱，因為 App 會在我電腦上替模型呼叫工具。但新版 Project 實際是在雲端的 Linux 環境執行，只拿得到雲端那一側的工具，例如 Gmail 連接器和專案記憶，碰不到我的電腦。
>
> 所以決定能不能用本機工具的，不是用哪個 App 打開，而是對話實際在哪裡執行。我的設計也照這個結論走：雲端排程負責整理和推播，本機收集的資料透過私有 git repo 傳過去，雲端讀取時再核對雜湊值。」

### 被追問時

- **怎麼測的？** 給唯讀的測試提示詞：照實列出可用工具、有沒有我的工具箱、有的話只呼叫一個讀取類工具、沒有就直接說沒有，**不准改用執行指令之類的方式繞過**。最後一條很重要，不然它可能自己找別的路完成，測試結果就不準。
- **為什麼要特別測？** 這關係到資料會不會離開我的電腦、雲端能不能動到本機。我有資安背景，會先確認邊界再決定架構，不假設它「應該可以」。
- **要讓雲端用本機工具怎麼辦？** 新版 Project 有 Remote Control 可以讓工作在自己電腦上跑，但我刻意沒開，不想讓雲端排程遠端操作我的電腦；用 repo 交換資料，邊界清楚、留得下紀錄。

### 講的時候注意

- **只講實際測過的**：經典版 Project（Chat 分頁）還沒測，被問到就說「那個還沒測，我推測可以，但會先驗證再下結論」。
- **不背工具名稱**：講「Gmail 連接器、專案記憶」這種一聽就懂的，`hearthbot` 這類內部名稱不用提。
- **只能記一句就記這句**：「不是看用哪個 App 打開，而是看實際在哪裡執行。」

### 延伸：為什麼不把本機 MCP 公開給雲端（2026-12-07 決定維持現狀）

接在上一段後面，或被問「那為什麼不讓雲端直接連你的工具箱」時講：

> 「技術上做得到：把工具箱用 HTTPS 公開到網際網路、加上 OAuth，再加成 claude.ai 的自訂連接器，雲端就叫得到。我評估過，最後決定不做，原因有三個。
>
> 第一是效益小：工具箱是下載影片到我的電腦，雲端就算叫得到，也只拿到工作編號，讀不到檔案；我真的需要從外面叫家裡電腦，已經有 Remote Control。
>
> 第二是風險大：工具箱沒有設計成對外服務，一公開就得另外補驗證與權限限制。要補 OAuth、限制工具、持續維護，成本不低。
>
> 第三是邊界：我的原則是雲端不能觸發本機的動作，所以雲端需要的資料，我改用私有 git repo 傳過去。等真的出現雲端排程非觸發本機不可的需求，我會用 Tailscale Funnel 加 OAuth，而且只開必要的工具。」

被追問時：

- **為什麼不用路由器轉埠？** 會暴露家裡 IP，還要自己處理憑證和動態 DNS；Funnel 自動給 HTTPS 網址，不必動路由器。
- **企業版有更好的做法嗎？** 有，官方的 MCP tunnels 由內往外連到 Anthropic，不必對外開埠，但只有 Enterprise 方案能用。

重點句：「**技術做得到，不等於值得做；我會先算效益、風險和維護成本，再決定要不要開。**」

## 心得與注意事項

- **我其實用過 Projects，而且是新版**：我的一個雲端專案就是新版 Project：協調者（Opus）開討論串（Sonnet）、專案記憶、Environment 接私有 repo、網路存取設為受限並逐一列允許網域、LINE Token 放網路密鑰、兩個雲端排程每天固定時間 產生職缺日報並推 LINE、讀 Gmail 日報，並透過 〈私人 repo〉 repo 接收本機 104 收集結果。。
- **選用判斷**：要產出的是「文字、判斷、文件」→ Projects；要產出的是「程式、設定、會被執行的東西」→ Claude Code。兩者都需要時，先在 Project 討論定案，再交給 Code 實作（和 [Claude 對話與 Code 的分工](Claude-對話與-Code-的分工-記憶與權限不共用.md) 的結論一致）。
- **經典版知識是快照**：上傳後原檔改了，Project 裡不會跟著變，要記得重傳；Code 直接讀 repo 就沒有這個問題。
- **快取省額度**（依官方「Usage limit best practices」頁的搜尋摘要，未逐字讀原文）：Project 內容會被快取，重複使用時較省用量；閒置一段時間後快取失效，回來的第一則訊息會重新完整計算。
- **新版 beta 還在變**：可用平台、方案、限制都可能更動，面試時講觀念與自己的實際用法，不要背數字。（2026-12-07 更正：原本寫「目前沒用過新版」是錯的，某個雲端專案就是新版。）
- 2026-12-01 筆記 [Claude 桌面版 11 項更新](Claude-桌面版-11-項更新-session-管理-Artifacts-與-Mods.md) 裡依影片寫「僅 Pro、Max」，官方文件目前列的是 Pro、Max、Ultra、Team、Enterprise，以官方為準。

## 相關筆記

- [Claude 對話與 Code 的分工：記憶與權限為什麼不共用](Claude-對話與-Code-的分工-記憶與權限不共用.md)：Chat 與 Code 的整體分工，本篇是其中「Projects」這一塊的展開
- [Claude 桌面版 11 項更新：session 管理、Artifacts 與 Mods](Claude-桌面版-11-項更新-session-管理-Artifacts-與-Mods.md)：最早從影片看到新版 Projects 的地方
- [CLAUDE.md 的 @path 匯入：載入機制與限制](CLAUDE-md-的-path-匯入-載入機制與限制.md)：Code 這邊「固定指示」的機制
- [AI 知識庫前處理：轉 Markdown、段落摘要與圖表轉文字](../ai/AI-知識庫前處理-轉-Markdown-段落摘要與圖表轉文字.md)：要把文件放進 Project 知識庫前，怎麼處理才讀得好

## 更新紀錄

- 2026-12-07：建立（來源：Claude 對話，對照 Claude Help Center 與 Claude Code Docs 官方說明）
- 2026-12-07：補「各自跑在哪裡」：模型一律雲端，差別在資料與工具執行位置（來源：同一對話追問）
- 2026-12-07：補「Project 裡能不能用本機 MCP 工具」查證結果；更正「沒用過新版」，補某個雲端專案實例（來源：同一對話、Claude Code Docs、Cowork 說明頁、知識庫紀錄）
- 2026-12-07：補某個雲端專案叫不到 local-toolbox 的實測結果與可用工具清單（來源：使用者在桌面 App 測試的截圖）
- 2026-12-07：新增「面試說法：本機 MCP 對照實測」（30 秒版、追問回答、注意事項）（來源：同一對話）
- 2026-12-07：新增「延伸：為什麼不把本機 MCP 公開給雲端」面試說法；使用者決定維持現狀、不公開（來源：同一對話）
