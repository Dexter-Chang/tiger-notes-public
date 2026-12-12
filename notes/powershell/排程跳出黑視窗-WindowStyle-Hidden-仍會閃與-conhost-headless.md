---
title: 排程跳出黑視窗：-WindowStyle Hidden 仍會閃與 conhost --headless
category: powershell
tags: [powershell, 工作排程, windows, conhost, 主控台視窗]
created: 2026-11-02
updated: 2026-12-01
sources: []
related:
  - ../claude/Claude-Code-終端機版更新-自動更新與更新紀錄欄位.md
  - PowerShell-增量備份到-NAS-雜湊比對舊版保留與-UNC-路徑.md
  - ../line/LINE-Messaging-API-推播-Token-好友條件與官方帳號設定.md
  - ./PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md
  - ./同一個指令裝了多份-PATH-順序與-fnm-暫時路徑.md
---

# 排程跳出黑視窗：-WindowStyle Hidden 仍會閃與 conhost --headless

> **一句話摘要：** Windows 工作排程用 `powershell.exe -WindowStyle Hidden` 啟動腳本，視窗是「先建立、再隱藏」，所以每次還是會閃一下；改用 `conhost.exe --headless` 包住它，才是一開始就不建立視窗。

`#powershell` `#工作排程` `#windows` `#conhost` `#主控台視窗`

## 來源

另有 2 段私人 AI 對話作為來源，未公開。

> 這份筆記大多是實際排查的經過與 AI 的判斷，**沒有對照 Microsoft 官方文件查證**；標示「補充」的部分是來源以外的知識。

## 核心觀念

### 現象：一直有 cmd 視窗閃一下就消失

使用者發現電腦偶爾跳出黑色視窗、一出現就關掉，擔心中毒。先用唯讀方式排查，不要急著殺程式：

1. **列出非 Microsoft 的工作排程**，看動作（Action）與觸發頻率（Trigger）。
2. **看開機啟動項目**（登錄檔 `Run` 機碼、啟動資料夾）。
3. **看排程近期的啟動紀錄**（事件檢視器 `Microsoft-Windows-TaskScheduler/Operational`，事件 ID 200 是「動作已啟動」），對照閃現的時間點。

這次的結果：所有項目都是認得的軟體，沒有可疑程式；頻率最高的是自己當天建的 `<通知排程>`（每 15 分鐘一次，每次約 0.4 秒），時間和「今天才發現」吻合。

### 為什麼 `-WindowStyle Hidden` 還是會閃

`powershell.exe` 是「主控台程式」。工作排程啟動它時，Windows 會**先替它建立主控台視窗**，PowerShell 開始執行後才讀到 `-WindowStyle Hidden` 把視窗藏起來。這中間的一瞬間視窗已經出現，所以看起來是「閃一下」。（這是已知行為，AI 說明時未附官方出處。）

`-NonInteractive`、`-NoProfile` 只影響互動與載入速度，不影響視窗有沒有被建立。

### 解法：不讓視窗被建立

| 做法 | 原理 | 備註 |
|---|---|---|
| `conhost.exe --headless powershell.exe ...` | 主控台主機（conhost）以「無頭」模式啟動，一開始就沒有視窗 | 這次採用；參數照原樣接在後面 |
| 排程設「不論使用者是否登入都要執行」 | 工作在背景工作階段執行，沒有桌面可顯示 | 需要輸入密碼或用特定登入類型；*（補充）* |
| 用 `pythonw.exe`（Python）或 VBScript／`wscript.exe` 啟動 | 它們是「視窗程式」而非主控台程式，本來就不開黑視窗 | *（補充）* 腳本是 PowerShell 時要多包一層 |

這次實際改的是排程動作：

```text
改前：powershell.exe -NoProfile -NonInteractive -WindowStyle Hidden -ExecutionPolicy Bypass -File "script.ps1"
改後：C:\Windows\System32\conhost.exe --headless powershell.exe -NoProfile -NonInteractive -WindowStyle Hidden -ExecutionPolicy Bypass -File "script.ps1"
```

```mermaid
flowchart LR
  A[工作排程器] --> B1["改前：powershell.exe"]
  B1 --> C1[先建立主控台視窗]
  C1 --> D1["讀到 -WindowStyle Hidden 才隱藏"]
  D1 --> E1[使用者看到閃一下]
  A --> B2["改後：conhost --headless"]
  B2 --> C2[不建立視窗]
  C2 --> D2[在無視窗環境執行 powershell]
```

*圖說：* 左邊是舊做法，視窗出現後才被隱藏；右邊是新做法，從頭就沒有視窗。圖為整理者依上述原理自行繪製。

### 改排程前先備份

用 `Export-ScheduledTask -TaskName ...` 把原設定存成 XML，改壞或要還原時有據可查；改完用 `Start-ScheduledTask` 手動觸發一次，再看 `Get-ScheduledTaskInfo` 的 `LastTaskResult` 與腳本自己的紀錄檔。用 `conhost --headless` 時，`LastTaskResult` 是 0 不代表腳本成功（見下一段），以紀錄檔為準。

### `conhost --headless` 不傳回腳本的結束碼（2026-12-01 實測）

直接啟動 `conhost.exe --headless pwsh.exe -Command "exit 7"` 並等它結束，拿到的結束碼是 **0**，不是 7。也就是腳本回報失敗時，外層仍顯示成功。

- 只用 PowerShell 7 在這台電腦直接啟動測過；沒有另外在工作排程裡用失敗的腳本驗證，但排程器拿到的是它啟動的程式（conhost）的結束碼，預期相同（推論）。
- 影響：靠 `LastTaskResult` 判斷成敗會漏掉失敗。要讓腳本自己寫紀錄檔（含錯誤），需要提醒時由腳本主動通知。

### 怎麼驗證真的不閃（2026-11-29 實測）

閃窗只有一瞬間，靠肉眼或定時掃描視窗清單容易漏。做法是請 Windows 在有視窗出現時通知腳本：

1. 用 `SetWinEventHook` 掛 `EVENT_OBJECT_SHOW`（值 `0x8002`），記下每個新出現的頂層視窗：時間、視窗類別、行程名稱、行程編號（PID）。呼叫端要持續處理訊息迴圈才收得到事件。
2. **先做對照組**：故意開一個黑視窗，確認抓得到，之後的「沒抓到」才算數。這次抓到 `WindowsTerminal`（類別 `CASCADIA_HOSTING_WINDOW_CLASS`）與 `PseudoConsoleWindow` 兩筆。
3. 在排程觸發前後監看，再用事件檢視器 `Microsoft-Windows-TaskScheduler/Operational` 的事件 ID 129（記錄啟動的程式與 PID）把視窗對回是哪個排程開的。

| 觸發時間 | 啟動方式 | 結果 |
|---|---|---|
| 第一次觸發 `<通知排程>` | `conhost.exe --headless` | 沒有屬於它的視窗 |
| 第一次觸發 另一個每日排程（同一秒啟動） | `powershell.exe -WindowStyle Hidden` | 跳出終端機視窗，PID 與事件 129 相符 |
| 15 分鐘後 `<通知排程>` | `conhost.exe --headless` | 監看 60 秒沒有任何新視窗 |

同一台電腦、同一次監看就看到兩種做法的差別：預設終端機是 Windows Terminal 時，`-WindowStyle Hidden` 的排程仍會跳出視窗。這次沒有涵蓋「檢查腳本真的發送訊息」的那一輪。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| console window（主控台視窗） | 黑色命令列視窗 | cmd、PowerShell 等文字介面程式顯示用的視窗；工作排程啟動這類程式時預設會建立。 |
| `-WindowStyle Hidden` | 隱藏視窗參數 | `powershell.exe` 的選項，啟動後把視窗藏起來，但視窗已先建立，仍可能閃一下。 |
| conhost.exe（`--headless`） | 主控台主機（無頭模式） | Windows 提供主控台視窗的程式；加上 `--headless` 時不建立視窗，把後面的指令在無視窗環境執行。 |
| pythonw | 無視窗 Python | 執行時不開主控台視窗的 Python，沒有標準輸出可用（詳見 [local-mcp-toolbox 筆記](../mcp/local-mcp-toolbox-本機-MCP-工具箱實作紀錄.md)）。 |

## 心得與注意事項

- **先查再下結論**：看到黑視窗不要立刻認定中毒。對照「排程動作＋觸發頻率＋閃現時間」就能快速辨認；這次一個每 15 分鐘的排程，閃現時間就會落在整點、:15、:30、:45。
- **結果 0 不等於成功**：經過 `conhost --headless` 的排程，結果欄不反映腳本的結束碼。
- **手動觸發成功不等於「不閃」**：結果 0、紀錄寫入正常只證明功能沒壞。11/2 改完當下沒驗證到，11/29 才用視窗監看確認（見上面「怎麼驗證真的不閃」）。若又看到閃窗，改查其他排程。
- 沒有做防毒掃描；若仍擔心，可另外跑 Windows 安全性的完整掃描。
- 排程失敗（結果非 0）不一定會有視窗；常見代碼可上網查，不要憑印象判斷。

## 相關筆記

- [PowerShell 增量備份到 NAS：雜湊比對、舊版保留與 UNC 路徑](PowerShell-增量備份到-NAS-雜湊比對舊版保留與-UNC-路徑.md)：每日備份排程 `<備份排程>` 也用 `conhost --headless`
- [Claude Code 終端機版更新：自動更新與 Last update attempt 欄位](../claude/Claude-Code-終端機版更新-自動更新與更新紀錄欄位.md)：定時更新排程同樣用 `conhost --headless`
- [LINE Messaging API 推播：Token、好友條件與官方帳號設定](../line/LINE-Messaging-API-推播-Token-好友條件與官方帳號設定.md)：`<通知排程>` 共用排程的來歷
- [PowerShell 編碼陷阱：無 BOM UTF-8 腳本變亂碼](./PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md)：同樣是排程呼叫 PowerShell 5.1 會碰到的坑
- [同一個指令裝了多份：PATH 順序與 fnm 暫時路徑](./同一個指令裝了多份-PATH-順序與-fnm-暫時路徑.md)：排程要用完整路徑的另一個理由

## 更新紀錄

- 2026-12-01：新增「`conhost --headless` 不傳回腳本的結束碼」並更正 `LastTaskResult` 的判讀（來源：Claude Code 對話（標題未公開））
- 2026-11-29：新增「怎麼驗證真的不閃」：視窗事件掛鉤加排程事件 129 比對，實測 `conhost --headless` 不開視窗（來源：Claude Code 對話，〈通知發送專案〉）
- 2026-11-02：建立（來源：Claude Code 對話（標題未公開））
- 2026-12-01：相關筆記加入「PowerShell 增量備份到 NAS」
