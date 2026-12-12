---
title: PowerShell 編碼陷阱：無 BOM UTF-8 腳本變亂碼
category: powershell
tags: [powershell, windows, 編碼, utf-8, bom, big5]
created: 2026-10-27
updated: 2026-12-01
sources: []
related:
  - ../security/安全掃描四工具-安裝與第一次使用注意.md
  - PowerShell-增量備份到-NAS-雜湊比對舊版保留與-UNC-路徑.md
  - ../mcp/local-mcp-toolbox-本機-MCP-工具箱實作紀錄.md
  - 排程跳出黑視窗-WindowStyle-Hidden-仍會閃與-conhost-headless.md
  - PowerShell-相對路徑陷阱-NET-方法不跟著-Set-Location.md
  - PowerShell-有序雜湊表-整數鍵被當成位置索引.md
---

# PowerShell 編碼陷阱：無 BOM UTF-8 腳本變亂碼

> **一句話摘要：** Windows PowerShell 5.1 看到沒有 BOM 的檔案，就用系統的 ANSI 字碼頁（繁中 Windows 是 Big5）解讀，UTF-8 中文被切錯位而變亂碼，嚴重時連引號、大括號都被吃掉而報語法錯誤；把 .ps1 存成「UTF-8 含 BOM」最簡單可靠。

`#powershell` `#windows` `#編碼` `#utf-8` `#bom` `#big5`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

> 這份筆記的來源是網頁版對話交過來的重點摘要，不是完整原文。標「（補充，非來源內容）」的部分是在電腦上整理時另外加的，其中語法錯誤的部分已在這台電腦上實測。

## 核心觀念

### 兩個 PowerShell，預設編碼不同

Windows 上其實有兩個 PowerShell：

| | Windows PowerShell 5.1 | PowerShell 7 |
|---|---|---|
| 執行檔 | `powershell.exe` | `pwsh.exe` |
| 來歷 | Windows 內建，不再加新功能 | 另外安裝，跨平台 |
| 讀沒有 BOM 的腳本 | 當成**系統 ANSI 字碼頁**（繁中 Windows＝CP950／Big5） | 當成 **UTF-8** |
| 這個問題 | **會發生** | 不會發生 |

容易忽略的是：**Windows 工作排程器、`.cmd` 批次檔裡寫的 `powershell.exe`，跑的都是 5.1**。自己在 pwsh 7 裡測試正常，丟給排程就壞掉，通常就是這個原因。

想知道目前是哪一版（補充，非來源內容）：

```powershell
$PSVersionTable.PSVersion
```

### BOM 是什麼、「存成含 BOM」是什麼意思

（補充，非來源內容：使用者在 Code 分頁追問後的說明）

電腦存檔時，存的不是「字」，而是一串數字（位元組，byte）。同一個「中」字，用 UTF-8 存是 `E4 B8 AD`，用 Big5 存是 `A4 A4`。打開檔案的程式必須**猜**這串數字當初是用哪種編碼存的，猜錯就是亂碼。

**BOM** 就是在檔案最前面多放幾個固定的位元組，當作標籤，直接告訴讀檔的程式「我用的是哪種編碼」，不用猜。UTF-8 的 BOM 固定是 `EF BB BF` 三個位元組。

- **UTF-8 含 BOM**（UTF-8 with BOM）：檔案開頭有 `EF BB BF`，後面才是內容。
- **UTF-8 不含 BOM**（UTF-8，或寫成 UTF-8 without BOM）：直接從內容開始，沒有標籤。

兩者的文字內容完全一樣，差別只在開頭有沒有這 3 個位元組。BOM 在一般編輯器裡**看不到**，只有用十六進位檢視（例如 `Format-Hex`）才看得到；編輯器通常把它顯示在狀態列，例如 VS Code 右下角寫「UTF-8 with BOM」。

**怎麼存成含 BOM**：
- VS Code：點右下角的編碼 →「以編碼儲存」→ 選「UTF-8 with BOM」。
- Windows 記事本：「另存新檔」對話框下方的「編碼」選有標示 BOM 的那個 UTF-8 選項（只寫「UTF-8」的是不含 BOM）。

**名字的由來**：BOM 全名 Byte Order Mark（位元組順序標記），原本是給 UTF-16 用的。UTF-16 每個單位 2 個位元組，有「大的在前」和「小的在前」兩種排法，BOM（`FE FF` 或 `FF FE`）用來標明是哪一種。UTF-8 沒有排列順序的問題，它的 BOM 只剩「標示這是 UTF-8」的作用，所以名稱有點名不副實。

**BOM 不是越多越好**：有些程式不認得 BOM，會把那 3 個位元組當成內容，反而出錯。例如 Python 的 `json.loads` 遇到含 BOM 的字串會報錯，Linux 的 `#!` 開頭腳本也會壞掉。所以原則是：**給 Windows PowerShell 5.1 執行的 `.ps1` 存成含 BOM；JSON、設定檔、給其他程式讀的檔案用不含 BOM**。

**各類檔案要不要 BOM**（判斷依據是「讀這個檔的程式沒標籤時會怎麼猜」，不是「在不在 Windows 上」）：

| 檔案 | 建議 | 原因 |
|---|---|---|
| `.ps1`、`.psm1`、`.psd1`，含中文 | 含 BOM | 5.1 沒標籤就當 Big5 讀；pwsh 7 也認得 BOM，加了沒壞處 |
| `.ps1` 只有英文、數字 | 都可以 | ASCII 在 UTF-8 和 Big5 裡長得一樣，不會被讀錯 |
| `.py` | 不含 BOM | Python 3 預設就用 UTF-8 讀程式碼，不用標籤（實測有 BOM 也能跑，只是多餘） |
| `.bat`、`.cmd` | 不含 BOM（保險起見） | 舊版 Windows 的 cmd.exe 會把 BOM 當成第一行指令的一部分而出錯；這台 Windows 11（26200）實測含 BOM 也能正常跑，但給別台電腦用時不保證 |
| JSON、YAML、設定檔 | 不含 BOM | 很多讀取程式不預期 BOM，可能報錯 |

**別把「程式碼檔案的編碼」和「程式讀寫資料的編碼」混在一起**：`.py` 本身不用 BOM，但 Python 程式在 Windows 上用 `open()` 讀寫檔案時，沒指定編碼可能會用系統的 Big5，所以讀寫中文檔要寫 `encoding="utf-8"`。這跟 PowerShell 5.1 的 `Get-Content` 預設 ANSI 是同一類陷阱。

### 為什麼會變亂碼

檔案只是一串位元組（byte），程式要知道用哪種**編碼（encoding）**才能還原成文字。BOM 是檔案最前面的幾個標記位元組（UTF-8 的 BOM 是 `EF BB BF`），等於在檔頭寫明「我是 UTF-8」。

5.1 載入腳本時：有 BOM 就照 BOM 解讀；**沒有 BOM 就用系統 ANSI 字碼頁**。問題在於兩種編碼切中文字的方式不同：

- UTF-8：一個中文字通常 **3 bytes**。
- Big5（CP950）：一個中文字 **2 bytes**。

用 Big5 去讀 UTF-8，每 2 bytes 湊一個字，切點跟原本對不上，就變成一串不相干的字或 `?`。例如 `完成` 會變成類似 `摰����` 的東西。

### 為什麼還會報語法錯誤

錯位時，中文的最後一個位元組可能落單，Big5 解碼器就把**下一個字元**一起湊成一個字，那個字元就「被吃掉」了。如果被吃掉的剛好是 `"`、`'`、`}`，PowerShell 就看不到字串或區塊的結尾，報出：

- 「字串遺漏結束字元」（The string is missing the terminator）
- 「陳述式區塊遺漏右大括號」（Missing closing '}'）

所以看到**中文附近莫名其妙的語法錯誤**，先懷疑編碼，不要急著改程式邏輯。

### 解法（依推薦順序）

1. **存成 UTF-8 含 BOM（推薦）**：5.1 和 7 都能正確讀，不必改執行方式。VS Code 可以只針對 PowerShell 檔案設定：
   ```json
   "[powershell]": { "files.encoding": "utf8bom" }
   ```
   已經存好的檔案，也可以點 VS Code 右下角的編碼（顯示 `UTF-8`）→「以編碼儲存」→ 選「UTF-8 with BOM」。（補充，非來源內容）
2. **改用 `pwsh.exe` 執行**：排程、`.cmd` 裡把 `powershell.exe` 換成 `pwsh.exe`。前提是電腦有裝 PowerShell 7，換到別台電腦時要注意。
3. **腳本只用 ASCII**：註解、訊息全用英文，就不會有編碼問題，但中文訊息就不能用了。
4. **不建議**：Windows 設定裡的「Beta：使用 Unicode UTF-8 提供全球語言支援」會把整台電腦的 ANSI 字碼頁改成 65001（UTF-8）。這會影響所有依賴 Big5 的舊程式，副作用大。

### 5.1 其他編碼陷阱

讀腳本只是其中一個，5.1 的檔案讀寫指令預設編碼也很亂：

| 指令 | 5.1 預設 | 注意 |
|---|---|---|
| `Get-Content` | ANSI（Big5） | 讀沒有 BOM 的 UTF-8 要加 `-Encoding UTF8`；有 BOM 的檔案會自動認出（補充，非來源內容） |
| `Set-Content`、`Add-Content` | ANSI（Big5） | 寫中文要指定編碼（`Add-Content` 為補充，非來源內容） |
| `Out-File`、`>`、`>>` | UTF-16 LE | 其他程式讀起來可能每個字中間夾著空字元（`>>` 為補充，非來源內容） |
| 任何指令加 `-Encoding UTF8` | UTF-8 **含 BOM** | 5.1 沒有「UTF-8 不含 BOM」選項；pwsh 7 才有 `utf8NoBOM` |

**主控台輸出亂碼是另一個問題**：在終端機印中文出現亂碼，跟的是 `[Console]::OutputEncoding`（主控台用什麼編碼顯示），和檔案怎麼存、怎麼讀無關。兩者症狀很像，但解法不同，不要混為一談。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| encoding | 編碼 | 文字和位元組互相轉換的規則。同一串位元組，用不同編碼解讀會得到不同文字。 |
| UTF-8 | 萬國碼 8 位元編碼 | 現在最通用的編碼，英文 1 byte、中文通常 3 bytes。 |
| BOM（Byte Order Mark） | 位元組順序標記 | 檔案最前面標示編碼的幾個位元組，UTF-8 的是 `EF BB BF`。 |
| ANSI code page | ANSI 字碼頁 | Windows 依系統語言決定的「舊式預設編碼」，繁中 Windows 是 CP950。 |
| CP950（Big5） | 繁中字碼頁 | 繁體中文的傳統編碼，中文字 2 bytes。CP950 是微軟版的 Big5。 |
| code page 65001 | UTF-8 字碼頁 | Windows 給 UTF-8 的字碼頁編號。 |
| UTF-16 LE | UTF-16 小端序 | 每個字至少 2 bytes 的編碼，5.1 的 `Out-File` 和 `>` 預設用它。 |
| Windows PowerShell 5.1（`powershell.exe`） | Windows 內建 PowerShell | Windows 內建的舊版 PowerShell，讀無 BOM 檔案時用 ANSI 字碼頁。 |
| PowerShell 7（`pwsh.exe`） | 新版 PowerShell | 另外安裝的跨平台版本，預設用 UTF-8 無 BOM。 |
| mojibake | 亂碼 | 用錯編碼解讀文字而出現的一堆怪字。 |

## 操作流程

（補充，非來源內容）檢查與修正一個已經寫好的 .ps1：

1. 看檔案開頭有沒有 BOM：第一行最前面是 `EF BB BF` 就是有 BOM。
   ```powershell
   Format-Hex .\script.ps1 | Select-Object -First 1
   ```
2. 沒有 BOM 就轉成含 BOM。在 5.1 裡執行這兩行剛好會得到「UTF-8 含 BOM」（先用 UTF-8 讀，再用 5.1 一定帶 BOM 的 UTF-8 寫回）：
   ```powershell
   $text = Get-Content .\script.ps1 -Raw -Encoding UTF8
   Set-Content .\script.ps1 -Value $text -Encoding UTF8 -NoNewline
   ```
   也可以直接用 VS Code「以編碼儲存」。
3. 用 5.1 實際跑一次確認：
   ```powershell
   powershell.exe -NoProfile -File .\script.ps1
   ```
4. 在 5.1 裡真的需要寫出「UTF-8 不含 BOM」的檔案（例如給別的程式讀的 JSON）時，改用 .NET 的方法，它預設就是無 BOM：
   ```powershell
   [System.IO.File]::WriteAllText("$PWD\data.json", $json)
   ```
   路徑要寫完整路徑，因為 .NET 的「目前資料夾」不一定跟 PowerShell 的一樣。

## 圖解

```mermaid
flowchart TD
  A[執行 .ps1] --> B{用哪個 PowerShell？}
  B -- pwsh.exe（7） --> C{有 BOM？}
  C -- 有 --> OK1[照 BOM 讀，正常]
  C -- 沒有 --> OK2[當 UTF-8 讀，正常]
  B -- powershell.exe（5.1）<br/>含排程、.cmd --> D{有 BOM？}
  D -- 有 --> OK3[照 BOM 讀，正常]
  D -- 沒有 --> E[當 Big5 讀]
  E --> F[中文 3 bytes 被 2 bytes 一切<br/>變亂碼]
  F --> G[結尾的 引號 或 大括號 被吃掉<br/>報語法錯誤]
```

*圖說：* 只有「用 5.1 執行」而且「檔案沒有 BOM」這條路會出問題。所以存成含 BOM，不管被哪一版執行都安全；改用 pwsh 則是避開 5.1 這條路。

## 心得與注意事項

- **實測確認**（補充，非來源內容）：在這台電腦用 5.1 執行無 BOM 的 `$s = "中"`，報「字串遺漏結束字元」；`{ ...; $x = 中}` 報缺右大括號；同樣內容存成含 BOM 就正常輸出。「中」的 UTF-8 是 `E4 B8 AD`，Big5 讀完前兩個 byte 後，落單的 `AD` 把後面的 `"` 一起吃掉了。
- **用 Python 模擬會看不到吞引號**（補充，非來源內容）：Python 的 `cp950` 解碼器遇到不合法的組合會留下引號，和 Windows 的行為不同。要重現問題，直接用 `powershell.exe` 跑最準。
- 自己在 pwsh 7 或 VS Code 終端機測試正常，不代表排程跑得起來：排程和 `.cmd` 用的是 5.1。給排程或讓別人雙擊執行的腳本，一律存成含 BOM。
- 看到中文附近的怪異語法錯誤，先查編碼，再查程式。
- 「腳本讀進來是亂碼」和「終端機印出來是亂碼」是兩件事：前者看檔案編碼，後者看 `[Console]::OutputEncoding`。
- 這份內容來自 AI 對話，重點已實測或和既有經驗吻合；其餘細節可以到 Microsoft 的 `about_Character_Encoding` 說明文件查證。
- **測試用腳本也要加 BOM**（2026-11-02 實測）：臨時寫的 `.ps1` 測試檔沒存成含 BOM，在 Windows PowerShell 5.1 裡中文與全形括號被當 Big5 讀，出現一長串語法錯誤；那是**測試檔本身**的問題，不是被測的腳本壞了。被測腳本有 BOM 時語法檢查是 OK 的，加上 BOM 重跑就正常。
- **用腳本改檔案時小心跳脫字元**（2026-11-02 踩坑）：用 Python 等字串去改 `.ps1`，如果字串裡有 Windows 路徑或正規表示式，`\r`、`\f`、`\n` 會被當成換行、換頁字元寫進檔案（例如 `logs\run.log` 的 `\r` 變成 CR、`logs\failed.json` 的 `\f` 變成換頁），檔案被汙染且肉眼不易發現。症狀：git 認為整份檔案都改了、`file` 指令顯示混合換行。做法：路徑與正規表示式用原始字串（`r'…'`）或用 `chr(92)` 組出反斜線，改完用位元組檢查（找 `0x0c`、落單的 `0x0d`）再 commit。
- **反斜線後面接數字也會出事**（2026-11-17 踩坑）：用 Python 一般字串寫入 `docs\reviews\2026-11-17-…` 這種路徑，`\r` 變成 CR，`\202` 被當成八進位跳脫、變成一個看不見的控制字元（後面只剩 `6-11-17`）。同一個字串裡的 `\P`、`\d` 不是合法跳脫所以原樣保留，結果是**同一條路徑只壞一部分**，更難發現。線索：Python 印出 `SyntaxWarning: invalid escape sequence '\P'` 時，代表這個字串裡有沒處理的反斜線，要回頭檢查整條路徑，不能當成無害的警告。修正時也不要再用字串寫反斜線，用 `bytes([92])` 組出來做位元組取代，改完用 `cat -A` 或 `grep -c $'\r'` 確認。

## 相關筆記

- [Windows 路徑分隔符：用 pathlib 比對檔案清單會誤判](../python/Windows-路徑分隔符-用-pathlib-比對檔案清單會誤判.md)：另一個 Windows 專屬的檔案處理陷阱
- [local-mcp-toolbox：本機 MCP 工具箱實作紀錄](../mcp/local-mcp-toolbox-本機-MCP-工具箱實作紀錄.md)：實作時第一次踩到這個坑（安裝腳本在獨立視窗用 5.1 執行出錯）
- [同一個指令裝了多份：PATH 順序與 fnm 暫時路徑](./同一個指令裝了多份-PATH-順序與-fnm-暫時路徑.md)：另一個「不同環境行為不一樣」的 Windows 坑
- [Claude 指揮 Codex：用 codex exec 做唯讀派工](../ai/Claude-指揮-Codex-用-codex-exec-做唯讀派工.md)：派工腳本因此寫成純 ASCII，避免 5.1 的編碼問題
- [排程跳出黑視窗：-WindowStyle Hidden 仍會閃與 conhost --headless](排程跳出黑視窗-WindowStyle-Hidden-仍會閃與-conhost-headless.md)
- [文件型專案健檢：狀態漂移與單一事實來源](../engineering/文件型專案健檢-狀態漂移與單一事實來源.md)：八進位跳脫那次踩坑的來源對話
- [PowerShell 相對路徑陷阱：.NET 方法不跟著 Set-Location](PowerShell-相對路徑陷阱-NET-方法不跟著-Set-Location.md)：用 `[IO.File]` 改檔時的另一個坑：相對路徑指到別的資料夾
- [PowerShell 有序雜湊表：整數鍵被當成位置索引](PowerShell-有序雜湊表-整數鍵被當成位置索引.md)：用 PowerShell 腳本改中文檔時的另一個坑：`[ordered]@{}` 的整數鍵取錯項目
- [PowerShell 增量備份到 NAS：雜湊比對、舊版保留與 UNC 路徑](PowerShell-增量備份到-NAS-雜湊比對舊版保留與-UNC-路徑.md)：含中文訊息的備份腳本存成 UTF-8 含 BOM 的實例
- [安全掃描四工具：安裝與第一次使用注意](../security/安全掃描四工具-安裝與第一次使用注意.md)：Python 工具遇到 cp950 的另一個實例

## 更新紀錄

- 2026-10-27：建立（來源：Claude 網頁版對話（標題未公開）交接摘要；另補充實測結果與檢查修正步驟）
- 2026-10-27：加入「BOM 是什麼、存成含 BOM 是什麼意思」的白話說明，以及 BOM 的副作用（來源：Code 分頁追問）
- 2026-10-27：加入「各類檔案要不要 BOM」對照表（.ps1、.py、.bat、JSON），以及程式碼檔編碼與程式讀寫資料編碼的區別（來源：Code 分頁追問）
- 2026-11-02：新增兩個心得——測試用腳本也要加 BOM、用腳本改檔案時跳脫字元會汙染檔案（來源：Claude Code 對話（標題未公開）實際踩坑）
- 2026-11-17：補上八進位跳脫（`\202`）與 `SyntaxWarning` 是線索（來源：Claude Code 對話（標題未公開）更新知識庫紀錄時踩坑）
- 2026-11-26：相關筆記加上「PowerShell 相對路徑陷阱」
- 2026-11-28：相關筆記加上「PowerShell 有序雜湊表」
- 2026-12-01：相關筆記加入「PowerShell 增量備份到 NAS」
- 2026-12-01：加上相關筆記「安全掃描四工具」
