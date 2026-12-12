---
title: Claude Code 終端機版更新：自動更新與 Last update attempt 欄位
category: claude
tags: [claude, claude-code, 更新, auto-update, claude-doctor, windows]
created: 2026-12-01
updated: 2026-12-01
sources:
  - type: web
    title: "Claude Code 安裝與更新（Advanced setup）"
    url: https://code.claude.com/docs/en/setup
    date: 2026-12-01
related:
  - Claude-桌面版-11-項更新-session-管理-Artifacts-與-Mods.md
  - ../powershell/同一個指令裝了多份-PATH-順序與-fnm-暫時路徑.md
  - Claude-Code-斜線指令的參數-怎麼查-doctor-prompt-audit.md
  - ../powershell/排程跳出黑視窗-WindowStyle-Hidden-仍會閃與-conhost-headless.md
---

# Claude Code 終端機版更新：自動更新與 Last update attempt 欄位

> **一句話摘要：** 終端機版和桌面版各自更新；背景自動更新只在互動畫面執行（讀程式碼得知），很少開終端機版時可用工作排程跑 `claude update`；手動更新不會改 `Last update attempt`。

`#claude` `#claude-code` `#更新` `#auto-update` `#claude-doctor`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | Claude Code 安裝與更新（Advanced setup） | 2026-12-01 | [原始網址](https://code.claude.com/docs/en/setup) |

另有 2 段私人 AI 對話作為來源，未公開。

## 核心觀念

- **兩份程式，各自更新。** Windows 原生安裝的終端機版在 `%USERPROFILE%\.local\bin\claude.exe`；桌面版用自己帶的引擎（`%APPDATA%\Claude\claude-code\<版本>\`）。這次終端機版停在 2.1.309 時，桌面版引擎已是 2.1.330。
- **自動更新是程式自己檢查**，不是 Windows 服務或排程。官方文件寫：啟動時與執行期間定期檢查，下載後下次啟動才生效。
- **只開非互動呼叫不會自動更新**（2.1.332 讀程式碼得知，見下面「背景更新在哪裡執行」）。
- **手動更新**：`claude update`。官方文件寫 `DISABLE_AUTOUPDATER=1` 只關背景檢查，手動更新仍可用；`DISABLE_UPDATES=1` 連手動更新也擋。

## 操作流程

1. 更新：
   ```powershell
   claude update
   ```
2. 確認版本（以這個為準）：
   ```powershell
   claude --version
   ```
3. 看安裝方式、自動更新是否開啟、背景更新紀錄：
   ```powershell
   claude doctor
   ```

## 實測紀錄（2026-12-01，Windows 11）

### 為什麼停在 2.1.309

| 查到的事 | 結果 |
|---|---|
| `.claude\.last-update-result.json` | `2026-10-23` 背景更新 2.1.296 → 2.1.309，成功 |
| 對話紀錄裡的啟動方式（10/23 起） | 互動式終端機（`cli`）只在 10/23；之後只有非互動呼叫（`sdk-cli`）8 份，11/04～11/14，版本都是 2.1.309 |
| 更新鎖定檔、下載殘留、執行中的終端機版程序 | 沒有發現 |

**推論（未證實）**：10/23 之後沒有再用互動模式開終端機版，背景更新沒有機會執行。

限制：
- 開了 `claude` 但沒送訊息不會留下對話紀錄，無法完全排除中間開過。
- 「非互動呼叫不會觸發自動更新」當時是從版本沒變推測的，後來讀程式碼得到支持（下一節）；官方文件沒查到明確說法。

### 背景更新在哪裡執行（讀 2.1.332 程式碼）

| 查到的事 | 結果 |
|---|---|
| 背景更新寫在哪 | 互動畫面的一個元件：出現時檢查一次，之後每 30 分鐘（1,800,000 毫秒）一次 |
| 更新安裝功能（`installLatest`）的呼叫處 | 只找到三個：上述元件、`claude update`、`claude install` |
| `claude -p` 非互動呼叫 | 沒有畫面，所以不會順便更新 |

這是靜態搜尋打包後程式碼的結論，沒有實測「長時間只跑 `claude -p` 版本是否不變」，之後版本可能改變。官方安裝文件寫 WinGet 安裝預設不自動更新，可設 `CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE=1` 讓 Claude Code 代跑升級（未實測）。

### 更新後 `Last update attempt` 還是 10/23

更新到 2.1.332 後，`claude doctor` 顯示 `Running: native (2.1.332)`，但 `Last update attempt: success → 2.1.309 (2026-10-23)` 沒變。舊執行檔被改名成 `claude.exe.old.<數字>`，新檔時間是 12/01 04:56。

讀 2.1.332 程式裡打包的 JavaScript（唯讀搜尋）：

| 更新途徑 | 會寫 `.last-update-result.json` 嗎 |
|---|---|
| 原生安裝的背景自動更新（有更新成功，或失敗） | 會 |
| npm 安裝的背景更新與手動 `update` | 會 |
| 原生安裝的手動 `claude update` | **不會**（該分支只印結果訊息，沒有呼叫寫入函式） |

所以原生安裝時，這個欄位其實是「背景自動更新最後一次的結果」。官方文件只寫 `claude doctor` 顯示最後一次更新嘗試的結果，沒有區分手動與背景。內部行為可能隨版本改變。

## 用工作排程定時更新（2026-12-01 建立）

很少開互動模式又想保持新版時，讓 Windows 工作排程定時跑 `claude update`。實作在 `C:\Projects\<project>\`（本機 git）。

| 項目 | 設定 |
|---|---|
| 排程名稱 | `<更新排程>` |
| 時間 | 每天固定時間，錯過會補跑 |
| 身分 | 目前使用者、一般權限、登入時執行 |
| 啟動方式 | `conhost.exe --headless` 呼叫 `pwsh`，不跳黑視窗 |
| 紀錄 | `logs\update-YYYY-MM.log`：時間、結果、更新前後版本、指令輸出 |
| 逾時 | 每次呼叫 claude 600 秒 |

寫腳本時要注意：

- **不能只看 `claude update` 的結束碼。** 讀程式碼看到：被另一個 Claude 程序鎖住時印出提示後回傳 0；查不到更新回傳 1。腳本要結束碼 0，而且版本有變或輸出含 `is up to date`，才算成功。
- **工作排程器的結果欄不可靠。** `conhost --headless` 不傳回腳本的結束碼（見[排程跳出黑視窗](../powershell/排程跳出黑視窗-WindowStyle-Hidden-仍會閃與-conhost-headless.md)），以紀錄檔為準。
- **取捨**：無人看管時自動升級，新版若有問題，用到 `claude -p` 的自動化可能跟著出錯。`stable` 頻道約晚一週、較保守，但原生安裝切過去可能降版；目前維持 `latest`。

停用：

```powershell
Disable-ScheduledTask -TaskName <更新排程>
```

驗證結果：用假的 claude 指令測過已是最新、被鎖定、網路錯誤、有更新、逾時、找不到程式六種情況；真實手動執行與排程觸發各一次，都是 `up-to-date`（2.1.332）。**還沒遇到排程實際把版本升上去的情況**，也還沒看過每天固定時間的定時觸發。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| native install | 原生安裝 | 用官方安裝腳本裝的 Claude Code，單一執行檔，會在背景自動更新。 |
| auto-update | 自動更新 | Claude Code 執行時自己檢查並下載新版。 |
| release channel | 發布頻道 | `latest`（最新）或 `stable`（約晚一週），設定鍵是 `autoUpdatesChannel`。 |
| headless | 非互動模式 | `claude -p` 這類由程式呼叫、跑完就結束的用法。 |

## 心得與注意事項

- **確認有沒有更新成功看版本號**，不要看 `Last update attempt`。
- 很少開終端機版、但有自動化呼叫 `claude -p` 時，版本可能長期停住；用上面的排程（或偶爾手動 `claude update`），更新後留意自動化下一次是否正常。
- 對話中 AI 一度依 `Last update attempt` 推論「之後沒有新的嘗試」；較精確的說法是「之後沒有背景更新成功或失敗的紀錄」。
- （官方文件摘要，未實測）Windows 更新失敗導致 `claude.exe` 不見時，可把 `claude.exe.old.*` 改回原名，或重新執行安裝腳本。

## 相關筆記

- [Claude 桌面版 11 項更新：session 管理、Artifacts 與 Mods](Claude-桌面版-11-項更新-session-管理-Artifacts-與-Mods.md)：桌面版安裝 mod 外掛與版本需求
- [同一個指令裝了多份：PATH 順序與 fnm 暫時路徑](../powershell/同一個指令裝了多份-PATH-順序與-fnm-暫時路徑.md)：查終端機實際跑哪一份
- [Claude Code 斜線指令的參數：怎麼查](Claude-Code-斜線指令的參數-怎麼查-doctor-prompt-audit.md)：`claude doctor` 與 `/doctor` 的差別

## 更新紀錄

- 2026-12-01：建立（來源：Claude 對話（標題未公開）、官方安裝文件）
- 2026-12-01：補「背景更新在哪裡執行」與「用工作排程定時更新」（來源：Claude 對話（標題未公開））
