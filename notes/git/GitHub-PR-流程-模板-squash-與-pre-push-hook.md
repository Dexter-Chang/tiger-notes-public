---
title: GitHub PR 流程：模板、squash 與 pre-push hook
category: git
tags: [git, github, pull-request, squash, hook, ssh]
created: 2026-11-08
updated: 2026-11-26
sources:
  - type: web
    title: "About pull requests — GitHub Docs"
    url: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests
    date: 2026-11-08
  - type: web
    title: "About pull request merges — GitHub Docs"
    url: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges
    date: 2026-11-08
  - type: web
    title: "Creating a pull request template for your repository — GitHub Docs"
    url: https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template-for-your-repository
    date: 2026-11-08
  - type: web
    title: "GitHub's plans — GitHub Docs"
    url: https://docs.github.com/en/get-started/learning-about-github/githubs-plans
    date: 2026-11-08
  - type: web
    title: "githooks Documentation"
    url: https://git-scm.com/docs/githooks
    date: 2026-11-08
  - type: web
    title: "Pro Git 8.3 Git Hooks"
    url: https://git-scm.com/book/zh-tw/v2/Customizing-Git-Git-Hooks
    date: 2026-11-08
  - type: web
    title: "gitcli Documentation"
    url: https://git-scm.com/docs/gitcli
    date: 2026-11-26
related:
  - Git-核心觀念-快照與三種狀態.md
---

# GitHub PR 流程：模板、squash 與 pre-push hook

> **一句話摘要：** 一個人開發也能對自己開 PR，把「改動先經過審查再進 main」變成固定流程；免費的私人 repo 沒有分支保護，所以用本機 pre-push hook 防手滑，但它只是提醒，不是強制。

`#git` `#github` `#pull-request` `#squash` `#hook` `#ssh`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | About pull requests | 2026-11-08 | [GitHub Docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) |
| 網頁 | About pull request merges | 2026-11-08 | [GitHub Docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges) |
| 網頁 | Creating a pull request template | 2026-11-08 | [GitHub Docs](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template-for-your-repository) |
| 網頁 | GitHub's plans | 2026-11-08 | [GitHub Docs](https://docs.github.com/en/get-started/learning-about-github/githubs-plans) |
| 網頁 | githooks、git push 文件 | 2026-11-08 | [githooks](https://git-scm.com/docs/githooks)・[git push](https://git-scm.com/docs/git-push) |
| 網頁 | Pro Git 8.3 Git Hooks（頁面導覽是繁中，正文是英文） | 2026-11-08 | [Pro Git](https://git-scm.com/book/zh-tw/v2/Customizing-Git-Git-Hooks) |
| 網頁 | Pro Git 6.2 GitHub 參與一個專案（繁體中文） | 2026-11-08 | [Pro Git](https://git-scm.com/book/zh-tw/v2/GitHub-%E5%8F%83%E8%88%87%E4%B8%80%E5%80%8B%E5%B0%88%E6%A1%88) |
| 網頁 | gitcli（長選項縮寫規則） | 2026-11-26 | [git-scm](https://git-scm.com/docs/gitcli) |

另有 2 段私人 AI 對話作為來源，未公開。

> GitHub 官方文件沒有查到繁體中文版；`docs.github.com/zh` 是簡體中文（只確認了 About pull requests 這一頁）。

## 核心觀念

### 1. Pull Request（PR）與 Draft PR

- **PR** 是「我想把這個分支合併進另一個分支」的提案，合併前可以在上面討論和審查。
- **Draft PR** 是還沒做完的 PR，不能合併，要先標成 ready for review。適合 Session 還沒做完、下次要接著做的情況。
- 一個人開發也可以對自己開 PR，好處是每次改動都有一份可以回頭看的紀錄和審查點。

### 2. 兩種比較：`git diff main...分支` 和 `--ff-only` 合併

（補充，Git 的標準行為，非上述網頁內容）

- **`git diff main...分支`（三個點）**：比較「兩條線分開的那個點」和分支最新的 commit，所以只顯示**這個分支自己做的、已 commit 的改動**。main 後來又多了什麼，不會混進來。
- **`git merge --ff-only 分支`**：只有 main 還停在分支的起點時才成功，合併後 main 直接往前移，不產生新 commit。**只要開分支之後 main 上有任何新 commit，它就會失敗**，所以分支開著的期間，main 上不能 commit，包含進度紀錄。
- **只看單一檔案**：diff 很長時，在最後加 `-- 路徑`，例如 `git diff main...分支 -- lessons/L01-markdown-git/EXERCISE.md`。`--` 後面的東西都當成檔案路徑。

**實際合併一次的證據**（2026-11-08，Lab 的 v1.2 教材，由我親手操作）：

| 想確認的事 | 指令 | 看到的結果 |
|---|---|---|
| 合併前，能不能 fast-forward | `git merge-base --is-ancestor main 分支`（結束碼 0 代表可以） | 可以；`git merge-base main 分支` 也正好等於 main 的 `7c34836` |
| main 有沒有移到分支的 commit | `git log --oneline -3` | main 最新一筆就是分支上的 `2f802a8`，SHA 沒有變 |
| 真的是快轉 | `git reflog` | 出現 `merge docs/curriculum-v1.2: Fast-forward` |
| 沒有多出合併 commit | `git rev-list --merges --count 7c34836..HEAD` | `0` |

`git reflog` 記的是**本機 HEAD 每次移到哪裡**（切分支、commit、merge 都有一筆），只存在自己電腦上，不會被推到遠端。想知道「剛才到底做了什麼」時很好用。

### 3. PR 模板要先進預設分支才生效

- 模板檔放在 repo 根目錄、`docs/` 或 `.github/`，例如 `.github/pull_request_template.md`。
- 官方文件寫明：模板要**合併進預設分支**之後才能使用。
- 所以「新增模板」的那個 PR 本身不會自動帶出模板，說明欄要照同樣的欄位手動填；從下一個 PR 才開始自動帶入。

### 4. Squash merge

- Squash merge 把 PR 裡的多個 commit **壓成一個 commit** 放進基底分支，main 的歷史比較短；中間的 commit 不會以各別 commit 的形式留在 main。
- 官方文件提醒：squash 合併後**繼續用同一個分支**再開新 PR，可能把已經合併過的內容帶進來，造成反覆衝突。所以每個 PR 開新分支。

### 5. 免費私人 repo 沒有分支保護

- 官方方案頁把「私人 repo 的 protected branches」列在 GitHub Pro，GitHub Free 沒有列。頁面沒有提 rulesets，實際能設什麼以 Settings → Branches 的畫面為準。
- PR、squash merge、刪除分支在免費私人 repo 仍然可以用，只是**沒有機制擋住直接推到 main**。

### 6. pre-push hook 怎麼運作

hook 是 Git 在特定動作時自動執行的腳本，放在 `.git/hooks/`。`pre-push` 在 `git push` 真正傳資料之前執行：

- stdin 每個要推送的 ref 一行，四欄：`<本機 ref> <本機 sha> <遠端 ref> <遠端 sha>`。
- 遠端分支還不存在時，遠端 sha 是**全 0**。
- 刪除遠端分支時，本機 ref 是 `(delete)`，本機 sha 是全 0。
- hook 結束碼**非 0** 就中止這次推送，可以把原因寫到 stderr。
- `git push --no-verify` 會直接跳過這個 hook。
- `.git/hooks/` **不受版本控制**：不會進 diff、不會進 PR，clone 時也不會被複製。

所以 pre-push hook 的定位是**防手滑的提醒**，不是強制的權限控管。可以用 stdin 餵假資料來測它，不必真的推送。

**判斷不了就擋下（fail-closed）**：hook 要處理「判斷失敗」的情況。例如只靠比對指令輸出，指令本身出錯時輸出是空的，可能被誤認為「沒有違規」而放行。要先確認指令成功，失敗就擋下。

### 7. commit-msg hook，以及為什麼它擋不住 `--no-verify`

（2026-11-26，在 〈研究專案〉 放 commit 訊息格式檢查時整理）

- **commit-msg hook** 在 `git commit` 寫入 commit 之前執行，唯一的參數是「暫存訊息檔的路徑」，hook 讀那個檔來檢查；結束碼非 0 就中止這次 commit。
- **hook 讀到的可能是還沒清理的訊息**：用編輯器寫訊息時，檔案裡可能還有 `#` 開頭的說明行、`commit -v` 附在剪刀線（`>8`）下方的 diff，Windows 編輯器存的也可能是 CRLF。git 會在 hook 之後才把這些清掉，所以 hook 要自己略過，否則會誤擋。（AI 說法，依 git 的行為推論，未查到官方文件明寫；當次測試是直接用假訊息檔執行 hook，沒有用 git 實測編輯器流程）
- **`--no-verify` 的意思就是「不要執行 hook」**：`git commit --no-verify`（短寫 `-n`）會跳過 pre-commit 和 commit-msg hook，hook 根本沒被叫起來，所以不可能在 hook 裡面擋它。要擋只能在 hook 外面，例如 Claude Code 的 deny 規則；但 deny 只約束 Claude Code，人在終端機下的指令擋不到。
- **改掉 hook 資料夾也能繞過**：`core.hooksPath` 設定可以讓 git 改去別的資料夾找 hook，`.git/hooks/` 裡的就不會執行，等於另一種 `--no-verify`。
- **git 的長選項可以縮寫**：只要不會跟別的選項混淆，打前幾個字就行（[gitcli 文件](https://git-scm.com/docs/gitcli)）。所以 deny 規則若只比對完整的 `--no-verify`，`--no-veri` 這種縮寫就漏掉了；〈研究專案〉 改成比對 `--no-veri`。短選項也能合寫（`-an` 等於 `-a -n`），這種變形文字比對擋不完。
- **在 hook 裡用 `[A-Z]` 時加 `LC_ALL=C`**：某些語系設定下 `[A-Z]` 會連小寫字母也比對到；設成 C 語系就只代表 ASCII 大寫。（補充，非來源內容）
- **測 hook 不必真的 commit**：準備幾個假訊息檔，直接 `sh .git/hooks/commit-msg 假檔`，看結束碼和錯誤訊息。比用錯誤訊息實際 commit 安全：萬一 hook 沒跑，後者會真的產生一筆 commit。

### 8. 一台電腦兩個 GitHub 帳號：SSH 別名決定用哪把金鑰

- remote 裡的主機名稱不只是網址，它決定 SSH 用哪一段設定、哪一把金鑰。
- 這台電腦：`github.com` 走另一把金鑰，`github-main` 才走 Dexter-Chang 的金鑰。兩個名稱實際連的都是 github.com。
- 所以 Dexter-Chang 的 repo，remote 要寫 `git@github-main:Dexter-Chang/<repo>.git`。
- 檢查方法（不必讀設定檔或私鑰）：

  ```powershell
  ssh -G github-main   # 看 hostname、identityfile 這幾行
  ssh -T git@github-main   # 要回 Hi Dexter-Chang!
  ```

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| pull request（PR） | 合併申請 | 提議把某個分支合併進另一個分支，合併前可以討論和審查。 |
| Draft pull request | 草稿 PR | 還沒做完的 PR，不能合併，標成 ready for review 後才能合併。 |
| PR template | PR 說明模板 | 開 PR 時自動帶入說明欄的檔案；要先合併進預設分支才生效。 |
| squash merge | 壓縮合併 | 把 PR 的多個 commit 壓成一個放進基底分支。 |
| Protected branches | 分支保護 | 限制誰能推送或合併到某分支的設定；私人 repo 列在 GitHub Pro。 |
| pre-push hook | 推送前鉤子 | `git push` 傳資料前執行的本機腳本，結束碼非 0 就中止推送。 |
| commit-msg hook | 提交訊息鉤子 | `git commit` 寫入前執行的本機腳本，參數是訊息檔路徑，結束碼非 0 就中止 commit。 |
| `--no-verify`（`-n`） | 跳過 hook | 讓 git 不執行 pre-commit、commit-msg（push 時是 pre-push）hook；hook 本身擋不住它。 |
| `core.hooksPath` | hook 資料夾設定 | 指定 git 去哪個資料夾找 hook；改掉就不會執行 `.git/hooks/` 裡的 hook。 |
| fail-closed | 失敗時關閉 | 判斷不了就當成不允許；相反的 fail-open 是判斷不了就放行。 |
| `git diff main...branch` | 三點比較 | 比較兩條線分開的點和分支最新 commit，只看分支自己的已 commit 改動。 |
| `git merge --ff-only` | 只允許快轉合併 | 只有目標分支還停在起點時才合併，否則失敗，不產生合併 commit。 |
| fast-forward | 快轉 | 目標分支直接移到另一分支的最新 commit，不新增任何 commit，SHA 也不變。 |
| `git merge-base --is-ancestor` | 檢查是否為祖先 | 結束碼 0 代表前者是後者的祖先；可用來確認能否 fast-forward。 |
| `git reflog` | HEAD 移動紀錄 | 本機記錄 HEAD 每次移到哪裡，不會推到遠端。 |
| SSH alias（別名） | SSH 主機別名 | SSH 設定裡的主機名稱，對應一組連線設定和金鑰。 |

## 操作流程

一次 PR 的完整循環（網頁操作）：

1. `git switch -c <分支名>`，改檔、commit。
2. `git push -u origin <分支名>`。
3. 在 GitHub 網頁開 PR，填說明。
4. 審查（可用本機 `git diff main...<分支名>`）。
5. 依審查結果在**同一分支**新增 commit，再 push。
6. 網頁按 Squash and merge，再按 Delete branch。
7. 回到本機：`git switch main`、`git pull`、`git fetch --prune`，再處理本機分支。

## 圖解

```mermaid
flowchart LR
  A["本機分支<br/>commit"] -- "git push" --> B["GitHub 上的分支"]
  B -- "開 PR" --> C["審查"]
  C -- "要修改：同一分支再 commit、push" --> B
  C -- "通過" --> D["Squash and merge<br/>刪除遠端分支"]
  D -- "git pull" --> E["本機 main 更新"]
```

*圖說：* 改動先在分支上完成，推上 GitHub 後開 PR 審查，修改都留在同一分支，審查通過才用 squash 進 main，最後回本機同步。（依對話中的課程方案繪製。）

```mermaid
flowchart TD
  P["git push 目標是 main？"] -- "否" --> OK["放行"]
  P -- "是" --> Q{"能判斷這次推送的內容嗎？"}
  Q -- "判斷不了" --> X["擋下"]
  Q -- "可以" --> R{"全部在允許的範圍內？"}
  R -- "是" --> OK
  R -- "否" --> X
```

*圖說：* fail-closed 的判斷順序：先確認判斷本身成立，才看內容是否允許。（依 Lab 的 hook 行為規格簡化繪製。）

## 心得與注意事項

- **hook 是提醒，不是權限**：可以 `--no-verify`、只在本機有效、重新 clone 就沒了。和文件規則、Claude Code 的 deny 規則一樣，要清楚各自擋得住什麼。
- **hook 檔要用 LF**：`core.autocrlf` 管不到 `.git/hooks`，編輯器存成 CRLF 會讓 sh 執行失敗。
- **PR 流程最常見的小錯**：網頁合併 PR 後，本機沒 pull 就接著 commit、push。
- **方案要重新對照現況**（2026-11-08）：10/24 批准的方案寫 `git@github.com:`，到了動手時帳號設定已經變了，用 `ssh -G` 一查才發現這個位址會走舊帳號的金鑰。舊方案裡的環境事實，動手前要重新驗證。
- 本筆記刻意不寫「squash 後 `git branch -d` 為什麼會失敗」和 hook 的完整腳本，那是 Lab 的 L01-T08、T09 要自己做的練習。

## 相關筆記

- [Git 核心觀念：快照與三種狀態](Git-核心觀念-快照與三種狀態.md)：Git 的基礎模型、換行設定、`--show-origin`；來自同一系列的 Lab 課程

## 更新紀錄

- 2026-11-08：建立（來源：GitHub 官方文件、Git 官方文件、Claude 對話（標題未公開））
- 2026-11-08：第 2 節補實際 fast-forward 合併的證據、單一檔案 diff、`git reflog`，新增 3 個名詞（來源：同一對話，親手合併）
- 2026-11-26：新增第 7 節 commit-msg hook（訊息檔可能未清理、`--no-verify` 只能在 hook 外面擋、`core.hooksPath`、長選項縮寫、測 hook 的方法），原第 7 節 SSH 改為第 8 節，新增 3 個名詞（來源：Claude 對話（標題未公開）、gitcli 文件）
