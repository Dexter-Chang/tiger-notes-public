---
title: Claude 桌面版 11 項更新：session 管理、Artifacts 與 Mods
category: claude
tags: [claude, claude-code, 桌面版, nested-sessions, artifacts, mods, prompt-cache]
created: 2026-11-02
updated: 2026-12-13
sources:
  - type: web
    title: "Anthropic Just Shipped Claude 2.0 (Master it in 17 minutes)"
    url: https://www.youtube.com/watch?v=yMnFHFf43Qg
    date: 2026-11-01
related:
  - Claude-Code-Remote-Control-從外面用家裡電腦.md
  - Plugin-Hook-Skill-與-Connector-的差別.md
  - Claude-Skill-載入與可見範圍.md
  - Claude-Code-權限規則-deny-ask-與自動模式.md
  - Claude-Code-終端機版更新-自動更新與更新紀錄欄位.md
  - Claude-Projects-與-Claude-Code-專案開發的差別.md
---

# Claude 桌面版 11 項更新：session 管理、Artifacts 與 Mods

> **一句話摘要：** 一支 17 分鐘的 YouTube 影片整理了 Claude 桌面版近期的更新：多個 session 的管理方式（nested sessions、master session、Projects、split view）、可分享的 Artifacts、新斜線指令與 mods，重點是「用一個主控對話指揮其他對話」和「省 token 的使用習慣」。

`#claude` `#claude-code` `#桌面版` `#nested-sessions` `#artifacts` `#mods` `#prompt-cache`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁（YouTube 影片） | Anthropic Just Shipped Claude 2.0 (Master it in 17 minutes)（講者 Jay，Robo Nuggets） | 2026-11-01 | [原始網址](https://www.youtube.com/watch?v=yMnFHFf43Qg) |
| 網頁 | theme-examples 外掛頁面；安裝外掛官方文件 | 2026-12-01 | [外掛頁面](https://claude.com/marketplace/plugins/theme-examples)・[官方文件](https://code.claude.com/docs/en/discover-plugins)・[GitHub 原始碼](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/theme-examples) |

另有 5 段私人 AI 對話作為來源，未公開。

> 本筆記依 YouTube 自動英文字幕與影片檔資訊整理，**沒有看影片畫面**。講者不是 Anthropic 官方人員，影片中段與結尾有推銷自家付費社群；影片說法都**尚未對照官方文件查證**。

## 核心觀念

### 一、session 管理（影片 0:53–10:18）

**1. Session rail（側欄卡片面板）**：視窗右側的面板，一組卡片顯示這個對話的狀態：
- 環境卡：工作資料夾、跑在本機還是雲端，裡面有 Remote Control 開關（可從手機接手同一個對話）；設定裡可開「新對話自動連線 Remote Control」和「Claude 工作時保持電腦清醒」。
- Context 卡：目前用掉多少 context window，並分項顯示訊息、記憶檔、skills、MCP connector 各佔多少。這些會在**每個新對話的第一則訊息就預先載入**，所以太肥會白白消耗用量上限，要定期瘦身。
- Connectors 卡、Outputs 卡（這個對話產生的檔案）。

**（補充，非來源內容；2026-12-13 查）用量在哪裡看**
- 依[官方桌面版文件](https://code.claude.com/docs/en/desktop)：context 用量看右側面板的 **Context 卡**（中文介面先前顯示為「背景資訊」）標頭的百分比；輸入框下方的用量圓圈點開看的是**方案額度**。任一版面都可在輸入框打 `/context` 看分類明細。
- App 的 Code 偏好設定項目裡（2026-12-13 用工具讀取）沒有「所有對話都顯示 context 用量」的開關。要每個本機對話都看得到，可用 mod：`$.session.usage()` 的 `context.percent` 與 `context.window` 就是 context 用量（2026-12-13 已加進 `usage-band`，模擬測試通過，使用者已在實際畫面看到）。
- 舊版面的 context 用量是點模型選單旁的用量圓圈看。[GitHub issue 102094](https://github.com/anthropics/claude-code/issues/102094)（使用者回報，2.37337.1 版起圓圈不再顯示 context）中，一位 Contributor 回覆已移到右側面板。
- 2026-12-13 使用者的面板只有環境、連接器、變更，**沒有 Context 卡**，原因未查到；讀到的官方文件段落沒說單張卡片何時隱藏（該頁未讀完）。

**2. 側邊欄分區**：對話旁的「⋯」→ 移到新區段，之後拖曳整理，像資料夾；可以一個專案或客戶一個區段。

**3. Nested sessions（巢狀 session）**：一個 session 可以啟動自己的子 session，子 session 掛在它底下，做完會回報給主 session。和 sub-agent 的差別在於：**子 session 是側邊欄裡真正的對話**，你可以點進去看它做了什麼、直接和它講話；sub-agent 只是主 session 單向派出去的幫手，只能等結果。

**4. Master session（主控 session）**：挑一個 session（可釘選在最上面）告訴 Claude「這是主控」，它就能看到你**最近 20 個**活躍的 session（可以要求看更早的），例如彙整「哪些對話在等我做決定」、幫你分區段、甚至替你開新 session 並統一指揮。

**5. Claude Code Projects**：概念和 nested sessions 類似（一個主對話帶一群子對話），但跑在 Anthropic 的雲端：
- 關機也繼續跑；有專案共用記憶（規則設一次，專案內所有對話都套用）和總覽頁（已完成／進行中／等你處理）。
- 本機的 skills、檔案要先加進專案；**上傳的業務檔案會放到 Anthropic 伺服器**。
- 目前是 beta，影片說只開放 Pro 和 Max；找不到時看側邊欄的「more」或候補名單。

**6. Side chat（`/btw`）**：主任務執行到一半想問「還要多久」「這個到底在做什麼」時，在旁邊開一個 side chat。它能讀整個主對話，不會打斷主任務，也不增加主對話的 token。以前的 `/btw` 是不保存的臨時視窗，現在每個 side chat 都會保存、可以回頭看。

**7. Split view**：Alt（Mac 是 Option）＋點側邊欄的對話，或右鍵「Open in split view」，同一個畫面並排多個對話。縮小畫面（Ctrl＋減號）講者塞到 10 個，但提醒這會塞爆自己的腦容量，建議先從兩個開始。

### 一之二、Nested sessions 怎麼用（對照官方文件，2026-11-02 補）

官方桌面版文件（[Use Claude Code Desktop](https://code.claude.com/docs/en/desktop)）**沒有**使用「nested／sub-session／master session」這幾個詞，講的是下面三個實際功能；影片的「nested sessions」就是它們組合起來的效果：

1. **Claude 建議的任務卡（Start）**：Claude 發現「目前任務以外值得做的事」時，聊天裡出現卡片：**Start**（在另一個 session 執行，預設沿用目前環境，新 session 在側邊欄**列在目前 session 底下**）、**Do it here**（當成訊息送回目前 session）、**Options**（Start 前先改環境、模型、worktree、權限）、**Start all**（多個任務各開一個 session，同時開跑）。
2. **跨 session 溝通**：Claude 可以列出你其他 Code 分頁 session、讀它們做了什麼、互相傳訊息。**預設只看最近活躍的 20 個**、不含已封存（要求才含）、不列出自己；只看得到桌面版自己跑的本機／SSH／WSL session，看不到雲端或終端機開的。收到訊息的 session 若正在忙，訊息會先擱著，做完才讀；也可以回覆。訊息以卡片顯示寄件 session 的標題與連結。Claude 封存 session 前會跳核准卡（自動模式與 bypass 除外）。
3. **側邊欄並行**：每個 session 各有自己的 context、改動與資料夾；可開獨立 worktree、split view 並排。

**使用步驟（實務）**：
- 在 Code 分頁開一個主 session，直接講「同時做 A、B、C，各開一個 session」。要子 session 回報時，說「做完把結果回報給我」。
- 子 session 在側邊欄掛在主 session 底下，可點進去看過程、直接和它講話。
- 會改到同一批檔案的任務，每個子 session 用獨立 worktree（Options 裡選），避免互相覆蓋。
- 並行會更快用完 5 小時額度，先從 2～3 個開始。

**實測結果（2026-11-02，Code 分頁，Windows 11）**：
- 請父 session 同時開兩個唯讀子 session（Haiku、低推理強度，各數一個資料夾的筆記數）。兩個在同一秒內建立，各自獨立執行。
- 用 `get_session` 查，兩個子 session 的 `parentSessionId` 都是父 session、`detached` 為 false，確認是巢狀關係。
- 子 session 結束後，結果**自動**回到父 session（開 session 時設 `wake_when_done`，父 session 被喚醒並收到摘要）；回報的數量經 `ls` 核對無誤，工作樹未被改動。
- 注意：這個自動回報是父 session 以工具開子 session 時的機制；在畫面上用 Start 卡片開的，是否同樣自動回報，沒有另外測。便宜模型很適合當唯讀子 session。
- 測完子 session 仍閒置、未封存，要保留或封存由使用者決定。
- **`detached` 欄位**：`get_session` 回傳的欄位，`false` 表示子 session 仍巢狀掛在父 session 底下（這次兩個都是），`true` 表示它已被移到最上層、變成獨立 session。依工具說明整理，官方桌面版文件沒提到這個欄位；`parentSessionId` 脫離後是否保留、`detach_session` 工具實際效果，都**沒有實測**。

**限制與提醒**：
- 第三方報導（pasqualepillitteri.it，非官方）說需要 Pro／Max／Team／Enterprise 方案，並說封存 session 會一併刪除它的 worktree，要保留分支請先發布；兩點官方頁面我沒讀到，**未查證**。
- 官方文件沒有說「子 session 做完自動回報主 session」的機制；實際回報是靠跨 session 訊息或你在主 session 問。第三方報導與影片都這樣描述，細節以自己 app 實測為準。
- 已知問題：GitHub issue 回報 `/btw`（side）session 在 Windows 11 不再縮排顯示在父 session 底下（[claudeissues.com 102329](https://claudeissues.com/issue/102329-bug-desktop-app-side-btw-sessions-no-longer-shown-under-their-parent-session-in)，單一回報，狀況可能已變）。
- 和 sub-agent 的取捨：只要結果、不需中途介入 → sub-agent（留在單一 session 內，官方稱為背景工作）；任務長、要你中途引導、要看完整過程 → 開 session。

### 一之三、用「主控 session」掃描對話進度，以及用量與 context 的看法（實測，2026-11-02 補）

（補充，非來源內容；來源：Claude 對話（標題未公開），無另存原文。）

**1. 主控 session 的實際做法**
- **沒有特別的「主控模式」要開。** 任何 session 都能列出你其他 session（工具 `list_sessions`，`limit` 預設 20，依最近活動排序，不含已封存與自己），再讀它們的對話結尾（`list_events`，可指定讀最近幾則）。「master session」是影片的說法，官方桌面版文件沒有這個詞；做法是告訴 Claude「這是主控」並釘選。
- **只在你問的時候才讀，不會背景自動追蹤。** 20 是預設值，不是硬上限；可以要求放寬，工具說明沒寫最大值，沒實測過。
- **看得到的範圍**：桌面版自己跑的本機、SSH、WSL session。看不到雲端 session、終端機另外開的對話，也看不到 Codex 那邊的對話。
- **可直接用的提示詞**（實測有效）：

```text
掃描最近 20 個對話，只列出「明確在等我決定或回應」的。
每個請附：對話標題、最後一則訊息的重點、它在等我決定什麼。
純問答、已經答完沒有後續的不要列。
不確定算不算的，另外放在最下面一區，不要混在上面。
```

**2. 實測結果與限制**（掃 20 個對話）
- 20 個裡列出 4 個「明確在等決定」，另有 6 個「不確定」、其餘不用理。「明確」的幾個都是最後一則有清楚寫出需要你決定的項目。
- **它一次只看一個對話，看不出別的對話已經處理過。** 3 個對話單看像在等你，實際上後續已在別的對話做完，應算過時。所以結果要自己快速核對。
- **停在半路的最難判斷**：有一個對話最後一則是「已達每週用量上限」，看不出原本在做什麼。
- **只讀結尾可能讀不到內容**：有幾個對話最後 4 則只有「done」結果標記，要多讀幾則才看得到最後的回覆。
- **舊對話會被擠出前 20 名**：〈研究專案〉 相關的對話大多排在 20 名之外，所以預設掃描漏掉它們；放了好幾天的事項，建議記在進度紀錄，或定期放寬掃描範圍（例如 45 個）。

**3. 用量：context window 不是額度**
- 側邊欄「背景資訊」的「已使用 14%」是**這一個對話的 context window 用了多少**（例如 143.1k / 1M），是「現在放著多少」，被壓縮摘要後會下降，**不是累計用量，也不是額度**。
- **額度**是 5 小時與每週兩個視窗，跨所有對話共用；可用 `get_usage` 查（實測顯示：5 小時 28%、每週 16%、額外用量未開啟）。兩者有關：context 越大，之後每問一句要重讀的內容越多，額度消耗越快。
- **掃描本身花多少額度量不出來**：沒有在掃描前先記基準值，而且 5 小時額度包含其他對話的用量。粗估這次掃描讀回來約 3～4 萬 token（依讀到的內容估，不是量測）。比較需要留意的是：這個對話之後每一句都要重讀這些內容。
- **建議**：掃描放在一個全新、很短的對話裡做；每個對話只讀最後 2～3 則；或交給較便宜的模型（Haiku、Sonnet 低強度）的子 session，只回傳摘要；一天掃一次就夠。

**4. 「System tools」與「MCP tools」是什麼**
- **System tools** 是 Claude Code 內建工具的「說明書」（Read、Edit、Write、Glob、Grep、Bash、PowerShell、Agent、Skill、Artifact 等），**不是用了多少次工具**；實際呼叫工具、讀回來的內容算在 Messages。**MCP tools** 是外接的功能（例如 local-toolbox、Chrome、computer-use、scheduled-tasks、terminal）的說明書。
- 這些是每個新對話一開始就占著的固定成本，約 7 萬 token（占 100 萬的一小部分）；固定成本還包含系統提示、Skills、規則檔（Memory files，你的 CLAUDE.md、知識庫目錄與進度總覽會隨筆記增加而變大）。
- **兩種畫面的分類數字不一致**：用 `get_usage` 讀到與側邊欄看到的分類（System tools、MCP tools、Memory files）差很多，但總量接近（約 14.2 萬對 14.3 萬）。原因沒查過；各分類數字只能當大概參考。
- **能不能減**：查官方設定頁（`settings.md`、`settings-reference.md`，後者只讀到約 10 萬字，總長約 44 萬字，**未讀完**）：沒找到能把核心內建工具整組關掉來省 token 的設定。查到可以關的有 Artifact 工具（`enableArtifact: false`）、內建技能（`disableBundledSkills`），以及 MCP server 的 `deniedMcpServers`、`disabledMcpjsonServers`；**這些是否確實減少固定成本，官方頁面沒寫**。不用的外接功能也可以在 App 的連接器／MCP 設定裡關掉。

### 二、Artifacts 與產出物（影片 10:18–13:05）

Artifact 是你和 Claude 在同一個畫布上一起編輯的成品，可以留言請 Claude 修改，也可以發布成連結分享給團隊或客戶。影片列的類型：

| 類型 | 用途 |
|---|---|
| Docs | 像 Google Docs，和 Claude 一起寫文件 |
| Slides | 做簡報，可下載成 PowerPoint 或直接從 Claude 播放 |
| Design | 社群圖、網頁等視覺設計（講者說像 Claude 版 Canva）；舊的獨立 Design 網站預計 12 月 14 日關閉；設計系統可在設定上傳 |
| Dashboards | 接已連線的 app，**每次開連結數字都是最新的** |
| Motion | 用程式碼做動畫影片，不是用影片模型，所以便宜、容易修改 |

方案支援不同：影片說 Pro、Max 目前只缺 Motion。

**AI-powered artifacts**：設定 → Capabilities 打開後，artifact 裡面可以內建 Claude。典型用法是在團隊共用的 dashboard 加一個問答框，不懂 Claude Code 的同事也能對著資料發問。

### 三、新斜線指令與 mods（影片 13:05–16:40）

| 指令 | 作用 |
|---|---|
| `/output-style` | 切換 Claude 的說話風格，例如更短、更白話（ELI5） |
| `/doctor` | 檢查設定、CLAUDE.md，並提議修正問題 |
| `/skill-doctor` | 列出每個 skill 佔多少 context、多久用一次，方便關掉沒在用的省 token |
| `/advisor` | 平常用較便宜的模型（例如 Sonnet），遇到關鍵決策才自動請更強的模型 |
| `/insights` | 你怎麼使用 Claude Code 的報告與建議 |
| `/recap` | 一行摘要這個對話進行到哪 |
| `/rewind` | 回到對話較早的時間點（像 undo） |

**Mods**：改變桌面 app 外觀或行為的小外掛，用描述就能請 Claude 生成。講者的兩個例子：`ribbon`（聊天框上方顯示本週剩餘用量與 prompt cache 冷熱，免費開源）、`savvy progress`（進度條與 sub-agent 即時面板）。

**Mods 只在本機桌面版 session 顯示；遠端或手機看的 session 沒有（2026-11-20 實測，原因部分未查證）**：mod 是裝在電腦上的外掛（正式安裝的放 `~/.claude/mods/`，Claude 在某個 session 裡寫的放 `~/.claude/dev-mods/<session id>/`），向引擎登記「要畫在哪個位置」，不跟著帳號同步。實測結果：
- 使用者已安裝的 `usage-band`（`~/.claude/mods/usage-band`）在聊天框上方顯示「5小時 10%（重設時間）· 7天 75% · 快取 熱 剩60分 · 今日 $ · 累計 $」。這次 session 在電腦版本機執行（即使開著遠端）就有顯示；先前在手機看的遠端 session 完全沒有。
- 我不知道 `usage-band` 已存在，另寫了一個同名同功能的 mod 放在 `dev-mods`，等於重複；兩個放在手機 app 的聊天框上方（`AbovePrompt`）與工具呼叫那一行（`ToolUse`）都沒出現。教訓：寫新 mod 前先看 `~/.claude/mods/` 與 `dev-mods/` 有沒有同名或同功能的。
- 用引擎的測試功能（`claude plugin test`，以 `mobile` 畫面規格繪製）畫得出來，所以不是程式寫錯。
- 結論（部分推測）：決定因素是 session 跑在哪裡，不是手機或電腦；先前那個 session 帶的是遠端工具，這次換成本機後就顯示。「先前確實跑在雲端」沒有直接證據，未查證。官方型別文件寫 `AbovePrompt`、`ToolUse` 會在 mobile 畫面被要求繪製，實測沒有出現。
- 要在外面看用量，可以靠 Claude app 自己的設定或用量頁面（手機 app 裡的確切位置未查證）。

**Prompt cache 重點**：Claude 在對話中暫存「前面講過的內容」，下一則訊息就不必以全價重讀整段對話。影片說這份快取超過一小時沒動就會變冷，下一則訊息要重讀全部，很吃用量。

**快取的範圍（補充，非來源內容，依一般機制整理、未對照官方文件）**：快取是比對「前文開頭的內容」，不是綁對話編號。只有從第一個字開始完全相同的部分才能共用，所以同一個帳號下，另一個對話的系統提示、工具、CLAUDE.md 若完全相同，開頭那段可以共用；從對話內容開始分岔，後面就各自獨立。子代理或分支（fork）能沿用主對話前面那段；不會跨到別人的帳號。前文開頭有任何改動（換模型、增減工具、改系統提示），後面整段快取失效。

快速鍵（影片 16:00 起）：Ctrl＋Alt＋Space 任何地方叫出 Claude、Esc 兩下等於 `/rewind`、Ctrl＋D 語音輸入、Ctrl＋/ 顯示全部快速鍵。

## 在桌面版安裝 mod 外掛：以 theme-examples 為例（補充，非來源內容；指令安裝與套用主題已實測）

`theme-examples` 是 Anthropic 發布的範例 mod：在 Code 分頁對話背後畫動態背景（38 個場景）。2026-12-01 依官方文件與本機市集副本（0.6.0）整理；步驟 1、2 的**畫面安裝操作還沒實際走過**；指令安裝與套用主題已實測成功。

1. 開一個本機對話，按輸入框旁的 **+** → **Add plugins**（若顯示 **Plugins**，點進去選 **Browse plugins** 或 **Manage plugins**）。
2. 搜尋 `theme-examples`，安裝範圍選 user（所有專案可用）。
3. 開新的本機對話，**用 `/custom-theme <名稱>` 套用一個主題**。安裝後沒有預設主題，只送訊息不會出現背景；套用後若沒馬上出現，再送一則訊息（README 寫新對話與 `/clear` 之後要送出訊息才顯示）。

**實測（2026-12-01）：** 安裝後沒有背景；`/custom-theme list` 正常列出 38 個主題（分深色、淺色視窗兩組），只列出、不套用。在 Claude 對話框輸入下面指令後，背景出現：

```text
/custom-theme night-reef session
```

用指令安裝（2026-12-01 實測成功，預設 user 範圍）：

```powershell
claude plugin install theme-examples@claude-plugins-official
```

確認有沒有裝好：

```powershell
claude plugin list
```

- 實測結果：清單出現 `theme-examples@claude-plugins-official`，版本 0.6.0、user 範圍、enabled；`~/.claude/settings.json` 的 `enabledPlugins` 也有這一筆。
- 側欄「外掛程式 → 您的外掛程式」選在「連接器」分頁時只列連接器，看不到外掛。
- 官方安裝文件寫：同一台電腦的終端機、桌面版本機對話、VS Code 擴充讀同一份設定；用 `claude plugin install` 裝的外掛留在本機，**不會加到 claude.ai 帳號**。所以帳號層的清單沒看到不代表沒裝好（側欄頁面是否列出本機外掛，文件沒寫）。
- 裝好後開新對話，或在既有對話執行 `/reload-plugins` 才會載入。

| 指令 | 作用 |
|---|---|
| `/custom-theme` | 顯示主題卡片，可預覽 |
| `/custom-theme list` | 列出主題名稱 |
| `/custom-theme <名稱>`（加 `session` 只套用目前對話） | 套用主題 |
| `/custom-theme off` | 清除 |
| `/fireworks auto off` | 關掉 Claude 說出「merged」時的煙火 |

- 本機安裝的外掛，雲端對話讀不到；WSL 對話不支援外掛。
- 聲音預設關閉，只有 Koi Pond、Falling Sand 有聲音。
- 移除：**Manage plugins** 停用或解除安裝；顏色殘留時在 Settings 搜尋 `code appearance` → **Remove colors**。
- mod 會在電腦上執行程式，安裝前先看發布者。
- 版本需求：官方 mods 文件寫主題顏色、訊息樣式與聲音需要 Code 分頁 2.1.329 以上（這台桌面版引擎是 2.1.330；終端機版的更新見[另一份筆記](Claude-Code-終端機版更新-自動更新與更新紀錄欄位.md)）。

### 詳情頁顯示「不明的開發者」（2026-12-01 查證）

從桌面版側欄「外掛程式」打開 `theme-examples`，名稱下方顯示「不明的開發者」（使用者截圖），查到它就是 Anthropic 官方那一份。

| 查的地方 | 結果 |
|---|---|
| 本機市集副本的 `plugin.json`、`marketplace.json`（0.6.0） | 作者是 `Anthropic`；市集來源是 GitHub `anthropics/claude-plugins-official` |
| 市集副本的 README | `/plugins` 資料夾是 Anthropic 開發維護的外掛；`theme-examples` 在這個資料夾 |
| 本機目錄快取 `plugin-directory-cache-v2.json`（2026-11-30 抓取） | 同名只有 1 筆，指向上面的 repo 與 `plugins/theme-examples`；**沒有 `publisher` 欄位** |
| [claude.com 外掛頁面](https://claude.com/marketplace/plugins/theme-examples) | 有「Anthropic verified」標記（其他公司的外掛也有，代表審核過，不代表作者） |

- 截圖裡的英文說明和目錄快取那一筆的文字相同。
- 目錄快取 3789 筆只有 38 筆有 `publisher`；官方 repo 的 54 筆只有 1 筆有（`Claude for Manufacturing`），`frontend-design`、`skill-creator`、`hookify` 也沒有。
- **對照 `frontend-design` 詳情頁（使用者截圖）**：顯示 Claude 圖示、`anthropics/claude-plugins-official`、「總覽／檔案」分頁、Skills 清單和「新增」按鈕。`theme-examples` 的截圖是插頭圖示、「不明的開發者」、只有說明文字。
- **一度推論缺 `publisher` 欄位造成，已被推翻**：`frontend-design` 的目錄快取同樣沒有 `publisher`。
- 兩筆快取資料的差別（名稱、版本等以外）：`surfaces`（適用介面）一個只有 `claude_code`，另一個是 `claude_code`、`cowork`、`claude_ai`；`reviewed_commit` 也不同。
- **第二個推測（只支援 `claude_code` 就不載入完整資料）也被推翻**：同樣只支援 `claude_code` 的 `typescript-lsp`，在側欄「外掛程式」詳情頁正常顯示來源 repo、分頁和「新增」按鈕（使用者截圖）。
- **原因目前不明。** 官方安裝外掛文件沒提到「不明的開發者」；桌面版紀錄檔搜尋 `theme-examples` 沒有結果。
- 判斷來源比看這行字可靠的方式：看市集是不是 `claude-plugins-official`、來源 repo 是不是 `anthropics/…`、路徑是 `plugins/` 還是 `external_plugins/`（後者含第三方）。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| session rail | 對話狀態面板 | 桌面版右側的卡片面板，顯示環境、context 用量、connector、產出檔案。 |
| context window | 對話容納量 | 模型一次能「記得」的內容上限，影片提到新模型為 100 萬 token（約四本哈利波特的長度）。側邊欄「已使用 N%」指的是這個對話目前放了多少，不是額度。 |
| System tools | 內建工具說明 | Claude Code 內建工具（Read、Edit、Bash 等）的名稱與用法說明，每個新對話一開始就占著 context，是固定成本。 |
| MCP tools | 外接工具說明 | 外接功能（MCP server 提供的工具）的名稱與用法說明，也占 context；不用的可以在連接器或 MCP 設定關掉。 |
| nested session | 巢狀 session | 一個 session 啟動的子 session，是側邊欄裡真正的對話，可以點進去互動；跑在你的電腦上。 |
| sub-agent | 子代理 | 主 session 單向派出去做一件事的幫手，只回傳結果，不能中途對話。 |
| master session | 主控 session | 被指定來統整、指揮其他 session 的那一個對話，能看最近 20 個 session。 |
| Claude Code Projects | Claude Code 專案 | 雲端執行的多對話專案，有共用記憶與總覽頁；影片說目前是 beta，僅 Pro、Max。 |
| side chat | 旁支對話 | 從主對話分出去、能讀主對話內容的保存式對話（`/btw`），問進度不打斷主任務。 |
| split view | 分割檢視 | 同一畫面並排多個對話。 |
| artifact | 共編成品 | 你和 Claude 在同一畫布編輯的文件、簡報、設計、儀表板或動畫，可發布連結。 |
| AI-powered artifact | 內建 AI 的成品 | 在設定開啟後，artifact 內可以嵌入 Claude，例如 dashboard 上的問答框。 |
| mod | 模組外掛 | 改變桌面 app 外觀或行為的小外掛，用描述就能生成（技術差別見[相關筆記](Plugin-Hook-Skill-與-Connector-的差別.md)）。 |
| prompt cache | 提示詞快取 | 對話中暫存已讀過的內容，下一則訊息不必全價重讀；影片說閒置超過一小時會變冷。 |
| `/advisor` | 顧問模式 | 平常用便宜模型，遇到關鍵決策才呼叫更強的模型。 |
| `/skill-doctor` | skill 健檢 | 顯示每個 skill 占用多少 context 與使用頻率。 |
| `/rewind` | 回溯 | 回到對話較早的點，快速鍵是 Esc 兩下。 |
| `/recap` | 一行回顧 | 用一行摘要對話進度。 |
| `/btw` | 順帶一問 | 開 side chat 的指令。 |

## 圖解

```mermaid
flowchart TD
  M["主 session / master session"]
  M -->|"啟動，跑在你的電腦"| N1["nested session：業務頁"]
  M -->|"啟動，跑在你的電腦"| N2["nested session：Email"]
  M -.->|"單向派工，只回結果"| S["sub-agent"]
  M -->|"旁問，不打斷"| B["side chat（可讀主對話）"]
  P["Claude Code Projects（雲端，關機照跑）"] --> P1["專案共用記憶＋總覽頁"]
```

*圖說：* 實線代表「你可以點進去直接互動」的對話；虛線的 sub-agent 只能等結果。Nested session 在你的電腦上跑（電腦睡著就停）；Projects 在雲端，關機照跑，但業務檔案會上傳。這張圖是依影片說法整理的示意圖。

**怎麼選（影片的經驗法則）**：工作需要用到你電腦上的檔案與工具，或偏好在本機做 → nested sessions；大型長期工作、想離開電腦也繼續跑 → Projects。

## 心得與注意事項

- **影片說法未查證**：Projects 的方案限制、Design 站台關閉日期、`/advisor` 能呼叫哪些模型、`/skill-doctor` 等指令的細節，都是影片的說法。實際使用前以官方文件或自己的 app 為準；講者也有推銷自己的付費社群，「最重要」「必學」是講者的觀點。
- **「Claude 2.0」不是正式版本名**：影片說是 Anthropic 一位工程師對這波更新的暱稱。
- **（補充，非來源內容）對照自己的環境**：這個 Code 分頁已經看得到 nested sessions（由主對話啟動新對話）、split view、Remote Control 等功能；`explanatory-zh` 外掛和 `plugin-authoring` skill 屬於 mod／plugin 這一類，細節見 [Plugin、Hook、Skill 與 Connector 的差別](Plugin-Hook-Skill-與-Connector-的差別.md)；Remote Control 見[這份筆記](Claude-Code-Remote-Control-從外面用家裡電腦.md)。
- **（補充，非來源內容）`/skill-doctor` 在桌面版 Code 分頁實測不能用**（2026-11-02）：輸入後只顯示「Skill usage reports are not available on this connection.」。原因沒有官方說明；推測是這個指令要的使用報表資料，桌面版這種連線方式沒有提供。替代做法：用 `~/.claude.json` 的 `skillUsage`、`pluginUsage` 計數器加上 `~/.claude/projects/` 的對話紀錄自己統計，`/doctor` 的流程就是這樣做的。
- **（補充，非來源內容）可以試的省 token 做法**：用 `/skill-doctor`、`/doctor` 看哪些 skill、記憶檔占 context；對話超過一小時沒動、又要續聊時，先 `/recap` 或開新對話，比直接接著聊省用量。
- **（補充，非來源內容）狀態列的「快取 熱 剩60分」是 mod 自己算的本機估算**（2026-11-02 實測讀原始碼）：使用者電腦上的 mod `usage-band`（`C:\Users\<user>\.claude\mods\usage-band\hooks\register.tsx`）把有效時間寫死成常數 `CACHE_TTL_MIN = 60`，用「60 分鐘 − 距離主對話最後一次送出請求的閒置時間」顯示「熱 剩 N 分」，歸零後顯示「冷」。它不是伺服器回報的數字；若實際 TTL 不是 60 分鐘就會不準。它只追蹤這個 session 的主對話，子代理與被中斷的回合不計，所以看不出跨對話共用的情況。同一條列的「5小時」「7天」是用量額度、「今日／累計」是估價，不是快取資訊。
- **（補充，非來源內容）對話壓縮後 `usage-band` 的 context 欄位**（2026-12-13 讀 mod 原始碼與引擎型別說明 `claude-code/index.d.ts`，**未實際壓縮測試**）：
  - 引擎在剛壓縮完、下一次回應之前不提供 `context.tokens` 與 `percent`，mod 這時若重新讀取會顯示「context —」。
  - mod 只在 `session.start`、`session.measure`、`turn.complete` 重新讀取；手動 `/compact` 後是否觸發不確定，沒觸發的話會暫時停在壓縮前的數字，到下一次回應才更新。
  - mod 沒有掛 `session.compact` 事件，所以不會提示「已壓縮」；要提示得另外加。
  - 百分比的分母是模型的 context window；自動壓縮用的視窗可能較小，所以不到 100% 就可能壓縮。
  - App 本身的壓縮提示長什麼樣，[context window 文件](https://code.claude.com/docs/en/context-window)沒有描述（桌面版文件未讀完），未查證。
- **（補充，非來源內容）mod 最小測試**（2026-11-02）：請 Claude 寫 mod 時，第一次寫檔後 App 會問是否開啟「Claude 在這個 session 寫的 mod」，選開啟才會在該回合結束時載入；測試 mod `mod-smoke-test` 放在 `~/.claude/dev-mods/<session id>/`，一個 mod 由 `plugin.json`、`hooks/hooks.json`、`hooks/register.ts` 三個檔組成，以 `claude plugin validate` 檢查。實測 toast、斜線指令、`tool.call` 鉤子加狀態列三種機制都能用。
- **對話太長的老問題**：影片的 prompt cache 與 context 卡片，和[對話壓縮](Claude-Skill-載入與可見範圍.md)是同一件事的兩面：越長越貴、越容易被摘要掉細節。

## 原文對照

> "a session can start its own sessions"
> 一個 session 可以啟動自己的子 session。

> "Claude Motion makes animated videos with code instead of a video model"
> Claude Motion 用程式碼而不是影片模型做動畫影片。

> "after an hour, that prompt cache goes cold"
> 一小時後，prompt cache 就冷掉了。

## 相關筆記

- [Claude Code Remote Control：從外面用家裡電腦](Claude-Code-Remote-Control-從外面用家裡電腦.md)：session rail 裡的 Remote Control 開關
- [Plugin、Hook、Skill 與 Connector 的差別](Plugin-Hook-Skill-與-Connector-的差別.md)：mod 和一般 plugin 的差別
- [Claude Skill 載入與可見範圍](Claude-Skill-載入與可見範圍.md)：skill 與 context 的關係、對話壓縮
- [Claude Code 權限規則：deny、ask 與自動模式](Claude-Code-權限規則-deny-ask-與自動模式.md)：新 session 的權限模式
- [Claude Code 終端機版更新：自動更新與 Last update attempt 欄位](Claude-Code-終端機版更新-自動更新與更新紀錄欄位.md)：終端機版與桌面版引擎分開更新
- [Claude Projects 與 Claude Code 專案開發的差別](Claude-Projects-與-Claude-Code-專案開發的差別.md)：新版 Projects 依官方文件的整理（方案已不只 Pro、Max）

## 更新紀錄

- 2026-11-02：建立（來源：YouTube 影片字幕與 Claude 對話（標題未公開））
- 2026-11-02：補 `/skill-doctor` 在桌面版不能用的實測與替代做法（來源：同一對話）
- 2026-11-02：補「Nested sessions 怎麼用」，對照官方桌面版文件（Start 卡片、跨 session 溝通、20 個上限），並標出未查證處（來源：Claude 對話（標題未公開））
- 2026-11-02：補 nested sessions 實測結果（兩個唯讀子 session，確認父子關係與自動回報）
- 2026-11-02：補 `detached` 欄位的意思（依工具說明，未實測）
- 2026-11-20：補 mods 顯示範圍實測並更正（本機 session 才顯示，已有同名正式安裝的 usage-band）（來源：Claude Code 對話（標題未公開））
- 2026-11-02：補快取範圍的機制說明、狀態列「快取 熱 剩N分」的算法（讀 `usage-band` 原始碼）、mod 最小測試（來源：Claude 對話（標題未公開））
- 2026-11-02：補「一之三、用主控 session 掃描對話進度，以及用量與 context 的看法」（掃描 20 個對話的實測與限制、context window 與額度的差別、System tools 與 MCP tools、可關閉的設定；來源：Claude 對話（標題未公開））
- 2026-12-01：補「在桌面版安裝 mod 外掛：以 theme-examples 為例」（尚未實測；來源：Claude 對話（標題未公開））
- 2026-12-01：補「詳情頁顯示『不明的開發者』」的查證（來源：Claude 對話（標題未公開）、本機市集資料、官方頁面）
- 2026-12-01：補指令安裝實測與「清單看不到」的判斷方式（來源：同一對話、官方安裝外掛文件）
- 2026-12-01：更正「送出訊息主題就會出現」，改為要先套用主題；補實測成功（來源：同一對話、外掛 README）
- 2026-12-07：相關筆記加上「Claude Projects 與 Claude Code 專案開發的差別」
- 2026-12-13：補「用量在哪裡看」（官方桌面版文件、GitHub issue 102094；面板缺 Context 卡的原因未查到）
- 2026-12-13：補對話壓縮後 `usage-band` context 欄位的行為（讀原始碼與型別說明，未實測）
