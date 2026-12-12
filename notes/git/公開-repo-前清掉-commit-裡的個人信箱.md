---
title: 公開 repo 前清掉 commit 裡的個人信箱
category: git
tags: [git, github, 隱私, rebase, noreply]
created: 2026-12-08
updated: 2026-12-13
sources:
  - type: web
    title: "Setting your commit email address（GitHub Docs）"
    url: https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address
    date: 2026-12-08
related:
  - ../security/私人筆記公開前的去識別化-單向匯出-allowlist-與事後掃描.md
  - ../network/Cloudflare-Email-Routing-用網域設轉寄信箱.md
  - Git-核心觀念-快照與三種狀態.md
---

# 公開 repo 前清掉 commit 裡的個人信箱

> **一句話摘要：** 每個 commit 都記著作者與提交者的信箱，repo 公開後任何人都看得到；趁還沒 push，把舊 commit 的信箱改成 GitHub 的 noreply 信箱，改寫後要逐一比對內容沒變。

`#git` `#github` `#隱私` `#rebase`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 官方文件 | Setting your commit email address | 2026-12-08 | [GitHub Docs](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address) |

另有 2 段私人 AI 對話作為來源，未公開。

## 核心觀念

### 信箱藏在 commit 裡，不在檔案裡

掃描檔案內容找不到信箱，不代表安全：commit 的**作者（author）**和**提交者（committer）**欄位各存一個信箱，`git log` 就看得到。先用這行檢查整個歷史用過哪些信箱：

```bash
git log --all --format='%ae%n%ce' | sort -u
```

### noreply 信箱

GitHub 為每個帳號提供一個不會收信的信箱，格式是 `ID+使用者名稱@users.noreply.github.com`（帳號設定的 Emails 頁可以看到）。把 repo 的 `git config user.email` 設成它，之後的 commit 就不會帶出真實信箱。

### 改寫歷史什麼時候安全

改寫 commit 會讓它和之後所有 commit 的 SHA 都變掉。危險在於**別人手上有舊版本**：已經 push、別人 clone 過，兩邊歷史就對不起來，只能 force push。改寫前確認：

| 會出問題的情況 | 檢查指令 |
|---|---|
| 已經有 remote、push 過 | `git remote -v` |
| 有其他分支或 worktree 從舊 commit 分出去 | `git branch -a`、`git worktree list` |
| 有 tag、stash 指著舊 commit | `git tag`、`git stash list` |

全部沒有，就只是改自己電腦上的紀錄。最好的時機是**建 GitHub repo 之前**。

## 操作流程

1. 先備份整個 repo 成一個檔：
   ```bash
   git bundle create <暫存區>/before-rewrite.bundle --all
   ```
2. 記下每個 commit 的 tree（檔案內容的雜湊），改寫後用來比對：
   ```bash
   git log --format='%T %s' > trees-before.txt
   ```
3. 從第一個 commit 開始重放，只改信箱是舊信箱的那幾個，日期維持原樣：
   ```bash
   GIT_SEQUENCE_EDITOR=: git rebase --root --committer-date-is-author-date \
     --exec 'if [ "$(git log -1 --format=%ae)" = "舊信箱" ]; then GIT_COMMITTER_DATE="$(git log -1 --format=%aI)" git commit --amend --no-edit --no-verify --quiet --author="名字 <noreply 信箱>"; fi'
   ```
   `GIT_SEQUENCE_EDITOR=:` 讓 rebase 不開編輯器（這個環境不能用互動模式）；`--amend` 時的提交者信箱取自目前的 `user.email`，所以要先設好 noreply。
4. 比對：
   ```bash
   git log --format='%T %s' | diff - trees-before.txt && echo "內容相同"
   git log --all --format='%ae%n%ce' | sort -u
   ```

### 已經公開、有 merge commit 的 repo：改用 filter-branch

上面的 `rebase` 會把合併 commit（merge commit）攤平，歷史形狀就變了；也不會改 tag。repo 已經公開、裡面有 merge 或 tag 時，改用 `git filter-branch --env-filter`，只換信箱、保留結構：

```bash
git bundle create <暫存區>/before.bundle --all
git log main --tags --format='%T %aI %cI %s' > before.txt
NR="noreply 信箱" FILTER_BRANCH_SQUELCH_WARNING=1 git filter-branch -f --env-filter '
  case "$GIT_AUTHOR_EMAIL" in *@example.com) GIT_AUTHOR_EMAIL="$NR";; esac
  case "$GIT_COMMITTER_EMAIL" in *@example.com) GIT_COMMITTER_EMAIL="$NR";; esac
  export GIT_AUTHOR_EMAIL GIT_COMMITTER_EMAIL' --tag-name-filter cat -- main --tags
git log main --tags --format='%T %aI %cI %s' | diff - before.txt && echo "內容與日期相同"
```

- `--env-filter` 只改環境變數（名字、信箱、日期），檔案內容不動，所以 tree 會一樣；作者與提交日期也保留。
- `--tag-name-filter cat` 讓 tag 跟著指到改寫後的 commit。
- 舊的分支會留在 `refs/original/`，比對時用 `main --tags`，不要用 `--all`，不然會看到舊信箱。
- 已公開的 repo 要 force push：`git push --force-with-lease origin main`，tag 另外 `git push --force origin refs/tags/<tag>`。`--force-with-lease` 會先確認 GitHub 上的分支還是改寫前那一版，不一樣就拒絕，不會蓋掉別人推的東西。
- 推完用 `gh api "repos/<帳號>/<repo>/commits?per_page=100" --jq '.[].commit.author.email'` 從 GitHub 讀回確認。

## 實測紀錄（2026-12-08）

`ai-handoff-workflow-demo` 有 4 個 commit，前 2 個作者是個人 Gmail。照上面流程改寫後，4 個 commit 的 tree 與改寫前逐一相同，作者與提交者日期都維持原值，`git log --all` 只剩 noreply 信箱，再建公開 repo 並 push。

## 實測紀錄（2026-12-09）

5 個已經公開的 demo 與網站 repo（4～36 個 commit，其中 3 個有 merge commit、1 個有 tag）照上面的 filter-branch 做法改寫：每個 commit 的 tree、作者與提交日期都和改寫前相同，force push 後 GitHub 讀回只剩 noreply 與 `noreply@github.com`。

## 延伸：從私人 repo 公開部分內容（2026-12-13）

要公開的只是私人 repo 的一部分（例如知識庫的 `notes/`）時，不要直接幫原 repo 接 remote（歷史 commit 裡有不打算公開的資料夾），改用「單向匯出」到另一個獨立 repo，新 repo 一開始就把 `user.email` 設成 noreply。allowlist、替換規則與事後掃描、設定值去識別化、截圖清 EXIF、同步模式的完整做法見 [私人筆記公開前的去識別化：單向匯出、allowlist 與事後掃描](../security/私人筆記公開前的去識別化-單向匯出-allowlist-與事後掃描.md)。

## 心得與注意事項

- **信箱也會從網頁操作漏出來**：這次幾個 repo 裡的舊信箱，都來自在 GitHub 網頁上做的 commit（提交者是 `GitHub <noreply@github.com>`）。GitHub 帳號 Emails 設定的「Keep my email address private」打開時，網頁操作會改用 noreply；個人頁的 Public email 要先取消這個勾選才能選，所以**不建議公開信箱**，要聯絡方式另外放網站。（依 GitHub Docs「Setting your commit email address」）
- **網頁 commit 會失去 Verified 標章**：網頁上做的 commit 由 GitHub 代為簽章，改寫後簽章不再有效，GitHub 不再顯示 Verified。（補充，非來源內容）
- **force push 建議由本人執行**：AI 只準備指令，由人確認後自己跑。
- **改寫前的 bundle 要放長期位置**：放在暫存區可能被系統清掉。

- **只看檔案內容會漏掉**：當天掃過 repo 檔案沒有信箱，是檢查 commit 作者時才發現。公開前兩邊都要查。
- **舊 commit 還留在本機**：改寫後舊 commit 仍在 reflog 裡，但 push 只會送出目前分支看得到的 commit，不會傳上去。
- **改寫後 SHA 全變**：筆記、紀錄裡寫過的舊 SHA 要跟著更新或加註。
- （補充，非來源內容）GitHub 帳號的 Emails 設定裡有「Block command line pushes that expose my email」，打開後 push 含私人信箱的 commit 會被擋下，可以當最後一道防線。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| author／committer | 作者／提交者 | 每個 commit 各存一組名字、信箱、日期；rebase 會改提交者，不會改作者。 |
| noreply email | 不收信信箱 | GitHub 提供的 `ID+帳號@users.noreply.github.com`，用來隱藏真實信箱。 |
| git bundle | git 打包檔 | 把 repo 的 commit 與分支打成一個檔，可以當備份或從它 clone 回來。 |
| `git filter-branch` | 批次改寫歷史 | 對每個 commit 套用過濾指令重新產生；`--env-filter` 只改名字、信箱、日期。 |
| `--force-with-lease` | 有條件的強制推送 | 只有遠端分支仍是自己預期的那一版時才覆蓋，避免蓋掉別人的 commit。 |
| tree | 樹物件 | 一個 commit 的檔案內容快照；tree 雜湊相同代表檔案內容完全一樣。 |

## 相關筆記

- [Git 核心觀念：快照與三種狀態](Git-核心觀念-快照與三種狀態.md)：commit 是快照、沒有 remote 就推不出去
- [私人筆記公開前的去識別化：單向匯出、allowlist 與事後掃描](../security/私人筆記公開前的去識別化-單向匯出-allowlist-與事後掃描.md)：單向匯出公開部分內容的完整流程
- [Cloudflare Email Routing：用網域設轉寄信箱](../network/Cloudflare-Email-Routing-用網域設轉寄信箱.md)：不公開私人信箱，改用網域轉寄信箱當聯絡方式

## 更新紀錄

- 2026-12-08：建立（來源：Claude（標題未公開））
- 2026-12-09：新增已公開、有 merge commit 的 repo 改用 filter-branch 與 force push 的做法、5 個 repo 實測、Keep my email private 的影響（來源：Claude（標題未公開））
- 2026-12-13：新增「從私人 repo 公開部分內容」：單向匯出、allowlist、事後掃描、設定值也要去識別化；心得補佔位字被當成 HTML、截圖與內文同標準（來源：Claude Code（標題未公開））
- 2026-12-13：「從私人 repo 公開部分內容」縮成摘要，完整做法移到新筆記；佔位字與截圖兩條心得一併移過去（來源：Claude（標題未公開））
