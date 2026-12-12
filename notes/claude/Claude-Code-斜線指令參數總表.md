---
title: Claude Code 斜線指令參數總表（v2.1.309 時點）
category: claude
tags: [claude-code, 斜線指令, 參數, 指令總表]
created: 2026-11-17
updated: 2026-11-18
sources:
  - type: web
    title: "Claude Code Commands（官方）"
    url: https://code.claude.com/docs/en/commands
    date: 2026-11-17
related:
  - Claude-Code-斜線指令的參數-怎麼查-doctor-prompt-audit.md
  - Plugin-Hook-Skill-與-Connector-的差別.md
---

# Claude Code 斜線指令參數總表（v2.1.309 時點）

> **一句話摘要：** 依官方 Commands 頁整理「哪些斜線指令可以加參數、加了會怎樣」；`<arg>` 是必填、`[arg]` 是可省略，`a|b` 是擇一。

`#claude-code` `#斜線指令` `#參數`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | Claude Code Commands | 2026-11-17 | [原始網址](https://code.claude.com/docs/en/commands) |

另有 1 段私人 AI 對話作為來源，未公開。

## 先看這裡：這份表的範圍

- 內容是**官方文件列出的全部指令**，不是「你畫面上一定看得到」的清單。官方說指令會依平台、方案、環境出現或隱藏（例如 Bedrock 專用的 `/setup-bedrock`）。
- 使用者的環境：Claude Code **2.1.309**、Windows、主要在**桌面 App 的 Code 分頁**。桌面 App 裡有些終端機對話框（例如 `/permissions`、`/config` 的設定面板、`/hooks`）打不開，帶參數的形式（如 `/config key=value`）是否可用要實際試。
- 官方標示「已移除」的（`/pr-comments`、`/vim`、`/ultraplan`）不列入。
- 最準的查法：在你自己的輸入框打 `/` 看實際清單，再對照本表。

## 一、有參數的內建指令

### 對話與工作階段

| 指令 | 不加參數 | 參數與作用 |
|---|---|---|
| `/clear [name]` | 清空對話、重新開始 | `name`：幫舊對話取名，之後在 `/resume` 清單好找。別名 `/reset`、`/new` |
| `/compact [instructions]` | 把目前對話摘要化，騰出 context | `instructions`：指定摘要要特別保留什麼，例如 `/compact 保留所有檔案路徑` |
| `/resume [session]` | 開對話清單挑一個接續 | `session`：直接填對話 ID 或名稱。別名 `/continue` |
| `/rename [name]` | 依對話內容自動取名 | `name`：自己指定名稱（最多 200 字） |
| `/branch [name]` | 從這裡分岔出新對話並切過去 | `name`：分岔的名稱 |
| `/fork [prompt]` | 複製對話成背景工作階段，等你下指令 | `prompt`：複製後立刻開始做這件事 |
| `/subtask <task>` | （必填） | 開一個繼承完整對話的背景子代理做 `task`，結果回到這個對話 |
| `/background [prompt]` | 把目前工作階段轉到背景跑 | `prompt`：轉背景前再交代一句。別名 `/bg` |
| `/btw [question]` | 顯示最近一次「順便問」的答案 | `question`：問個旁支問題，不會加進主對話 |
| `/export [filename]` | 開對話框選複製或存檔 | `filename`：直接存成這個檔 |
| `/copy [N]` | 複製最後一則回覆 | `N`：複製倒數第 N 則，例如 `/copy 2` |
| `/goal [condition\|clear]` | 顯示目前目標 | `condition`：設定目標，Claude 會跨回合做到達成為止；`clear`（或 `stop`、`off`、`cancel` 等）提前取消 |
| `/plan [description]` | 進入計畫模式 | `description`：進入計畫模式並立刻開始規劃這件事 |

### 模型、強度與畫面

| 指令 | 不加參數 | 參數與作用 |
|---|---|---|
| `/model [model]` | 開模型選單（存成預設） | `model`：直接切換，例如 `/model claude-opus-5-5` |
| `/effort [level\|auto\|status\|ultracode [on\|off]]` | 調整推理強度 | `low`～`xhigh`、`max`（只在本次）、`auto`；`status` 顯示目前值；`ultracode on/off` 開關 ultracode |
| `/fast [on\|off]` | 切換快速模式 | `on`／`off` 直接指定 |
| `/advisor [model\|off]` | 開選單 | 指定顧問模型（`fable`、`opus`、`sonnet` 或完整 ID）讓它在關鍵時刻給建議；`off` 關閉 |
| `/autocompact [auto\|<tokens>]` | 顯示目前自動壓縮門檻 | `<tokens>` 如 `500k`：context 用到多少就自動壓縮；`auto` 回到預設 |
| `/output-style [style]` | 列出輸出風格 | `style`：直接切換，例如 `/output-style concise` |
| `/color [color\|default]` | 隨機換提示列顏色 | `red`、`blue`、`green`… 指定顏色；`default` 還原 |
| `/tui [default\|fullscreen]` | 顯示目前畫面模式 | 切換終端機畫面模式並重新開啟 |
| `/voice [hold\|tap\|off]` | 開關語音輸入 | `hold` 按住說話、`tap` 點一下開始、`off` 關閉 |
| `/context [all]` | 用色塊顯示 context 用量 | `all`：展開每一項的明細 |

### 設定、擴充與連線

| 指令 | 不加參數 | 參數與作用 |
|---|---|---|
| `/config [key=value ...]` | 開設定面板 | `key=value`：直接改設定，例如 `/config theme=dark`；`/config --help` 列出可用的 key。別名 `/settings` |
| `/mcp [reconnect\|enable\|disable ...]` | 開 MCP 伺服器清單 | `reconnect <server>\|all` 重連；`enable`／`disable <server>\|all` 開關，不必開清單 |
| `/plugin [subcommand]` | 開 plugin 選單 | `list`、`install`、`enable`、`disable` 等子指令直接操作 |
| `/reload-plugins [--force]` | 重新載入 plugin | `--force`：即使會讓提示詞快取失效也照樣重載 |
| `/import [codex\|gemini\|cursor] [--dry-run] [--yes]` | 從其他 AI 工具匯入設定 | 指定來源；`--dry-run` 只預覽不寫入；`--yes` 跳過勾選畫面 |
| `/add-dir <path>` | （必填） | 加一個可讀寫的工作資料夾（打部分路徑可按 Tab 補全） |
| `/cd <path>` | （必填） | 把工作階段搬到另一個資料夾，對話保留 |
| `/update-config [request]` | 載入設定修改說明 | `request`：用一句話描述要改的設定，Claude 幫你改 `settings.json` |

### 檢查、除錯與回饋

| 指令 | 不加參數 | 參數與作用 |
|---|---|---|
| `/doctor [prompt-audit [path]]` | 檢查安裝、設定、`CLAUDE.md`，確認後才修。別名 `/checkup` | `prompt-audit`：改成檢查指示是否過時或衝突；`path`：只檢查某個位置（官方說明不詳；2026-11-18 實測 `prompt-audit` 預設只出報告與建議 diff、不自己改檔，細節見[另一份筆記](Claude-Code-斜線指令的參數-怎麼查-doctor-prompt-audit.md)） |
| `/debug [description]` | 開啟除錯紀錄並分析 | `description`：描述問題，讓分析聚焦 |
| `/bug [report]` | 開回報畫面。別名 `/share` | `report`：直接帶入回報內容 |
| `/feedback [report]` | 開草稿佇列或回饋畫面 | `report`：直接開回饋畫面並帶入內容 |

### 程式審查與自動化

| 指令 | 不加參數 | 參數與作用 |
|---|---|---|
| `/code-review [等級] [--fix] [--comment] [--max-findings n\|all\|default] [目標]` | 審查目前的 diff 找 bug。別名 `/review` | 等級 `low`～`max`（越高找得越多）、`ultra`（雲端多代理深度審查，會計費）；`--fix` 直接套用修正；`--comment` 貼到 PR；`--max-findings` 限制件數；目標可填 PR 編號、分支或路徑 |
| `/ultrareview [PR or branch]` | 雲端深度審查（`/code-review ultra` 的別名） | 指定 PR 或比較基準 |
| `/simplify [target]` | 找可精簡、重用的地方並修改 | `target`：指定路徑或 PR |
| `/batch <instruction>` | （必填） | 把大型修改拆成 5～30 份平行處理，例如 `/batch 把 src/ 改成 TypeScript` |
| `/loop [interval] [prompt]` | 自己決定間隔、跑內建維護提示 | `interval` 如 `5m`；`prompt` 要重複做的事。例：`/loop 5m 檢查部署好了沒` |
| `/schedule [description]` | 引導建立雲端排程 | `description`：直接描述排程內容 |
| `/autofix-pr [prompt]` | 雲端盯 PR，CI 失敗就自動修 | `prompt`：改變修的範圍，例如「只修 lint」 |

### 研究、設計與其他 skill 型指令

| 指令 | 不加參數 | 參數與作用 |
|---|---|---|
| `/deep-research <question>` | （必填） | 多方搜尋、交叉查證後寫出附來源的報告 |
| `/claude-api [子指令]` | 載入 Claude API 參考資料 | `migrate`、`upgrade`、`prompt-audit`、`cost-optimize`、`latency-optimize`、`build-eval` 等，各自做專門的事（細節見官方 Skills 頁） |
| `/design [brief]`、`/slides [brief]` | 開始設計稿／簡報 | `brief`：描述要做什麼。`/design consent`、`/design revoke` 是授權與撤銷 |
| `/design-sync [hint]` | 上傳設計系統到 Claude Design | `hint`：設計系統名稱 |
| `/dataviz [request]` | 載入圖表設計指引 | `request`：要做的圖表 |
| `/claude-in-chrome [task]` | 透過 Chrome 外掛操作瀏覽器 | `task`：要做的事 |

## 二、本機自訂指令（plugin／skill）

| 指令 | 參數 | 說明 |
|---|---|---|
| `/hookify [behavior]` | 選填文字（`argument-hint: Optional specific behavior to address`） | 有填：針對你描述的行為寫 hook 規則；沒填：分析這次對話找出該擋的行為 |
| `/learning-notes`、`/youtube-download`、`/my-skill` 等 | 沒有宣告 `argument-hint` | 指令後面的文字會整段當成補充說明交給 skill，沒有固定格式 |

> 查法：在 `~/.claude` 與 plugin 目錄搜尋 `argument-hint:` 與 `$ARGUMENTS`，2026-11-17 只找到 hookify 有宣告。

## 三、沒有參數的常用指令（打了就執行）

`/help`、`/status`、`/usage`（別名 `/cost`、`/stats`）、`/diff`、`/rewind`、`/memory`、`/permissions`、`/hooks`、`/skills`、`/skill-doctor`、`/reload-skills`、`/agents`、`/tasks`、`/init`、`/insights`、`/recap`、`/release-notes`、`/login`、`/logout`、`/theme`、`/statusline`、`/keybindings`、`/security-review`、`/run`、`/verify`、`/fewer-permission-prompts`、`/remote-control`、`/exit` 等。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| alias | 別名 | 同一個指令的另一個名字，例如 `/review` 等於 `/code-review`。 |
| subcommand | 子指令 | 接在主指令後、決定做哪件事的固定字，例如 `/mcp reconnect`。 |
| flag | 旗標 | 以 `--` 開頭的開關型參數，例如 `--fix`、`--dry-run`。 |

## 心得與注意事項

- 最常用到參數的：`/model`、`/effort`、`/compact`、`/clear`、`/resume`、`/context all`、`/code-review`、`/loop`。
- 會花錢或動到外部的參數要小心：`/code-review ultra`（雲端計費）、`--comment`（貼到 GitHub）、`--fix`（直接改檔）。依授權規則，貼 PR 留言、改檔前仍要自己確認。
- 官方文件更新很快（表中有很多「需要 v2.1.xxx 以上」），版本更新後用 `/release-notes` 看新增了什麼。
- 本表是 2026-11-17 從官方頁整理，參數說明是精簡改寫，細節以官方頁為準。

## 相關筆記

- [Claude Code 斜線指令的參數：怎麼查（以 /doctor prompt-audit 為例）](Claude-Code-斜線指令的參數-怎麼查-doctor-prompt-audit.md)：怎麼查參數、`/doctor` 的細節
- [Plugin、Hook、Skill 與 Connector 的差別](Plugin-Hook-Skill-與-Connector-的差別.md)：skill 型指令與 plugin 指令的來源

## 更新紀錄

- 2026-11-17：建立（來源：官方 Commands 頁、本機 skill／plugin 掃描）
- 2026-11-18：`/doctor` 列補上 prompt-audit 實測結論
