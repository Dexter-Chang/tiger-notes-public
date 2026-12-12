---
title: local-mcp-toolbox：本機 MCP 工具箱實作紀錄
category: mcp
tags: [mcp, python, windows, yt-dlp, ffmpeg, 工作排程, claude-code]
created: 2026-10-25
updated: 2026-10-28
sources: []
related:
  - Tool-與-Skill-的分工.md
  - ../powershell/PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md
  - MCP-基礎-Server-用戶端與-Connector.md
  - MCP-長時間工作設計-背景工作與-check_job.md
  - ../claude/跨平台通用的-Skill-寫法.md
  - ../claude/Claude-Code-Remote-Control-從外面用家裡電腦.md
  - ../ai/Agent-Harness-模型外面那層軟體會不會消失.md
  - ../python/asyncio-取消-重複-cancel-會打斷清理流程.md
  - ../powershell/排程跳出黑視窗-WindowStyle-Hidden-仍會閃與-conhost-headless.md
---

# local-mcp-toolbox：本機 MCP 工具箱實作紀錄

> **一句話摘要：** 在 `C:\Projects\<project>` 做了一個常駐在 `127.0.0.1:<toolbox-port>` 的個人 MCP 工具箱，第一個工具是背景下載 YouTube（下載完自動驗證檔案），另有檢查既有影音檔的 `verify_media`；登入 Windows 時自動啟動、當掉自動重啟，已註冊到 Claude Code；桌面 App 的 Chat 分頁透過自己寫的轉接程式 `toolbox/bridge.py` 接上。

`#mcp` `#python` `#windows` `#yt-dlp` `#ffmpeg` `#工作排程` `#claude-code`

## 來源

另有 3 段私人 AI 對話作為來源，未公開。

專案本身：`C:\Projects\<project>`（git repository，內有 README.md 與 CLAUDE.md）。

## 核心觀念

### 為什麼選「本機 HTTP、只綁 127.0.0.1」

| 選項 | 問題或好處 |
|---|---|
| stdio | 每個 App 各跑一份 server、各有各的工作清單；「一次只下載一部」的限制只管得到自己那份 |
| **本機 HTTP，只綁 `127.0.0.1`**（採用） | 只有這台電腦連得到，安全性接近 stdio；所有本機 App 共用同一個佇列與工作紀錄；之後要搬上網路架構不用改 |
| 開放到網路上 | 暫緩：要加驗證、要維護。外出改用 [Remote Control](../claude/Claude-Code-Remote-Control-從外面用家裡電腦.md) |

### 架構

```
MCP server（toolbox/server.py：只負責接單、轉接、回報）
├── download_video → 背景執行 yt-dlp.exe（沿用 %APPDATA%\yt-dlp\config.txt），下載完自動驗證
├── verify_media   → 檢查電腦上已存在的影音檔或資料夾
├── check_job      → 查詢狀態、輸出檔案（含驗證結果）或失敗原因
├── list_jobs      → 找回忘記的工作編號
└── cancel_job     → 取消排隊中或執行中的工作
```

- **五個工具不是五個檔案**，而是 `toolbox/server.py` 裡的五個函式。函式上方的 `@mcp.tool()` 就是「把這個函式登記成工具」；函式名稱就是工具名稱，函式底下的說明文字就是 AI 看到的工具說明。
- `toolbox/youtube.py`：組 yt-dlp 指令、讀進度、找輸出檔、取消時結束整個程序樹。
- `toolbox/media.py`：影音檔驗證（ffprobe／ffmpeg），下載工具和 `verify_media` 共用，見下方。
- `toolbox/jobs.py`：工作佇列。每類工作一條「線道（lane）」，各自排隊與限制同時執行數；`youtube` 線道一次只跑一個。狀態存在 SQLite（`data/jobs.sqlite3`），每個工作的完整 log 在 `data/logs/`。
- `toolbox/supervisor.py`：守護程序，server 結束時自動重新啟動。
- `toolbox/bridge.py`：給桌面 App Chat 分頁用的轉接程式，見下方。
- 設計原理見[MCP 長時間工作設計](MCP-長時間工作設計-背景工作與-check_job.md)。

### download_video 的參數

| 參數 | 說明 |
|---|---|
| `url` | YouTube 網址（watch、youtu.be、shorts、播放清單） |
| `mode` | `video`：一般下載（H.264＋AAC mp4，含字幕、縮圖、章節）；`audio`：mp3；`original`：原始畫質（跳過 config） |
| `folder` | 不填＝預設資料夾；只給名稱＝預設資料夾底下的子資料夾；也可給完整路徑 |
| `playlist` | 網址含 `list=` 時才有作用；`true` 整個清單、`false` 只下載這一支 |

### 下載後自動驗證（`toolbox/media.py`）

`download_video` 下載完，會對每個輸出檔做三項檢查，結果附在 `check_job` 的檔案清單後面：

| 檢查 | 怎麼做 | 什麼情況算不通過 |
|---|---|---|
| 串流 | `ffprobe` 列出串流 | 影片沒有影像或聲音、音訊沒有聲音；**內嵌縮圖（attached_pic）不算影像** |
| 長度 | 跟 yt-dlp 回報的 YouTube 長度比 | 差超過 2 秒，或超過總長的 1%（取大者） |
| 完整解碼 | `ffmpeg -v error -i 檔案 -f null -` | 從頭解碼到尾有任何錯誤輸出 |

- 通過時顯示例如「驗證通過（h264 320x240、aac、0:19，完整解碼無錯誤）」。
- 任一檔沒通過，工作標為**失敗**，原因寫出是哪個檔案、什麼問題。重新下載前要先刪掉壞檔，否則 yt-dlp 會判斷「已經下載過」，又去驗證同一個壞檔。
- 找不到 ffprobe／ffmpeg 時標為「未驗證」，不算失敗。
- 解碼錯誤寫進該工作的 log（`data/logs/<工作編號>.log`）。
- YouTube 長度的取得方式：yt-dlp 多印一行 `[duration]`，緊接在對應的 `[file]` 前面，程式靠這個順序配對。

### verify_media：檢查已存在的檔案

| 參數 | 說明 |
|---|---|
| `path` | 檔案的完整路徑；給資料夾則檢查裡面所有影音檔（不含子資料夾） |
| `kind` | `auto`：依副檔名判斷（mp3、m4a 等當音訊）；`video`：要有影像和聲音；`audio`：只要聲音 |
| `expected_seconds` | 預期長度（秒），只在檢查單一檔案時比對；不知道就不填 |

- 用的是同一個 `media.verify_file()`，判斷標準和下載後驗證完全一樣。
- 走自己的 `media` 線道，一次只驗一個工作（完整解碼很吃 CPU），不會卡住 YouTube 下載。
- 跟下載不同：**檢查完就算工作完成**，個別檔案沒過只寫在結果裡（「檢查結果：…驗證失敗…」）。路徑不存在才算工作失敗。
- 為什麼要多做這個 tool、它和 skill 怎麼分工，見[Tool 與 Skill 的分工](Tool-與-Skill-的分工.md)。

### 回覆裡的查詢間隔提示

為了讓沒載入 skill 的對話也知道多久查一次，間隔寫在工具的回覆裡：

| 情況 | 回覆 |
|---|---|
| 送出時，輪到自己 | 「……請在約 15 秒後用 check_job("job-xxx") 查詢進度……」 |
| 送出時，前面還有工作 | 「前面還有 1 個下載尚未完成……請在約 30 秒後……」 |
| 查詢時，執行中 | 「進度：27.4% ETA 00:04。建議約 15 秒後再查。」 |
| 查詢時，排隊中 | 「前面還有 1 個工作尚未完成，建議約 30 秒後再查。」 |

### 桌面 App Chat 分頁的轉接程式（`toolbox/bridge.py`）

Chat 分頁的設定檔只能啟動 stdio 程式，所以由它啟動 `python -m toolbox.bridge`，轉接程式再用 MCP SDK 的 `mcp.Client` 把請求轉給 `127.0.0.1:<toolbox-port>`（原理見[MCP 基礎](MCP-基礎-Server-用戶端與-Connector.md)）。

**為什麼自己寫，不用現成的 `mcp-remote`**

| | `mcp-remote`（npm 套件） | 自己寫 `bridge.py`（採用） |
|---|---|---|
| 工作量 | 設定檔加幾行 | 約 100 行程式加測試 |
| 套件來源 | 第一次執行時從 npm 下載第三方套件，之後也可能自動更新 | 用工具箱已安裝的 MCP 套件，不多下載任何東西 |
| 可調整性 | 照它的行為 | 可以加上「server 還沒好就等一下」 |

**設計重點**

| 情況 | 做法 | 原因 |
|---|---|---|
| 查工具清單（`tools/list`） | 連不上時每 3 秒重試，最多約 45 秒 | 開機時桌面 App 可能比工具箱早啟動（工具箱約 25 秒才就緒） |
| 呼叫工具（`tools/call`） | **不重試**，連不上就回覆「本機工具箱沒有回應」 | 請求可能已經送到 server，重送會重複下載 |
| 每個請求 | 開一次新連線 | server 被重啟也不受影響；本機連線成本很低 |
| server 說明文字 | 啟動時向 server 拿；10 秒內拿不到就用備用文字 | 不讓桌面 App 等太久 |
| 新增工具 | 不用改轉接程式 | 工具清單每次都轉問 server |

**實測**（`tests/bridge_test.py`，模擬桌面 App 從專案資料夾以外啟動）：server 有開時 5 個工具都拿得到、`list_jobs` 正常；改連沒人監聽的埠模擬 server 沒開，約 47 秒後回覆清楚的中文錯誤。

### 程序結構與自動啟動

```
工作排程「local-mcp-toolbox」（使用者登入時）
  └ pythonw -m toolbox.supervisor（守護程序，不跳視窗）
      └ pythonw -m toolbox（MCP server，127.0.0.1:<toolbox-port>）
          └ yt-dlp.exe → ffmpeg（下載時）
```

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| lane | 線道 | 工具箱裡每類工作自己的佇列，可各自限制同時執行的數量。 |
| supervisor | 守護程序 | 負責啟動另一個程式、並在它結束時自動重新啟動的程式。 |
| Task Scheduler | 工作排程器 | Windows 內建的排程工具，可設定登入時自動執行程式。 |
| pythonw | 無視窗 Python | 執行時不開主控台視窗的 Python，沒有標準輸出可用。 |
| yt-dlp | YouTube 下載工具 | 開源的影片下載命令列程式，YouTube 改版後常需要更新。 |
| MCP Python SDK | MCP 官方 Python 套件 | 用 Python 寫 MCP server 和用戶端的官方套件；2.x 版的 server 類別叫 `MCPServer`。 |
| ffprobe | 影音檔資訊工具 | FFmpeg 附帶的程式，列出檔案的串流、編碼、解析度、長度。 |
| ffmpeg | 影音處理工具 | 轉檔、合併、解碼影音的命令列程式；解碼到 null 可以檢查檔案是否完整。 |
| attached_pic | 內嵌封面 | 存在影音檔裡的縮圖，ffprobe 會把它列成一個 video 串流，判斷有沒有影像時要排除。 |

## 操作流程

**安裝與第一次啟動**（在專案資料夾）

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\install-autostart.ps1      # 建立登入時自動啟動的排程並立刻啟動
```

**註冊到 Claude Code**（user scope，所有專案都能用）

```powershell
claude mcp add --transport http --scope user local-toolbox http://127.0.0.1:<toolbox-port>/mcp
claude mcp get local-toolbox   # 狀態應為 Connected
```

註冊後要**開新 session** 才會載入工具；第一次呼叫會詢問是否允許。

**接到桌面 App 的 Chat 分頁**：要在 `%APPDATA%\Claude\claude_desktop_config.json` 加上 `mcpServers`（內容見[MCP 基礎](MCP-基礎-Server-用戶端與-Connector.md)或專案 README）。**App 開著時手動改會被蓋掉**（見下方踩坑），所以用腳本：在桌面 App 以外的 PowerShell 視窗執行，再完全結束桌面 App（系統匣 → Quit），腳本會等 App 結束後備份、寫入、讀回驗證，再重開 App。

```powershell
powershell -ExecutionPolicy Bypass -File C:\Projects\<project>\install-desktop-chat.ps1
```

```powershell
.\.venv\Scripts\python.exe tests\bridge_test.py          # 模擬桌面 App 透過轉接程式連線
.\.venv\Scripts\python.exe tests\bridge_test.py --down   # 模擬 server 沒開（約 1 分鐘）
```

**修改程式後套用**：結束監聽 〈toolbox-port〉 埠的程序，守護程序約 10 秒內用新程式重啟。

```powershell
Get-NetTCPConnection -LocalPort <toolbox-port> -State Listen | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
```

**停用並移除**

```powershell
.\uninstall-autostart.ps1
```

**測試**（對已啟動的 server 做真實下載）

```powershell
.\.venv\Scripts\python.exe tests\smoke_test.py "<網址>" video "$PWD\test-output"
.\.venv\Scripts\python.exe tests\queue_test.py "<網址>" "$PWD\test-output\queue"
.\.venv\Scripts\python.exe tests\edge_test.py "<長影片網址>" "$PWD\test-output\edge"
.\.venv\Scripts\python.exe tests\verify_test.py "<檔案或資料夾>" auto [預期秒數]
```

**搭配的 skill**：專案的 `skills/youtube-download/` 是通用版 skill（三條路線，見[跨平台通用的 Skill 寫法](../claude/跨平台通用的-Skill-寫法.md)），打包成 `dist\youtube-download.zip` 後**上傳到 claude.ai 帳號**，不裝在電腦上。

- 路線 A（用 `download_video`）已自動驗證，skill 寫明不必再檢查。
- 路線 B 下載完、或要檢查舊檔案時：有 `verify_media` 就呼叫它，沒有才用 skill 裡的 `ffprobe`／`ffmpeg` 指令（保留當退路）。
- **改了 skill 要重新上傳 zip**：2026-10-25 比對時發現，帳號上同步下來的版本比專案裡的舊，連路線 A 都沒有。專案裡改好不代表其他對話用到的是新版。

## 圖解

```mermaid
flowchart TD
  T[工作排程：登入時] --> S[守護程序 supervisor]
  S --> M[MCP server 127.0.0.1:〈toolbox-port〉]
  M -->|server 結束| S
  S -->|約 10 秒後重新啟動| M
  C1[Claude Code session<br>含 Remote Control] --> M
  C2[桌面 App Chat 分頁] -->|stdio| BR[轉接程式 bridge.py]
  BR -->|HTTP| M
  M --> Q[youtube 線道：一次一個]
  Q --> Y[yt-dlp.exe → ffmpeg]
  M --> D[(SQLite 工作紀錄)]
```

*圖說：* 排程只負責在登入時啟動守護程序；守護程序看著 server，server 一結束就重新叫起。所有 Claude Code session 都連同一個 server、共用同一條 YouTube 佇列與工作紀錄；桌面 App 的 Chat 分頁經由轉接程式連進同一個 server。

## 心得與注意事項

**Windows 上踩過的坑**

- **工作排程的「失敗時重新啟動」不處理執行中結束的程式**：只在工作啟動失敗時才觸發。實測把 server 強制結束後，150 秒內都沒有重啟，所以才加了守護程序。加上之後，12 秒就自動重啟。
- **venv 的 `pythonw.exe` 只是轉接器**：它會再啟動真正的 Python 當子程序，所以每一層都多一個程序。**只停止排程會留下真正的守護程序**，它又把 server 叫起來。移除腳本改成依指令列 `-m toolbox.supervisor` 找出程序，用 `taskkill /T` 連同整個程序樹一起結束。
- **pythonw 沒有主控台**：server 的 logging 在建立時綁到不存在的輸出，log 裡出現一大段錯誤。解法是在載入 server 之前，先把輸出導向 `data/server.log`。
- **PATH 不一定齊全**：server 由排程啟動時，可能找不到 winget 安裝的 yt-dlp、ffmpeg、deno，所以 server 啟動時會從登錄檔重新讀取 PATH。
- **取消下載要結束整個程序樹**：yt-dlp 會叫起 ffmpeg，只結束 yt-dlp 會留下 ffmpeg 繼續跑。

**寫轉接程式時踩過的坑**

- **stdout 是協定專用通道**：stdio 模式下，程式的標準輸出就是傳給桌面 App 的訊息，任何 `print` 都會弄壞通訊。所有 log 只能寫到 stderr（桌面 App 會收進它自己的 log）。
- **中文 log 變亂碼**：Windows 預設用 cp950 輸出 stderr，要在程式開頭 `sys.stderr.reconfigure(encoding="utf-8")`。
- **httpx 每次連線都寫一行 log**：MCP 的用戶端底層用 httpx，INFO 等級會記錄每個請求，太吵；把 `httpx` 的 logger 調到 WARNING。
- **桌面 App 設定檔不能指定工作資料夾**：`python -m toolbox.bridge` 要找得到 `toolbox` 套件，所以在設定的 `env` 加 `PYTHONPATH` 指向專案資料夾。
- **查不到工具清單時的錯誤訊息**：直接丟出例外，桌面 App 只會看到「Internal server error」和一大段錯誤；改成丟出帶中文說明的 `MCPError`。
- **桌面 App 開著時改設定檔會被蓋掉**（2026-10-27 實際發生）：App 會把開機時讀進記憶體的設定整份寫回 `claude_desktop_config.json`（例如開新對話時），手動加的 `mcpServers` 就不見了，連一次都沒載入過。要先完全結束 App（系統匣 → Quit，只關視窗不算）再改。判斷 App 有沒有真的重開：看 `claude.exe`（`AnthropicClaude\app-*` 底下的）程序的啟動時間。
- **Windows PowerShell 5.1 讀沒有 BOM 的 UTF-8 腳本會變亂碼**：5.1 把沒有 BOM 的檔案當成系統預設編碼（中文 Windows 是 cp950），中文字串被拆壞，連引號都對不上，出現 `Unexpected token` 錯誤。pwsh 7 預設 UTF-8 沒這個問題。會讓人在獨立視窗執行（不確定是哪一版）的腳本，存成「UTF-8 含 BOM」最保險；腳本讀寫 JSON 時也要明確指定 UTF-8，不要靠預設。完整原因與解法見 [PowerShell 編碼陷阱](../powershell/PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md)。
- **MCP SDK 2.3 的低階 server 寫法**：`Server("名稱", on_list_tools=…, on_call_tool=…)` 用建構參數註冊處理函式，再配合 `stdio_server()` 執行；網路上很多範例還是 v1 的裝飾器寫法。

**其他**

- MCP Python SDK **2.x** 把 v1 的 `FastMCP` 改名為 `MCPServer`（`from mcp.server.mcpserver import MCPServer`），網路上很多範例還是 v1 寫法（補充：2.x 在 import 舊路徑時會直接報錯並指向遷移指南）。
- 第一次測試時，第二個下載沒顯示「前面還有 1 個」：計算排隊位置時只算了排隊中、沒算執行中的工作，已修正。
- 實測通過：一般下載（H.264＋AAC，縮圖章節有內嵌）、mp3 存進中文資料夾、排隊、排隊中與執行中取消（無殘留程序）、無效網址錯誤訊息、檔案已存在、由排程啟動的 server 下載、當掉自動重啟、移除與重新安裝。
- **重開機實測自動啟動（2026-10-27）**：20:24:07 開機 → 20:24:22 排程啟動守護程序 → 20:24:32 server 開始監聽 〈toolbox-port〉，約 25 秒可用。自己確認的方法：`Get-NetTCPConnection -LocalPort <toolbox-port> -State Listen` 有結果，或看 `data/server.log` 最後幾行。排程狀態顯示「執行中」、結果碼 267009 是正常的（守護程序一直在背景執行）。
- **Chat 分頁實測（2026-10-27）**：用 `install-desktop-chat.ps1` 寫入設定、重開桌面 App 後，轉接程式隨 App 啟動，在 Chat 分頁能下載。**尚未實測**：開機時「桌面 App 先開、工具箱後就緒」的重試。
- server 沒有任何驗證，**只能綁 `127.0.0.1`**；若要開放給 tailnet 或網際網路，必須先加驗證，並限制可寫入的資料夾（目前 `folder` 接受任意絕對路徑）。
- 驗證功能實測通過：正常 mp4／mp3、故意截斷一半的 mp4（抓到 `partial file` 解碼錯誤）、長度不符、音訊檔被要求要有影像、資料夾批次檢查、路徑不存在、透過 server 實際下載影片與音訊、重複下載已存在的檔案。
- 完整解碼需要時間（大約是影片長度的幾分之一），所以下載工作會比加驗證前晚一點顯示完成。
- **webm 驗證誤判：「non monotonically increasing dts」**（2026-10-28 修正）：一支好好的 1080p webm（vp9＋opus）被判定失敗，ffmpeg 印了 70 行這個訊息。
  - 判斷是誤判的線索：每一行都來自 `[null @ …]`（ffmpeg 的虛擬輸出），沒有任何一行來自 `vp9`、`opus` 解碼器；ffmpeg 結束碼是 0；用 ffprobe 看檔案裡的封包，時間戳記沒有重複。
  - 原因：webm 的時間戳記只到毫秒，30 fps 每格約 33.33ms，只能存成 33 或 34ms。ffmpeg 預設把每格換算成「第幾格」（時間單位約 1/30 秒）再送進輸出，間隔 33ms 的相鄰兩格四捨五入後可能變成同一格，輸出端就抱怨時間沒有遞增。mp4 的時間單位很細，所以不會遇到。
  - 解法：解碼指令加 `-enc_time_base demux`，沿用檔案本身的時間單位，不做換算：`ffmpeg -v error -nostdin -i <檔案> -enc_time_base demux -f null -`。`-fps_mode passthrough` 沒有用，因為它只管要不要補格或丟格，不管時間單位。
  - 改完後確認真正的問題仍然抓得到：截斷的 webm 報「File ended prematurely」，中段塞亂數的 webm 報 13 行容器與 vp9 解碼錯誤；資料夾裡另外 9 個 mp4／webm 照樣通過。
  - 心得：「`-v error` 有輸出就算失敗」的規則很簡單，但輸出端（`null`）的抱怨不代表檔案壞掉。判斷前先看訊息是**哪個元件**印的。
- 開發方式：在 `feat/verify-downloads` 分支做好、測試後合併回 `main`；`verify_media` 在 `feat/verify-media` 分支。專案沒有設定遠端，commit 只在這台電腦上。

## 相關筆記

- [Tool 與 Skill 的分工](Tool-與-Skill-的分工.md)：驗證功能為什麼做成內部函式＋`verify_media` tool，skill 只寫什麼時候用
- [MCP 基礎：Server、用戶端與 Connector](MCP-基礎-Server-用戶端與-Connector.md)：為什麼選本機 HTTP、網頁版為什麼連不到；來自同一個對話
- [MCP 長時間工作設計：背景工作與 check_job](MCP-長時間工作設計-背景工作與-check_job.md)：這個工具箱背後的設計原理；來自同一個對話
- [跨平台通用的 Skill 寫法](../claude/跨平台通用的-Skill-寫法.md)：搭配的 youtube-download skill 怎麼寫；來自同一個對話
- [Claude Code Remote Control：從外面用家裡電腦](../claude/Claude-Code-Remote-Control-從外面用家裡電腦.md)：外出時怎麼用到這個工具箱；來自同一個對話
- [PowerShell 編碼陷阱：無 BOM UTF-8 腳本變亂碼](../powershell/PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md)：安裝腳本在 5.1 出錯的完整原因與解法
- [Agent Harness：模型外面那層軟體會不會消失](../ai/Agent-Harness-模型外面那層軟體會不會消失.md)：用工具箱下載的影片之一，1080p webm 也遇到 dts 誤判
- [asyncio 取消：重複 cancel 會打斷清理流程](../python/asyncio-取消-重複-cancel-會打斷清理流程.md)：同樣是「取消時要確實收乾淨子程序」，從 asyncio 層面看清理被打斷的陷阱
- [排程跳出黑視窗：-WindowStyle Hidden 仍會閃與 conhost --headless](../powershell/排程跳出黑視窗-WindowStyle-Hidden-仍會閃與-conhost-headless.md)

## 更新紀錄

- 2026-10-25：建立（來源：Claude 對話（標題未公開））
- 2026-10-25：加入下載後自動驗證、`verify_media` 工具、skill 重新上傳的提醒（來源：Claude 對話（標題未公開））
- 2026-10-27：加入 Chat 分頁轉接程式的設計、實測與踩坑，重開機自動啟動的實測結果（來源：Claude 對話（標題未公開））
- 2026-10-27：加入「App 開著時設定會被蓋掉」與 PowerShell 5.1 BOM 的坑、`install-desktop-chat.ps1` 用法（來源：Claude 對話（標題未公開））
- 2026-10-28：加入 Chat 分頁實測結果、webm 驗證誤判的原因與 `-enc_time_base demux` 解法（來源：同上）
