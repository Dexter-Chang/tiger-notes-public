---
title: 同一個指令裝了多份：PATH 順序與 fnm 暫時路徑
category: powershell
tags: [powershell, path, npm, fnm, codex, windows]
created: 2026-10-31
updated: 2026-12-01
sources: []
related:
  - Windows-套件管理-scoop-winget-uv-的更新與盤點.md
  - ../ai/Claude-指揮-Codex-用-codex-exec-做唯讀派工.md
  - ./PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md
  - 排程跳出黑視窗-WindowStyle-Hidden-仍會閃與-conhost-headless.md
  - 搬移專案資料夾-venv-git-worktree-與雜湊驗證.md
  - ../claude/Claude-Code-終端機版更新-自動更新與更新紀錄欄位.md
---

# 同一個指令裝了多份：PATH 順序與 fnm 暫時路徑

> **一句話摘要：** 同一個指令名稱（例如 `codex`）可能裝了好幾份；打指令時跑哪一份取決於 PATH 的順序，而且終端機、Claude、排程看到的 PATH 不一定一樣，所以自動化要用完整路徑並記錄版本。

`#powershell` `#path` `#npm` `#fnm` `#codex` `#windows`

## 來源

另有 2 段私人 AI 對話作為來源，未公開。

## 核心觀念

### PATH 順序決定誰先被執行

打 `codex` 時，Windows 會依 PATH 環境變數裡資料夾的順序往下找，**第一個找到的就是被執行的那份**，後面的同名程式被「遮蔽」。所以兩份並存不一定會壞，但容易搞混版本。

這次 Codex 的實際狀況是**三份**：

| 來源 | 位置 | 版本（當時） | 在 PATH 嗎 |
|---|---|---|---|
| npm 全域安裝（fnm 管理的 Node） | `AppData\Local\fnm_multishells\<編號>\` | 0.166.0 | 在，終端機裡排第一 |
| OpenAI 獨立安裝器 | `AppData\Local\Programs\OpenAI\Codex\bin\codex.exe` | 0.155.0 | 在，排第二 |
| Codex 桌面 App 內建 | `C:\Program Files\WindowsApps\OpenAI.Codex_…\app\resources\codex.exe` | 0.166.0-alpha.5.1 | 不在，由 App 自己管理 |

### 為什麼「我的終端機」和「Claude」看到的不一樣

- npm 的全域位置在 fnm 產生的 `fnm_multishells\<編號>` 底下，這是 **每開一個終端機才建立的暫時資料夾**（Junction，指向 fnm 的預設 Node 版本）。
- 從 Claude 或排程腳本呼叫時，PATH 裡沒有這個暫時資料夾，所以只看得到獨立版。
- 結果：使用者在終端機測到 0.166.0，Claude 實際跑的卻是 0.155.0，兩邊版本對不上。

```mermaid
flowchart LR
  T[使用者的終端機] -->|PATH 含 fnm 暫時資料夾| N[npm 版 0.166.0]
  C[Claude 或排程] -->|PATH 沒有 fnm 暫時資料夾| S[獨立版 0.155.0]
```

*圖說：* 同一個指令名稱，因為各環境的 PATH 不同，實際跑到不同的程式與版本。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| PATH | 執行檔搜尋路徑 | Windows 找指令時依序搜尋的資料夾清單。 |
| shadowing | 遮蔽 | 同名程式在 PATH 較後面，因為前面已有一份而永遠不會被執行。 |
| fnm（Fast Node Manager） | Node 版本管理工具 | 讓一台電腦切換多個 Node.js 版本；每個終端機會產生自己的暫時資料夾（`fnm_multishells`）。 |
| Junction | 目錄連接點 | 一種指向別的資料夾的連結；`Get-Item` 的 `LinkType` 欄位會顯示。 |
| `npm prefix -g` | npm 全域安裝位置 | 顯示 npm 把全域套件裝在哪個資料夾。 |
| standalone installer | 獨立安裝器 | 不透過 npm、自己管理安裝與更新的版本，不依賴 Node.js。 |
| MSIX／AppxPackage | Windows 應用程式套件 | 桌面 App 的安裝格式，檔案放在 `WindowsApps` 底下，用 `Get-AppxPackage` 查。 |

## 操作流程

找出「這個指令到底有幾份、各是哪裡來的」：

1. **列出所有同名指令（依 PATH 順序）。**
   ```powershell
   Get-Command codex -All | Select-Object Name, CommandType, Source
   where.exe codex
   ```
2. **查 npm 版：** 全域位置與版本。
   ```powershell
   npm prefix -g
   npm list -g @openai/codex --depth=0
   ```
3. **查獨立版：** 直接用完整路徑問版本。
   ```powershell
   & "$env:LOCALAPPDATA\Programs\OpenAI\Codex\bin\codex.exe" --version
   ```
4. **查桌面 App 內建版：**
   ```powershell
   $pkg = Get-AppxPackage OpenAI.Codex
   & "$($pkg.InstallLocation)\app\resources\codex.exe" --version
   ```
5. **查路徑是不是連結，指向哪裡：**
   ```powershell
   Get-Item -LiteralPath <資料夾> -Force | Select-Object FullName, LinkType, Target
   ```
6. **查有沒有被環境變數指定：**
   ```powershell
   [Environment]::GetEnvironmentVariable("CODEX_CLI_PATH", "User")
   ```
7. **其他安裝管理員也順便查：** `winget list --query Codex`、`scoop list`、`choco list`、`pnpm list -g`。

## 心得與注意事項

- **不急著刪。** 兩份並存沒有證據會互相衝突；先確認自己要用哪一份，再整併。
- **自動化一律寫完整路徑，並先記錄 `--version`。** 不依賴 PATH 順序，萬一之後版本變了還能追得到。
- **判斷是不是自己裝出來的：** npm 安裝時顯示 `added N packages` 代表原本沒有、是新裝；若原本就有，通常會顯示 `changed`（補充，非來源內容）。這次是 `added 2 packages`，所以第二份是使用者自己裝出來的，原本的 0.155.0 就是獨立版。
- **移除 npm 版：** 用 `npm uninstall -g @openai/codex`，不要直接刪 fnm 的資料夾或 Junction（ChatGPT 的建議）。這次使用者已自行移除，之後 PATH 上只剩獨立版 0.166.0。
- **桌面 App 內建那份別動。** 它是 App 自己管理的檔案，不在 PATH 上。
- **截圖沒顯示輸出就不能下結論。** 使用者查 `CODEX_CLI_PATH` 的那張截圖停在指令那一行，看不到輸出；Claude 這邊查是空的，只代表 Claude 的環境沒設，不代表使用者層級沒設。
- **「ChatGPT 說核對過官方安裝程式原始碼」這點未查證。** 筆記只採用能由截圖與指令輸出直接看到的事實。

## 相關筆記

- [Claude 指揮 Codex：用 codex exec 做唯讀派工](../ai/Claude-指揮-Codex-用-codex-exec-做唯讀派工.md)：這次整理多份安裝，是為了讓派工腳本固定用同一份 Codex
- [PowerShell 編碼陷阱：無 BOM UTF-8 腳本變亂碼](./PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md)：同樣是「不同環境行為不一樣」的 Windows 坑
- [排程跳出黑視窗：-WindowStyle Hidden 仍會閃與 conhost --headless](排程跳出黑視窗-WindowStyle-Hidden-仍會閃與-conhost-headless.md)
- [搬移專案資料夾：venv、git worktree 與雜湊驗證](搬移專案資料夾-venv-git-worktree-與雜湊驗證.md)：搬資料夾時哪些絕對路徑會壞掉
- [Claude Code 終端機版更新：自動更新與 Last update attempt 欄位](../claude/Claude-Code-終端機版更新-自動更新與更新紀錄欄位.md)：終端機版與桌面版是兩份、版本各自更新
- [Windows 套件管理：scoop、winget、uv 的更新與盤點](Windows-套件管理-scoop-winget-uv-的更新與盤點.md)：同一個工具只用一個管理器安裝，避免多份

## 更新紀錄

- 2026-10-31：建立（來源：Claude 對話（標題未公開）、AI 對話（標題未公開））
- 2026-12-01：加上相關筆記「搬移專案資料夾」、「Claude Code 終端機版更新」
- 2026-12-01：加上相關筆記「Windows 套件管理」
