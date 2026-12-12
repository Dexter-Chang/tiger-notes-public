---
title: PowerShell 指令歷史會留下密鑰：PSReadLine 歷史檔與過濾規則
category: powershell
tags: [powershell, psreadline, 資安, token, 指令歷史]
created: 2026-12-08
updated: 2026-12-08
sources:
  - type: web
    title: "about_PSReadLine"
    url: https://learn.microsoft.com/en-us/powershell/module/psreadline/about/about_psreadline
    date: 2026-12-08
  - type: web
    title: "Set-PSReadLineOption"
    url: https://learn.microsoft.com/en-us/powershell/module/psreadline/set-psreadlineoption
    date: 2026-12-08
related:
  - ../mcp/MCP-基礎-Server-用戶端與-Connector.md
---

# PowerShell 指令歷史會留下密鑰：PSReadLine 歷史檔與過濾規則

> **一句話摘要：** 在 PowerShell 命令列直接打的指令，整行都會存進 PSReadLine 的歷史檔；內建過濾只認幾個關鍵字，像 `Authorization: Bearer …` 這種寫法不會被擋，token 就以明文留在檔案裡。

`#powershell` `#psreadline` `#資安` `#token` `#指令歷史`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | about_PSReadLine（Microsoft Learn） | 2026-12-08 | [原始網址](https://learn.microsoft.com/en-us/powershell/module/psreadline/about/about_psreadline) |
| 網頁 | Set-PSReadLineOption（Microsoft Learn） | 2026-12-08 | [原始網址](https://learn.microsoft.com/en-us/powershell/module/psreadline/set-psreadlineoption) |

另有 1 段私人 AI 對話作為來源，未公開。

## 核心觀念

### 起因

在終端機用 `claude mcp add ... --header "Authorization: Bearer <token>"` 登記遠端 MCP server。Claude Code 的輸出把 header 顯示成 `[REDACTED]`，但那只是**畫面遮蔽**；指令本身是你打的，PowerShell 在執行前就把整行記進歷史了。

### 歷史存在哪裡

PowerShell 7 與 Windows PowerShell 5.1 的命令列編輯功能都由 **PSReadLine** 模組負責，按上箭頭、`Ctrl+R` 搜尋舊指令都靠它。它會把指令寫進一個純文字檔：

- Windows 預設路徑：`$Env:APPDATA\Microsoft\Windows\PowerShell\PSReadLine\$($Host.Name)_history.txt`
- 一般終端機的 `$Host.Name` 是 `ConsoleHost`，所以本機實際是 `C:\Users\<user>\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt`（2026-12-08 用 `(Get-PSReadLineOption).HistorySavePath` 確認）。
- 預設存法 `SaveIncrementally`：**每執行一條指令就寫一次**，而且多個 PowerShell 視窗共用同一個檔。另外兩種是 `SaveAtExit`（關閉時才寫）與 `SaveNothing`（不寫檔）。

這個檔**不會自動清**，關掉視窗、重開機都還在。

### 內建過濾：只認關鍵字

官方說明：只要指令列含有下面任何一個字串，就**不寫進歷史檔**：

`password`、`asplaintext`、`token`、`apikey`、`secret`

- 2.2.0 起改用語法分析（AST）判斷，並放行 `Get-Secret` 等 SecretManagement 指令；2.3.4 起部分 `az`、`gcloud`、`kubectl` 取 token 的指令也可能被寫入。
- 本機 PowerShell 7.6.10 帶的 PSReadLine 是 **2.4.5**。

**這次的漏洞**：`--header "Authorization: Bearer [已遮蔽]"` 裡沒有上面任何一個字。`Bearer`、`Authorization`、`--header` 都不在清單上，JWT 本身是一串亂碼，所以整行照樣寫進檔案。

### 會留在哪些地方

一次在命令列打出 token，可能留在：

| 位置 | 會留多久 | 說明 |
|---|---|---|
| PSReadLine 歷史檔 | 永久，直到手動刪 | 這份筆記的重點 |
| 終端機畫面捲動紀錄 | 到視窗關閉 | 截圖、分享畫面時會露出 |
| 程式自己的設定檔 | 依程式而定 | 例如 `claude mcp add` 寫進 `~/.claude.json`，見 [MCP 基礎](../mcp/MCP-基礎-Server-用戶端與-Connector.md) |

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| PSReadLine | PowerShell 命令列編輯模組 | 負責上下鍵翻歷史、語法著色、`Ctrl+R` 搜尋，並把指令寫進歷史檔。 |
| HistorySavePath | 歷史檔路徑 | PSReadLine 歷史檔的位置，用 `Get-PSReadLineOption` 查。 |
| HistorySaveStyle | 歷史存檔方式 | `SaveIncrementally`（預設，每條都存）、`SaveAtExit`、`SaveNothing`。 |
| AddToHistoryHandler | 歷史過濾函式 | 自訂哪些指令要記、只記在本次視窗或完全不記。 |
| Bearer token | 持有者權杖 | 放在 `Authorization` header 的通行證，誰拿到誰就能用。 |

## 操作流程

1. **只數行數、不印內容**，確認歷史檔裡有沒有含密鑰的指令（把關鍵字換成你要找的）：
   ```powershell
   $p = (Get-PSReadLineOption).HistorySavePath
   (Select-String -LiteralPath $p -SimpleMatch 'Bearer' | Measure-Object).Count
   ```
   用 `Measure-Object` 只回傳數字，不會把 token 再印到畫面上一次。
2. **刪掉那一行**：用記事本打開上面的檔案，找到那行刪除、存檔。刪之前先關掉其他 PowerShell 視窗，因為多個視窗共用同一個檔（補充，非來源內容；關掉其他視窗是保守做法，未查證是否必要）。
3. **token 若可能外流，到服務端重新產生一組**，讓舊的失效。刪檔只能防之後被看到，擋不住已經被複製走的。

## 下次怎麼避免（補充，非來源內容）

- **用變數接 token，指令裡只出現變數名稱**。歷史檔記下的是 `$t`，不是 token 本身：
  ```powershell
  $t = Read-Host 'Token' -MaskInput
  claude mcp add --scope user --transport http <名稱> <網址> --header "Authorization: Bearer $t"
  Remove-Variable t
  ```
  `-MaskInput` 是 PowerShell 7.1 起才有的參數（未查證版本）。
- **自訂過濾規則**：用 `Set-PSReadLineOption -AddToHistoryHandler` 把含 `Bearer`、`Authorization` 的行設成不寫檔。官方範例用的是同一種寫法：判斷 `$Line` 後回傳 `SkipAdding` 或 `MemoryAndFile`。要長期有效得寫進 `$PROFILE`。
- `Clear-History` 只清 PowerShell 本身的工作階段歷史，**不會**清 PSReadLine 的歷史檔（未查證）。

## 心得與注意事項

- 「畫面上顯示 `[REDACTED]`」不代表沒留下紀錄。遮蔽的是那支程式的**輸出**，你打的**輸入**早就被 shell 記下了。
- 內建過濾是比對關鍵字，不是真的看得懂哪些是密鑰。不要因為「PowerShell 會過濾敏感資料」就放心把 token 打在命令列上。
- 要查歷史檔裡有沒有敏感資料時，只數行數或印出行號，不要把內容整行印出來。印出來就等於又多一個地方看得到。
- **AI 說法更正**：對話中第一次提到 PSReadLine 歷史時，沒有提到內建過濾。實際上有過濾，只是這次的寫法剛好沒被擋到，結論不變。

## 原文對照

> "PSReadLine attempts to filter out sensitive information."
> PSReadLine 會嘗試過濾掉敏感資訊。（about_PSReadLine）

## 相關筆記

- [MCP 基礎：Server、用戶端與 Connector](../mcp/MCP-基礎-Server-用戶端與-Connector.md)：這次登記 MCP server 時，token 另外存進 `~/.claude.json`；來自同一個對話

## 更新紀錄

- 2026-12-08：建立（來源：Claude 對話（標題未公開）、Microsoft Learn 的 PSReadLine 文件與本機實測）
