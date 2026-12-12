---
title: Git 核心觀念：快照與三種狀態
category: git
tags: [git, 版本控制, snapshot, staging-area]
created: 2026-10-25
updated: 2026-12-08
sources:
  - type: web
    title: "Git - What is Git?（Pro Git 第 2 版 1.3 節）"
    url: https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F
    date: 2026-10-25
related:
  - ../engineering/repo-該合併還是分開-隔離邊界與核准鏈.md
  - ../engineering/文件型專案健檢-狀態漂移與單一事實來源.md
  - GitHub-PR-流程-模板-squash-與-pre-push-hook.md
  - 公開-repo-前清掉-commit-裡的個人信箱.md
---

# Git 核心觀念：快照與三種狀態

> **一句話摘要：** Git 把每次提交（commit）存成整個專案的**快照（snapshot）**，幾乎所有操作都在本機完成、所有資料都用雜湊值（hash）驗證；檔案會在「已修改 → 已暫存 → 已提交」三種狀態之間移動，對應工作目錄、暫存區、Git 目錄三個區域。

`#git` `#版本控制` `#snapshot` `#staging-area`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | Git - What is Git?（Pro Git 第 2 版，1.3 Getting Started） | 2026-10-25 | [原始網址](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F) |

另有 7 段私人 AI 對話作為來源，未公開。

> 本筆記的三張圖取自 Pro Git 一書（Scott Chacon、Ben Straub 著），該書以 CC BY-NC-SA 3.0 授權公開。

## 核心觀念

學 Git 之前，最好先把對其他版本控制系統（VCS，例如 CVS、Subversion、Perforce）的印象放下。Git 的指令看起來差不多，但**儲存和看待資料的方式完全不同**，搞懂這點之後用起來比較不會混淆。

### 1. 存的是快照，不是差異

- **多數舊式 VCS 是「差異式」（delta-based）**：每個檔案存一份原始版本，之後只記錄每次改了哪裡（差異，delta）。要還原某個版本，得從原始檔一路套用差異。
- **Git 存的是「快照」**：每次提交時，Git 把當下**所有檔案的樣子**拍一張照存起來，並記住這張快照的參照。
- 為了省空間，**沒改過的檔案不會再存一份**，只留一個連結指向上一個版本裡完全相同的那份檔案。
- 所以 Git 比較像一個「迷你檔案系統」，資料是**一連串的快照**。

### 2. 幾乎所有操作都在本機

- 整個專案歷史都存在你自己電腦上，**看歷史紀錄、比對舊版本都不用連到伺服器**，所以幾乎是瞬間完成。
- 沒網路、沒連 VPN 也能照常工作、照常提交，等有網路再上傳（push）。
- 對比：Perforce 沒連伺服器幾乎什麼都不能做；Subversion、CVS 離線時可以改檔案，但**不能提交**。

### 3. 資料完整性有保障

- Git 存任何東西之前都會先算一個**校驗碼（checksum）**，之後就用這個校驗碼來稱呼它。
- 用的是 **SHA-1 雜湊**：40 個十六進位字元組成的字串，例如：
  ```
  24b9da6552252987aa493b52f8696cd6d3b00373
  ```
- Git 資料庫裡的東西是**依內容的雜湊值存放，不是依檔名**。
- 結果：任何檔案或資料夾被改動、傳輸中毀損，Git 都一定會發現。這些雜湊值在 Git 裡到處都看得到。

### 4. Git 通常只會「新增」資料

- 幾乎所有 Git 操作都是**往資料庫裡加東西**，很難讓它做出無法復原或刪除資料的事。
- **已經提交（commit）的快照很難弄丟**，尤其是有定期推送（push）到另一個儲存庫時。
- 但**還沒提交的修改**一樣可能弄丟或改壞。
- 如何救回資料，原書在後面的「Undoing Things」章節介紹。

### 5. 三種狀態與三個區域（最重要）

檔案在 Git 裡有三種狀態：

| 狀態 | 意思 |
|---|---|
| **已修改（modified）** | 檔案改了，但還沒提交進資料庫。 |
| **已暫存（staged）** | 把某個已修改檔案的「目前版本」標記起來，要放進下一次提交。 |
| **已提交（committed）** | 資料已經安全存進本機資料庫。 |

對應到 Git 專案的三個區域：

| 區域 | 說明 |
|---|---|
| **工作目錄（working tree）** | 從資料庫取出（checkout）的某一個版本，放在磁碟上讓你使用、修改。 |
| **暫存區（staging area，又叫 index）** | 一個檔案，通常放在 Git 目錄裡，記錄「下一次提交要放哪些內容」。 |
| **Git 目錄（`.git` 資料夾）** | 存放專案的中繼資料和物件資料庫，是 Git 最重要的部分；**複製（clone）儲存庫時複製的就是它**。 |

判斷檔案狀態的方法：

- 某個版本已經在 Git 目錄裡 → **已提交**
- 改過、而且已經加進暫存區 → **已暫存**
- 從上次取出後改過、但還沒暫存 → **已修改**

### 6. commit 不等於上傳：沒有 remote 就推不出去

（來自 Claude 對話（標題未公開））

- `git init` 只在本機建立 `.git`，**不會連到任何伺服器**。之後的 commit 全部存在自己電腦上。
- 要上傳，得先用 `git remote add` 設定遠端（例如 GitHub 的網址），再 `git push`。沒有 remote，`git push` 根本不知道要推去哪裡。
- 檢查方法：`git remote -v` 沒有任何輸出，就代表這個 repo 沒有遠端。
- 實例：`C:\Projects\<project>` 放了含不公開資料的研究壓縮檔，仍然可以 commit 進 git，因為它只在本機、沒有 remote；README 也寫明「不得 push」。哪天要接 GitHub，先想清楚裡面有沒有不能公開的檔案，**一旦推上去就很難徹底收回**。

### 7. 「LF will be replaced by CRLF」警告是什麼

（來自 Claude 對話（標題未公開），2026-10-29 在〈研究專案〉實測）

commit 時出現：

```
warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it
```

- **換行字元有兩種**：Linux／macOS 用 LF（`\n`），Windows 傳統上用 CRLF（`\r\n`）。
- **`core.autocrlf=true`**（Windows 版 Git 安裝時的預設，寫在 `C:/Program Files/Git/etc/gitconfig`）會讓 Git 做兩件事：
  - 存進 repo（index）時一律轉成 LF；
  - 取出到工作目錄（checkout）時轉成 CRLF。
- 警告的意思是：「你這個檔案現在是 LF，**下次 Git 取出它時會改成 CRLF**」。內容沒變，只有換行字元會變，**不是錯誤**，不用處理。
- **二進位檔不受影響**：Git 判斷是二進位檔（例如 ZIP、圖片）就不做換行轉換，原封不動存。所以 ZIP 的 SHA-256 不會因為 git 而改變。
- 實測結果（`git ls-files --eol`）：

  ```
  i/lf    w/lf    attr/    README.md
  i/-text w/-text attr/    sources/archive.zip
  ```

  `i/` 是 repo 裡存的、`w/` 是工作目錄裡的：README 兩邊都是 LF；ZIP 標 `-text`，代表被當成二進位檔，不轉換。`git show --numstat` 對 ZIP 顯示 `-  -`（不算行數），也是二進位的意思。
- 查自己的設定：`git config --show-origin core.autocrlf`，會同時告訴你值和寫在哪個設定檔。
- **同一個 repo 的工作目錄可以混用兩種換行**（2026-11-08 在 `〈學習專案〉` 查到）：`i/lf w/crlf` 24 個、`i/lf w/lf` 32 個。repo 裡存的全是 LF，只有工作目錄不同。依 `autocrlf=true` 的轉換規則，比較時 CRLF 會轉回 LF，所以換行不同不會讓 `git diff` 出現整份變更（這點是推論，沒有另外實測把換行改掉的情況）。要確認修改有沒有動到換行，看 `git ls-files --eol` 的 `w/` 欄前後是否一致。
- **用 SHA-256 認定版本的檔案，要叫 Git 不要轉換**（2026-11-17 規劃一個腳本 repo 時想到）：換行從 CRLF 變 LF，內容「看起來」一樣，但每個位元組的雜湊完全不同。有些流程用 SHA-256 認定核准的腳本版本，所以腳本的 repo 要在 `.gitattributes` 寫 `*.ps1 -text`（以及 `.cmd`、`.json` 等），讓 Git 原樣存取，取出的檔案雜湊才會等於核准值。`-text` 只是不轉換，`git diff` 照樣看得到差異。
  - 實測（`C:\Projects\<project>`，`.gitattributes` 只寫一行 `* -text`）：`git ls-files --eol` 顯示 CRLF 檔是 `i/crlf w/crlf`（repo 裡也原樣存 CRLF），`git cat-file blob v1.2.1:src/script.ps1 | sha256sum` 等於核准的 SHA-256。
  - 要比對「某個檔案」和「某個 tag 裡的版本」是否位元組相同，用 `git hash-object --no-filters <檔案>` 對 `git rev-parse <tag>:<路徑>`：`--no-filters` 讓 Git 不套用任何轉換，直接算原始位元組的 blob 編號。
  - 補回歷史：把舊版備份依序放進同一個路徑 commit，用環境變數 `GIT_AUTHOR_DATE` 設成當時的時間、每版打 tag，之後 `git diff v1.2.0 v1.2.1` 就能看每一版改了什麼。committer 日期維持實際 commit 的時間，看得出是事後補的。

```mermaid
flowchart LR
  W1["工作目錄<br/>README.md（LF 或 CRLF）"] -- "git add（轉成 LF）" --> I["repo／index<br/>一律存 LF"]
  I -- "checkout（轉成 CRLF）" --> W2["工作目錄<br/>README.md（CRLF）"]
  Z["ZIP（二進位）"] -- "不轉換，原樣存取" --> I
```

*圖說：* `core.autocrlf=true` 時，文字檔進 repo 轉成 LF、取出時轉成 CRLF；ZIP 這類二進位檔兩個方向都不轉換。（依對話說明與實測結果繪製。）

### 8. `.gitignore` 的黑名單與白名單寫法

（來自 Claude 對話（標題未公開），2026-11-04 實際操作）

`.gitignore` 列出「git 不要管」的檔案。一般寫法是**黑名單**：預設全部納入，只把不要的列進去。但 `.gitignore` 也支援**白名單**：先全部忽略，再逐一放行。這是 git 內建功能，不用額外安裝或設定。

```
/*          ← 忽略根目錄下所有東西
!CLAUDE.md  ← 開頭的 ! 代表「例外：這個不要忽略」
!hooks/     ← 放行整個資料夾
skills/synced/   ← 放行後的資料夾裡，個別子資料夾仍可再忽略
```

- **後面的規則蓋掉前面的**，所以一定是先寫 `/*`，再寫 `!` 例外。
- **要放行資料夾裡的檔案，資料夾本身要先放行**（`!hooks/`）。git 不會進入被忽略的資料夾，裡面的 `!檔名` 不會生效。
- 查某個檔案被哪一條規則擋住：`git check-ignore -v 檔名`。

兩種寫法的取捨：

| | 黑名單（一般做法） | 白名單 |
|---|---|---|
| 預設 | 全部納入 | 全部不納入 |
| 新檔案 | 自動進版控 | 不會進，要手動放行 |
| 忘記設定的後果 | 可能把憑證、暫存檔 commit 進去 | 只是漏管控，不會洩漏 |
| 適合 | 專案程式碼（檔案多又常新增） | 放滿雜物的資料夾 |

```mermaid
flowchart TD
  F["新增一個檔案"] --> Q{"採用哪種寫法？"}
  Q -- "黑名單" --> B1{"有列進 .gitignore？"}
  B1 -- "有" --> N1["不納入"]
  B1 -- "忘了列" --> R1["被納入，可能洩漏憑證"]
  Q -- "白名單" --> B2{"有用 ! 放行？"}
  B2 -- "有" --> Y2["納入版控"]
  B2 -- "忘了放行" --> R2["不納入，只是漏管控，之後補一行即可"]
```

*圖說：* 「忘記設定」時兩種寫法的結果不同：黑名單會多管（風險是洩漏），白名單會少管（風險只是漏掉備份）。（依對話說明繪製。）

實例：`C:\Users\<user>\.claude` 裡有 `.credentials.json` 和約 240 MB 的對話紀錄，所以改用白名單，只放行 `CLAUDE.md`、`settings.json`、`hooks/`、`skills/`（其中 `skills/synced/` 是帳號同步來的，再忽略）。一般專案檔案多又常新增，用黑名單比較省事。

**`*` 放在哪裡，意思就不同**（來自實作課程）：`*` 代表「這個位置可以是任何字」。

| 規則 | 符合的檔名 | 不符合 |
|---|---|---|
| `.env` | 名稱剛好是 `.env`（任何子目錄都算） | `.env.local` |
| `.env.*` | 以 `.env.` **開頭**：`.env.local`、`.env.production` | `.env` |
| `*.pyc` | 以 `.pyc` **結尾**：`main.pyc` | — |

`.gitignore` 只擋「還沒被追蹤」的檔案；已經 commit 過的檔案，事後加進 ignore 也不會從歷史消失。被忽略的東西通常是**秘密**（`.env`、`secrets/`）或**能重新產生的東西**（`.venv/`、`__pycache__/`）。查目前有哪些檔案被忽略：`git status --short --ignored`，開頭是 `!!` 的就是。

### 9. Git 設定的三個層級與 `--show-origin`

（來自實作課程，2026-11-08 在 `〈學習專案〉` 實作）

Git 設定分三層，**越下面優先**：

| 層級 | 參數 | 範圍 | 存放位置（這台電腦） |
|---|---|---|---|
| system | `--system` | 整台電腦 | `C:/Program Files/Git/etc/gitconfig`（安裝 Git 時寫入） |
| global | `--global` | 目前的 Windows 帳號 | `C:/Users/<user>/.gitconfig` |
| local | 不加參數，在 repo 裡執行 | 單一 repo | `.git/config` |

查某個設定的值**和它來自哪一層**：

```powershell
git config --show-origin --get init.defaultBranch
```

輸出有兩欄，第一欄是來源檔、第二欄是值：

```text
file:C:/Program Files/Git/etc/gitconfig	master
```

**實際踩到的坑：** system 層級的 `init.defaultBranch=master`，直接 `git init` 會建出 `master` 分支，但課程流程用 `main`。解法是**只在這次 init 指定分支名稱**，不必改任何設定檔：

```powershell
git init -b main     # -b 的完整寫法是 --initial-branch
```

驗證：`git symbolic-ref HEAD` 輸出 `refs/heads/main`，或 `git status` 第一行是 `On branch main`。

```mermaid
flowchart TD
  S["system<br/>C:/Program Files/Git/etc/gitconfig"] --> G["global<br/>~/.gitconfig"] --> L["local<br/>.git/config"]
  L --> R["實際生效的值<br/>（同一項目以最下層為準）"]
```

*圖說：* 同一個設定項目在多層都有值時，越靠近 repo 的那層會蓋過上面的。（依課程說明繪製。）

### 10. 用 GitHub noreply 地址，不讓個人信箱進 commit 歷史

（來自實作課程）

- 每個 commit 都會**永久**記下作者的 `user.email`。repo 推上 GitHub 之後，看得到 repo 的人就看得到這個信箱。
- GitHub 提供一個專屬的 **noreply 地址**，格式是 `數字+帳號@users.noreply.github.com`，可以取代真實信箱，而且本來就設計成可以公開。
- 一定要在**第一個 commit 之前**設定好；已經寫進歷史的信箱很難改掉。

操作步驟：

1. GitHub（確認登入的是要用的那個帳號）→ Settings → Emails。
2. 勾選「Keep my email addresses private」，它的說明文字裡就有 noreply 地址。
3. 「Block command line pushes that expose my email」可以不勾（勾了會擋下其他還在用真實信箱的專案的 push）。
4. 在 repo 裡只設 local 層級，**不加 `--global`**，其他專案不受影響：

   ```powershell
   git config user.email "<你的 noreply 地址>"
   git config --show-origin user.email   # 第一欄要是 file:.git/config
   ```

5. commit 之後用 `git show --stat` 確認 `Author:` 那一行是 noreply 地址。

**踩過的坑：** 第一次回報「設好了」，但 `--show-origin` 查到的來源仍是 `~/.gitconfig`，代表命令沒有在 repo 裡成功執行。**一定要用 `--show-origin` 驗證來源，不能只看值。**

### 11. 讀懂 `git status`

（來自實作課程）

`git status` 只列出「和上一個快照不同的東西」，並依狀態分組在三個標題下：

| 標題 | 意思 | 例子 |
|---|---|---|
| `Changes to be committed` | 已在 index，下一個 commit 會寫進去 | 剛 `git add` 的新檔案 |
| `Changes not staged for commit` | 已追蹤的檔案被改了，但還沒 add | 修改過的 `goal.txt` |
| `Untracked files` | Git 還沒追蹤的檔案 | 剛建立、從沒 add 過的檔案 |

- 已追蹤又**沒有變動**的檔案，`git status` 不會列出來。所以 commit 之後，剛才那個檔案就從清單消失了。
- 每個標題下的括號是 Git 給的提示命令，例如怎麼 unstage。**這行提示只會出現在那個標題底下**：沒有東西被 stage 時，就沒有 `Changes to be committed`，也就看不到 unstage 的提示。
- unstage 的提示命令**會變**：還沒有任何 commit 時，Git 建議 `git rm --cached <file>`；有 commit 之後改成建議 `git restore --staged <file>`。
- 資料夾裡全部都是 untracked 檔案時，Git 會把它縮成一行（例如 `docs/`）；只要裡面有一個已追蹤的檔案，就會往下展開顯示。
- `nothing added to commit but untracked files present` 代表 index 是空的，現在 commit 不會有任何東西。

**短格式** `git status --short` 用兩欄字母表示狀態：

| 顯示 | 第 1 欄（index） | 第 2 欄（working tree） | 意思 |
|---|---|---|---|
| `?? file` | — | — | untracked |
| `A  file` | A（新增） | 空白 | 新檔案已 stage |
| ` M file` | 空白 | M | 改了但還沒 stage |
| `M  file` | M | 空白 | 改動已 stage |

一個檔案從頭到尾的狀態變化：

```mermaid
flowchart LR
  U["untracked"] -- "git add" --> S["staged<br/>Changes to be committed"]
  S -- "git commit" --> C["tracked、未修改<br/>（status 不列出）"]
  C -- "編輯檔案" --> M["modified, not staged<br/>Changes not staged for commit"]
  M -- "git add" --> S
  S -- "git restore --staged" --> M
```

*圖說：* 「tracked（已追蹤）」不是 `git status` 的標題，而是一個大範圍：檔案只要 commit 過就是 tracked，之後可能是未修改、modified 或 staged。（依課程實作繪製；`git restore --staged` 那條是取消 stage 的路徑。）

**「全部 stage，只排除一個檔案」的做法：**

```powershell
git add .                                          # . 代表目前目錄底下全部
git restore --staged progress/environment-check.md # 只把這個檔案拿出 index，磁碟內容不動
```

`git log --oneline` 則是一行一個 commit，**最新的在最上面**，前面的英數字串是 commit 編號的縮寫。

### 12. `git diff` 與 `git diff --staged`：比較的是哪兩個區域

（來自實作課程）

```text
          git diff --staged            git diff
HEAD（最新 commit） ←———→ index（stage） ←———→ working tree（磁碟）
```

- **`git diff`**：working tree 和 index 的差異，也就是「改了但還沒 add」的內容。
- **`git diff --staged`**：index 和最新 commit 的差異，也就是「已經 add、下一次 commit 會寫進去」的內容。
- 所以 `git add` 之後，`git diff` 會變成**沒有輸出**，同一份變更改在 `git diff --staged` 裡出現。內容完全一樣，只是換了一個區域。
- 反過來說：**`git commit` 只會存 index 裡的東西。**改了檔案沒有 add 就 commit，快照裡仍是舊內容，改動還留在 working tree。

實際輸出（把一行目標改長）：

```text
diff --git a/lessons/L00-environment/work/goal.txt b/lessons/L00-environment/work/goal.txt
index e89c6f4..beb103a 100644
--- a/lessons/L00-environment/work/goal.txt
+++ b/lessons/L00-environment/work/goal.txt
@@ -1 +1 @@
-我要真正的能了解整個git流程
\ No newline at end of file
+我要真正的能了解整個git流程還要實際操作過指令
\ No newline at end of file
```

| 片段 | 意思 |
|---|---|
| `--- a/…` ／ `+++ b/…` | `a` 是比較的舊方，`b` 是新方 |
| `@@ -1 +1 @@` | 舊版第 1 行換成新版第 1 行 |
| `-` 開頭／`+` 開頭 | 刪掉的行／加入的行。Git 以「行」為單位比較：一行裡改一個字，也會顯示成刪一整行、加一整行 |
| `\ No newline at end of file` | 那一版的檔案結尾沒有換行。新舊兩版都出現，代表結尾格式沒變 |

```mermaid
sequenceDiagram
  participant H as HEAD（最新 commit）
  participant I as index
  participant W as working tree
  Note over W: 編輯 goal.txt
  Note over I,W: git diff 有輸出（W 與 I 不同）
  W->>I: git add
  Note over I,W: git diff 無輸出
  Note over H,I: git diff --staged 有輸出（I 與 H 不同）
  I->>H: git commit
  Note over H,W: 兩種 diff 都無輸出
```

*圖說：* 同一份變更隨著 `git add`、`git commit` 從右邊移到左邊，所以有輸出的 diff 指令也跟著換。（依課程實作繪製。）

### 13. 把「已經存在的大型專案」納入 git：先盤點、再寫忽略規則、最後驗證

（來自 Claude 對話（標題未公開），2026-11-17 實際操作：`C:\Projects\<project>`，約 2.4 萬個檔案、其中 1,136 個設成 Windows 唯讀）

新專案從零開始 `git init` 很簡單；**已經有內容的專案**不能直接 `git init` 再 `git add -A`，因為 `git add -A` 會把資料夾裡**所有沒被忽略的東西**都收進去，包含你沒注意到的巨檔。順序是：

1. **盤點**：每個頂層資料夾有多少檔、多大；有沒有疑似祕密的檔名（`.env`、`.key`、`.pem`、含 `credential`／`token` 的檔名）；有沒有超過 20 MB 的單檔。
   ```powershell
   Get-ChildItem -Force | ForEach-Object { <# 對每個資料夾加總 Length #> }
   Get-ChildItem -Recurse -Force -File | Where-Object { $_.Name -match '^\.env|\.key$|\.pem$' -or $_.Length -gt 20MB }
   ```
   檔名含 `token` 的結果大多是程式庫裡的 `tokenizer.py` 這類誤判，要人工看過，不能直接當祕密也不能直接略過。
2. **分類決定進不進版控**：

   | 類型 | 例子（本次） | 處理 |
   |---|---|---|
   | 祕密 | `.env`、`secrets/` | 忽略（本次沒有實際的祕密檔，但規則先寫好） |
   | 可重建的環境 | `.venv-transcription/`（294 MB）、pip 快取 | 忽略 |
   | 可重新下載的大檔 | `models/`（3.4 GB 模型權重） | 忽略 |
   | 巨大的原始素材 | `videos/`（1.45 GB） | 忽略（這是取捨，見下方） |
   | 有 manifest／雜湊登錄的證據檔 | `evidence/`、`metadata/` | **一定要進**，而且位元組不能變 |
3. **寫 `.gitignore` 與 `.gitattributes`**，再 `git add -A`。
4. **commit 前先驗證**（見下方），確認沒有收進不該收的、也沒漏掉該收的。

**忽略規則不能直接套模板**：`__pycache__/`、`*.pyc` 是常見的忽略項目，但這個專案的凍結證據 manifest 裡**登錄了 `.pyc` 檔**（`evidence/…/manifest.json` 等），其中 2 個還是唯讀的凍結檔。若照模板忽略，版控裡的檔案集合就和 manifest 對不上。做法是先用 `git status --short --ignored` 看被忽略的有哪些，再用 `git ls-files -o -i --exclude-standard` 列出被規則擋住的檔案、拿去和 manifest 比對（`Select-String` 搜 `pyc`）；有登錄的就把那條忽略規則拿掉，只忽略 `.venv*/` 這種明確不屬於證據的路徑。代價是之後在這個專案裡執行 Python 產生的新 `__pycache__` 會顯示成 untracked，要自己留意，這是刻意選擇的（補充：這個取捨是依本專案的 manifest 決定的，別的專案不一定需要）。

**`.gitattributes` 用 `* -text`**：換行轉換會改變位元組，雜湊就對不上（第 7 節）。本專案的 `evidence/` 以 SHA-256 認定凍結檔，所以整個 repo 一律不轉換。另外在這個 repo 的 local 層設了 `core.autocrlf=false`、`core.safecrlf=false`（不再為換行發警告）、`core.longpaths=true`（Windows 路徑超過 260 字元時 git 才不會失敗）、`core.quotepath=false`（`測試紀錄` 這類中文路徑才不會被顯示成 `\346\270...` 的跳脫碼）。（補充：`-text` 本身已經足以讓 git 不轉換，`autocrlf=false` 是雙重保險，沒有另外實測兩者缺一時的差異。）

**驗證清單**（commit 前後各做一次，不要只相信 `git add` 沒報錯）：

| 要確認什麼 | 指令 |
|---|---|
| 哪些被忽略（開頭 `!!`） | `git status --short --ignored` |
| 實際收進幾個檔 | `git diff --cached --name-only` 再計數（本次 4,048） |
| 有沒有祕密類檔名被收進去 | 對上面的清單用 `Select-String` 搜 `\.env`、`\.key$`、`credentials` |
| commit 後工作區是否乾淨 | `git status --short` 無輸出 |
| 位元組有沒有被 git 動過 | 用 `git show HEAD:<路徑>` 取出 blob，與工作目錄的檔案各算 SHA-256 比對 |

位元組比對實測：一個凍結的 ZIP 與一個 CRLF 的 Markdown，從 commit 取出後的 SHA-256 都和工作目錄的檔案一致。這證明至少這兩種（二進位、CRLF 文字）沒被改；只抽驗了這兩個，不是全部 4,048 個。

**其他實測發現**：
- **唯讀屬性不擋 `git add`**：`git add` 只讀取檔案，所以 1,136 個唯讀的凍結檔都能正常 commit。反過來，之後若用 git 還原（`checkout`／`restore`）覆寫這些唯讀檔，可能會被 Windows 拒絕（推論，沒有實測）；而且凍結檔本來就不該被覆寫。
- **`.git` 約 345 MB，比被納管的內容小很多**：被納管的內容粗估約 1.2 GB（`evidence` 521 MB＋`metadata` 554 MB＋`outputs` 約 76 MB 等，是目錄大小加總，不是精確值）。推測是文字檔被壓縮、相同內容的檔案只存一份（物件依內容雜湊存放，第 3 節）；沒有實際驗證是哪一個因素貢獻多少。
- **大檔要不要進版控是取捨**：影片已是壓縮格式，git 壓不小，進版控會讓 `.git` 多約 1.4 GB 且每次 clone 都得帶著。若只是想確保影片沒被改過，可以改成只記錄雜湊清單（補充，非對話內容）；若之後想追蹤，把 `.gitignore` 的 `videos/` 拿掉再 commit 一次即可。
- **被忽略的東西不在版控裡，換電腦要自己重建**：`.venv`、`models/` 都不會跟著 repo 走，要在別處重新安裝與下載。

```mermaid
flowchart TD
  A["既有專案資料夾"] --> B["盤點：大小、疑似祕密、巨檔"]
  B --> C{"這類檔案要進版控嗎？"}
  C -- "祕密／可重建／可重新下載／巨檔" --> D["寫進 .gitignore"]
  C -- "有 manifest 登錄的證據" --> E["不忽略，.gitattributes 設 -text"]
  D --> F["git add -A"]
  E --> F
  F --> G["驗證：--ignored 清單、檔案數、祕密檔名、雜湊比對"]
  G --> H["git commit"]
```

*圖說：* 納管既有專案的順序：先盤點再分類，分類結果分成「寫進忽略清單」與「必須原樣納管」兩條路，兩條合流後暫存，驗證通過才 commit。（依本次對話實作過程繪製。）

### 14. 納管之後才出現的風險：git 會覆寫唯讀檔、資料進了歷史、空資料夾不見

第 13 節講「怎麼安全地收進去」。收進去之後，專案多了一個新的工具（git），它本身也會帶來原本沒有的風險。以下是 〈研究專案〉 納管當天做全專案掃描時整理出來的（2026-11-17）。

**（1）唯讀屬性擋得住腳本，擋不住 git**

〈研究專案〉 把 1,136 個凍結檔設成 Windows 唯讀屬性，用來擋腳本誤寫。在專案外用兩個假檔案建測試 repo 實測（git 2.53.0.windows.1），結果：

| 操作 | 對唯讀檔的結果 |
|---|---|
| shell 直接寫入（`>` 重導向） | 被擋，`Permission denied`，內容不變 |
| `git checkout <分支>` | 成功覆寫；唯讀屬性消失；修改時間變成當下 |
| `git reset --hard` | 成功；唯讀屬性消失 |
| `git checkout <分支> -- <檔>` | 成功覆寫；唯讀屬性消失 |
| `git restore` | 成功覆寫；唯讀屬性消失 |
| `git clean -fd` | 成功**刪除**唯讀的未追蹤檔 |

- 原因：唯讀屬性是「防呆」，不是「存取控制」。它讓一般的「開檔寫入」失敗，但 git 重寫檔案的做法是**先拿掉屬性、刪掉舊檔、再建新檔**，所以不受影響，而且全程沒有任何警告。
- 新建出來的檔案不帶唯讀屬性，修改時間（mtime）是當下。內容如果回到 commit 的版本，SHA-256 還是相符；但「用修改時間判斷檔案有沒有被動過」的檢查會失敗。
- 所以**從 git 還原或 clone 出來的副本，和原本的資料夾不完全等價**：位元組一樣，屬性和時間不一樣。
- 對策：
  - 在專案規則裡明列這個 repo 只能用哪些 git 指令。不會動工作區的：`add`、`commit`、`status`、`diff`、`log`、`show`、`fsck`、`bundle`。會重寫或刪除工作區檔案的：`checkout`、`restore`、`reset --hard`、`stash`、`clean`、`rebase`、`merge`、切換分支。
  - 維持單一分支，不開功能分支（切分支就會重寫檔案）。
  - 真的要從 git 還原時，還原後重設唯讀屬性、重驗 Hash，並另外記錄修改時間已經改變。

**（2）受限資料一旦 commit，就跟著整個 repo 走**

- 「角色隔離」（某些角色不能看受限資料）原本靠「不把那些檔案交給對方」做到。全部 commit 進同一個 repo 後，只要把 repo push 出去或 clone 給別人，對方就拿到全部，連歷史版本也在內。
- 放進 git 歷史的內容很難真的移除（要改寫歷史，所有 commit SHA 都會變）。
- 對策：含受限資料的 repo 明訂**永不設 remote**；要給別人材料時，從核准的清單逐檔挑出，不要給整個資料夾或 clone。真的需要放上 GitHub，就另建一個只含可公開內容的 repo，不要對原 repo 改寫歷史。

**（3）不設 remote 也能備份：`git bundle`**

- 沒有 remote 的 repo 只有本機一份，硬碟壞了就全沒了。
- `git bundle create <檔名>.bundle --all` 把整個 repo（含全部歷史）打包成**單一檔案**，可以放到外接硬碟或加密的儲存空間；還原時 `git clone <檔名>.bundle <資料夾>`。（補充，非來源內容：指令寫法依 git 官方文件，這次對話只提出做法、沒有實際執行。）
- 被 `.gitignore` 排除的東西（例如原始影片）不在 bundle 裡，要另外複製，並留一份 SHA-256 清單當備份驗證的依據。
- **實際做過一次（2026-11-17，個人知識庫）**：
  ```bash
  git bundle create docs/backup.bundle --all
  git bundle verify docs/backup.bundle
  ```
  `verify` 回報 `The bundle records a complete history.` 才算打包成功。340 多個 commit、約 6 MB 的圖片，打包後是一個 6.4 MB 的檔案。
- **bundle 是某個時間點的快照**：之後的新 commit 不會自動進去，要重新產生一份（檔名帶日期就看得出是哪一天的）。
- **bundle 放在 repo 裡面時，要加進 `.gitignore`**（例如 `docs/*.bundle`）。否則備份檔自己會被 commit，下一次打包又把上一份備份包進去，越包越大。
- **放在同一顆硬碟只擋得住一半**：擋得住誤刪資料夾、`.git` 損壞；擋不住硬碟故障。真正的備份要再複製一份到另一顆硬碟或雲端硬碟。

**（4）git 不追蹤空資料夾**

- git 只記錄檔案，不記錄資料夾。空資料夾不會進 commit，clone 出來就沒有。〈研究專案〉 有 8 個空資料夾屬於這種情況。
- 常見做法是在空資料夾放一個 `.gitkeep` 佔位檔（補充，非來源內容）。但**凍結的證據樹不能這樣做**：多一個檔，manifest 的檔案數就對不上。這種情況只在文件記一筆即可。
- `.gitkeep` 只是大家約定的檔名，**git 本身沒有特別處理它**，任何檔案都行（例如放一份 `README.md` 說明這個資料夾放什麼，比空檔更有用）。內容一律不想進版本庫、但資料夾要留著時，改放一個 `.gitignore`，內容寫 `*` 與 `!.gitignore` 兩行（補充，非來源內容）。kb-notes 測試時，Claude 就自己替知識庫的 `notes/`、`records/`、`assets/`、`sources/` 加了 `.gitkeep`（2026-12-07）；v0.1.4 起把它寫進 kb-notes 的初始化步驟（只在用 git 管理時放），讓「初始化」那個 commit 真的包含資料夾結構。

**（5）用 `git fsck` 檢查物件庫**

- `git fsck` 檢查 `.git` 裡的物件有沒有損壞或缺漏，沒有輸出代表正常。它只讀不寫，適合放在定期檢查裡。

**（6）被別的紀錄引用過 Hash 的檔案改了：舊值留著，驗證舊快照改用 commit 的 blob**（2026-11-20，〈研究專案〉 更新 `AGENTS.md`）

- 情境：`AGENTS.md` 的 SHA-256 被一份已登錄的 Manifest 引用。內容追加註記後，現行檔案的 Hash 變了，但那份 Manifest 記的是**當時的快照**，不會因此失效。
- 做法（依審查用的對話唯讀核對後的回覆，已對 commit 驗證）：
  - 舊的 Hash 原樣保存，不去改歷史紀錄；新的 Hash 在**下一次**獲授權登錄的 Manifest 當新基準，不必為這次更新單獨登錄決策。
  - 要驗證「舊快照」時，從改動前的 commit 取出舊版（用那次改動的父 commit，用 `git show <父 commit>:AGENTS.md`），位元組數與完整 SHA-256 都符合原紀錄。
  - **會直接讀現行檔案的舊驗證器**，驗到被改過的那一項會得到新的 Hash，所以那一項要改用父 commit 的 blob 核對。
- 這是第 7 節「用 SHA-256 認定版本的檔案」的延伸：git 讓「某個時間點的位元組」永遠取得回來，所以不用為了保住舊 Hash 而不敢更新文件。（依審查對話的回覆整理；`git show <commit>:路徑` 的用法與第 13 節相同，沒有另外重跑。）

```mermaid
flowchart TD
  A["唯讀檔（已 commit）"] --> B{"誰要改它？"}
  B -- "腳本或 shell 直接寫入" --> C["被擋：Permission denied"]
  B -- "git checkout / restore / reset --hard" --> D["成功覆寫"]
  B -- "git clean（未追蹤檔）" --> E["成功刪除"]
  D --> F["唯讀屬性消失、修改時間改變；內容回到 commit 版本時雜湊仍相符"]
```

*圖說：* 同一個唯讀檔遇到不同來源的寫入，結果不同：腳本被擋，git 不被擋。依 2026-11-17 在專案外用假檔案的實測結果繪製。

### 15. 暫存區不必等於工作區的檔案：只提交自己那幾行

第 5 節說三個區域各自獨立。平常用 `git add 檔名`，是把**工作區的整個檔案**複製進暫存區，所以容易以為「暫存區就是工作區的副本」。其實暫存區只是一張清單，記著「下一次 commit，每個路徑要用哪一份內容」；那份內容可以和工作區的檔案不一樣。

**什麼時候用得到（2026-11-17 實際遇到）：** 知識庫的 `index.md` 有另一個工作階段改到一半、還沒提交的修改，我也要在同一個檔案加幾行。直接 `git add index.md` 會把對方未完成的修改一起提交。需要的是：commit 只含我的那幾行，對方的修改原樣留在工作區。

**做法：** 不經過工作區，直接把「HEAD 版本加上我的修改」做成一份內容放進暫存區。

1. 取出 HEAD 版本的內容，套上自己的修改，交給 `git hash-object -w --stdin`。它把內容寫進 git 的物件庫，回傳這份內容的編號（blob 的雜湊）。
   ```bash
   BLOB=$( (git show HEAD:f.txt; echo "D（我的）") | git hash-object -w --stdin )
   ```
2. 告訴暫存區「這個路徑下一次 commit 用這份內容」。`100644` 是一般檔案的模式。
   ```bash
   git update-index --cacheinfo 100644,$BLOB,f.txt
   ```
3. 工作區的檔案也套上同樣的修改（這樣工作區同時有對方的和我的）。
4. `git commit`。

**在暫存 repo 的實測（2026-11-17）：** 檔案原本三行 A、B、C，先模擬別人把 B 改到一半，再照上面做：

| 檢查 | 結果 |
|---|---|
| `git status --short` | `MM f.txt`：左邊的 M 是暫存區和 HEAD 不同，右邊的 M 是工作區和暫存區不同 |
| `git diff --cached` | 只有 `+D（我的）` |
| `git diff` | 只有 B 那一行（別人的修改） |
| commit 之後 | commit 只有 1 行新增；`git status` 仍顯示 ` M f.txt`，別人的修改還在工作區 |

這也是第 11 節「`--short` 兩欄」和第 12 節「`git diff` 比的是哪兩個區域」的實際例子：同一個檔案可以同時「已暫存一部分、還有一部分沒暫存」。

**一般人的做法是 `git add -p`**（補充，非來源內容）：它會把檔案的修改切成一塊一塊，逐塊問你要不要暫存，效果相同。它是互動式的，要有人在終端機回答，AI 在這個環境不能用，所以才改用上面兩個底層指令。

**注意：**

- 兩個修改落在**同一行**時，這招分不開，照樣要人決定。
- 內容要用和 repo 相同的換行（這個知識庫是 LF），否則暫存區的版本整份檔案都會顯示成修改（見第 7 節）。
- 這只是補救。真正的原則是不要讓兩個代理同時改同一個工作區（見 專案治理角色：單一寫入者與職責分離）；這次是寫到一半才發現另一個工作階段也在改。

**對方的修改已經「暫存」時（2026-12-01 實際遇到）：** 上面的做法假設對方的修改只在工作區。這次知識庫裡另一個對話已經把 `progress.md` 的修改 `git add` 進暫存區、還沒 commit；我也要改 `progress.md` 的另一列。這時直接 `git commit` 會把對方暫存的東西一起帶走，用 `git update-index` 改暫存區又會蓋掉對方暫存的內容。做法是**另開一份暫時的暫存區**：

1. 環境變數 `GIT_INDEX_FILE` 指到暫存資料夾裡的新檔，git 這時就改用那份暫存區，真正的暫存區完全不動。
2. `git read-tree HEAD`：讓這份暫時暫存區等於 HEAD。
3. 跟上面一樣，用 `git hash-object -w` 做出「HEAD 版本加上我的那一列」，再 `git update-index --cacheinfo` 放進去；其他只有我改的檔案照常 `git add`。
4. `git commit`，再取消 `GIT_INDEX_FILE`，回到真正的暫存區。
5. 真正的暫存區還記著舊的 HEAD，要補回來：對方那個檔案重新 `git add`（工作區本來就同時有雙方的修改，加完以後和新 HEAD 只差對方那一列）；只有我改的檔案用 `git reset -- 路徑`（讓暫存區等於新 HEAD）。
6. 用 `git status --short` 和 `git diff --cached` 確認：暫存區只剩對方原本暫存的內容，和開始前一樣。

### 16. 搬動或改名檔案用 `git mv`：歷史不會斷，但連結要自己改

（2026-11-17，個人知識庫：把一份放錯資料夾的檔案從 `records/` 搬到 `sources/`。）

- `git mv 舊路徑 新路徑` 等於「搬檔案＋`git add` 新路徑＋`git rm` 舊路徑」三件事一次做完。`git status --short` 會顯示 `R  舊路徑 -> 新路徑`（R 是 rename）。
- git 其實**不記錄「改名」這個動作**。它存的是快照（第 1 節），「改名」是 git 事後比較兩個快照，發現一個檔案消失、另一個內容相同或很像的檔案出現，才判斷成改名。所以直接用檔案總管搬、再 `git add -A`，結果一樣；`git mv` 只是省事、不容易漏。
- 因為是比內容判斷的，**搬檔案和大改內容不要放在同一個 commit**：內容差太多，git 會認成「刪一個、加一個」，`git log --follow 新路徑` 就追不回搬動前的歷史。
- **git 不會幫你改其他檔案裡的連結**。搬完之後，所有指向舊路徑的相對連結都要自己找出來改：
  ```bash
  git grep -n "舊檔名"
  ```
  這次改了三處，再用連結檢查腳本確認沒有漏（見[文件型專案健檢：狀態漂移與單一事實來源](../engineering/文件型專案健檢-狀態漂移與單一事實來源.md)的 `check_kb.py`）。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| blob | 內容物件 | git 物件庫裡存「一份檔案內容」的物件，用內容的雜湊當編號；不含檔名。 |
| `git hash-object -w` | 寫入物件 | 把一份內容寫進 git 物件庫並回傳它的編號；不動工作區、也不動暫存區。 |
| `git update-index --cacheinfo` | 直接改暫存區 | 指定「這個路徑在暫存區用哪一個 blob」，不必經過工作區的檔案。 |
| `git add -p` | 分塊暫存 | 把一個檔案的修改切成幾塊，逐塊決定要不要放進暫存區；互動式指令。 |
| `.gitignore` | 忽略清單 | 列出 git 不要管的檔案；可用黑名單（只列不要的）或白名單（先全忽略再用 `!` 放行）。 |
| whitelist（`.gitignore` 白名單） | 白名單寫法 | 先用 `/*` 全部忽略，再用 `!` 開頭的規則逐一放行；忘記設定只會漏管控，不會洩漏檔案。 |
| VCS（version control system） | 版本控制系統 | 記錄檔案每次變動、可回到舊版本的系統，例如 Git、Subversion、CVS、Perforce。 |
| delta-based | 差異式（版本控制） | 每個檔案存原始版本，之後只記錄每次的差異；多數舊式 VCS 用這種方式。 |
| snapshot | 快照 | 某個時間點整個專案所有檔案的樣子；Git 每次提交就存一張。 |
| git commit | 提交版本 | 把暫存區的內容存成一張快照，永久寫進 Git 目錄。 |
| checksum | 校驗碼 | 依資料內容算出的一串值，內容只要有變，值就不同，用來偵測竄改或毀損。 |
| SHA-1 | SHA-1 雜湊 | Git 用來算校驗碼的演算法，結果是 40 個十六進位字元。 |
| object database | 物件資料庫 | Git 目錄裡存放所有快照與檔案內容的地方，依內容雜湊值存放。 |
| repository（repo） | 儲存庫 | 用 git 管理的專案資料夾；其中的 `.git` 就是 Git 目錄。 |
| working tree | 工作目錄 | 從 Git 目錄取出的某一個版本，實際放在磁碟上讓你編輯的檔案。 |
| staging area（index） | 暫存區 | 記錄「下一次提交要包含哪些變更」的檔案。 |
| Git directory（`.git`） | Git 目錄 | 存放中繼資料和物件資料庫的資料夾，clone 時複製的就是它。 |
| modified | 已修改 | 檔案改了但還沒暫存、也還沒提交。 |
| staged | 已暫存 | 已標記要放進下一次提交的修改。 |
| committed | 已提交 | 已安全存進本機資料庫的狀態。 |
| checkout | 取出 | 把 Git 目錄裡某個版本的檔案放到工作目錄。 |
| clone | 複製儲存庫 | 把別處的整個儲存庫（含 Git 目錄）複製一份到本機。 |
| git remote | 遠端設定 | repo 記住的遠端位置（例如 GitHub 網址）；沒有設定就無法 push。 |
| LF／CRLF | 換行字元 | LF（`\n`）是 Linux／macOS 的換行，CRLF（`\r\n`）是 Windows 傳統的換行。 |
| core.autocrlf | 自動換行轉換 | Git 設定；`true` 時文字檔存進 repo 轉 LF、取出時轉 CRLF。Windows 版 Git 預設為 `true`。 |
| binary file（`-text`） | 二進位檔 | Git 判斷不是文字的檔案（ZIP、圖片等），不做換行轉換，原樣存取。 |
| Git 設定層級（system／global／local） | 設定的三層 | system 是整台電腦、global 是目前帳號、local 是單一 repo（`.git/config`）；同一項目以越靠近 repo 的層級為準。 |
| `git config --show-origin` | 顯示設定來源 | 同時印出設定值和它來自哪個設定檔，用來確認是哪一層生效。 |
| init.defaultBranch | 預設初始分支 | `git init` 時建立的第一個分支名稱；這台電腦的 system 層級是 `master`。 |
| `git init -b` | 指定初始分支 | `--initial-branch` 的縮寫，只對這次 init 有效，不改任何設定檔。 |
| GitHub noreply email | GitHub 隱私信箱 | `數字+帳號@users.noreply.github.com`，可取代真實信箱寫進 commit，避免個人信箱外洩。 |
| user.email | 提交者信箱 | commit 時寫進作者欄位的信箱，會永久留在歷史裡。 |
| tracked／untracked | 已追蹤／未追蹤 | 檔案只要 commit 過就是 tracked；從沒 add 過的是 untracked。 |
| unstage | 取消暫存 | 把檔案從 index 拿出來，磁碟內容不變；指令是 `git restore --staged`。 |
| `git restore --staged` | 取消暫存指令 | 有 commit 之後的 unstage 指令；還沒有 commit 時 Git 會建議 `git rm --cached`。 |
| `git status --short` | 短格式狀態 | 用兩欄字母表示狀態：第 1 欄是 index、第 2 欄是 working tree，`??` 代表 untracked。 |
| `git diff --staged` | 已暫存差異 | 比較 index 和最新 commit（HEAD）；`git diff` 則比較 working tree 和 index。 |
| HEAD | 目前所在的 commit | 指向目前分支最新的 commit；`git diff --staged` 拿它和 index 比較。 |
| hunk header（`@@ -1 +1 @@`） | 區塊標頭 | diff 裡標示「舊版第幾行換成新版第幾行」的那一行。 |
| `* -text`（`.gitattributes`） | 全部不轉換 | 寫在 `.gitattributes`，讓所有檔案都原樣存取、不做換行轉換，位元組與雜湊才不變。 |
| `git ls-files -o -i --exclude-standard` | 列出被忽略的檔案 | `-o` 未追蹤、`-i` 被忽略，只列被 `.gitignore` 擋住的檔案；比 `status --ignored` 更適合拿去比對。 |
| `core.longpaths` | 啟用長路徑 | Git 設定；Windows 路徑超過 260 字元時，設為 `true` 才不會操作失敗。 |
| `core.quotepath` | 路徑引號跳脫 | Git 設定；`false` 時中文路徑照原樣顯示，不變成 `\346\270...`。 |
| `git show HEAD:<路徑>` | 取出 commit 中的檔案 | 印出該路徑在最新 commit 裡的內容；可轉存成檔案算雜湊，驗證 git 沒改動位元組。 |
| read-only attribute | 唯讀屬性 | Windows 檔案的一個標記，讓一般的開檔寫入失敗；可以被解除，git 重寫檔案時也不受它限制，所以只是防呆、不是存取控制。 |
| mtime（modification time） | 修改時間 | 檔案內容最後一次被寫入的時間；git 重寫檔案後會變成當下，即使內容和原本一樣。 |
| `git bundle` | 打包 repo | 把整個 repo 連同歷史打包成單一檔案，不需要 remote 就能備份或搬移；可以直接 `git clone` 這個檔案還原。 |
| `git bundle verify` | 驗證打包檔 | 檢查 bundle 檔是否完整、能不能還原；回報 complete history 才算成功。 |
| `git mv` | 搬動或改名 | 搬檔案並同時把新舊路徑的變更加進暫存區；git 事後靠內容相似度判斷成改名（rename）。 |
| `git log --follow` | 跨改名追歷史 | 查單一檔案的歷史時，連改名前的 commit 一起列出來。 |
| `git fsck` | 檢查物件庫 | 檢查 `.git` 裡的物件有沒有損壞或缺漏；只讀不寫，沒有輸出代表正常。 |
| `git clean` | 清除未追蹤檔 | 刪除工作區裡沒被追蹤的檔案（`-f` 強制、`-d` 含資料夾）；刪掉的東西不在 git 裡，找不回來。 |

## 操作流程

Git 的基本工作循環（原書這一節只講觀念，沒有教指令）：

1. **在工作目錄修改檔案**。此時檔案是「已修改」。
2. **挑選要放進下次提交的修改，加入暫存區**。只有被挑選的部分會進到下一次提交，所以可以把一堆修改分成幾次有意義的提交。此時是「已暫存」。
3. **提交**：把暫存區的內容當成一張快照，永久存進 Git 目錄。此時是「已提交」。

> 補充（不在這一頁的內容）：第 2 步對應的指令是 `git add`，第 3 步是 `git commit`，原書第 2 章會正式介紹。

## 圖解

### 差異式儲存 vs. 快照式儲存

![其他 VCS：以差異方式儲存](../../assets/Git-核心觀念-快照與三種狀態/01-deltas.png)

*圖說：* 舊式 VCS 的做法。橫軸是時間上的五個版本（Version 1～5），每一列是一個檔案（File A、B、C）。每個檔案只在有改動的版本記一筆差異（Δ1、Δ2…），沒改的版本就空著；要還原某版本得把差異一路疊加上去。

![Git：以快照方式儲存](../../assets/Git-核心觀念-快照與三種狀態/02-snapshots.png)

*圖說：* Git 的做法。每個版本都是一張完整快照，列出當下 A、B、C 三個檔案的版本（如 A1、B、C2）。**虛線框**代表該檔案這一版沒有變動，Git 不重存，只連結到上一版那份一模一樣的檔案。

```mermaid
flowchart LR
  subgraph 差異式["其他 VCS：存差異"]
    A0[File A 原始] --> AD1[Δ1] --> AD2[Δ2]
  end
  subgraph 快照式["Git：存快照"]
    V1["Version 1<br/>A, B, C"] --> V2["Version 2<br/>A1, B(連結), C1"] --> V3["Version 3<br/>A1(連結), B(連結), C2"]
  end
```

### 三個區域與工作循環

![工作目錄、暫存區與 Git 目錄](../../assets/Git-核心觀念-快照與三種狀態/03-areas.png)

*圖說：* 三條直線由左到右是工作目錄（Working Directory）、暫存區（Staging Area）、Git 目錄（.git directory / Repository）。由 Git 目錄往左「Checkout the project」把版本取出到工作目錄；改完後「Stage Fixes」把修改送進暫存區；最後「Commit」把暫存區內容存進 Git 目錄。

```mermaid
sequenceDiagram
  participant W as 工作目錄
  participant S as 暫存區
  participant G as Git 目錄
  G->>W: checkout（取出某個版本）
  W->>S: stage（挑選修改加入暫存）
  S->>G: commit（存成快照）
```

### 檔案的三種狀態

```mermaid
stateDiagram-v2
  [*] --> 已提交: 取出（checkout）後尚未修改
  已提交 --> 已修改: 編輯檔案
  已修改 --> 已暫存: 加入暫存區
  已暫存 --> 已提交: commit
  已暫存 --> 已修改: 暫存後又再修改
```

*圖說：* 檔案從乾淨的已提交狀態開始，編輯後變成已修改，加入暫存區後變成已暫存，提交後又回到已提交。暫存後如果又改了，新的修改要再暫存一次才會進到提交裡。（最後一條「暫存後又再修改」是依原書觀念推得的補充。）

## 心得與注意事項

- **「快照」不等於每次都整份複製**：沒變的檔案只存連結，所以不用擔心 Git 很佔空間。
- **離線也能 commit**：commit 是存進本機資料庫，跟上傳（push）是兩回事。
- **還沒 commit 的東西才是最容易丟的**；已 commit、尤其已 push 到別處的資料很難真的弄丟。所以養成常 commit 的習慣。
- **暫存區是 Git 跟其他 VCS 最不一樣的地方之一**：它讓你決定「這次提交只放哪些修改」，不必一次把所有改動全部提交。
- Git 用內容雜湊值存資料，所以看到一長串 40 字元的十六進位字串時，那就是某個物件（例如一次提交）的「身分證」。
- **在 Windows 看到 LF→CRLF 警告不用慌**：只是換行字元的提醒。真的要檔案保持 LF（例如給 Linux 執行的 shell 腳本），才需要另外用 `.gitattributes` 指定（補充，非對話內容）。
- **含機密的 repo 先確認沒有 remote**：`git remote -v` 空白才代表推不出去。
- **資料夾裡有憑證或大量雜物，就用 `.gitignore` 白名單**：黑名單靠記性，忘了列就可能把憑證 commit 進去；白名單忘了放行只是漏管控。新增想管控的檔案時，記得補一行 `!檔名`。
- **證據有時間點**（實作課程）：拿來判斷的輸出，必須在最後一個動作**之後**取得。課堂上一張在 `git add .` 之前拍的 status 截圖，讓人誤以為 Git 沒給 unstage 提示；查 `.git/index` 的修改時間才發現截圖比 add 早。
- **「說改好了」不等於磁碟上改好了**（實作課程）：編輯器沒存檔、改錯檔案都很常見。要用 `git diff`、`--show-origin` 或直接讀檔確認。
- **預測和測試判定是兩回事**（實作課程）：事前預測猜錯，代表有觀念要補；PASS／FAIL 只看實際結果符不符合測試規格的 expected，不看自己猜得準不準。
- **新的一天要重跑環境命令**（實作課程）：PowerShell 在 S1 和 S2 之間自動從 7.6.6 更新成 7.6.9，沿用舊紀錄就會寫錯。
- **既有專案納管前，先盤點再 `git add -A`**（第 13 節）：`git add -A` 會收進所有沒被忽略的東西，先看大小與疑似祕密檔名，才不會把 3 GB 的模型或憑證 commit 進去。
- **忽略規則要對照 manifest，不要照抄模板**（第 13 節）：`__pycache__`、`*.pyc` 通常該忽略，但凍結證據的 manifest 若登錄了它們，忽略就會讓版控與 manifest 對不上。
- **驗證要看實際位元組**（第 13 節）：`git add` 沒報錯不代表內容沒被轉換；用 `git show HEAD:<路徑>` 取出再算 SHA-256，和工作檔比對才算證據。
- **唯讀屬性是防呆，不是存取控制**（第 14 節）：它擋腳本、不擋 git。靠唯讀屬性保護的專案納入 git 後，要另外用規則限制可用的 git 指令。
- **「不確定的行為」用假檔案在專案外實測**（第 14 節）：git 遇到唯讀檔會怎樣，原本只是推測；在暫存資料夾建一個兩個檔的測試 repo，幾分鐘就得到確定答案，而且不必碰真正受保護的檔案。
- **導入新工具後，回頭檢查舊文件**（第 14 節）：納管當天，專案裡還有四份文件寫著「無 Git」「不要 git init」。工具變了，規則文件沒跟著改，下一個接手的人或 AI 會照舊規則判斷。
- **commit 前看一下信箱**（第 9、10 節的延伸）：〈研究專案〉 的 commit 用到全域設定裡另一個信箱。沒有 remote 時沒有對外影響，但應該在 push 之前用 `git config --show-origin --get-all user.email` 確認，需要時在該 repo 設 local 的信箱。

## 原文對照

> "Git thinks about its data more like a stream of snapshots."
> Git 把資料看成一連串的快照。

> "Everything in Git is checksummed before it is stored."
> Git 裡的所有東西在存入前都會先計算校驗碼。

> "Git has three main states that your files can reside in"
> 檔案在 Git 裡可能處於三種主要狀態。

## 相關筆記

- [GitHub PR 流程：模板、squash 與 pre-push hook](GitHub-PR-流程-模板-squash-與-pre-push-hook.md)：同一門課往後接的遠端與 PR 流程
- [文件型專案健檢：狀態漂移與單一事實來源](../engineering/文件型專案健檢-狀態漂移與單一事實來源.md)：搬檔案後用檢查腳本確認連結沒有斷
- [repo 該合併還是分開：隔離邊界與核准鏈](../engineering/repo-該合併還是分開-隔離邊界與核准鏈.md)：remote 規則與 `-text`／SHA-256 認定版本，怎麼影響兩個 repo 能不能合併
- [公開 repo 前清掉 commit 裡的個人信箱](公開-repo-前清掉-commit-裡的個人信箱.md)：第 10 節 noreply 的延伸：舊 commit 已用私人信箱時，公開前怎麼改寫並驗證

## 更新紀錄

- 2026-10-25：建立（來源：Pro Git 第 2 版〈What is Git?〉）
- 2026-10-29：加上相關筆記連結
- 2026-10-29：新增第 6 節「commit 不等於上傳」、第 7 節「LF→CRLF 警告」與 4 個名詞（來源：Claude 對話（標題未公開），含實測）
- 2026-11-04：新增第 8 節「`.gitignore` 的黑名單與白名單寫法」與 2 個名詞（來源：Claude 對話（標題未公開））
- 2026-11-08：第 8 節補 `*` 位置與 `--ignored`；新增第 9 節「設定三層與 `--show-origin`」、第 10 節「GitHub noreply」、第 11 節「讀懂 `git status`」、第 12 節「`git diff` 與 `--staged`」、4 條心得與 14 個名詞（來源：Claude 對話（標題未公開），〈學習專案〉親手實作）
- 2026-11-08：第 7 節補「工作目錄混用兩種換行」（來源：Claude 對話（標題未公開））
- 2026-11-17：第 7 節補「用 SHA-256 認定版本的檔案要設 `-text`」，並補實測、`git hash-object --no-filters` 比對與補回歷史的做法（來源：Claude 對話（標題未公開））
- 2026-11-17：新增第 13 節「把既有大型專案納入 git：先盤點、再寫忽略規則、最後驗證」、3 條心得與 5 個名詞（來源：Claude 對話（標題未公開），含實測）
- 2026-11-17：新增第 14 節「納管之後才出現的風險」（git 會覆寫唯讀檔的實測、受限資料進歷史、`git bundle` 備份、空資料夾、`git fsck`）、4 條心得與 5 個名詞（來源：Claude 對話（標題未公開），含實測）
- 2026-11-17：新增第 15 節「暫存區不必等於工作區的檔案：只提交自己那幾行」（含暫存 repo 實測）與 4 個名詞（來源：Claude 對話（標題未公開））
- 2026-11-17：第 14 節補 `git bundle` 的實作（`verify`、快照不會自動更新、放在 repo 裡要加 `.gitignore`、同一顆硬碟的限制）；新增第 16 節「搬動或改名檔案用 `git mv`」與 3 個名詞（來源：Claude 對話（標題未公開），個人知識庫）
- 2026-11-20：第 14 節新增（6）「被引用過 Hash 的檔案改了：舊值留著，驗證舊快照改用父 commit 的 blob」（來源：Claude 對話（標題未公開）；審查對話的唯讀核對回覆）
- 2026-11-23：相關筆記加入「repo 該合併還是分開：隔離邊界與核准鏈」（來源：Claude 對話（標題未公開））
- 2026-12-01：第 15 節補「對方的修改已經暫存時：用 `GIT_INDEX_FILE` 另開暫時的暫存區」（來源：Claude 對話（標題未公開））
- 2026-12-07：第 14 節補「`.gitkeep` 只是慣例檔名、可改放 README 或 `.gitignore`」，以及 kb-notes v0.1.4 把它寫進初始化步驟（來源：Claude 對話（標題未公開））
- 2026-12-08：相關筆記加入「公開 repo 前清掉 commit 裡的個人信箱」（來源：Claude 對話（標題未公開））
