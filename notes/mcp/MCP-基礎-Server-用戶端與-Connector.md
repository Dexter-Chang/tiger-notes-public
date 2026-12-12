---
title: MCP 基礎：Server、用戶端與 Connector
category: mcp
tags: [mcp, claude, connector, tailscale]
created: 2026-10-25
updated: 2026-12-08
sources:
  - type: web
    title: "Connect Claude Code to tools via MCP"
    url: https://code.claude.com/docs/en/mcp
    date: 2026-12-08
related:
  - ../claude/Plugin-Hook-Skill-與-Connector-的差別.md
  - ../network/Android-私人-DNS-與-Tailscale-DNS-的查詢路徑.md
  - ../network/Tailscale-設定總覽-電腦與手機.md
  - Tool-與-Skill-的分工.md
  - MCP-長時間工作設計-背景工作與-check_job.md
  - local-mcp-toolbox-本機-MCP-工具箱實作紀錄.md
  - ../claude/跨平台通用的-Skill-寫法.md
  - ../claude/Claude-Code-Remote-Control-從外面用家裡電腦.md
  - ../gmail/Claude-Gmail-連接器-權限範圍與限制方式.md
  - ../powershell/PowerShell-指令歷史會留下密鑰-PSReadLine-歷史檔與過濾規則.md
---

# MCP 基礎：Server、用戶端與 Connector

> **一句話摘要：** MCP 是讓 AI 呼叫外部工具的公開標準；一個 MCP server 可以提供很多工具。網頁版只能用網路上連得到的遠端 server，因為連線是從 Anthropic 的雲端發出的。

`#mcp` `#claude` `#connector` `#tailscale`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | Connect Claude Code to tools via MCP（Claude Code 官方文件） | 2026-12-08 | [原始網址](https://code.claude.com/docs/en/mcp) |

另有 4 段私人 AI 對話作為來源，未公開。

**AI 引用的資料：**
- [About custom connectors（Claude Help Center）](https://support.claude.com/en/articles/11175166-about-custom-connectors)
- [Use Google Workspace connectors（Claude Help Center）](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors)
- [Google Calendar connector（Claude Docs）](https://claude.com/docs/connectors/google/calendar)

## 核心觀念

### MCP 是什麼

MCP（Model Context Protocol）是一套「讓 AI 呼叫外部工具」的**公開標準**。一個 **MCP server** 是一個小程式，它向 AI 宣告「我提供這幾個工具，每個需要什麼參數」；AI 需要時就呼叫，server 執行完把結果傳回來。

| | 角色 | 比喻 |
|---|---|---|
| Skill | 說明書：什麼情況下、照什麼步驟做 | 腦袋裡的 SOP |
| MCP server | 實際能做事的工具 | 手腳 |

兩者可以搭配：skill 裡寫「如果有 `download_video` 這個工具就用它」，工具由 MCP server 提供。

除了**工具（tools）**，MCP 規格還有 **resources**（讓 AI 讀資料）和 **prompts**（預寫的提示範本），但最常用、各家支援最完整的是工具。

### 用戶端是誰

**用戶端（client）**就是連上 MCP server、讓 AI 去呼叫工具的那個 App。server 是你寫的，用戶端是各家公司各自寫的：

| 公司 | 用戶端 |
|---|---|
| Anthropic | claude.ai 網頁版、桌面 App、手機 App、Claude Code |
| 其他公司 | ChatGPT、Cursor、VS Code（Copilot）、Gemini CLI 等 |

規格裡的功能，每家用戶端只實作一部分、更新進度也不同（就像網站用了新功能，某個瀏覽器還沒跟上）。所以**只用「工具」這種最基本的功能**，同一個 server 才能到處用。

### 用戶端怎麼知道有哪些工具

MCP 內建「問 server 有哪些工具」這一步：用戶端一連上就自動取得**工具清單**（名稱、說明、參數）並轉給 AI。所以：

- 新增工具只要改 server，所有用戶端下次連線就看得到，用戶端不用裝任何東西。
- AI 是靠**工具名稱和說明**決定用哪個工具、怎麼用，說明要寫清楚。
- 改完 server 的程式要**重新啟動 server**；已經開著的對話可能要重新連線，最保險是開新對話。

### 同一台電腦上，註冊在哪裡決定誰看得到

server 寫好之後，要「註冊」到用戶端，用戶端才會去連。**每種用戶端讀自己的設定檔**，註冊在 A 不代表 B 看得到：

| 註冊方式 | 設定存在哪 | 誰看得到 |
|---|---|---|
| `claude mcp add --scope user` | `C:\Users\<user>\.claude.json` | 這台電腦上所有 Claude Code：終端機版、桌面 App 的 **Code 分頁**，不分專案 |
| `claude mcp add`（不寫 scope ＝ `--scope local`，**預設**） | 也是 `C:\Users\<user>\.claude.json`，記在該專案底下 | 只有在**目前這個專案資料夾**開的 Claude Code，而且只有你自己 |
| 專案的 `.mcp.json`（`--scope project`） | 專案資料夾裡，可進 git | 在那個專案開的 Claude Code 對話，clone 這個 repo 的人也會拿到 |
| 桌面版設定 | `%APPDATA%\Claude\claude_desktop_config.json` | 這台電腦的桌面 App **Chat 分頁**；只能啟動 stdio 程式，常駐的 HTTP server 要靠轉接程式（見下方） |
| claude.ai 的自訂 Connector | 帳號上 | 網頁版、手機、桌面 App；但只能連**網路上連得到**的 server |

實例：`local-toolbox` 用 `--scope user` 註冊，所以 Code 分頁的任何對話都能用；它只綁 `127.0.0.1`，網頁版和手機連不到（原因見下方）。Chat 分頁原本用不到它，2026-10-27 在桌面版設定加了轉接程式 `toolbox/bridge.py` 接上（設定已加入）。**2026-12-07 實際確認可用**：桌面 App Chat 分頁的「影片下載」對話成功呼叫 `local-toolbox` 的 Download video 與 Check job，工具列旁顯示電腦圖示，表示在本機執行（使用者截圖）。同一時間，computer-use 截圖看不到 Claude 視窗，沒辦法用 computer-use 操作 App 本身（原因推測是 App 把自己排除在截圖之外，未查證）。

### 加入需要 token 的遠端 server，以及怎麼使用（2026-12-08）

實例：登記第三方提供的唯讀 server `example-profile`（網址與 token 由服務方給）：

```powershell
claude mcp add --scope user --transport http example-profile https://<服務網址>/mcp --header "Authorization: Bearer [已遮蔽]"
```

| 部分 | 意思 |
|---|---|
| `--transport http` | 用網址連遠端 server，不在本機啟動程式 |
| `--header`（`-H`） | 每次連線都附上這個 HTTP header；要多個 header 就重複寫 |
| `Authorization: Bearer …` | 通行證，誰拿到就能用你的身分讀資料 |

要注意的地方：

- 輸出顯示 `"Authorization": "[REDACTED]"` 只是**畫面遮蔽**，`~/.claude.json` 裡存的是**明文 token**。這個檔不要分享、不要進 git。
- 指令是直接打在命令列的，整行也會進 PowerShell 歷史檔，見 [PowerShell 指令歷史會留下密鑰](../powershell/PowerShell-指令歷史會留下密鑰-PSReadLine-歷史檔與過濾規則.md)。
- 官方說這個指令**只存設定、不驗證 token**：打錯或過期，要等實際連線才會知道。
- token 過期要換：同一個 scope 底下同名的 server 不能重複加，要先 `claude mcp remove <名稱>` 再加。

**怎麼使用**：不用記工具名稱，在 Claude Code 裡用平常的話問就好（「看一下我的 Epic Life 有哪些文件」）。Claude 是看**工具說明**決定何時呼叫，所以提到服務名稱或資料類型最容易觸發；想確定它會用，就直接說「用 example-profile 查…」。第一次呼叫時可能跳出權限詢問。

`example-profile` 提供三個唯讀工具，是很典型的「**先列清單、再讀單份**」設計：

1. `example-profile_profile_summary`：一段總覽，開始工作時先看
2. `list_my_example-profile_documents`：只回傳每份文件的編號、標題、日期
3. `read_my_example-profile_document`：用編號讀一份全文

先拿清單、再挑需要的讀，不會一次把所有文件都塞進對話。

**管理指令**（官方文件）：

| 指令 | 用途 |
|---|---|
| `claude mcp list` | 列出所有已設定的 server |
| `claude mcp get <名稱>` | 看單一 server 的設定（header 會遮蔽） |
| `claude mcp remove <名稱>` | 移除 |
| `/mcp`（在 Claude Code 對話裡） | 看連線狀態：打勾是連上，✘ 是失敗；OAuth server 也在這裡登入 |

**哪裡能用**：`--scope user` 的設定只在這台電腦的 Claude Code（終端機、桌面 App 的 Code 分頁）。claude.ai 網頁版、手機讀不到 `~/.claude.json`，要用就得另外加成 Connector。

### 桌面 App 的兩種接法：差在「誰去連」

桌面 App 會讀帳號上的設定，但它還有一份**只存在這台電腦**的設定檔。兩者連線的發起者不同：

| | 帳號上的 Connector | 本機設定檔 `claude_desktop_config.json` |
|---|---|---|
| 設定存在哪 | Anthropic 的伺服器，跟著帳號同步 | 這台電腦 |
| 哪些地方用得到 | 網頁版、手機、各台電腦的桌面 App | 只有這台電腦的桌面 App |
| **誰去連工具** | **Anthropic 雲端** | **你電腦上的桌面 App 自己** |
| 連得到 127.0.0.1 嗎 | 不能：雲端的 127.0.0.1 是它自己 | 能：就在同一台電腦 |
| 接受的 server 形式 | 網路上的 HTTP server | 只接「由它啟動、用標準輸入輸出溝通」的程式（stdio） |

用本機設定檔時的流程：雲端的 Claude 決定要用某個工具 → 把「呼叫這個工具」傳回你電腦上的桌面 App → **桌面 App 在你的電腦上**把請求交給它啟動的程式 → 結果再送回 Claude。工具真正執行的那一步發生在你的電腦內部。

### 轉接程式（bridge）：讓 stdio 用戶端連上 HTTP server

本機設定檔只會「叫一個程式來，當面傳紙條」（stdio），但常駐的工具箱是「已經開門、只收從網址送進來的單」（HTTP）。**轉接程式**就是中間跑腿的人：桌面 App 啟動它、把請求交給它，它再轉送到 `http://127.0.0.1:<toolbox-port>/mcp`，把回覆帶回來。

- 轉接程式**不是 server 裡的工具**，而是一支獨立的小程式；對 server 來說，它只是另一個來連線的用戶端，跟 Claude Code 沒有差別。
- 它不做實際工作，所以工具、佇列、工作紀錄還是 server 那一份；Code 分頁和 Chat 分頁的下載排在同一個佇列。
- 現成的選擇有 npm 套件 `mcp-remote`；這次選擇自己寫，理由見[local-mcp-toolbox 實作紀錄](local-mcp-toolbox-本機-MCP-工具箱實作紀錄.md)。

設定檔裡**只寫「怎麼啟動」，不列工具**：

```json
"mcpServers": {
  "local-toolbox": {
    "command": "C:\\Projects\\<project>\\.venv\\Scripts\\python.exe",
    "args": ["-m", "toolbox.bridge"],
    "env": { "PYTHONPATH": "C:\\Projects\\<project>" }
  }
}
```

**桌面 App 怎麼知道有哪些工具**：它一開始不需要知道。啟動時照設定把轉接程式叫起來，依 MCP 規定先打招呼（`initialize`），再問「你有哪些工具？」（`tools/list`）；轉接程式自己不知道，就轉問 server，把五個工具的清單原樣帶回。之後每個 Chat 對話開始時，桌面 App 都把這份清單附給 Claude。

| | 知道什麼 | 不知道什麼 |
|---|---|---|
| 桌面 App | 怎麼啟動轉接程式（設定檔） | server 在哪、有哪些工具（要問了才知道） |
| 轉接程式 | server 的網址 | 有哪些工具（每次都轉問 server） |
| server | 自己有哪些工具 | 轉接程式的存在，只看到有人來連線 |

改完 `claude_desktop_config.json` 要**完全結束桌面 App 再重開**才會讀到新設定。

### 兩種 server：跑在哪裡

| | 本機 MCP（stdio） | 本機 HTTP | 遠端 MCP（HTTP） |
|---|---|---|---|
| 執行位置 | 你的電腦，由 App 自己啟動 | 你的電腦，常駐在 `127.0.0.1` | 網路上的伺服器 |
| 誰能用 | 該 App（每個 App 各跑一份） | 這台電腦上的所有 App（共用一份） | 網頁版、手機、桌面全部 |
| 能碰你的電腦嗎 | 能 | 能 | 不能 |
| 難度 | 最低 | 低 | 高：要架站、對外可連、處理驗證 |

### 為什麼網頁版連不到你電腦上的 server

網頁版呼叫 Connector 時，連線**不是從你的瀏覽器或手機發出**，而是從 **Anthropic 的伺服器**發出。所以：

- `localhost`／`127.0.0.1` 連不到：那是 Anthropic 伺服器自己。
- 你的手機、電腦有沒有連 Tailscale 都沒用：Anthropic 的伺服器不在你的 tailnet 裡。
- 寫一個 skill 叫它「先連 Tailscale」也沒用：skill 改變不了 Anthropic 伺服器的網路。硬要在雲端沙箱裝 Tailscale，就得把 **Tailscale 授權金鑰放進 skill**，等於把家裡網路的鑰匙交出去；而且 Connector 的連線也不是從沙箱發出的。

Tailscale 在這裡能做的：

| 功能 | 網頁版能用嗎 | 說明 |
|---|---|---|
| Tailscale Serve | 不能 | 只開放給 tailnet 內的裝置 |
| Tailscale Funnel | 能 | 給一個公開的 `https://xxx.ts.net` 網址，等於開放到網際網路，**一定要加驗證** |
| 你其他裝置上的 Claude Code | 能（不是網頁版） | 例如筆電上的 Claude Code 透過 tailnet 連回家裡的 server |

想在外面用到家裡電腦的工具，比較安全的是 [Remote Control](../claude/Claude-Code-Remote-Control-從外面用家裡電腦.md)。

#### 真的要公開給雲端：條件與風險（2026-12-07 查證）

官方對 claude.ai 自訂 Connector 的要求：

- 從**公開網際網路的 443 埠**連得到，因為連線是從 Anthropic 的機房發出；有防火牆時要放行 Anthropic 的 IP 範圍。
- 網址必須是 **HTTPS**（例如 `https://…/mcp`）。
- 驗證建議用 OAuth（官方推薦 Anthropic 託管的 Client ID Metadata Document，也支援 Dynamic Client Registration 或自行註冊的 client ID）。
- 不想開公網的正規做法是 MCP tunnels（由內往外連到 Anthropic，不需要對外開埠），但**只有 Enterprise 能用**。

用 Tailscale Funnel 開的話：自動給 `xxx.ts.net` 網址與 TLS 憑證，不必動路由器；只能用 443、8443、10000 埠；要開 MagicDNS、HTTPS 與政策檔的 funnel 屬性；頻寬有不可調的上限；官方提醒不要用 Funnel 公開含敏感資料或不打算給大眾用的服務。

套到 `local-toolbox` 的考量（補充，非來源內容）：

- 公開後網頁版、手機、新版 Project 的雲端 thread 都叫得到（雲端 thread 還要環境的網路權限允許那個網域）。
- **但檔案下載到的是你的電腦**，雲端只拿到工作編號與路徑文字，讀不到影片本身。
- 沒有驗證時，任何拿到網址的人都能叫你的電腦下載東西（佔硬碟與頻寬）；`verify_media` 接受任意路徑，等於讓外人探測你電腦上的檔案是否存在（推論，未實測）。
- Funnel 轉進來的 `Host` 是 `*.ts.net` 名稱，工具箱若有 `Host` 檢查要加進允許清單。
- 工具箱實作紀錄早就決定「開放到網路上：暫緩，要加驗證、要維護」，外出改用 Remote Control。

### Connector：官方與自訂

在 claude.ai 裡，遠端 MCP server 以 **Connector** 的形式加入：

| | 官方 Connector | 自訂 Connector |
|---|---|---|
| 是什麼 | 列在 Connector 目錄裡、廠商做好的 | 自己貼上一個遠端 MCP server 網址加入的 |
| 例子 | Gmail、Google 日曆、Google Drive、Notion | 自己架的工具箱、第三方給的 MCP 網址 |
| 怎麼加 | Settings → Connectors 點選、登入授權 | Settings → Connectors →「新增自訂 Connector」填網址 |

**自訂 Connector 的方案限制**（AI 依官方說明整理，功能仍標為 beta）：

| 方案 | 自訂 Connector |
|---|---|
| Free | 可以，但**只能 1 個** |
| Pro / Max | 可以多個（沒找到明確上限） |
| Team / Enterprise | 要組織 Owner 先在組織設定加入，成員再各自連線 |

- Free 的「1 個」只算自訂的，**官方的 Gmail、日曆不佔名額**。
- 在網頁版加好的 Connector，桌面 App 的對話和手機也能用。

**Connector 之間不會直接互連。** 「把信裡的會議加進日曆」是 Claude 在同一個對話裡，先用 Gmail 工具讀信、再用日曆工具建立活動。兩個都開著就能串；這種固定流程很適合寫成 skill。

### 一個 server 可以放很多工具

一個 MCP server 可以同時提供很多工具，例如一個「個人工具箱」裡放 `download_video`、`gitbook_to_epub`。這對 Free 方案特別有用：1 個自訂 Connector 名額，裡面可以放很多工具。

放在一起要注意：

- **工具名稱和說明要明確**：`convert` 這種模糊名字容易選錯，`gitbook_to_epub` 就很清楚。
- **工具太多會佔用 context**：每次對話都載入全部工具說明，十幾個沒問題，幾十個以上考慮拆開。
- **依賴會綁在一起**：例如 yt-dlp 需要 ffmpeg，GitBook 轉 EPUB 常用 HonKit 搭配 Calibre 或 Pandoc；放同一台機器上要避免互相影響，做法見[MCP 長時間工作設計](MCP-長時間工作設計-背景工作與-check_job.md)。
- **開放到網路上時，工具越多入口越多**：每個工具都要限制範圍，例如只能寫進固定資料夾，絕對不要做成「執行任意指令」。
- 在 claude.ai 的 Connector 設定裡，通常可以針對單一工具決定允許、每次詢問或停用。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| MCP（Model Context Protocol） | 模型上下文協定 | 讓 AI 呼叫外部工具的公開標準，不是 Anthropic 專用。 |
| MCP server | MCP 伺服器 | 向 AI 宣告並提供工具的小程式。 |
| MCP client | 用戶端 | 連上 MCP server、讓 AI 呼叫工具的 App，例如 Claude Code、ChatGPT。 |
| tool（MCP） | 工具 | MCP server 提供、讓 AI 執行動作的功能，有名稱、說明和參數。 |
| stdio | 標準輸入輸出 | 由 App 直接啟動 server、透過程式的輸入輸出溝通的連線方式，只限本機。 |
| Streamable HTTP | HTTP 傳輸 | 用網址連線到 MCP server 的方式，本機或遠端都可以。 |
| localhost（127.0.0.1） | 本機位址 | 指「這台電腦自己」的網址，其他電腦連不到。 |
| Connector | 連接器 | claude.ai 裡接上遠端 MCP server 的方式，設定在帳號層級。 |
| custom connector | 自訂 Connector | 自己填 MCP server 網址加入的 Connector；Free 方案只能 1 個，官方 Connector 不算。 |
| Tailscale | Tailscale 私人網路 | 把自己的多台裝置連成一個私人網路的服務。 |
| tailnet | Tailscale 網路 | 用 Tailscale 連起來的那群裝置，位址通常是 `100.x.x.x`。 |
| Tailscale Serve | 私人分享 | 把電腦上的服務分享給同一個 tailnet 的裝置。 |
| Tailscale Funnel | 公開分享 | 把電腦上的服務開放到網際網路，會有公開網址。 |
| bridge | 轉接程式 | 由用戶端用 stdio 啟動、再把請求轉給 HTTP server 的小程式，讓只支援 stdio 的用戶端也能用常駐 server。 |
| claude_desktop_config.json | 桌面版設定檔 | 桌面 App 存在這台電腦上的設定，`mcpServers` 寫要啟動哪些 stdio 程式，只給 Chat 分頁用、不跟帳號同步。 |
| initialize | 初始化（打招呼） | MCP 連線的第一步，用戶端和 server 互相告知版本與支援的功能。 |
| tools/list | 工具清單查詢 | 用戶端問 server「有哪些工具」的請求，回覆包含每個工具的名稱、說明和參數。 |
| scope（MCP 註冊） | 註冊範圍 | `claude mcp add` 的 `--scope`，決定 server 給哪些 Claude Code 對話使用：`local`（預設）是目前專案、只有自己；`project` 寫進專案的 `.mcp.json`；`user` 是這台電腦全部。 |
| Bearer token | 持有者權杖 | 放在 `Authorization` header 的通行證，誰拿到誰就能用；`claude mcp add --header` 會把它明文存進 `~/.claude.json`。 |

## 圖解

```mermaid
sequenceDiagram
  participant U as 你的瀏覽器／手機
  participant A as Anthropic 雲端
  participant R as 遠端 MCP server
  participant L as 你電腦上的 127.0.0.1
  U->>A: 在網頁版對話
  A->>R: 呼叫 Connector 工具（從雲端發出）
  R-->>A: 回傳結果
  A--xL: 連不到（不在同一台機器、也不在你的 tailnet）
  A-->>U: 顯示回覆
```

*圖說：* 網頁版的工具呼叫是由 Anthropic 雲端發出的，所以只能連到網路上公開可達的 server，連不到你電腦上的 `127.0.0.1`。

```mermaid
flowchart LR
  C1[Claude Code] --> S[一個 MCP server]
  C2[桌面 App] --> S
  C3[其他公司的用戶端] --> S
  S --> T1[download_video]
  S --> T2[check_job]
  S --> T3[gitbook_to_epub 等]
```

*圖說：* 一個 server 可以提供多個工具，也可以同時被多個用戶端使用；用戶端連上時會自動取得整份工具清單。

```mermaid
sequenceDiagram
  participant D as 桌面 App（你的電腦）
  participant B as 轉接程式 bridge
  participant S as 工具箱 server 127.0.0.1:〈toolbox-port〉
  D->>B: 依設定檔啟動，用標準輸入輸出溝通
  D->>B: initialize（打招呼）
  D->>B: tools/list（有哪些工具？）
  B->>S: 轉問工具清單（HTTP）
  S-->>B: 5 個工具的名稱、說明、參數
  B-->>D: 原樣帶回
  Note over D: 之後每個 Chat 對話都附上這份清單
  D->>B: 呼叫 download_video
  B->>S: 轉送呼叫
  S-->>B: 工作編號
  B-->>D: 帶回結果
```

*圖說：* 桌面 App 只知道「怎麼啟動轉接程式」，工具清單和工具呼叫都由轉接程式轉給常駐的 server。整個過程在你的電腦內部，所以連得到 `127.0.0.1`。

## 心得與注意事項

- 一開始以為「讓網頁版先連 Tailscale」就能直連家裡電腦，行不通的原因是**連線不是從你的裝置發出**，這是理解 Connector 的關鍵。
- 想從外面叫家裡電腦做事，有兩條路：自架並開放 server（要驗證、要維護），或用 Remote Control（不用開放任何入口）。這次選了先做本機版。
- 「桌面 App 也讀帳號設定，那它應該也連不到電腦上的 server」是容易混淆的地方：帳號上的 Connector 確實連不到，但本機設定檔是**桌面 App 自己在電腦上啟動程式**，連線不經過雲端。判斷一個工具連不連得到電腦，看的是「連線從哪裡發出」，不是「在哪個 App 裡」。
- 方案限制、Gmail／日曆在 Free 能否使用、能否直接寄信，查到的資料**彼此不一致**，以帳號設定頁實際看到的為準；可點上方「AI 引用的資料」查證。

## 相關筆記

- [MCP 長時間工作設計：背景工作與 check_job](MCP-長時間工作設計-背景工作與-check_job.md)：多個工具放同一個 server 時的設計；來自同一個對話
- [local-mcp-toolbox：本機 MCP 工具箱實作紀錄](local-mcp-toolbox-本機-MCP-工具箱實作紀錄.md)：實際做出來的本機 HTTP server；來自同一個對話
- [跨平台通用的 Skill 寫法](../claude/跨平台通用的-Skill-寫法.md)：MCP 是讓雲端也能用工具的方法之一；來自同一個對話
- [Claude Code Remote Control：從外面用家裡電腦](../claude/Claude-Code-Remote-Control-從外面用家裡電腦.md)：不開放 server 也能在外面用到本機工具；來自同一個對話
- [Tool 與 Skill 的分工](Tool-與-Skill-的分工.md)：在 server 裡新增 tool 的步驟，以及 tool 和 skill 各負責什麼
- [Android 私人 DNS 與 Tailscale DNS 的查詢路徑](../network/Android-私人-DNS-與-Tailscale-DNS-的查詢路徑.md)：手機用 Tailscale 名稱連電腦時，DNS 要怎麼設定
- [Tailscale 設定總覽：電腦與手機](../network/Tailscale-設定總覽-電腦與手機.md)：Tailscale 在電腦和手機上的完整設定（筆記入口）
- [Plugin、Hook、Skill 與 Connector 的差別](../claude/Plugin-Hook-Skill-與-Connector-的差別.md)：MCP／Connector 和 plugin、hook、skill 放在一起比較
- [Claude Gmail 連接器：權限範圍與限制方式](../gmail/Claude-Gmail-連接器-權限範圍與限制方式.md)
- [PowerShell 指令歷史會留下密鑰：PSReadLine 歷史檔與過濾規則](../powershell/PowerShell-指令歷史會留下密鑰-PSReadLine-歷史檔與過濾規則.md)：在命令列打 `--header` 的 token 會留在歷史檔；來自同一個對話

## 更新紀錄

- 2026-10-25：建立（來源：Claude 對話（標題未公開））
- 2026-10-25：加入「註冊在哪裡決定誰看得到」與改完 server 要重啟（來源：Claude 對話（標題未公開））
- 2026-10-27：加入桌面 App 的兩種接法、轉接程式與工具清單取得流程，修正「Chat 分頁用不到工具箱」的過時說法（來源：Claude 對話（標題未公開））
- 2026-12-07：補「真的要公開給雲端：條件與風險」（來源：claude.com 自訂 Connector 說明、Tailscale Funnel 官方文件）
- 2026-12-07：確認 Chat 分頁經轉接程式可實際呼叫 `local-toolbox`（來源：使用者截圖，Claude Code 對話（標題未公開））
- 2026-12-08：補 `local` 預設 scope、加入需要 token 的遠端 server、怎麼使用與管理指令（來源：Claude 對話（標題未公開）、Claude Code MCP 官方文件）
