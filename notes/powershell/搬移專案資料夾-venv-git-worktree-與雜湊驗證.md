---
title: 搬移專案資料夾：venv、git worktree 與雜湊驗證
category: powershell
tags: [windows, powershell, git, python, 檔案系統]
created: 2026-12-01
updated: 2026-12-09
sources: []
related:
  - Windows-保留檔名-nul-檔案怎麼刪除.md
  - 同一個指令裝了多份-PATH-順序與-fnm-暫時路徑.md
  - ../python/pandas-3-字串欄位的缺值變-NaN-not-判斷失效.md
---

# 搬移專案資料夾：venv、git worktree 與雜湊驗證

> **一句話摘要：** 專案資料夾裡常藏著絕對路徑，搬之前先查誰引用它，搬的時候用改名，搬完用雜湊和 git 狀態證明內容沒變。

`#windows` `#powershell` `#git` `#python` `#檔案系統`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

> 內容來自這次實際搬移 15 個資料夾的過程（Windows 11、PowerShell 7、git 2.53.0.windows.1）。沒有另外查官方文件。

## 核心觀念

### 搬之前：查誰引用這個路徑

- AI 工具設定：`~/.claude/settings.json`、hooks、`push-allowlist.txt`、排程任務的 `SKILL.md`、`~/.codex/config.toml`、桌面版 Claude 設定。
- 系統：工作排程、啟動項目、啟動捷徑、環境變數與 `PATH`、Windows 服務、正在執行的行程指令列。
- 資料夾內部：venv、editable 安裝、git worktree、符號連結、寫死絕對路徑的腳本。
- 「停滯」要看最新檔案時間。**自己的檢查動作也會改時間**（見下方 git 索引）。

### 哪些東西會因為搬移而壞掉

| 東西 | 為什麼 | 處理 |
|---|---|---|
| git worktree | worktree 裡的 `.git` 是一個文字檔，寫著主 repo 的絕對路徑 | 在主 repo 新位置跑 `git worktree repair`（本次實測通過） |
| editable 安裝 | `site-packages` 裡的 `__editable__*.pth` 和 `direct_url.json` 記著原始碼路徑 | 重新啟用時在 venv 重跑 `pip install -e .`（本次只查到路徑，沒有實測壞掉與修復） |
| venv 的啟動腳本 | `activate.bat`、`pip.exe` 通常寫死建立時的路徑（一般行為，本次未實測） | 改用 `venv\Scripts\python.exe -m pip`，或重建 venv |
| AI 工具的路徑設定 | 信任清單、開啟偏好依路徑記錄 | 視需要重新設定 |

git 的 remote 與 repo 本地設定放在 `.git` 裡，會跟著資料夾走。

### 用改名搬移

同一顆磁碟上，`[System.IO.Directory]::Move` 只改目錄的名稱位置，不複製檔案內容；本次 15 個資料夾（含約 1.26 GB 的一個）都是這樣搬，沒有出現搬一半的情況。跨磁碟不適用。

### 怎麼證明內容沒變

- 搬前、搬後各做一次快照：每個檔案的相對路徑、大小、SHA-256，加上子資料夾清單、連結指向。兩份快照比對差異要是 0。
- 檔案用 `\\?\` 前置詞開啟，叫 `nul` 的檔案和長路徑才讀得到。
- PowerShell 7 的 `Get-ChildItem -Recurse` 預設不跟著符號連結走進去，連結另外記錄指向。
- git repo 另外比對 HEAD 和 `git status`；有 worktree 的再比對 `git diff HEAD` 的雜湊。

### 唯讀檢查時別讓 git 改到索引

`git status` 可能順手更新索引檔（`.git/index`）。加 `--no-optional-locks`，或設環境變數 `GIT_OPTIONAL_LOCKS=0`，可以避免。本次第一輪沒加，之後看到 7 個 worktree 索引檔的時間變成當天，推測就是這個原因。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| venv（virtual environment） | 虛擬環境 | Python 專案專用的獨立套件環境。 |
| editable install | 可編輯安裝 | `pip install -e .`：套件不複製進環境，而是指向原始碼資料夾。 |
| git worktree | 工作樹 | 同一個 repo 的額外工作資料夾，共用版本資料。 |
| `git worktree repair` | 修復工作樹指向 | 資料夾搬移後，重新寫好主 repo 與 worktree 之間的路徑。 |
| `GIT_OPTIONAL_LOCKS` | git 選用鎖定開關 | 設為 `0` 時，`git status` 這類指令不順手更新索引。 |
| `[System.IO.Directory]::Move` | .NET 搬移資料夾 | 同磁碟上等於改名；目的地已存在會失敗。 |
| SHA-256 | 雜湊函數 | 內容指紋，內容相同指紋就相同。 |

## 操作流程

1. 確認目的地不存在、沒有行程在用，記下搬前快照（有 worktree 的，每個 worktree 的 HEAD、狀態、diff 也要記）。
2. 搬移：
   ```powershell
   [System.IO.Directory]::Move('C:\Projects\<名稱>', 'C:\Projects\<分類>\<名稱>')
   ```
3. 做搬後快照並比對，不一致就停下來。
4. 有 worktree 時修復指向：
   ```powershell
   git -C 'C:\Projects\<分類>\<名稱>' worktree repair
   ```
   本次輸出每個 worktree 一行 `repair: .git file broken: <路徑>`，結束碼 0；意思是它找到壞掉的指向並處理，不能只看到 broken 就以為失敗，要自己核對。
5. 核對每個 worktree：
   ```powershell
   git -C '<worktree 路徑>' --no-optional-locks status --porcelain
   ```

## 心得與注意事項

- 分批做，每批先列清單確認，出問題時範圍小。
- `git worktree repair` 會改寫 worktree 資料夾裡的 `.git` 檔，那些資料夾可能在專案目錄外面（本次在 `~/.codex/worktrees`）。
- 檔案數很多時快照很花時間：64,294 個檔案、約 890 MB 的資料夾，前後兩次快照超過 10 分鐘，要用背景執行。
- 很快就會重新啟用的專案，搬移要付修 venv 的成本；本次 5 個 demo 因此留在原位。
- 重建 venv 需要刪舊檔，屬於另一個要確認的動作。

## 相關筆記

- [Windows 保留檔名：nul 檔案怎麼刪除](Windows-保留檔名-nul-檔案怎麼刪除.md)：`\\?\` 前置詞的用法
- [同一個指令裝了多份：PATH 順序與 fnm 暫時路徑](同一個指令裝了多份-PATH-順序與-fnm-暫時路徑.md)：連結類型與路徑解讀
- [pandas 3 字串欄位的缺值變 NaN：not 判斷失效](../python/pandas-3-字串欄位的缺值變-NaN-not-判斷失效.md)：資料夾改名後 venv 的 pip.exe 寫死舊路徑而失效的實例

## 更新紀錄

- 2026-12-01：建立（來源：Claude 對話中實際整理 `C:\Projects`）
- 2026-12-09：相關筆記加入 pandas 3 缺值筆記（同次除錯遇到 venv 因資料夾改名失效）
