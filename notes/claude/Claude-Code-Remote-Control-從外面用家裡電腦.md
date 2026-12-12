---
title: Claude Code Remote Control：從外面用家裡電腦
category: claude
tags: [claude, claude-code, remote-control, 手機, 筆電]
created: 2026-10-25
updated: 2026-11-20
sources: []
related:
  - ../ai/DeepSeek-Super-agent-Router-Worker-雙層與事件驅動架構.md
  - ../network/Android-私人-DNS-與-Tailscale-DNS-的查詢路徑.md
  - ../network/Tailscale-設定總覽-電腦與手機.md
  - Claude-Skill-載入與可見範圍.md
  - ../mcp/MCP-基礎-Server-用戶端與-Connector.md
  - ../mcp/local-mcp-toolbox-本機-MCP-工具箱實作紀錄.md
  - Claude-桌面版-11-項更新-session-管理-Artifacts-與-Mods.md
  - ../browser/瀏覽器自動化被網站擋下-專用profile-真實Edge與外掛的差別.md
  - Claude-對話與-Code-的分工-記憶與權限不共用.md
  - ../line/LINE-Messaging-API-推播-Token-好友條件與官方帳號設定.md
  - ../security/用安全金鑰保護-Claude-與-Codex-帳號-官方規則整理.md
---

# Claude Code Remote Control：從外面用家裡電腦

> **一句話摘要：** Remote Control 讓你從手機或任何瀏覽器（包括外出的筆電）操控**在家裡電腦上執行**的 Claude Code session，所以本機的檔案、程式和 MCP 工具在外面也用得到，而且不必開放任何對外入口。

`#claude` `#claude-code` `#remote-control` `#手機` `#筆電`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

**AI 引用的資料：** [Remote Control（Claude Code Docs）](https://code.claude.com/docs/en/remote-control.md)

> 圖片出處：使用者在對話中提供的自己的畫面截圖（2026-10-25）。

## 核心觀念

### 運作方式

```
家裡電腦：Claude Code session 執行中（檔案、程式、MCP server 都在這台）
     ▲
     │  Remote Control
     │
外面：手機的 Claude App（Code）或任何瀏覽器開 claude.ai/code
```

外面的裝置只是**一扇看進家裡 session 的窗**，實際執行、下載、存檔都在家裡那台電腦上。所以外出用筆電時，**筆電上不需要安裝 Claude Code**，用瀏覽器就行。

### 使用條件（AI 依官方文件整理）

- 家裡電腦要**開著**，那個 session 也要一直執行；電腦進入睡眠就會斷線，要調整睡眠設定。
- 方案：Pro、Max、Team、Enterprise。**Free 不能用。** Team／Enterprise 預設關閉，要管理員開啟。
- 不支援用 API 金鑰登入的方式，要用 claude.ai 帳號。

### 網頁版和手機的畫面為什麼不一樣

兩邊功能一樣，只是**預設顯示的頁面不同**：

- **手機（Code 頁面）**：首頁直接列出「裝置」（例如 MyPC，綠點代表在線）和「工作階段」，每個標示「已連接 • Remote control」，點進去就能接續。
- **網頁版（claude.ai/code）**：打開時停在「新增工作階段」頁面。已有的工作階段要點**左上角的方框圖示**展開側邊欄才看得到；要在家裡電腦開新 session，從「選擇環境」選 **Remote Control → 裝置名稱**。

「選擇環境」選單裡的選項：

| 選項 | 在哪裡執行 | 什麼時候用 |
|---|---|---|
| 本機（僅限桌面版應用程式） | 你**正在使用的這台**電腦 | 坐在那台電腦前用桌面 App 時 |
| 雲端 | Anthropic 的機器 | 不需要碰你電腦的工作，碰不到家裡電腦 |
| Remote Control | 清單裡選的那台裝置（例如家裡的 MyPC） | **在外面要用家裡電腦時** |

### 跟 skill、MCP 工具的關係

skill **不會**自動幫你切換到 Remote Control，入口要由你選：

| 入口 | 執行位置 | 看得到帳號裡的 skill | 有電腦上註冊的 MCP 工具 |
|---|---|---|---|
| 一般對話（網頁、桌面 Chat、手機 Chat） | Anthropic 雲端 | 是 | **否** |
| Code session（桌面 App Code 分頁，或從外面用 Remote Control 連回來） | 你的電腦 | 是 | **是** |

所以要在外面用家裡電腦的工具，流程是：**先用 Remote Control 進到家裡電腦的 Code session，再下指令。**

### 筆電的另一條路：Tailscale

| | Remote Control | 筆電 Claude Code ＋ Tailscale |
|---|---|---|
| 筆電要裝什麼 | 只要瀏覽器 | Claude Code ＋ Tailscale |
| 方案要求 | Pro 以上 | 跟一般 Claude Code 相同 |
| 對話在哪裡跑 | 家裡電腦 | 筆電（工具仍在家裡電腦執行） |
| 手機能用嗎 | 能 | 不能 |
| server 設定 | 只綁 `127.0.0.1` 即可 | 要改成也綁在 Tailscale 網路介面上 |

有 Pro 以上方案時，Remote Control 最簡單，家裡的 MCP server 也能維持只綁 `127.0.0.1`，最安全。

## 安全性：誰連得進來、「不啟動」是什麼意思

> 依官方文件整理（[Remote Control](https://code.claude.com/docs/en/remote-control.md)，2026-11-02 查閱）；標「判斷」的是對話中的推論，不是官方說法。

### 連線方式
- 電腦上的 session **只對外發出 HTTPS 連線，不開任何對內連接埠**；向 Anthropic API 登記後等人連入，流量走 TLS，連線用多個短效、各自限定用途的憑證。
- 外面的手機或瀏覽器只是「窗」，指令實際在你的電腦上跑，用的是你電腦的檔案、工具與 MCP。

### 誰連得進來
- 自動連線用你自己的 claude.ai 帳號，session 只出現在**你自己帳號**的 App 與 claude.ai/code，不會給別人存取權。
- 官方有「受信任裝置」機制（Trusted Devices，beta）：每個裝置登記、登入超過 18 小時要 Face ID／指紋／Windows Hello／passkey 再確認；撤銷入口在 claude.ai/settings/account。**2026-11-04 查證：Pro、Max、Ultra 的個人帳號也適用**，預設關閉，要自己在 Cowork 或 Account 頁開「Require trusted devices」（中文介面：「要求使用受信任的裝置」）。它沒有專案層級的範圍，是整個帳號一起套用；管的是「哪些**裝置**能控制你的電腦或啟動雲端工作階段」，雲端專案本身不是裝置，不會被登錄。
- 帳號登入只有 Google 或 email 連結兩種，**不能設專用密碼**（[登入說明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)）；說明頁沒提 Claude 自己的兩步驟驗證。判斷：實際防線是 Google 帳號與 Gmail 的兩步驟驗證。
- 判斷：「別人」連進來的實際路徑是**帳號被盜**（密碼外洩、沒開兩步驟驗證）、**登入的裝置遺失或沒鎖**、**自動化程式借用你的帳號**（例如雲端排程被網頁裡的惡意指令影響，也就是提示詞注入）。所以保護重點在帳號本身。

### 「不啟動它」是什麼意思
Remote Control 預設是關的，只有下列方式會打開它：
1. 終端機執行 `claude remote-control`（伺服器模式，第一次會問 `Enable Remote Control? (y/n)`）。
2. 終端機執行 `claude --remote-control`（或 `--rc`）。
3. 在 session 裡輸入 `/remote-control`。
4. **自動連線**：`/config` 的「Enable Remote Control for all sessions」；VS Code 擴充套件與電腦版 App（Settings → Code 的「Connect new sessions to Remote Control」）也各有一個開關。開了之後每個新 session 都自動開放。

「不啟動」就是平常不執行 1～3，並確認 4 沒有被打開。

### 實際檢查的結果（唯讀，2026-11-02；2026-11-04 的調整見下一節）
- 電腦版 App 設定檔有 `ccRemoteControlDefaultEnabled: true`（鍵名對應畫面上哪個開關是推論，官方沒寫鍵名）、`remoteControlExcludedFolders`（被排除的資料夾不連）、`remoteSessionFolderGrants`（遠端 session 可存取的資料夾，含整個 `C:\Projects`）。
- 命令列的 `settings.json` 沒有相關設定；`.claude.json` 的 `hasUsedRemoteControl: true` 表示以前用過。
- 判斷：要保留「外出也能處理工作」，就做好帳號保護（兩步驟驗證或 passkey、手機螢幕鎖、定期看受信任裝置），再把不想暴露的資料夾加入排除清單、縮小可存取的資料夾範圍。

### 實際做的調整（2026-11-04，使用者自己操作，我只唯讀驗證）

| 項目 | 調整前 | 調整後 | 驗證 |
|---|---|---|---|
| 電腦版 App「Connect new sessions to Remote Control」 | 開 | **關** | 唯讀確認：App 設定顯示 Off，設定檔 `ccRemoteControlDefaultEnabled` 為 false |
| 「要求使用受信任的裝置」 | 關（列表只是紀錄） | 使用者回報已開 | 未驗證（我沒有登入帳號頁） |
| 「受信任的裝置」列表 | 兩筆「Electron on Windows · 〈城市〉」（2026-10-11） | 使用者回報已處理 | 未驗證 |
| 登入裝置、Google 兩步驟驗證 | — | 使用者回報已檢查 | 未驗證 |

- **「Electron on Windows」**：Electron 是做桌面程式的框架，Claude 桌面版就是用它做的，所以這個名稱最可能是桌面版 App（判斷，文件沒明講）；城市名稱是依 IP 推估的大概位置。每個瀏覽器、手機、桌面 App 各登記一個憑證，終端機登入 CLI 時也會自動取得一個，所以同一台電腦可能出現兩筆。移除後憑證立刻失效，之後可重新登記。
- **「密碼金鑰」（passkey）**：Settings → 帳戶的「受信任的裝置」下方有「新增通行密鑰」，畫面說明是「用來確認是您本人，無需重新登入」。它不是 Claude 登入用的 passkey，而是受信任裝置「18 小時內要確認本人」的方式：有 passkey 用 Windows Hello 驗證，沒有就要重新登入（官方文件寫明可擇一）。是否新增是方便性取捨，我的建議是這台自己的電腦可以新增；這是畫面與官方文件對照後的判斷。
- **登錄檔**：`%APPDATA%\Claude\remote-control-state.json` 列了曾登錄的資料夾（含系統資料夾與整個專案根目錄），檔案沒有時間戳。對照 `~/.claude/projects` 的本機對話紀錄，`C:\Windows` 在 2026-10-26～27 有 6 份對話，是這台電腦上開的，沒有外部連入跡象；改關自動連線後這份登錄檔沒有變動（它是歷史登錄，不是目前連線）。
- **排除／釘選資料夾**：App 設定檔有 `remoteControlExcludedFolders`、`remoteControlPinnedFolders`，但官方文件（desktop.md）**沒有說明**這兩個欄位，行為未確認，不要當唯一防線。2026-11-04 出門後的實際觀察見下一則。
- **出門後發現：遠端可連的清單還是很多（2026-11-04，唯讀查證）**
  - 事實（本機實際讀到）：`ccRemoteControlDefaultEnabled` 已是 false，但電腦上 10/31～11/2 開的許多 session 仍標示「遠端控制中」；桌面版 App 從 10/31 起沒重開過；`remote-control-state.json` 登記了 6 個資料夾（知識庫、`C:\temp`、`C:\Windows`、`C:\Projects`、line-ai-customer-service、`C:\<handoff-dir>`）；另有一個 `claude remote-control` 程式（伺服器模式）在跑，看不出它的資料夾。
  - 手機「選擇環境」清單剛好 = 4 個釘選資料夾 ＋ 有過去 session 的 `C:\Windows`（4 個）、`C:\Projects`（3 個）；排除清單裡的兩個專案 沒有出現在清單。這是對照畫面與設定檔的推論，不是官方說明。
  - 推論（未驗證）：「自動連線」開關只決定**新開的** session 要不要連，不會讓已連著的舊 session 斷線；重開 App 或結束舊 session 是否會斷，沒有試過。被排除資料夾裡也有舊 session 標示連著，兩者關係未確認。
  - 風險提醒（我的建議）：`C:\Windows` 是系統資料夾，`C:\Projects` 涵蓋所有專案；從手機在這兩處新開 session，Claude 的工作範圍就很大，建議不要讓它們出現在清單。
  - **排除資料夾要在哪設定？沒有找到畫面入口。** 我在官方文件、網路搜尋與本機 App 的介面文字（ion-dist 裡的字串，只有「排除資料夾」是程式碼審查用的選項，與 Remote Control 無關）都沒找到設定這個清單的畫面；使用者表示自己沒設定過，該清單的來源（App 自動寫入或先前某個 AI 對話改的）也不明。可行做法：把不想出現的資料夾裡的舊 session 在桌面版封存或關掉遠端控制，看清單是否消失（推論，未試）；直接改 `claude_desktop_config.json` 屬於未文件化的做法，要先關 App、備份，並由本人操作。
- **兩種來源的環境：桌面版 App vs 終端機（2026-11-04 實測）**
  - 手機「選擇環境」清單把兩種來源混在一起，看不出差別：
    - **桌面版 App**：登記在 `%APPDATA%\Claude\remote-control-state.json` 的 `folders`（當天有 6 個）。App 開著就持續顯示在線（綠點），即使底下沒有任何工作階段。
    - **終端機**：每執行一次 `claude remote-control` 就是一個獨立程式，**不寫進**上面的登記檔。例：〈某個自己的專案〉 出現在手機清單，但登記檔裡沒有。
  - 登記檔裡有某個資料夾（例如 `C:\temp`），**不代表**終端機也開了它；兩邊互不對應。
  - 怎麼查終端機開了幾個：`Get-CimInstance Win32_Process` 篩 `claude.exe` 且命令列含 `remote-control`，只看得到數量與啟動時間；看資料夾要回到終端機視窗看提示列，或查它底下子工作階段的 cwd（`~/.claude/sessions/<pid>.json`，該程式還沒開過工作階段時查不到）。
  - **關終端機的實測**：關掉後該程式消失（查到 0 個），手機清單上 〈某個自己的專案〉 變成灰色「已中斷連線」，**但那一筆沒有立刻從清單消失**，要留多久不明；另外 6 個桌面版登記的綠點不受影響。結論：關終端機能讓連線確實斷掉，但清不掉桌面版的登記。較穩的關法是先 Ctrl+C 再關視窗，用上面的指令確認程式已不在。
  - 伺服器模式啟動時會自動開一個工作階段（畫面的 `Capacity: 1/32` 就是它，名稱自動產生，例如 `blue-happy-fairy`）；第一次在某專案啟動會問 spawn mode：[1] same-dir（預設，所有新工作階段共用該資料夾）、[2] worktree（每個新工作階段一份獨立 git 工作副本）；之後可用 `--spawn` 或畫面上按 `w` 切換。個人單人使用維持預設即可（官方畫面說明，是否另有影響未測）。
- **桌面版 App 關掉後，從手機傳訊息會怎樣？（2026-11-04 實測）**
  - 做法與看到的現象：使用者關閉桌面版 App，工作管理員搜尋 `claude` 沒有程序（只有 Edge，因為搜尋也比對分頁標題，推論是開著 claude.ai 分頁）。接著在手機對 MyPC 上的一個對話送出一張截圖加一句話，手機下方一直輪播「computing、cogitating、noodling、pondering」等字樣，轉了約 4 分鐘；使用者把手機 App 從背景關掉、強制停止再重開，列表時間從 4 分鐘變 6 分鐘，對話裡只有自己的訊息，**沒有回覆**。之後使用者打開桌面版，只是切到那個對話，結果出現，回手機看訊息也同步了。
  - 我的理解（推論，官方沒逐字寫排隊機制）：
    1. 那個輪播字樣只是手機端「等待回覆」的動畫，**不代表電腦正在處理**；桌面版關著時，訊息沒有被取走，動畫就一直轉。
    2. 訊息和對話紀錄存放在 Anthropic 伺服器（官方明載：連線期間逐字稿存在伺服器，用來讓各裝置同步），所以訊息沒有遺失，桌面版開啟後才被接手處理、回覆再同步回手機。
    3. 這個結果和官方「本機程序必須持續執行：關掉終端機或退出桌面版，session 就離線」一致：**桌面版關掉時，電腦端沒有執行任何東西**；強制停止手機 App 也不影響，因為執行本來就不在手機上。
  - **未解的矛盾**：桌面版已關閉、工作管理員也沒有 claude 程序，手機的裝置列「MyPC」仍顯示**綠點**（列表中另有一個對話顯示斜線圖示，代表已中斷）。官方文件只說離線的 session 會顯示 `Remote Control disconnected`／`Can't reach`，並提醒這兩個訊息**不代表**電腦上是否還在工作；**沒有寫**裝置綠點多久才會變灰。可能是雲端還沒更新的快取，也可能有別的程序（例如 `node.exe`）撐著，目前無法區分。
  - 之後驗證：過一陣子看綠點是否自己變灰；在工作管理員「詳細資料」或用 `Get-Process node,claude -ErrorAction SilentlyContinue` 確認沒有殘留程序。
  - 實用結論：**手機上看到轉圈，不能當作電腦在工作的證據**；要確認電腦端有沒有在跑，看桌面版或程序列表。想確保從外面一定連得到，電腦要開著、App 要開著、不能睡眠（官方：睡眠或斷網後，session 會在電腦恢復連線時自動重連）。
- **手機遺失時（建議，部分為官方明載）**：① 電腦版網頁的 Settings → Account 全部登出（官方：只限網頁版，手機 App 沒有此選項，會一併登出 Claude Code）；② 到 claude.ai/settings/account#trusted-devices 移除該手機；③ 從 Google 帳號登出那支手機。平時可在 Settings → Account 的 Active sessions（新版叫「Where you're logged in」）看裝置、大約位置與最後使用時間，不認得的用 ⋮ → Terminate。
- **雲端專案借用本機瀏覽器？做不到。** Remote Control 的方向是「人從別的裝置操控本機 session」，不是讓雲端專案接管本機；官方文件查不到雲端可連本機，且已定規則禁止。雲端專案若要用本機已登入的網站（例如 104），做法是在本機新建排程，不是開遠端連線。

### 雲端能不能啟動 Remote Control？hook 擋得住嗎？
- 官方文件把它寫成「人從手機或瀏覽器接續本機 session」，**沒有查到「雲端 session 或排程自動啟動它」的說明**，是否支援沒有確認。即使可行也不建議：雲端要讀不可信的外部網頁，一旦被注入指令，就可能間接驅動你的電腦。
- hook 擋不了連線本身（那是電腦主動向外發起的），只能攔「session 裡要執行的動作」，所以只能管到 LINE 這類特定動作，其他靠 ask／deny 規則、權限模式與「不啟動」。

## 外出使用前的準備（2026-11-04 對話整理，依官方文件，標「判斷」「建議」者為推論）

### 每台遠端裝置各自登記一次
- 手機、平板、筆電、其他電腦的瀏覽器或 App，**每個各登記一個憑證**（官方明載）；App 與瀏覽器算不同筆。
- 開啟「要求使用受信任的裝置」後，**第一次在該裝置查看或操作遠端 session 時會提示登記**；登記只在剛完整登入後提供。官方沒有手機專用的設定頁，介面按鈕名稱以畫面為準。
- 開啟設定**之前**已在跑的 session 不受保護，要用開啟之後新建的。
- 登記步驟（手機）：① 電腦上開一個 session 並 `/remote-control`（自動連線已關，必須自己開）；② 手機 App 用 Google 剛登入後，Code → 點標示「已連接 • Remote control」的 session；③ 出現登記提示就確認並用生物辨識；④ 到 Settings → 帳戶 →「受信任的裝置」確認多一筆。提示沒出現時，先確認開關已開、session 是開啟後建的；登出重登入再試是推論。
- 沒有生物辨識的裝置：官方說可用硬體安全金鑰，或每次過期重新登入。
- 借來或公用的電腦**不建議登記**；用完要到受信任的裝置移除，並在 Active sessions 終止登入。
- 判斷：出門前先在家把會用到的每一台登記好；不用的裝置就移除（移除立即失效，可重新登記）。passkey 是否能在多台裝置間同步、裝置數量上限，官方文件沒寫，未確認。

### 臨時用外部（借來或公用）電腦能不能連回家？（2026-11-19 對話整理，依上面官方資訊推論，外部電腦實際流程未實測）

- **不是完全不行，但「要求使用受信任的裝置」開著時會變麻煩**：沒登記的裝置預設被擋；登記提示只在剛完整登入後出現，要用生物辨識或 passkey 確認。外部電腦通常沒有你的指紋或 Windows Hello，可能卡在這一步（官方只寫沒有生物辨識時可用硬體安全金鑰，或每次過期重新登入；外部電腦實際會怎麼走，未確認）。
- 三種做法：

| 做法 | 怎麼做 | 取捨 |
|---|---|---|
| 用手機當入口（建議） | 手機已登記，直接操作家裡電腦；外部電腦只當螢幕，資料請 Claude 整理好用手機看或轉傳 | 最安全，不必在外部電腦登入帳號 |
| 登記後用完移除 | 外部電腦登入並登記，辦完到 `claude.ai/settings/account#trusted-devices` 移除，再到 Active sessions 終止登入，清瀏覽器資料 | 登記是在「剛完整登入後」提供，拿到你 Google 登入的人也能登記新裝置（推論）；可能卡在生物辨識 |
| 暫時關掉受信任裝置要求 | 帳號設定關閉後，外部電腦用 Google 登入即可連 | 整個帳號防護降低，不建議，除非是信任的電腦 |

- 建議：公用或借來的電腦盡量走手機；真要登入才用「登記後移除」。出門前可先在家用沒登記過的瀏覽器試一次，看登記提示長什麼樣、會不會被生物辨識卡住。
- **官方文件確認（2026-11-20 逐字讀 `remote-control` 頁）**：沒有 Face ID、Touch ID、Windows Hello 的裝置，文件明寫「可以用 hardware security key，或重新登入」；文件沒點名 YubiKey／FIDO2、沒寫金鑰登記步驟、沒寫能登記幾把。所以外部電腦靠安全金鑰是官方允許的路，但你的金鑰實際會不會被接受要實測。金鑰與 OpenAI 進階帳號安全的完整整理見 [用安全金鑰保護 Claude 與 Codex 帳號：官方規則整理](../security/用安全金鑰保護-Claude-與-Codex-帳號-官方規則整理.md)。

### 外面對話太長，要怎麼繼續
| 做法 | 說明 | 取捨 |
|---|---|---|
| 同一個 session 內處理 | 在 session 輸入 `/clear`（連線不斷，各裝置同步重置）；變長時壓縮，手機會顯示進度（官方明載） | 不用準備；前面細節可能被壓縮或清掉 |
| 伺服器模式 | 出門前在專案資料夾執行 `claude remote-control`；在手機「新增工作階段」選家裡電腦就能新開 session，預設最多 32 個並行 | 終端機要一直開著、電腦不能睡眠；專案資料夾要選對；它是終端機功能，桌面版與 VS Code 只有 `/remote-control` |

- 伺服器模式常用旗標（官方明載）：`--name` 設標題、`--spawn worktree` 讓每個新 session 用獨立 git worktree（需 git 儲存庫）、`--capacity <N>` 並行上限、`--permission-mode` 設起始權限模式（我的建議：維持詢問，不要在手機上連按允許）。啟動時要先答一次 `Enable Remote Control? (y/n)`。
- 停掉伺服器（Ctrl+C）後，session 約四小時內可用 `claude remote-control --continue` 或 `--session-id` 接回。
- 桌面版 App 開的 session 從手機新開時能否指定其他資料夾：文件沒寫，未確認。

### 驗證層與限制（判斷）
1. 受信任裝置：擋沒登記的裝置。2. 18 小時內本人確認（Face ID／指紋／Windows Hello／passkey）。3. Google 兩步驟驗證：目前最根本的第二因子（Claude 本身查不到原生 2FA）。
- 不是絕對的本人驗證：登記在「剛完整登入後」提供，理論上拿到你 Google 登入的人也能登記新裝置；所以 Google 兩步驟驗證才是根本防線。這是推論，官方沒有這樣說。
- 出門前清單：每台要用的裝置已登記並設好螢幕鎖與生物辨識；電腦不睡眠並接電源；要處理的 session 或伺服器模式已開好，並在 claude.ai/code 看得到；回家後關掉不用的 Remote Control。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| Remote Control | 遠端操控 | 從手機或瀏覽器操控在自己電腦上執行的 Claude Code session。 |
| Trusted Devices | 受信任裝置 | 要求遠端操作前，裝置先登記、且 18 小時內確認過本人的機制（beta）；個人 Pro／Max／Ultra 也能開，整個帳號一起套用。 |
| passkey | 通行密鑰（密碼金鑰） | 用裝置的指紋、臉部或 Windows Hello 證明本人，取代輸入密碼；在這裡用於受信任裝置的本人確認。 |
| 伺服器模式（`claude remote-control`） | 伺服器模式 | 在終端機一直執行、可同時服務多個遠端 session，從手機能新開 session。 |

## 操作流程

**在家裡電腦上開啟（已有 session 時）**

1. 在 session 裡輸入：
   ```
   /remote-control
   ```
   （或簡寫 `/rc`），會出現網址和 QR code，對話內容會一起帶過去。
2. 用手機掃 QR code，或之後直接在 `claude.ai/code` 的清單裡選它。

**外出時用筆電**

1. 瀏覽器打開 `claude.ai/code`。
2. 接續既有的：點左上角方框圖示展開側邊欄，選標示 Remote control 的工作階段。
3. 開新的：「選擇環境」→ **Remote Control** → 選家裡的電腦（例如 MyPC）。

**外出時用手機**

1. 打開 Claude App 的 **Code**。
2. 「工作階段」清單點標示「已連接 • Remote control」的那個，或按「新增工作階段」選家裡的電腦。

## 圖解

![網頁版 claude.ai/code 的新增工作階段頁面](../../assets/Claude-Code-Remote-Control-從外面用家裡電腦/01-網頁版-選擇環境.png)

*圖說：* 網頁版 `claude.ai/code` 的「新增工作階段」頁面，展開了「選擇環境」選單：本機（標示「僅限桌面版應用程式」）、雲端、Remote Control、新增環境。在外面要用家裡電腦，就選 Remote Control。左上角的方框圖示可以展開已有工作階段的清單。

*（截圖未公開：手機 Claude App 的 Code 頁面）*

*圖說：* 手機 Claude App 的 Code 頁面。上方「裝置」列出家裡的電腦 MyPC（綠點表示在線），下方「工作階段」清單的項目都標示「已連接 • Remote control」或「已連接 • MyPC」，點進去就是接續在家裡電腦上執行的對話。右下角是「新增工作階段」。

**桌面版關掉後從手機傳訊息的實測（2026-11-04，對應「桌面版 App 關掉後，從手機傳訊息會怎樣？」）**

*（截圖未公開：工作管理員搜尋 claude 只有 Microsoft Edge）*

*圖說：* 桌面版 App 關閉後，Windows 工作管理員「處理程序」搜尋 `claude`，只剩一列 Microsoft Edge（104.7 MB）。沒有 Claude 桌面版的程序；Edge 會出現，推論是搜尋也比對分頁標題。這張只看了「處理程序」分頁，沒查「詳細資料」裡的 `node.exe`、`claude.exe`。

*（截圖未公開：手機上桌面版關閉時送出的訊息，沒有回覆）*

*圖說：* 在手機上強制停止 Claude App 再重開後的對話畫面：只有使用者送出的截圖與一句話，下面沒有任何回覆。送出後手機曾轉了約 4 分鐘的「computing、cogitating」動畫，但那不代表電腦在處理。

*（截圖未公開：手機 Code 頁面：裝置 MyPC 仍是綠點）*

*圖說：* 同一時間手機的 Code 頁面。最上面那個對話（時間顯示 6 分鐘）剛送出訊息；裝置列的 MyPC 與多數對話仍是**綠點**，只有其中幾個對話例外。桌面版明明已經關了，綠點卻沒消失，這是筆記中「未解的矛盾」的畫面。

```mermaid
flowchart TD
  A[想在外面用家裡電腦的工具] --> B{用什麼裝置？}
  B -->|手機| C[Claude App → Code<br>選 Remote control 工作階段]
  B -->|筆電| D[瀏覽器開 claude.ai/code]
  D --> E{接續還是新開？}
  E -->|接續| F[左上角展開側邊欄選工作階段]
  E -->|新開| G[選擇環境 → Remote Control → 家裡電腦]
  C --> H[在家裡電腦的 Code session 裡下指令<br>本機檔案、程式、MCP 工具都能用]
  F --> H
  G --> H
```

*圖說：* 不論用手機或筆電，目的都是進到家裡電腦上的 Code session；在那裡下的指令就是在家裡電腦執行。

## 心得與注意事項

- 一開始以為網頁版和手機的 Remote Control 不一樣，其實只是網頁版預設停在「新增工作階段」頁，工作階段清單藏在側邊欄。
- 「本機」選項的「本機」是指**正在用的那台電腦**，在筆電上選它不會跑到家裡電腦。
- 能用 Remote Control，就代表帳號是 Pro 以上方案。
- 方案與功能條件來自官方文件，可能更新；可點上方連結查證。

## 相關筆記

- [DeepSeek Super-agent：Router／Worker 雙層與事件驅動架構](../ai/DeepSeek-Super-agent-Router-Worker-雙層與事件驅動架構.md)：BYOM 是「雲端大腦操作本機」的設計，和這裡的遠端控制風險相同
- [Claude Skill 載入與可見範圍](Claude-Skill-載入與可見範圍.md)：哪些入口看得到 skill、在哪裡執行
- [MCP 基礎：Server、用戶端與 Connector](../mcp/MCP-基礎-Server-用戶端與-Connector.md)：為什麼網頁版連不到電腦上的 server；來自同一個對話
- [local-mcp-toolbox：本機 MCP 工具箱實作紀錄](../mcp/local-mcp-toolbox-本機-MCP-工具箱實作紀錄.md)：透過 Remote Control 在外面使用的本機工具；來自同一個對話
- [Android 私人 DNS 與 Tailscale DNS 的查詢路徑](../network/Android-私人-DNS-與-Tailscale-DNS-的查詢路徑.md)：手機透過 Tailscale 連回電腦時的 DNS 設定
- [Tailscale 設定總覽：電腦與手機](../network/Tailscale-設定總覽-電腦與手機.md)：Tailscale 在電腦和手機上的完整設定（筆記入口）
- [Claude 桌面版 11 項更新：session 管理、Artifacts 與 Mods](Claude-桌面版-11-項更新-session-管理-Artifacts-與-Mods.md)：session rail 裡的 Remote Control 開關，與其他桌面版更新
- [瀏覽器自動化被網站擋下：專用 profile、真實 Edge 與外掛的差別](../browser/瀏覽器自動化被網站擋下-專用profile-真實Edge與外掛的差別.md)
- [Claude 對話與 Code 的分工：記憶與權限為什麼不共用](Claude-對話與-Code-的分工-記憶與權限不共用.md)
- [LINE Messaging API 推播：Token、好友條件與官方帳號設定](../line/LINE-Messaging-API-推播-Token-好友條件與官方帳號設定.md)
- [用安全金鑰保護 Claude 與 Codex 帳號：官方規則整理](../security/用安全金鑰保護-Claude-與-Codex-帳號-官方規則整理.md)：受信任裝置的官方細節、OpenAI 進階帳號安全；來自同一個對話

## 更新紀錄

- 2026-10-25：建立（來源：Claude 對話（標題未公開））
- 2026-11-02：新增「安全性」一節（連線方式、誰連得進來、不啟動的意思、本機設定檢查、雲端與 hook 的限制；來源：Claude Code 對話（標題未公開），對照官方 Remote Control 文件）
- 2026-11-04：查證受信任裝置適用個人帳號（Pro/Max/Ultra）、範圍是整個帳號；新增「實際做的調整」（自動連線已關並驗證、Electron on Windows 說明、登錄檔判讀、手機遺失步驟、雲端不能借用本機瀏覽器）；更正受信任裝置「未確認」的舊說法（來源：Claude Code 對話（標題未公開），對照官方 Remote Control／desktop 文件與 support.claude.com）
- 2026-11-04：補「兩種來源的環境」（桌面版登記檔 vs 終端機 remote-control、關終端機後手機顯示已中斷連線但仍留在清單、伺服器模式自動開的工作階段與 spawn mode）
- 2026-11-04：補「出門後遠端清單仍很多」的唯讀查證（舊 session 仍連著、清單來源、排除資料夾找不到設定畫面）
- 2026-11-04：補「桌面版關掉後從手機傳訊息」的實測（轉圈動畫不代表電腦在處理、訊息存在伺服器、開桌面版後才回覆並同步、裝置綠點未消失的矛盾待驗證；對照官方 Remote Control 文件）
- 2026-11-04：「圖解」補三張實測截圖（工作管理員、手機無回覆畫面、手機工作階段清單）
- 2026-11-04：補「外出使用前的準備」（多台裝置登記與移除、手機登記步驟、對話太長的兩種做法、驗證層與限制、出門前清單）與三個名詞
- 2026-11-19：補「臨時用外部電腦能不能連回家」（受信任裝置開著時的限制與三種做法；推論，未實測外部電腦流程）
- 2026-11-20：補官方文件確認（硬體安全金鑰可替代生物辨識、文件沒寫的項目）與新筆記連結（來源：Claude 對話（標題未公開），逐字讀官方 Remote Control 文件）
