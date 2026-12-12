---
title: PowerShell 相對路徑陷阱：.NET 方法不跟著 Set-Location
category: powershell
tags: [powershell, windows, dotnet, 路徑, 錯誤處理, git]
created: 2026-11-26
updated: 2026-12-01
sources: []
related:
  - PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md
  - PowerShell-有序雜湊表-整數鍵被當成位置索引.md
  - Windows-保留檔名-nul-檔案怎麼刪除.md
---

# PowerShell 相對路徑陷阱：.NET 方法不跟著 Set-Location

> **一句話摘要：** 在 PowerShell 裡 `cd` 只改 PowerShell 自己的「目前位置」，`[IO.File]::ReadAllText('x.md')` 這類 .NET 方法卻用行程（process）的工作目錄解讀相對路徑，兩者不會同步；寫腳本時一律用完整路徑或先 `Convert-Path`。

`#powershell` `#windows` `#dotnet` `#路徑` `#錯誤處理` `#git`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

## 核心觀念

### 兩個「目前資料夾」

PowerShell 裡其實有兩個「目前資料夾」：

| | 誰在用 | 怎麼改 | 怎麼查 |
|---|---|---|---|
| PowerShell 位置（location） | PowerShell cmdlet：`Get-Content`、`Set-Content`、`Get-ChildItem`、`Test-Path`，以及外部程式（`git` 等） | `Set-Location`／`cd` | `Get-Location`、`$PWD` |
| 行程工作目錄 | .NET 方法：`[IO.File]::*`、`[IO.Directory]::*`、`New-Object IO.StreamWriter` 等 | `[Environment]::CurrentDirectory = ...`（`cd` 不會改它） | `[Environment]::CurrentDirectory` |

`cd` 之後，cmdlet 和 `git` 都在新位置工作，只有 .NET 方法還停在舊位置。所以同一段腳本裡，有的步驟讀寫 A 資料夾、有的讀寫 B 資料夾，而且不會出現警告。

PowerShell 這樣設計是因為一個行程裡可以同時有多個 runspace（執行空間），每個都有自己的位置，不能共用一個行程層級的工作目錄。另外，PowerShell 的位置也可能是 `HKCU:\` 這種非檔案系統位置，.NET 看不懂。（補充，非來源內容）

### 實測（2026-11-26，PowerShell 7.6.10）

```powershell
Set-Location C:\Projects\<project-B>
(Get-Location).Path                 # C:\Projects\<project-B>
[Environment]::CurrentDirectory     # C:\Projects\<project-A>   ← 沒跟著變
```

`[IO.File]::ReadAllText('progress.md')` 的錯誤訊息直接寫出它找的是 `C:\Projects\<project-A>\progress.md`。

### 錯誤之後，後面的步驟照樣執行

.NET 方法丟出的例外，在 PowerShell 預設只中止「那一行」，下一行照常執行。實測：

| 寫法 | 結果 |
|---|---|
| 預設 | 讀檔失敗後，下一行 `'line2 ran'` 照樣印出 |
| `$ErrorActionPreference = 'Stop'` | 讀檔失敗後整段停止，下一行沒有執行，結束碼 1 |
| `$ErrorActionPreference = 'Stop'` 加 `try／catch` | 進入 `catch`，之後的程式照常執行 |

所以把「改檔 → `git add` → `git commit`」寫在同一段腳本裡時，改檔那步失敗，commit 還是會做出來，只是內容少了東西。

## 操作流程

1. 腳本裡呼叫 .NET 方法前，先把相對路徑轉成完整路徑：
   ```powershell
   $p = Convert-Path progress.md   # 檔案必須已存在
   $t = [IO.File]::ReadAllText($p)
   ```
   檔案還不存在（要新建）時，改用：
   ```powershell
   $p = $ExecutionContext.SessionState.Path.GetUnresolvedProviderPathFromPSPath('new.md')
   ```
   最簡單的做法是一開始就寫完整路徑，例如 `'C:\Projects\<project>\progress.md'`。
2. 多步驟腳本最前面加 `$ErrorActionPreference = 'Stop'`，前一步失敗就不會繼續往下做。注意：外部程式（例如 `git`）的非零結束碼不受這個設定影響，要另外檢查 `$LASTEXITCODE`，或在 PowerShell 7 用 `&&` 串接。
3. commit 前先看 `git status --short` 或 `git diff --cached --stat`，確認暫存區的檔案數量和預期相同，再 commit。

## 圖解

```mermaid
flowchart LR
  A["cd C:\Projects\〈project-B〉"] --> B[PowerShell 位置改變]
  A -.不會改.-> C["[Environment]::CurrentDirectory<br/>仍是 C:\Projects\〈project-A〉"]
  B --> D["Get-Content progress.md<br/>git add progress.md<br/>→ 知識庫資料夾"]
  C --> E["[IO.File]::ReadAllText('progress.md')<br/>→ 〈研究專案〉（找不到）"]
```

*圖說：* `cd` 只改上面那條路。cmdlet 和 git 跟著 PowerShell 位置走，.NET 方法跟著行程工作目錄走，所以同一個相對路徑會指到兩個不同的資料夾。

## 心得與注意事項

- **實際踩坑（2026-11-26）：** Claude Code 在 `〈研究專案〉` 開啟，用一段 PowerShell 先 `cd` 到知識庫資料夾，再用 `[IO.File]::ReadAllText('progress.md')` 改進度總覽。讀檔失敗，但後面的 `git add`、`git commit` 照樣執行，結果那次 commit 只收進一個檔，commit 訊息卻寫了兩件事；之後再用完整路徑補一個 commit。
- 同一個腳本裡 `Get-Content` 正常、`[IO.File]` 卻出錯時，先懷疑這個問題。錯誤訊息裡的完整路徑就是線索。
- Claude Code 的 PowerShell 工具每次執行後，位置會被重設回專案資料夾，所以在別的 repo 工作時，每段腳本都要自己 `cd` 或寫完整路徑；`git -C <資料夾>` 也是一種寫法。
- 這個問題和編碼無關，但常一起出現：用 `[IO.File]::WriteAllText` 寫中文檔時，要指定 `New-Object Text.UTF8Encoding $false` 才會是無 BOM UTF-8，見 [PowerShell 編碼陷阱](PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md)。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| `[Environment]::CurrentDirectory` | 行程工作目錄 | .NET 解讀相對路徑時用的資料夾；PowerShell 的 `cd` 不會改它。 |
| `Convert-Path` | 轉成完整路徑 | 依 PowerShell 目前位置，把相對路徑轉成檔案系統的完整路徑；檔案必須已存在。 |
| `$ErrorActionPreference` | 錯誤處理偏好 | 設成 `Stop` 時，錯誤會中止整段腳本，不再往下執行。 |

## 相關筆記

- [PowerShell 編碼陷阱：無 BOM UTF-8 腳本變亂碼](PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md)：同樣是用 PowerShell 改檔案時的坑，常和 `[IO.File]` 一起出現
- [PowerShell 有序雜湊表：整數鍵被當成位置索引](PowerShell-有序雜湊表-整數鍵被當成位置索引.md)：同樣是 PowerShell 與 .NET 規則不一致造成的坑
- [Windows 保留檔名：nul 檔案怎麼刪除](Windows-保留檔名-nul-檔案怎麼刪除.md)：保留裝置名稱讓路徑被另作解讀

## 更新紀錄

- 2026-11-26：建立（來源：Claude Code 對話（標題未公開）實際踩坑與實測）
- 2026-11-28：相關筆記加上「PowerShell 有序雜湊表」
- 2026-12-01：相關筆記加上「Windows 保留檔名」
