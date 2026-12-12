---
title: PowerShell 增量備份到 NAS：雜湊比對、舊版保留與 UNC 路徑
category: powershell
tags: [powershell, 備份, NAS, SMB, UNC, sha256]
created: 2026-12-01
updated: 2026-12-09
sources: []
related:
  - PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md
  - ../engineering/離線同步與重試-較新者為準-刪除標記與冪等.md
  - 排程跳出黑視窗-WindowStyle-Hidden-仍會閃與-conhost-headless.md
---

# PowerShell 增量備份到 NAS：雜湊比對、舊版保留與 UNC 路徑

> **一句話摘要：** 小量的 JSON 資料不必每次打包整份 zip：用 SHA-256 比對只複製有變的檔，被改的舊版移到 `history\<時間>\` 保留，目的地一律寫 UNC 路徑，連不到就停下來；再用工作排程每天自動跑，錯誤寫進本機 log。

`#powershell` `#備份` `#NAS`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

例子是 `C:\Projects\<project>\backup-data.ps1`，把 `data\` 底下的資料檔備份到 NAS `\\<nas>\<share>\<backup-dir>`。在 Windows PowerShell 5.1 與 PowerShell 7 都測過。

## 核心觀念

### 增量備份：只複製有變的

完整備份（full backup）每次複製全部；增量備份（incremental backup）只複製上次之後新增或變動的。資料是「每天一個檔」時，舊的日子幾乎不會再變，每次通常只複製一兩個檔。

判斷「有沒有變」用**內容的雜湊**，不用修改時間：

- 檔案經 SMB 複製到 NAS 後，修改時間可能被改寫或精度不同，比時間容易誤判。
- 檔案小（每個幾 KB），每次都算 SHA-256 也只要一瞬間。

### 舊版不要直接蓋掉

只保留「最新一份」的鏡像備份有個洞：來源檔被改壞（或被誤刪內容），下一次備份就把好的那份蓋掉了。做法：

1. `current\` 放最新一份，路徑結構和來源一樣。
2. 某個檔有變時，先把 `current\` 裡的舊版**移到** `history\<執行時間>\<同樣的相對路徑>`，再放新版。
3. 備份端永遠不刪檔；來源已經沒有、備份還在的檔案只計數回報。

這樣每個版本都還在，而且 `history\` 只放「有變過的檔」，佔用很小。

### 寫入：先寫暫存檔、核對後再改名

新版先複製成 `檔名.partial`，算一次雜湊確認和來源相同，再改名成正式檔名。複製到一半斷線時，`current\` 裡不會出現寫一半的檔。

### 目的地寫 UNC，不寫磁碟代號

網路磁碟機代號（例如 `P:` 對應 `\\<nas>\<share>`）可能顯示 Unavailable：`Get-SmbMapping` 或 `net use` 看得到它，但 `Test-Path P:\` 是 `False`；同一時間 `Test-Path \\<nas>\<share>` 卻是 `True`，直接讀得到。腳本一律寫 UNC 路徑（`\\主機\分享\…`）就不受影響。

連線檢查用 `[System.IO.Path]::GetPathRoot($Destination)` 取出分享根目錄（UNC 是 `\\主機\分享`、本機是 `C:\`），連不到就 `Write-Error` 停下，**不要改寫到別的地方**，否則會以為有備份、其實沒有。

## 操作流程

1. 檢查 NAS（不需要掛磁碟代號）：
   ```powershell
   Test-NetConnection <nas-ip> -Port 445 -InformationLevel Quiet
   Test-Path \\<nas>\<share>
   ```
2. 手動備份：
   ```powershell
   cd C:\Projects\<project>
   .\backup-data.ps1
   ```
   最後一行是摘要，例如「新增 0、更新 1（舊版在 history\20261201-090000）、未變 45、只在備份 0」，同時追加到目的地的 `backup.log`。
3. 先在暫存資料夾測過再對真資料跑：`-Destination` 指到暫存資料夾，依序試「首次」「沒變化」「改一個檔＋新增一個檔」「目的地連不到」。
4. 改成每天自動執行（`install-backup.ps1` 的重點）：
   ```powershell
   $action = New-ScheduledTaskAction -Execute "$env:SystemRoot\System32\conhost.exe" `
       -Argument "--headless powershell.exe -NoProfile -NonInteractive -WindowStyle Hidden -ExecutionPolicy Bypass -File `"$Script`""
   $trigger = New-ScheduledTaskTrigger -Daily -At "03:00"
   $settings = New-ScheduledTaskSettingsSet -StartWhenAvailable -ExecutionTimeLimit (New-TimeSpan -Minutes 10) -MultipleInstances IgnoreNew
   $principal = New-ScheduledTaskPrincipal -UserId $env:USERNAME -LogonType Interactive -RunLevel Limited
   ```
   註冊後用 `Start-ScheduledTask` 手動觸發一次，再看 `Get-ScheduledTaskInfo` 的 `LastTaskResult`（0 是成功）和本機 log。

## 圖解

```mermaid
flowchart TD
  A[來源檔] --> B{current 裡有同名檔?}
  B -- 沒有 --> N[新增]
  B -- 有 --> C{SHA-256 相同?}
  C -- 相同 --> S[跳過]
  C -- 不同 --> H[舊版移到 history/時間/]
  H --> N
  N --> P[複製成 .partial 並核對雜湊]
  P --> R[改名成正式檔]
```

*圖說：* 每個來源檔的處理流程。只有「新增」與「有變」兩種情況會寫入 NAS，有變的會先把舊版保留下來。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| incremental backup | 增量備份 | 只複製上次之後新增或變動的檔案。 |
| full backup | 完整備份 | 每次複製全部資料。 |
| UNC path | 通用命名慣例路徑 | `\\主機\分享\路徑` 形式的網路路徑，不靠磁碟代號。 |
| SMB | 網路檔案分享協定 | Windows 分享資料夾用的協定，使用 445 埠。 |
| `Get-FileHash` | 檔案雜湊 cmdlet | PowerShell 計算檔案雜湊值，預設 SHA-256。 |
| `GetPathRoot` | 取路徑根目錄 | .NET 方法，回傳 `C:\` 或 `\\主機\分享`。 |

## 心得與注意事項

- **`Join-Path` 遇到不存在的磁碟代號會直接丟錯**（「找不到磁碟機」），連線檢查要放在所有 `Join-Path` 之前，使用者才看得到自己寫的友善訊息。
- **`try`／`catch` 只接得到「中止錯誤」**：cmdlet 讀不到檔時預設是非中止錯誤，會印出紅字後繼續往下，`catch` 不會執行。這份腳本開頭設了 `$ErrorActionPreference = "Stop"`，另外在 `Get-FileHash` 加 `-ErrorAction Stop` 當保險，這段搬到別的腳本也會被 `catch` 接到。用在「server 正在用替換方式寫檔，讀取剛好撞上」時重試 5 次，最後一次再 `throw`。（重試路徑本身沒有實際觸發過，只測了正常與連不到的情境。）
- 腳本有中文就存成 UTF-8 含 BOM，Windows PowerShell 5.1 才不會讀成亂碼（見相關筆記）。
- `Add-Content -Encoding UTF8` 在 5.1 建新檔會加 BOM、7 不會，記錄檔兩種版本都讀得了。
- 備份放 NAS 只防硬碟壞掉與誤刪，房子出事時 NAS 也在同一處；要異地保存再另外考慮（雲端要先判斷資料敏感度，例如記帳含卡號末 4 碼）。
- **排程執行時看不到畫面，錯誤要寫進本機檔案**：NAS 連不到時，NAS 上的 `backup.log` 也寫不進去。腳本開頭放 `trap { … }`：任何中止錯誤都會進來，把時間與 `$_.Exception.Message` 追加到本機 `data\backup.log`，再 `exit 1`，排程的「上次執行結果」就會是 1。
- **排程身分用 Interactive（使用者登入時才跑）**：這樣執行時帶著使用者的網路憑證，連得到 NAS 分享（實測手動觸發可以寫入 NAS）。代價是使用者沒登入時不會跑；加了 `StartWhenAvailable`，錯過的那次預期會在之後補跑，但「沒登入時錯過、登入後是否補跑」沒有實測。
- 不閃黑視窗沿用 `conhost.exe --headless` 的做法（見相關筆記「排程跳出黑視窗」）；這個排程本身有沒有閃視窗沒有另外監看驗證。
- 排程要經過使用者核准才建立（2026-12-01 使用者選每天固定時間）。

## 相關筆記

- [PowerShell 編碼陷阱：無 BOM UTF-8 腳本變亂碼](PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md)：備份腳本存成 UTF-8 含 BOM 的原因
- [排程跳出黑視窗：-WindowStyle Hidden 仍會閃與 conhost --headless](排程跳出黑視窗-WindowStyle-Hidden-仍會閃與-conhost-headless.md)：備份排程沿用的不閃視窗做法
- [離線同步與重試：較新者為準、刪除標記與冪等](../engineering/離線同步與重試-較新者為準-刪除標記與冪等.md)：同一個專案的資料設計；「先寫暫存檔再替換」在 server 端也這樣用
- QNAP NAS 驗證碼登入失敗與備援信箱：另一份 NAS 相關筆記（登入驗證與校時）

## 更新紀錄

- 2026-12-01：建立（來源：Claude Code（標題未公開））
- 2026-12-01：加入改成每天固定時間排程的做法、`trap` 寫本機 log、排程身分與未實測項目（來源：同一個對話的追問）
- 2026-12-09：加相關筆記連結（QNAP 驗證碼登入失敗）
