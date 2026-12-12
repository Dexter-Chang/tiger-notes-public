---
title: Windows 套件管理：scoop、winget、uv 的更新與盤點
category: powershell
tags: [windows, scoop, winget, uv, 套件管理, powershell]
created: 2026-12-01
updated: 2026-12-01
sources: []
related:
  - 同一個指令裝了多份-PATH-順序與-fnm-暫時路徑.md
  - ../security/安全掃描四工具-安裝與第一次使用注意.md
---

# Windows 套件管理：scoop、winget、uv 的更新與盤點

> **一句話摘要：** 更新「管理器本身」「套件清單」「已安裝軟體」是三件事；要記得自己裝過什麼，就用一份清單加上定期和電腦實況對帳。

`#windows` `#scoop` `#winget` `#uv` `#套件管理`

## 來源

另有 2 段私人 AI 對話作為來源，未公開。

## 核心觀念

### 更新分三層

| 要更新什麼 | 指令 |
|---|---|
| winget 本身（App Installer） | `winget upgrade --id Microsoft.AppInstaller --exact` |
| Scoop 本體與套件清單（bucket） | `scoop update` |
| 單一已安裝軟體 | `winget upgrade --id <套件> --exact`、`scoop update <套件>`、`uv tool upgrade <套件>` |

- `scoop update` **不會升級已安裝的軟體**；更新後用 `scoop status` 看哪些有新版。
- bucket 是本機的一份套件清單。清單很舊時，`scoop install` 裝到的也是舊版。這次清單停了約 8 個月，裡面的 Trivy 還是 0.69.3。

### 誰裝的就用誰更新

`uv` 這次是 winget 裝的，所以用 winget 更新。Scoop 清單裡也有 `uv`，但再裝一份會變成同一個指令兩份。

### 清單加對帳

只在安裝時記錄，哪天直接打安裝指令就漏掉了。做法是清單保存電腦查不到的「用途」，另外用比對指令找出「裝了但沒記」「記了但不見」。查詢某個管理器失敗時要標成「狀態未知」，不能當成套件不見了。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| winget | Windows 套件管理器 | 微軟的指令列安裝工具，本體包含在 App Installer 套件裡。 |
| Scoop | Windows 套件管理器 | 把軟體裝在使用者資料夾的指令列工具。 |
| ARP（Add/Remove Programs） | 已安裝程式清單 | Windows「應用程式」清單背後的解除安裝登記；winget 用 `ARP\` 標示。 |
| Authenticode | Windows 程式簽章 | Windows 用來標示執行檔由誰簽署、簽署後有沒有被改過的機制。 |
| bucket | 套件清單庫 | Scoop 的套件說明檔集合，是一個 git repo。 |
| `uv tool` | 獨立環境安裝指令工具 | 把 Python 寫的指令工具各自裝在獨立虛擬環境。 |

## 操作流程

盤點各管理器裝了什麼：

```powershell
scoop export
```

```powershell
winget export --output winget.json --source winget --include-versions
```

```powershell
uv tool list
```

```powershell
npm ls -g --depth=0
```

## 抓出對不上 winget 來源的軟體

`winget list` 裡識別碼以 `ARP\` 開頭的是傳統安裝程式登記的軟體，以 `MSIX\` 開頭的是應用程式套件。

```powershell
winget list --details
```

- `--details` 每筆有一行 `(序號/總數) 名稱 [識別碼]`，不受欄寬截斷，用總數核對有沒有漏。
- **識別碼要穩定**：傳統安裝程式的識別碼常是隨版本改變的 GUID，改用去掉版本號的名稱；`MSIX` 用套件名稱，少數套件把版本寫進名稱（`.v26-1130-1169-0`）也要去掉。
- **編碼**：主控台是 cp950 時，PowerShell 讀 winget 的中文輸出會變亂碼；呼叫前把 `[Console]::OutputEncoding` 設成 UTF-8，呼叫後還原。
- 免安裝版（解壓縮即用）沒有登記，掃不到。

## 辨認不認得的已安裝軟體

清單裡看到想不起來的軟體時，用唯讀指令查。

查發行者、安裝日期、安裝位置（把 `軟體名稱` 換成關鍵字）：

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*', 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*', 'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*' -ErrorAction SilentlyContinue | Where-Object DisplayName -Match '軟體名稱' | Format-List DisplayName, Publisher, InstallDate, InstallLocation
```

查它有沒有常駐服務、用什麼身分執行：

```powershell
Get-CimInstance Win32_Service | Where-Object PathName -Match '軟體名稱' | Format-List Name, State, StartMode, StartName, PathName
```

查執行檔是誰簽的：

```powershell
Get-AuthenticodeSignature 'C:\完整路徑\程式.exe' | Format-List Status, SignerCertificate
```

- 同一個地方要查三組登錄路徑：64 位元、32 位元（`WOW6432Node`）、目前使用者（`HKCU`）。
- 版本號可能夾在顯示名稱中間（例如 `... Hotspot 17.0.17+10 (x64)`），用開頭比對會找不到，改用關鍵字。
- 欄位常有空白（沒有安裝日期或發行者），空白不代表有問題。
- 簽章 `Status` 不是 `Valid`，例如自簽憑證，要再看簽署者名稱判斷來源；單看這一項不能認定是惡意程式。

## 心得與注意事項

- **版本號可能對不起來。** 更新前 `winget --version` 顯示 v1.29.380，但 App Installer 套件版本是 1.29.379.0；跑一次更新後套件版本才變 1.29.380.0。更新完要開新的程序再查。
- **`winget export` 不是全部軟體。** 對不上 winget 來源的軟體只會印出訊息、不進 JSON；要另外用 `winget list --details` 補（見下一節）。
- **要解析就用 JSON 輸出**（`scoop export`、`winget export`），畫面表格的欄寬和中英文標題會變。
- **不要只看結束碼。** 腳本裡安裝或移除後，重新掃描一次確認結果（設計上的取捨）。
- **`npm ls -g` 在從沒裝過全域套件時會報 `ENOENT`**，因為 `npm prefix -g` 指的資料夾不存在。
- **寫 PowerShell 腳本呼叫 `scoop`、`npm` 時**，它們本身是 PowerShell 腳本，會繼承呼叫端的 `Set-StrictMode`；呼叫前在函式內 `Set-StrictMode -Off`（預防做法，未實測不關會怎樣）。

## 相關筆記

- [同一個指令裝了多份：PATH 順序與 fnm 暫時路徑](同一個指令裝了多份-PATH-順序與-fnm-暫時路徑.md)
- [安全掃描四工具：安裝與第一次使用注意](../security/安全掃描四工具-安裝與第一次使用注意.md)

## 更新紀錄

- 2026-12-01：建立（來源：Claude 對話（標題未公開））
- 2026-12-01：加上用 `winget list --details` 抓出對不上來源的軟體、穩定識別碼與 cp950 問題（同一個對話）
- 2026-12-01：加上「辨認不認得的已安裝軟體」：登錄檔、服務、簽章三種查法（來源：Claude 對話（標題未公開））
