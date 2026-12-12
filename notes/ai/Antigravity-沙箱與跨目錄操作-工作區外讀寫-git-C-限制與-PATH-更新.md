---
title: Antigravity 沙箱與跨目錄操作：工作區外讀寫、git -C 限制與 PATH 更新
category: ai
tags: [antigravity, sandbox, git, powershell, windows, 知識庫]
created: 2026-12-01
updated: 2026-12-01
sources: []
related:
  - ../security/安全掃描四工具-安裝與第一次使用注意.md
  - ../security/UserScript-與擴充功能靜態審查-MV3-注入世界-供應鏈與權限邊界.md
---

# Antigravity 沙箱與跨目錄操作：工作區外讀寫、git -C 限制與 PATH 更新

> **一句話摘要：** 在 Antigravity 開啟專案工作區時，內建讀寫工具可操作工作區外的知識庫檔案，但預設終端機沙箱會擋下 `git -C <工作區外路徑>`（含內部呼叫 git 的檢查腳本），需改用沙箱外單一指令核准執行。

`#antigravity` `#sandbox` `#git` `#powershell` `#windows` `#知識庫`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

## 核心觀念

### 預設沙箱對「工作區外資料夾」各操作的實際差異

當 Antigravity 開啟的工作區在 `C:\temp\<workspace>`，卻需要跨目錄存取位於 `C:\Projects\<project>` 的個人知識庫時，內建檔案工具與終端機預設沙箱（Standard Sandbox，`BypassSandbox: false`）的實際表現不同（2026-12-01 Windows 11 實測）：

| 操作方式 | 實際執行的動作 | 結果 |
|---|---|---|
| 內建檔案工具（`read_file`、`write_file`、`edit_file`） | 直接以絕對路徑讀寫 `C:\Projects\<project>\...` | **成功**（不經過終端機 shell，同時避開 Windows 終端機預設非 UTF-8 的編碼問題） |
| 預設沙箱 `run_command`（`pwsh`） | `Get-ChildItem "C:\Projects\<project>\records" -Name` | **成功**列出工作區外子目錄 |
| 預設沙箱 `run_command`（`pwsh`） | `python "C:/Projects/<project>/_tools/check_kb.py"` | Python 成功讀入腳本，但腳本內部執行 `git -C C:\Projects\<project> ... ls-files` 時**失敗**（結束碼 128） |
| 預設沙箱 `run_command`（`pwsh`） | `git -C "C:/Projects/<project>" log -n 5 --oneline` | **失敗**：`fatal: cannot change to 'C:/Projects/<project>': Permission denied` |
| 預設沙箱 `run_command`（`pwsh`） | 對工作區內執行 `gitleaks ... --redact` | **成功**（純離線檔案掃描可在預設沙箱直接完成） |
| 預設沙箱 `run_command`（`pwsh`） | 執行 `semgrep --version` | **失敗**：`Unix.Unix_error(Unix.EACCES, "socketpair", "")`（底層 `semgrep-core` 建立內部通訊 socket 被無網路沙箱阻擋，需改用 `BypassSandbox: true`） |
| 沙箱外 `run_command`（`BypassSandbox: true`，經使用者核准） | `git -C C:/Projects/<project> status`／`log`／`commit`、`check_kb.py` 及 `semgrep` | **成功** |

關鍵差別在於：**預設沙箱在這個環境下沒有擋住直接以完整路徑讀檔，但擋住了子程序將工作目錄切換（`chdir`／`git -C`）到工作區以外的資料夾**。因此只要腳本（如 `check_kb.py`）內部有 `git -C <知識庫根目錄>`，在預設沙箱就會因為 git 無法切換目錄而報結束碼 128。

另外，預設沙箱內每次執行 `pwsh` 指令，輸出第一行都會固定出現：

```text
嘗試在 'FileSystem' 提供者上執行 InitializDefaultDrives 作業失敗。
```

（訊息原文即少一個 `e`。）這行訊息不影響後續指令執行與結束碼（仍為 0），判讀輸出時直接略過即可。這個訊息加上「可讀外部路徑、但不能切換工作目錄到外部」的現象，與 Windows 程序隔離容器的行為吻合（底層是否與其他工具共用同一種 Windows 沙箱機制未查證）。

### 對話中途在外部安裝工具與 `PATH` 生效時機

本次審查開始時，在 Antigravity 內以 `Get-Command` 檢查 `semgrep`、`gitleaks`、`osv-scanner`、`trivy` 皆顯示 `MISSING`。使用者隨後在外部建立套件管理流程並安裝四套工具：

- `gitleaks`、`osv-scanner`、`trivy` 裝在 `C:\Users\<user>\scoop\shims\`
- `semgrep` 透過 `uv tool` 裝在 `C:\Users\<user>\.local\bin\semgrep.exe`

Antigravity 服務重啟後，再跑一次 `Get-Command` 四者皆能直接定位。一般而言，若安裝位置原本已在 Antigravity 啟動時的 `PATH` 內（如既有的 `scoop\shims`），執行檔放進去後就能找到；若安裝器剛把新路徑加入使用者環境變數，舊行程不會自動重讀環境變數，重啟服務是最穩的做法（本次重啟前 `.local\bin` 是否已在舊 `PATH` 內未單獨分離測試）。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| Standard Sandbox | Antigravity 預設沙箱 | Antigravity `run_command` 預設啟用的隔離模式（`BypassSandbox: false`），無網路存取權，且不能用 `git -C` 切換到工作區以外的資料夾。 |
| `BypassSandbox` | 沙箱外執行參數 | Antigravity `run_command` 的布林參數；設為 `true` 時需經使用者核准才會在沙箱外執行，用於網路連線或跨工作區 `git -C` 操作。 |

## 操作流程

在 Antigravity 開啟專案工作區時，跨目錄更新 `C:\Projects\<project>` 並完成檢查與 commit 的步驟：

1. **讀寫知識庫檔案一律走內建檔案工具**：用 `read_file`、`write_file`、`edit_file` 直接操作 `C:\Projects\<project>` 下的 Markdown 檔，不用終端機重導向寫中文檔。
2. **先 `git add -A` 暫存新檔（單純指令以利前置詞核准）**：`check_kb.py` 靠 `git ls-files` 取得檔案清單，若新建的筆記或紀錄尚未加入暫存區，`index.md` 與 `progress.md` 指向新檔的連結會被誤判為壞連結；避免用 `;`、`&&` 或變數串成單行。
   ```powershell
   git -C C:/Projects/<project> add -A
   ```
3. **執行 `check_kb.py` 時申請沙箱外執行**：因 `check_kb.py` 內部呼叫 `git -C`，需設 `BypassSandbox: true`，並用 `-X utf8` 確保 UTF-8 輸出。
   ```powershell
   python -X utf8 C:/Projects/<project>/_tools/check_kb.py
   ```
4. **檢查通過後執行本機 `git commit`**：
   ```powershell
   git -C C:/Projects/<project> commit -m "紀錄：新增「<標題>」；筆記：新增「<標題>」"
   ```

## 圖解

```mermaid
flowchart TD
  A[Antigravity 目前工作區：專案資料夾] --> B{要對工作區外的知識庫做什麼？}
  B -->|讀寫 Markdown 筆記與紀錄| C[直接用 read_file / write_file / edit_file]
  C --> D[成功寫入 UTF-8 檔案]
  B -->|跑 check_kb.py 或 git add / commit| E{是否在預設沙箱執行？}
  E -->|BypassSandbox: false| F[git -C 切換目錄遭拒 Permission denied 結束碼 128]
  E -->|BypassSandbox: true 經使用者核准| G[單獨執行 python -X utf8 check_kb.py 與 git -C 指令]
  G --> H[檢查通過並完成本機 commit]
```

*圖說：* 在專案工作區跨目錄維護知識庫時，檔案讀寫直接走內建檔案工具即可；只有會觸發 `git -C <工作區外路徑>` 的一致性檢查腳本與 git 版控指令會被預設沙箱擋下，才需要單獨透過 `BypassSandbox: true` 請使用者核准執行。

## 心得與注意事項

- **不要因為腳本是 Python 就以為不會踩到 git 目錄限制。** `check_kb.py` 看起來只是讀檔檢查，但它靠 `git -C ... ls-files` 取得追蹤清單，所以在預設沙箱一樣會死在 `git -C` 這一步。
- **用 `python -X utf8` 取代用 `;` 串接環境變數（補充，非來源內容）。** 在 Antigravity 裡若寫 `$env:PYTHONUTF8 = '1'; python ...`，因為含分號與變數，無法套用單純的執行檔前置詞核准；Python 3.7+ 內建的 `-X utf8` 旗標效果等同 `PYTHONUTF8=1`，能維持單一指令形式。（註：Semgrep 等外部命令列工具本身不是用 `python -X utf8` 啟動時，仍照〈[安全掃描四工具：安裝與第一次使用注意](../security/安全掃描四工具-安裝與第一次使用注意.md)〉設定 `$env:PYTHONUTF8 = '1'`。）
- **AI 對 Windows 套件支援度的既定印象要先查本機現況。** 本次對話初期 AI 憑舊印象提醒「Semgrep 在原生 Windows 支援有限，多半要 WSL 或 `pip`」，實際上使用者用 `uv tool install semgrep` 就能裝進獨立環境並產生 `semgrep.exe`。涉及安裝方式時應先查證套件來源與本機慣例，不直接憑記憶下結論。
- **驗證本機未封裝擴充功能時，複製安裝來源副本進工作區比對即可。** 審查瀏覽器擴充功能不需要、也不應該去讀使用者的私人 Chrome 設定檔資料夾；請使用者把當初下載的 `.zip` 與未封裝資料夾複製一份到工作區子目錄（如 `local-violentmonkey\`），就能在不越界的前提下和 GitHub 官方 Release 逐檔核對 SHA-256。

## 相關筆記

- [安全掃描四工具：安裝與第一次使用注意](../security/安全掃描四工具-安裝與第一次使用注意.md)：同日安裝 Semgrep、Gitleaks、OSV-Scanner、Trivy 的方式與 `PYTHONUTF8` 注意事項
- [UserScript 與擴充功能靜態審查：MV3 注入世界、供應鏈與權限邊界](../security/UserScript-與擴充功能靜態審查-MV3-注入世界-供應鏈與權限邊界.md)：本次安全審查的技術發現與靜態檢核要點

## 更新紀錄

- 2026-12-01：建立（來源：Antigravity 對話（標題未公開））
- 2026-12-01：補充預設沙箱執行 Gitleaks 與 Semgrep（`socketpair` 遭拒）之實測差異，並新增相關筆記連結
