---
title: Skill 跨 Harness 可攜與評測：載入位置與固定驗收
category: ai
tags: [skill, agent-skills, codex, claude-code, antigravity, junction, hook, 評測, 可攜, harness]
created: 2026-11-28
updated: 2026-11-29
sources:
  - type: web
    title: "Use Agent Skills in VS Code"
    url: https://code.visualstudio.com/docs/agent-customization/agent-skills
    date: 2026-11-28
  - type: web
    title: "Specification（Agent Skills）"
    url: https://agentskills.io/specification
    date: 2026-11-28
  - type: web
    title: "Build skills（OpenAI，ChatGPT Learn）"
    url: https://learn.chatgpt.com/docs/build-skills
    date: 2026-11-28
  - type: web
    title: "What Does Skill Lift Actually Measure? A Source-Code-Level Audit and Noise-Aware Reanalysis of SkillsBench"
    url: https://arxiv.org/abs/2611.33943
    date: 2026-11-28
  - type: web
    title: "skillsbench-lift-reanalysis（GitHub）"
    url: https://github.com/rrrrr4788/skillsbench-lift-reanalysis
    date: 2026-11-28
  - type: web
    title: "SkillBuffBench: Measuring What Agent Skills Contribute across Harnesses, Models, Skill Access Modes and Memory"
    url: https://arxiv.org/abs/2611.22017
    date: 2026-11-28
  - type: web
    title: "Extend Claude with skills（Claude Code Docs）"
    url: https://code.claude.com/docs/en/skills
    date: 2026-11-29
  - type: web
    title: "AGENTS.md（OpenAI，ChatGPT Learn）"
    url: https://learn.chatgpt.com/docs/agent-configuration/agents-md
    date: 2026-11-29
  - type: web
    title: "AGENTS.md"
    url: https://agents.md/
    date: 2026-11-29
  - type: web
    title: "Adding skills support（Agent Skills）"
    url: https://agentskills.io/client-implementation/adding-skills-support
    date: 2026-11-29
  - type: web
    title: "Hooks（OpenAI Codex）"
    url: https://learn.chatgpt.com/docs/hooks
    date: 2026-11-29
  - type: web
    title: "Hooks（Antigravity）"
    url: https://antigravity.google/docs/hooks
    date: 2026-11-29
  - type: web
    title: "Rules（Antigravity）"
    url: https://antigravity.google/docs/rules
    date: 2026-11-29
related:
  - ChatGPT-Skills-上傳格式-從-Claude-skill-轉換.md
  - ../claude/跨平台通用的-Skill-寫法.md
  - AI-任務交接要保住的狀態-HSC-Bench-與四項資訊.md
  - 讓-AI-懂你的記憶系統-三層記憶-六種記憶與說明書.md
---

# Skill 跨 Harness 可攜與評測：載入位置與固定驗收

> **一句話摘要：** `SKILL.md` 的格式各家相同，但「去哪裡找 skill」「讀哪個指示檔」各家不同：Claude Code 讀 `.claude/skills/` 與 CLAUDE.md，Codex 讀 `.agents/skills/` 與 AGENTS.md。要判斷一份 skill 有沒有用，驗收方式要先固定，並記下實際載入了哪些 skill，否則看到的「進步」可能是評分方式造成的。

`#skill` `#agent-skills` `#codex` `#claude-code` `#評測` `#可攜`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁（官方） | Use Agent Skills in VS Code | 2026-11-28 讀 | [原始網址](https://code.visualstudio.com/docs/agent-customization/agent-skills) |
| 網頁（規格） | Agent Skills Specification | 2026-11-28 讀 | [原始網址](https://agentskills.io/specification) |
| 網頁（官方） | Build skills（OpenAI） | 2026-11-28 讀 | [原始網址](https://learn.chatgpt.com/docs/build-skills) |
| 論文（預印本） | SkillsBench 原始碼稽核與重析（arXiv:2611.33943，2026-11-25） | 2026-11-28 讀摘要 | [原始網址](https://arxiv.org/abs/2611.33943)・[資料與腳本](https://github.com/rrrrr4788/skillsbench-lift-reanalysis) |
| 論文（預印本） | SkillBuffBench（arXiv:2611.22017，v2 2026-11-23） | 2026-11-28 讀摘要 | [原始網址](https://arxiv.org/abs/2611.22017) |
| 網頁（官方） | Extend Claude with skills（Claude Code） | 2026-11-29 讀 | [原始網址](https://code.claude.com/docs/en/skills) |
| 網頁（官方） | AGENTS.md（OpenAI Codex） | 2026-11-29 讀 | [原始網址](https://learn.chatgpt.com/docs/agent-configuration/agents-md) |
| 網頁（規格） | AGENTS.md 開放格式 | 2026-11-29 讀 | [原始網址](https://agents.md/) |
| 網頁（規格） | Adding skills support（Agent Skills） | 2026-11-29 讀 | [原始網址](https://agentskills.io/client-implementation/adding-skills-support) |
| 網頁（官方） | Hooks（OpenAI Codex） | 2026-11-29 讀 | [原始網址](https://learn.chatgpt.com/docs/hooks) |
| 網頁（官方） | Hooks、Rules（Antigravity） | 2026-11-29 讀 | [Hooks](https://antigravity.google/docs/hooks)・[Rules](https://antigravity.google/docs/rules) |

另有 1 段私人 AI 對話作為來源，未公開。

> 線索來自一份 AI 產生的研究週報。這裡的內容是 Claude 逐一打開原始頁面核對後整理的；兩篇論文只讀了摘要，沒有讀全文。

## 核心觀念

### 格式相同，載入位置不同

**Agent Skills 規格**定義的是 skill 的「長相」：一個資料夾，裡面一定要有 `SKILL.md`，開頭是 YAML frontmatter，下面是 Markdown 說明。Claude、OpenAI 都照這份規格。但每個 harness（包在模型外面的執行環境，例如 Claude Code、Codex）**去哪裡找 skill**、**每次開工讀哪個指示檔**，各自決定。

VS Code 官方文件的「Skill locations」表（原文逐字核對）：

| Harness | 專案層 | 個人層 |
|---|---|---|
| Copilot | `.github/skills/` | `~/.copilot/skills/` |
| Claude | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |

- VS Code 的 Codex 整合（實驗性）除了 `.agents/skills/`，也會在第一次提問前掃 `.github/skills/`。
- OpenAI 的 Build skills 頁也寫 Codex 從目前資料夾一路往上到 repo 根目錄，掃每一層的 `.agents/skills`，個人層是 `$HOME/.agents/skills`。（這段是讀頁工具整理的摘要，不是原文；和 VS Code 的表一致。）`~/.codex/skills` 沒有列在這頁上。
- **指示檔也不同**：Claude Code 讀 CLAUDE.md，Codex 讀 AGENTS.md。所以寫在 CLAUDE.md 裡的 `@memory/core.md` 匯入，Codex 不會照做。

### 能不能在 CLAUDE.md／AGENTS.md 指定 skill 位置？（2026-11-29 查證）

**不能真的「指定」，只能「叫 AI 去讀」。** 兩者效果不一樣：

| 問題 | 官方文件怎麼寫 |
|---|---|
| AGENTS.md 是什麼 | 開放格式，放在 repo 根目錄（子資料夾也可以放，離檔案最近的那份優先）；**純 Markdown，沒有任何固定欄位**，也完全沒提到 skill（agents.md、OpenAI AGENTS.md 頁）。Codex、Cursor、Gemini CLI、Copilot 等多家工具都列名支援；Claude Code 文件沒有提到 AGENTS.md。 |
| Claude Code 能加自訂 skill 資料夾嗎 | 沒有這個設定。只從個人層 `~/.claude/skills/`、專案層 `.claude/skills/`（從啟動資料夾往上到 repo 根目錄）、子資料夾的 `.claude/skills/`（碰到那個資料夾的檔案才載入）、`--add-dir` 加進來的資料夾、plugin 載入。`permissions.additionalDirectories` 只給讀檔權限，不會載入 skill。文件沒有提到 `.agents/skills/`。 |
| Codex 能加自訂 skill 資料夾嗎 | 沒有。只掃 `.agents/skills/`（目前資料夾往上到 repo 根目錄）、`~/.agents/skills/`、`/etc/codex/skills` 與內建。`config.toml` 的 `[[skills.config]]` 只能停用某份 skill，不能新增路徑。 |
| 兩邊支援 symlink 嗎 | **都支援。** Claude Code：個人層、專案層的 skill 資料夾可以是指向別處的 symlink，多個位置指向同一份只載入一次。Codex：支援 symlink 的 skill 資料夾，掃描時跟著連結走。 |
| 共通位置 | Agent Skills 規格本身不規定位置；它的實作指南建議各家都掃 `.agents/skills/`（跨工具共用），也提到有些工具會順便掃 `.claude/skills/`。是建議，不是強制。 |

**只在 CLAUDE.md／AGENTS.md 寫「skill 在某某資料夾」會少掉什麼**：真正被 harness 載入的 skill，開工時就把 `name` 和 `description` 放進目錄，AI 依描述**自己判斷**要不要用，Claude Code 還能用 `/名稱` 叫出來。只寫在指示檔裡，等於 AI 讀到一段「有需要時去讀某個檔案」的文字：要不要讀、什麼時候讀，全靠它有沒有照做，也沒有 `/名稱` 可以叫。Agent Skills 的實作指南也是用這個辦法讓不支援 skill 的工具「勉強能用」：在提示詞裡列出名稱、描述和檔案位置，讓 AI 自己用讀檔工具打開。能用，但比較不穩。

**比較穩的做法：正本只放一份，其他位置用 symlink 指過去。** 例如正本放在 `.agents/skills/today-brief/`，再讓 `.claude/skills/today-brief` 指向它。兩邊都是正式載入，不用同步兩份檔案。指示檔只負責寫規則（例如 AGENTS.md 也寫「說『今天』就用 today-brief」），不負責「找 skill」。

Windows 上要注意（補充，非來源內容）：建立 symlink 要開「開發人員模式」或用系統管理員權限；git 存 symlink 也要開 `core.symlinks`，否則 clone 下來只會變成一個寫著路徑的文字檔。

### 實測：用 junction 代替 symlink（2026-11-29）

junction（目錄連接）是 Windows 的資料夾連結，一般權限就能建（`New-Item -ItemType Junction -Path <連結> -Target <正本>`）。三家文件都沒提到它，所以在暫存資料夾用測試 skill 實測。環境：Windows 11、開發人員模式關閉；Claude Code（`claude -p`）、Codex CLI 0.172.0（`codex exec --sandbox read-only`）、Antigravity CLI 1.5.19（`agy --mode plan --sandbox -p`）。

Antigravity CLI（指令 `agy`）是 Google 取代 Gemini CLI 的新版，專案層 skill 也放 `.agents/skills/`。

| 連結方式 | Claude Code | Codex | Antigravity |
|---|---|---|---|
| **單一 skill 資料夾**是 junction（`skills/<名稱>` → 別處） | ✅ | ✅ | ❌ 清單裡看不到 |
| **整個 `skills` 資料夾**是 junction（`.claude/skills` → `.agents/skills`，或反過來） | ✅ | ✅ | ✅ |

結論：**正本放 `.agents/skills/`（Codex 和 Antigravity 原生就讀這裡），再讓 `.claude/skills` 整個資料夾是 junction 指過去**。三家都測過能讀到 skill 清單，也能用暗號觸發、讀到 `SKILL.md` 內文。不要用「每個 skill 各建一個 junction」，Antigravity 讀不到。

測試時的小插曲：Haiku 收到暗號「資料夾暗號 …」時，把字面上的「資料夾 junction」當成要它去檢查檔案系統，沒有照 skill 回覆；改問 skill 清單確認有載入，換 Sonnet 也正確觸發。所以「沒觸發」不一定是沒載入，要先問清單再判斷。

**git 會把 junction 當成真資料夾**：實測 `git add` 會跟進 junction，把同一份檔案用兩個路徑各存一次（blob 雜湊相同）。在原本這台電腦上兩個路徑其實是同一份，但別人或另一台電腦 clone 下來會得到兩份各自獨立的檔案，之後只改一邊就會分岔。做法：正本照常 commit，`.claude/skills` 寫進 `.gitignore`，另外放一支建 junction 的小腳本，換電腦時跑一次。

**跨作業系統（2026-11-29 實作，〈個人 AI 專案〉 `scripts/link_skills.py`）**：腳本寫成 Python（專案本來就需要 Python，不多一個依賴），依作業系統分開處理：

| 系統 | 建什麼 | 搬家後 |
|---|---|---|
| Windows | junction（呼叫內建的 `mklink /J`；Python 沒有公開的建 junction 函式） | junction 只能存絕對路徑，搬家會指錯，重跑腳本自動修 |
| Mac、Linux | 相對路徑 symlink（`../.agents/skills`），一般權限就能建 | 相對路徑跟著整個資料夾走，不會斷 |

實測（Windows 11 與 WSL Ubuntu 24.04，Python 3.12）：新建、重跑不做事、指向舊路徑、連結斷掉、遇到真資料夾拒絕，兩邊都通過；Linux 另測整個專案搬家不重跑也讀得到。Mac 沒有實測，做法和 Linux 相同。移除舊連結時只刪連結本身：Windows 用 `os.rmdir`（對 junction 只刪連結），Mac／Linux 用 `unlink`。判斷 junction 用 Python 3.12 新增的 `Path.is_junction()`。

**用 SessionStart hook 自動建連結（實測）**：專案 `.claude/settings.json` 加一個 SessionStart hook 跑這支腳本，就不用手動。但 **Claude Code 掃描 skill 在 hook 之前**：連結不存在時，第一個工作階段由 hook 建好連結，那個工作階段的 skill 清單裡卻還沒有；第二個工作階段起才看得到（`claude -p`、Sonnet 實測）。所以新環境的第一次要嘛先手動跑腳本，要嘛在 CLAUDE.md 寫明 skill 正本路徑當備援。hook 指令先試 `python`、失敗再試 `python3`：Windows 的 `python3` 常是 Microsoft Store 的佔位程式，Ubuntu 預設沒有 `python`（WSL 實測走到 `python3`）。

### 規格裡的實驗欄位

`allowed-tools`（列出 skill 可以先行核准使用的工具）在規格上標為**實驗性**，規格本身就寫各家實作的支援可能不同。流程不要依賴它，這和[跨平台通用的 Skill 寫法](../claude/跨平台通用的-Skill-寫法.md)「只有 Claude Code 認得的欄位不要依賴」是同一件事。

### 「skill 有用」可能是量錯了：SkillsBench 重析

一篇 11/25 的預印本重新分析 SkillsBench 公開的 7,554 次試驗，摘要寫到：

- 有些題目的**評分器**（grader，判定答對與否的程式）本身會影響看起來由 skill 帶來的增益。
- 某個 harness 在多數試驗裡**額外載入了 48 個內建 skill**（摘要沒點名是哪個），所以「有 skill」和「沒 skill」兩組其實不只差一份 skill。
- 做多重比較校正後，沒有任何單一任務的退步達到統計顯著。
- 一種「依不用 skill 時的分數決定要不要啟用 skill」的策略，在原紀錄裡看起來進步 2～3 個百分點，但把標籤打亂後還是有 4～7 個百分點，在留出試驗（held-out，沒拿來調整策略的資料）上也沒有顯著改善。

意思是：**評分方式和實際載入的東西沒固定，比出來的差距可能不是 skill 本身造成的。**

### 評測設計可以借用：SkillBuffBench

另一篇（v1 11/17、v2 11/23 只更新作者名單）把 skill 的使用方式分三種：**不給 skill、給一份挑好的 skill、從已安裝的 skill 庫自動選用**，再和「有沒有記憶」交叉，同一個模型放進四種 harness 都跑一遍。摘要寫明評測還在進行，**成績還沒公布**。目前能借用的是設計：把「找不到」「沒觸發」「觸發了但做不好」分開看。

### 三家的 hook 與指示檔：同一套規則怎麼讓每家都吃到（2026-11-29 查證＋實測）

在 〈個人 AI 專案〉 做「全平台通用」規則的提醒與關卡時，查了 Codex、Antigravity CLI 的官方 hook 文件，並在 Windows 實測：

| | Claude Code | Codex（0.172.0） | Antigravity CLI（1.5.19） |
|---|---|---|---|
| 指示檔 | CLAUDE.md（可 `@AGENTS.md` 匯入） | AGENTS.md ✅ 實測讀到 | AGENTS.md 或 GEMINI.md ✅ 實測讀到 |
| 專案 hook 設定檔 | `.claude/settings.json` | `.codex/hooks.json`（或 `.codex/config.toml` 的 `[hooks]`） | `.agents/hooks.json` |
| 每則訊息注入提醒 | UserPromptSubmit，純文字 stdout | UserPromptSubmit，純文字 stdout | 沒有這個事件；SessionStart 回 JSON `injectSteps` |
| 擋住收工 | Stop `decision: block` | Stop `decision: block`（理由變成新的提示） | Stop `decision: continue` |
| hook 的工作目錄 | 用 `$CLAUDE_PROJECT_DIR` 指專案根目錄 | 工作階段的目錄 | ⚠️ **hooks.json 所在的 `.agents/`**，不是專案根目錄（實測） |
| Windows 怎麼執行 | Git Bash | 文件沒寫 shell；有 `commandWindows` 欄位。**實測 Windows 上用的是 `commandWindows`**，不是 `command` | cmd（實測 `||` 有效） |
| 信任 | 專案設定直接生效 | 專案要先被信任，每個 hook 還要用 `/hooks` 信任一次（依內容雜湊，改了要重新信任）。實測：互動式 Codex 信任後，UserPromptSubmit 提醒有進到對話，SessionStart 也有跑（暫時拿掉 `core.hooksPath`，重開 Codex 後被 `setup.py` 設回來）；`codex exec --dangerously-bypass-hook-trust` 加 `-c` 覆寫專案信任，hook 仍沒跑 | 第一次開資料夾會問是否信任 |

踩到的坑：

- **Antigravity 的工作目錄是 `.agents/`**：寫 `python scripts/x.py` 會找不到檔案（exit 2），要寫 `../scripts/x.py`。log（`agy --log-file`）只印 stderr 第一行，看起來像是 Python 的 Store 佔位程式出錯，用探測腳本寫出 `os.getcwd()` 才確定。
- **Windows 的 `python3` 是 Microsoft Store 佔位程式**：不輸出 stdout、exit 9009。寫成 `python3 … || python …`，Mac／Linux 走前者、Windows 走後者；cmd、bash 都實測有效。
- **Codex 的專案路徑鍵是小寫**（`config.toml` 裡是 `[projects.'c:\projects\…']`），用 `-c` 覆寫時大小寫不同就對不上。
- **Codex 在 Windows 讀的是 `commandWindows`**：`/hooks` 的詳細頁顯示 SessionStart 的指令是 `python3 scripts/setup.py --quiet 2>nul || python …`，就是 `commandWindows` 那行，不是給 Mac／Linux 的 `command`。所以 Windows 和 Mac／Linux 的語法差異（`2>nul` 對 `2>/dev/null`、找專案根目錄的寫法）可以分開寫在同一份設定裡。
- **Codex 的 `/hooks` 操作**：清單頁底下有寫 `t trust all · enter review · esc close`；按 Enter 進詳細頁後畫面沒有按鍵說明，使用者卡住過。要信任就在清單頁按 `t`。信任後 `config.toml` 會多出 `[hooks.state.'<hooks.json 路徑>:session_start:0:0']`，裡面記 `trusted_hash`（hook 內容的 SHA-256），內容改了就要重新信任。
- **Windows Python 寫到管線時用 cp950**：git hook 的錯誤訊息在 Git Bash、AI 工具裡變亂碼，AI 就看不懂為什麼被擋。腳本在輸出不是終端機時改用 UTF-8（`stream.reconfigure(encoding="utf-8")`）；接真正終端機時 Python 本來就正確。
- **sh 腳本要固定 LF**：`core.autocrlf=true` 會在 checkout 時把 `.githooks/commit-msg` 改成 CRLF，sh 會出錯；用 `.gitattributes` 寫 `.githooks/* text eol=lf`。

最通用的一層其實不是 AI 的 hook，而是 **git 的 hook**：git 一律用 sh 執行（Git for Windows 也內附），哪家 AI、人、作業系統 commit 都會經過。〈個人 AI 專案〉 用 `.githooks/commit-msg` 擋「改到給 AI 讀或執行的檔案，commit 訊息卻沒有『平台：』行」，Windows 與 WSL Ubuntu 都實測有效。啟用要每個 clone 設一次 `git config core.hooksPath .githooks`（交給各家 SessionStart 跑的 `setup.py`）；`--no-verify` 可以繞過。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| Agent Skills 規格 | skill 開放格式 | 資料夾加 `SKILL.md`（YAML frontmatter＋Markdown）的格式；只定義長相，不管各家去哪裡找。 |
| AGENTS.md | Codex 指示檔 | Codex 每次開工會讀的規則檔，地位相當於 Claude Code 的 CLAUDE.md。 |
| allowed-tools | 預先核准工具欄位 | `SKILL.md` frontmatter 的實驗欄位，列出 skill 可先行使用的工具；各家支援不一。 |
| grader | 評分器 | 判定 agent 有沒有完成任務的程式或規則；評分器不穩，比較結果就不可信。 |
| held-out | 留出資料 | 刻意不拿來調整做法、只用來最後檢驗的資料，用來確認進步不是碰巧。 |
| skill lift | skill 增益 | 有 skill 和沒 skill 的成績差距。 |

## 操作流程

把一份 skill 做成兩個 harness 都能用、並且比得出好壞（以 〈個人 AI 專案〉 的 today-brief 為例，補充，非來源內容）：

1. **先固定驗收方式**：寫成清單放進 skill 本身，例如某個自寫 skill 的「送出前自我檢查」：剛好三件、每件有理由與第一步、3 天內行程全列、沒有敏感個資、每件找得到出處。改標準時記下來，才比得出前後版本。
2. **確認各家找得到**：正本放 `.agents/skills/<名稱>/`（Codex、Antigravity 原生讀這裡），`.claude/skills` 整個資料夾用 junction（或 symlink）指向 `.agents/skills`，並寫進 `.gitignore`。連結做不了才複製兩份，並比對 SHA-256 確認同步。
3. **補指示檔**：CLAUDE.md 寫的規則（載入哪個記憶檔、收尾要做什麼），要另外寫進 AGENTS.md，Codex 才看得到。
4. **分開測兩種觸發**：明確點名用這個 skill、讓它自己選用。明確點名兩邊都過、只有一邊會自己選，問題就在觸發（`description` 寫法或該 harness 的選用機制）。
5. **記下實際載入了什麼**：對話一開始載入了哪些 skill、哪些指示檔，跟結果一起記。

```mermaid
flowchart TD
  A[同一份 SKILL.md] --> B{放在對的位置？}
  B -->|Claude Code| C[.claude/skills/ ＋ CLAUDE.md]
  B -->|Codex| D[.agents/skills/ ＋ AGENTS.md]
  C --> E[明確點名]
  C --> F[自動選用]
  D --> G[明確點名]
  D --> H[自動選用]
  E & F & G & H --> I[同一份固定驗收清單]
  I --> J{明確點名過、自動選用不過？}
  J -->|是| K[問題在觸發]
  J -->|否| L[看執行結果本身]
```

*圖說：* 同一份 skill 分別放進兩個 harness 各自的位置，各測「明確點名」與「自動選用」，全部用同一份驗收清單判定；用結果組合找出問題出在找不到、沒觸發，還是做不好。（依本次對話整理，非來源流程圖。）

## 心得與注意事項

- 「格式通用」不等於「放著就通用」：今天在 〈個人 AI 專案〉 做的 today-brief 放在 `.claude/skills/`，載入記憶寫在 CLAUDE.md，換到 Codex 兩個都找不到。可攜層要處理的第一件事就是這種載入位置的差異。
- 對個人使用來說，不必照論文做「三種條件 × 多次重跑」；最有用的是**固定驗收清單**和**記下實際載入了什麼**，成本低，又擋得住「自己標準變鬆」的誤判。
- 兩篇論文都是預印本，只讀了摘要；SkillBuffBench 還沒有成績，不能拿來說哪個 harness 比較好。
- 週報對 SkillsBench 的轉述有一處和摘要不同（寫成「依歷史成績決定是否啟用」），引用時以原文為準。

## 原文對照

> "Support for this field may vary between agent implementations"
> （Agent Skills 規格談 `allowed-tools`）這個欄位的支援可能因各家實作而不同。

> "The evaluation is in progress: results will be added once the runs are complete."
> （SkillBuffBench 摘要）評測仍在進行，跑完才會補上結果。

## 相關筆記

- [ChatGPT Skills 上傳格式：從 Claude skill 轉換](ChatGPT-Skills-上傳格式-從-Claude-skill-轉換.md)：同一份 skill 打包給 ChatGPT 的格式規則
- [跨平台通用的 Skill 寫法](../claude/跨平台通用的-Skill-寫法.md)：一份 skill 在不同環境走不同路線的寫法
- [AI 任務交接要保住的狀態：HSC-Bench 與四項資訊](AI-任務交接要保住的狀態-HSC-Bench-與四項資訊.md)：來自同一個對話、同一份週報
- [讓 AI 懂你的記憶系統：三層記憶、六種記憶與說明書](讓-AI-懂你的記憶系統-三層記憶-六種記憶與說明書.md)：規則只寫一份、用 symlink 讓 Claude Code 與 Codex 共用的做法

## 更新紀錄

- 2026-11-28：建立（來源：VS Code 官方文件、Agent Skills 規格、OpenAI Build skills、SkillsBench 重析與 SkillBuffBench 摘要，以及 Claude 對話（標題未公開））
- 2026-11-29：補上週報的產生平台（ChatGPT，使用者確認）
- 2026-11-29：相關筆記加上〈讓 AI 懂你的記憶系統：三層記憶、六種記憶與說明書〉
- 2026-11-29：新增「能不能在 CLAUDE.md／AGENTS.md 指定 skill 位置」：兩家都沒有自訂 skill 路徑的設定、AGENTS.md 沒有固定欄位、兩家都支援 symlink；操作流程第 2 步改成正本一份加 symlink（來源：Claude Code skills 文件、OpenAI AGENTS.md 頁、agents.md、Agent Skills 實作指南）
- 2026-11-29：新增 junction 實測（Claude Code、Codex、Antigravity CLI）：整個 skills 資料夾當 junction 三家都讀得到，單一 skill 資料夾的 junction Antigravity 讀不到；git 會把 junction 存成兩份真檔案；操作流程第 2 步改成實測過的做法
- 2026-11-29：新增「三家的 hook 與指示檔」：Claude Code、Codex、Antigravity 的 hook 設定檔、事件、工作目錄、信任差異對照，與實測踩到的五個坑；git commit-msg 當最通用的一層（來源：Codex hooks 文件、Antigravity hooks／rules 文件、本機實測）
- 2026-11-29：補 Codex 互動式實測（SessionStart 也已驗證）：Windows 上用的是 `commandWindows`、信任後 UserPromptSubmit 提醒有效、`/hooks` 要在清單頁按 `t` 信任、信任紀錄存在 `config.toml` 的 `hooks.state`
