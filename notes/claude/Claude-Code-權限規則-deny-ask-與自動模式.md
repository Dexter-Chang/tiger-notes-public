---
title: Claude Code 權限規則：deny、ask 與自動模式
category: claude
tags: [claude, claude-code, 權限, 自動模式, hook, git]
created: 2026-10-29
updated: 2026-11-29
sources:
  - type: web
    title: "Configure permissions"
    url: https://code.claude.com/docs/en/permissions
    date: 2026-10-29
  - type: web
    title: "Configure permissions（Markdown 原文版，檔案規則段落）"
    url: https://code.claude.com/docs/en/permissions.md
    date: 2026-11-23
  - type: web
    title: "Configure auto mode"
    url: https://code.claude.com/docs/en/auto-mode-config
    date: 2026-10-29
related:
  - Claude-Code-hook-結束碼與-Stop-hook-實測.md
  - Plugin-Hook-Skill-與-Connector-的差別.md
  - Claude-Code-排程任務-指定模型與強度.md
  - ../ai/Agent-Harness-模型外面那層軟體會不會消失.md
  - Claude-桌面版-11-項更新-session-管理-Artifacts-與-Mods.md
  - CLAUDE-md-的-path-匯入-載入機制與限制.md
  - Claude-對話與-Code-的分工-記憶與權限不共用.md
  - ../line/LINE-Messaging-API-推播-Token-好友條件與官方帳號設定.md
  - Claude-Code-skill-停用與隱藏-skillOverrides-與-disable-model-invocation.md
  - ../security/把資料交給-AI-前-資料分級與外流四條路.md
---

# Claude Code 權限規則：deny、ask 與自動模式

> **一句話摘要：** 自動模式（auto mode）下，`settings.json` 的 `permissions.deny` 和 `permissions.ask` 仍然有效，而且在 AI 分類器之前就先檢查；deny 誰都推翻不了。但使用者層級的 ask 不能被專案層級的 allow 取消，所以想「依專案開放 push」要改用 PreToolUse hook 加一份允許清單來做。

`#claude` `#claude-code` `#權限` `#自動模式` `#hook` `#git`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | Configure permissions（Claude Code 官方文件） | 2026-10-29 | [原始網址](https://code.claude.com/docs/en/permissions) |
| 網頁 | Configure permissions（Markdown 原文版，檔案規則段落） | 2026-11-23 | [原始網址](https://code.claude.com/docs/en/permissions.md) |
| 網頁 | Configure auto mode（Claude Code 官方文件） | 2026-10-29 | [原始網址](https://code.claude.com/docs/en/auto-mode-config) |

另有 1 段私人 AI 對話作為來源，未公開。

## 核心觀念

### 自動模式不是「什麼都放行」，前面還有兩道關卡

自動模式下，每個工具呼叫依序通過這幾關：

1. **`permissions.deny`（禁止）**：最先檢查。命中就直接擋下，**分類器和使用者在對話裡的同意都推翻不了**。
2. **`permissions.ask`（詢問）**：命中就一定跳確認視窗，自動模式也一樣。
3. **自動模式分類器（classifier）**：前兩關都沒命中才輪到它，由 AI 判斷這個動作安不安全、是不是使用者要的。

規則一律照「deny → ask → allow」的順序比對，先命中的算數，**跟規則寫得多精確無關**。所以範圍廣的 deny（例如 `Bash(aws *)`）會蓋過範圍窄的 allow（例如 `Bash(aws s3 ls)`）；ask 和 allow 之間也一樣。

### 不分設定檔層級：上層的 ask，下層的 allow 打不開

使用者層級（`~/.claude/settings.json`）、專案層級（`.claude/settings.json`）、本機層級（`.claude/settings.local.json`）的規則會合在一起比對，順序還是 deny → ask → allow。

- 使用者層級寫了 `ask: Bash(git push *)`，專案裡寫 `allow: Bash(git push *)` **沒有用**，照樣會問。
- 確認視窗的「Yes, and don't ask again」也只是存一條 allow 規則，一樣蓋不過 ask。
- PreToolUse hook 回傳「allow」也繞不過 deny 和 ask。

### 自動模式分類器的設定：`autoMode`

這組設定**用白話句子寫**，交給分類器參考，不是規則比對。只會從 `~/.claude/settings.json`（或組織的 managed settings、`--settings` 參數）讀取；**專案裡的設定檔不算**，避免 clone 下來的 repo 替自己開權限。

| 欄位 | 作用 |
|---|---|
| `environment` | 告訴分類器哪些 repo、網域、儲存空間是自己人，沒列的都當外部 |
| `hard_deny` | 無條件禁止，使用者同意也解除不了 |
| `soft_deny` | 預設擋下；使用者在對話裡明確指名要做那個動作時可放行 |
| `allow` | soft_deny 的例外 |
| `classifyAllShell` | 設成 `true` 時，所有 shell 指令都交給分類器，不再被 allow 規則直接放行 |

**陣列裡一定要放 `"$defaults"`**，否則內建規則（擋 force push、`curl | bash`、資料外洩等）會整組被你寫的內容取代。

分類器也會讀 CLAUDE.md，所以 CLAUDE.md 裡的規則會影響它的判斷。但那是「AI 判斷」，不是「機制保證」；要保證，就寫成 deny 或 ask。

### 規則只比對指令文字，不是真正的安全邊界

- Bash／PowerShell 規則比對的是 Claude 寫出來的指令文字。`Bash(rm *)` 擋得住 `rm -rf x`，但換成完整路徑呼叫、包在 `sh -c "..."` 裡，可能就比對不到。
- `Bash(git push --force*)` 擋不住 `git push origin main --force`（flag 放在後面），也擋不住 `git -C 路徑 push`。
- 一定要守住的地方，要再搭配 hook（看得到完整指令）或沙箱（作業系統層級限制）。
- **檔案規則的涵蓋範圍**（2026-11-23 查證官方 permissions 頁原文）：
  - `Edit(...)` 規則涵蓋**所有內建改檔工具**（Edit、Write、NotebookEdit）；沒有 `Write(...)` 這種規則，要擋 Write 就寫 `Edit(...)`。
  - 在 Claude Code 看得懂的 Bash 指令裡，Read／Edit 的 deny 也會套用到重新導向目標（`>`、`>>`）和它認得的檔案指令（`cat`、`sed`、`tee` 等）。
  - **Python、Node 這類程式自己開檔寫入，完全不受檔案規則管**；不指名檔案的指令（例如在該資料夾跑 `grep -r`）也一樣。
  - 官方這段講的是 deny 與 allow；ask 規則、PowerShell 的 `Set-Content` 是否同樣套用沒有寫明（未查證）。所以 `Edit(~/.claude/settings.json)` 這類 ask 規則是「多一道詢問」，不是完整保證。

### commit、push、開 PR、merge 是四件事

設定權限時容易混在一起，其實影響範圍完全不同：

| 動作 | 實際發生什麼 | 影響範圍 |
|---|---|---|
| commit | 把變更記錄到**目前所在的分支**（在 worktree 裡就是那個分支） | 只在本機 |
| push | 把分支上傳到 GitHub | 遠端多一份；除非推的就是 main，否則 main 不受影響 |
| 開 PR | 在 GitHub 上提出「請把這個分支合併進 main」的申請 | 只是申請，還沒合併 |
| merge | 真的把分支併進 main（`git merge`、`gh pr merge`） | main 改變了 |

另外，`git push origin feat/x:main` 把其他分支直接推到遠端 main，效果等於合併回 main。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| permission rule（allow／ask／deny） | 權限規則 | `settings.json` 裡 `permissions` 底下三種清單：直接放行、先問、禁止。照 deny → ask → allow 的順序比對。 |
| auto mode | 自動模式 | Claude Code 的權限模式之一，不逐一詢問，改由背景的 AI 分類器判斷動作安不安全。 |
| classifier（auto mode） | 自動模式分類器 | 自動模式裡判斷「這個動作該不該放行」的 AI，排在 deny、ask 規則之後。 |
| `autoMode`（hard_deny／soft_deny） | 自動模式設定 | 寫給分類器看的白話規則；hard_deny 無條件禁止，soft_deny 可被使用者明確同意解除。 |
| `$defaults` | 內建規則佔位字 | 放進 `autoMode` 陣列裡，代表「保留內建規則」；漏掉就會整組被取代。 |
| PreToolUse hook | 工具執行前的鉤子程式 | 每次工具執行前跑的自訂程式，可以回傳放行、詢問或擋下（exit 2）。 |
| allowlist | 允許清單 | 只有列在上面的對象才放行的名單。 |
| refspec | 推送對應規則 | `git push` 裡「本機分支:遠端分支」的寫法，例如 `feat/x:main`；開頭加 `+` 代表強制推送。 |
| force push | 強制推送 | 用 `--force`、`-f` 或 `+refspec` 覆蓋遠端歷史，別人的提交可能因此消失。 |
| pull request（PR） | 合併申請 | 在 GitHub 上申請把某個分支合併進另一個分支，審查後才 merge。 |
| merge（git merge） | 合併 | 把一個分支的變更併進另一個分支。 |
| settings.json（Claude Code） | Claude Code 設定檔 | 使用者層級在 `~/.claude/settings.json`，專案層級在 `.claude/settings.json`；放權限規則、hook、環境變數等。 |

## 操作流程

以下是這次實際裝好的設定（2026-10-29）。修改前的備份在 `~/.claude/settings.json.bak-2026-10-29`。

1. **把「絕對不能做」的事放進 deny**：機密檔（`.env`、`~/.ssh`、Claude 登入憑證）、force push、改 `C:\<handoff-dir>` 的封存內容和維護腳本、清空資源回收筒。
   ```json
   "deny": [
     "Read(.env)",
     "Read(.env.*)",
     "Read(!.env.example)",
     "Read(~/.ssh/**)",
     "Bash(git push --force*)",
     "Edit(//c/<handoff-dir>/archive/**)",
     "PowerShell(Clear-RecycleBin *)"
   ]
   ```
   （節錄，完整內容見 `~/.claude/settings.json`）
2. **把「要我點頭」的事放進 ask**：merge、開 PR、合併 PR、`reset --hard`、`git clean`、`rm`／`Remove-Item`、Windows 工作排程、修改 push 允許清單（`Edit(~/.claude/push-allowlist.txt)`）。
3. **把很難寫成指令比對的禁令寫進 `autoMode.hard_deny`**（保留 `"$defaults"`）：自訂清理腳本只能由使用者手動執行、不得清空封存資料夾、不得改相關排程。
4. **push 改由 hook 依專案決定**：從 ask 拿掉 `git push`，改裝 `~/.claude/hooks/custom-hook.py`（掛在 PreToolUse，matcher 是 `Bash|PowerShell`）。
   - `~/.claude/push-allowlist.txt` 列出的 repo：hook 不介入，交給自動模式判斷
   - 清單外、找不到 repo、看不懂的寫法（例如包在 `bash -c` 裡）：回傳 ask
   - `feat/x:main`、在 feat 分支上的 `HEAD:main`、`--all`：視同合併回 main，回傳 ask
   - `--force`、`-f`、`--force-with-lease`、`+refspec`、刪除遠端分支：exit 2 擋下
   - 指令裡碰到 `push-allowlist`（例如 `echo >>`、`Add-Content`）：回傳 ask
5. **同步改 CLAUDE.md 那邊的規則**：個人規則檔 的 git 段落改成依動作分層（commit、開分支自動；push 看清單；開 PR、合併回 main 先問）。只改機制不改規則文字的話，Claude 照規則還是會先問，分類器也會讀到舊規則。
6. **驗證**：讀回 JSON 確認格式和原設定都還在；直接餵測試資料給 hook（25 種情況）；用下面的指令確認 `hard_deny` 有被讀進去。
   ```bash
   claude auto-mode config
   ```
7. **開新對話**：新的權限規則和 hook 要在新對話才會完整生效。

要開放某個專案自動 push：在 `~/.claude/push-allowlist.txt` 加一行 repo 根目錄路徑（大小寫、斜線方向不拘）。

## 圖解

```mermaid
flowchart TD
  A[Claude 要執行一個工具] --> H{PreToolUse hook<br/>例如 custom-hook.py}
  H -- exit 2 --> X[擋下]
  H -- 回傳 ask 或不介入 --> D{符合 deny 規則？}
  D -- 是 --> X
  D -- 否 --> Q{符合 ask 規則<br/>或 hook 回傳 ask？}
  Q -- 是 --> P[跳確認視窗，等使用者決定]
  Q -- 否 --> W{符合 allow 規則？}
  W -- 是 --> R[執行]
  W -- 否 --> C{自動模式分類器<br/>hard_deny → soft_deny → allow}
  C -- 安全 --> R
  C -- 不安全 --> X
```

*圖說：* 一個工具呼叫在自動模式下的判斷順序。hook 最先跑，但它回傳的「放行」推翻不了 deny 和 ask；deny、ask 都在分類器之前；分類器只處理前面都沒決定的呼叫。圖是依兩份官方文件和這次的設定整理的簡化流程（例如 allow 規則在自動模式下，像 `Bash(*)` 這種過寬的規則會被暫停），細節以官方文件為準。

```mermaid
flowchart LR
  P[git push] --> F{force、+refspec<br/>或刪除遠端分支？}
  F -- 是 --> X[擋下 exit 2]
  F -- 否 --> M{推到 main，<br/>來源不是 main？}
  M -- 是 --> Q[ask]
  M -- 否 --> L{repo 在<br/>push-allowlist.txt？}
  L -- 否 --> Q
  L -- 是 --> A[不介入，交給自動模式]
```

*圖說：* `custom-hook.py` 對一個 `git push` 的判斷流程。看不懂的寫法、找不到 repo 也會走 ask，原則是「不確定就問」。

## 心得與注意事項

- **使用者層級的 ask 是全域鎖**：一開始草稿把 `git push` 放進使用者層級 ask，後來想依專案開放才發現行不通，因為下層的 allow 打不開。想要「預設詢問、個別開放」，就不能用 ask 規則，要用 hook 自己判斷。
- **允許清單要放在使用者資料夾，不能放在專案裡**：如果專案裡放個標記檔就能開權限，任何 clone 下來的 repo 都能替自己開。授權來源要在被授權的對象之外，跟 `autoMode` 不讀專案設定是同一個道理。
- **清單本身也要保護**：Claude 如果能自己改清單，「依專案開放」就形同沒限制。所以加了 `Edit(~/.claude/push-allowlist.txt)` 的 ask 規則；但 ask 規則管不到 `echo >>`、`Add-Content` 這類 shell 寫入，要靠 hook 補。
- **`custom-hook.py` 只看 refspec，不看「是不是目前分支」**（2026-11-07 用暫時 repo 測判斷函式）：只看 refspec 的檢查，會漏掉沒有寫冒號的推送；要另外判斷目前分支。
- **安裝 hook 的順序很重要**：Python 找不到腳本時，結束碼正好是 2，而 hook 回傳 2 代表「擋下」。如果設定先生效、腳本還沒放好，所有 Bash／PowerShell 指令都會被擋住。要先放好腳本，再寫入 hook 設定。
- **大小寫的坑**：hook 一開始用 `'push' not in command` 提早結束，結果 `Push-Allowlist.txt` 這種大寫寫法被直接放行；測試抓到後改成先轉小寫再比對。
- **Windows 路徑在規則裡要寫成 POSIX 形式**：`C:\<handoff-dir>` 寫成 `//c/<handoff-dir>`。在使用者設定裡寫 `/<handoff-dir>`（只有一個斜線），會被解讀成 `~/.claude/<handoff-dir>`。
- **`Read` 的 deny 會連帶擋住 Edit／Write 同一路徑**；不帶路徑的 `Read(.env)` 會比對專案裡任何深度的 `.env`。`!.env.example` 這種例外寫法要排在它排除的規則後面，而且只對相對路徑規則有效，`//**/.env` 這種絕對路徑規則排除不了。
- **PowerShell 規則會自動對應別名**：`PowerShell(Remove-Item *)` 也會擋 `rm`、`del`。
- **`git merge` 的 ask 會多問**：規則看不出目前在哪個分支，所以「把 main 同步進 feat 分支」也會被問。這次選擇接受偶爾多問，換取設定單純。
- **規則文字和機制要一起改**：只改 settings.json 不改 CLAUDE.md，Claude 照舊規則還是會先問；只改 CLAUDE.md 不改機制，就只是 AI 自律，沒有保證。
- 本筆記的 Mermaid 判斷流程是依官方文件整理的簡化版，細節（例如 allow 規則在自動模式下哪些會被暫停）以官方文件為準。
- **hook 攔的是「本機 Claude 要做的動作」，不是外部連入的請求**：`custom-hook.py`（2026-11-02）在動作執行前比對文字，直接碰 LINE API 網域或 LINE 憑證時改成詢問；正常流程不觸發——專案呼叫統一入口 `send.ps1` 時指令裡沒有那些字串，Windows 排程更是直接由 Windows 叫醒腳本、完全不經過 Claude Code，hook 根本碰不到。
- **要攔「寫程式」就不能只攔指令**：只匹配 Bash／PowerShell，Claude 可以先用 Write／Edit 寫一個含 `api.line.me` 的腳本再執行，指令裡反而沒有字串。所以 matcher 要加 `Write|Edit`，並限制只看程式檔副檔名，避免筆記（.md）提到網址也被攔。
- **只讀指令與例外要事先排除**：`grep api.line.me`、`git commit -m "…"` 這類只是提到字串的指令不該攔；在統一入口專案（`〈通知發送專案〉`）內的動作也不攔。用「逐段判斷第一個指令是不是只讀」處理，多行腳本（here-string）保守詢問。
- **比對文字不是絕對保證**：字串被拆開、用變數拼接就比對不到，是多一道防線，要搭配寫在 個人規則檔 的規則。
- 設計用 14 個案例測過（含攔與不攔、Write／Edit、多行腳本），並要登記進 `settings.json` 的 PreToolUse 才生效。
- **自動模式的分類器也會擋「沒被要求的對外動作」**（2026-11-02 實測）：我想用「會真的發出 LINE 訊息」的案例測格式檢查，被分類器以「未被要求的對外發送」擋下。這是對的：測試也不能順手發出真實訊息。做法是只測比對規則（不呼叫發送程式），或先問使用者「要不要發一則測試」，使用者說好才發、並說明會用掉額度。

## 原文對照

> "Rules are evaluated in order: deny, then ask, then allow."
> 規則依序比對：先 deny，再 ask，最後 allow。（Configure permissions）

> "An allow rule can't carve an exception out of a deny rule."
> allow 規則沒辦法替 deny 規則開例外。（Configure permissions）

> "Deny and explicit ask rules are evaluated before the classifier and still block or prompt."
> deny 和明確的 ask 規則在分類器之前判斷，照樣會擋下或詢問。（Configure auto mode）

## 相關筆記

- [Claude Code hook 結束碼與 Stop hook 實測](Claude-Code-hook-結束碼與-Stop-hook-實測.md)：exit code 約定與 Stop hook 實測
- [Claude Code 排程任務：指定模型與強度](Claude-Code-排程任務-指定模型與強度.md)：同樣是 `~/.claude/settings.json` 的設定（`modelSettings`），以及設定分層的檢查方式
- [Agent Harness：模型外面那層軟體會不會消失](../ai/Agent-Harness-模型外面那層軟體會不會消失.md)：「能碰什麼」是模型吃不掉的那層，這份筆記就是它的實際做法
- [Plugin、Hook、Skill 與 Connector 的差別](Plugin-Hook-Skill-與-Connector-的差別.md)：hook 可以直接寫在 settings.json，也可以包在 plugin 裡；SessionStart hook 的實例
- [Claude 指揮 Codex：用 codex exec 做唯讀派工](../ai/Claude-指揮-Codex-用-codex-exec-做唯讀派工.md)：同樣是用機制（沙箱、腳本）而不是提示詞限制 AI，用在 Claude 呼叫 Codex 的場合
- [Claude 桌面版 11 項更新：session 管理、Artifacts 與 Mods](Claude-桌面版-11-項更新-session-管理-Artifacts-與-Mods.md)：同一波桌面版更新（nested sessions、`/advisor` 等）
- [CLAUDE.md 的 @path 匯入：載入機制與限制](CLAUDE-md-的-path-匯入-載入機制與限制.md)
- [Claude 對話與 Code 的分工：記憶與權限為什麼不共用](Claude-對話與-Code-的分工-記憶與權限不共用.md)
- [LINE Messaging API 推播：Token、好友條件與官方帳號設定](../line/LINE-Messaging-API-推播-Token-好友條件與官方帳號設定.md)
- [Claude Code skill 停用與隱藏：skillOverrides 與 disable-model-invocation](Claude-Code-skill-停用與隱藏-skillOverrides-與-disable-model-invocation.md)：`Skill(名稱)` deny 規則可停用特定 skill；與 `skillOverrides` 的差別
- [把資料交給 AI 前：資料分級與外流四條路](../security/把資料交給-AI-前-資料分級與外流四條路.md)：資料送進 AI 前的分級與外流路徑

## 更新紀錄

- 2026-10-29：建立（來源：Claude 對話（標題未公開）、Claude Code 官方文件 Configure permissions 與 Configure auto mode）
- 2026-11-02：新增 line-gate hook 的設計心得（攔動作不攔連入請求、Write／Edit 也要攔、只讀例外、非絕對保證；來源：Claude Code 對話（標題未公開））
- 2026-11-02：新增「自動模式分類器會擋沒被要求的對外動作」（來源：Claude Code 對話（標題未公開））
- 2026-11-07：新增 `custom-hook.py` 只看 refspec、不看目前分支的實測（來源：AI 對話（標題未公開））
- 2026-11-23：新增檔案規則的涵蓋範圍：Edit 規則涵蓋 Write、Bash 重新導向與 `sed`／`tee` 會套用、程式自己開檔不受管（來源：官方 `permissions.md` 原文）
- 2026-11-23：相關筆記加上「skill 停用與隱藏」的連結（`Skill(名稱)` deny 規則）
- 2026-11-29：相關筆記加上〈把資料交給 AI 前：資料分級與外流四條路〉
