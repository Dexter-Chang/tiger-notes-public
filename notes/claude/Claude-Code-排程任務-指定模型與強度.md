---
title: Claude Code 排程任務：指定模型與強度
category: claude
tags: [claude, claude-code, 排程任務, 模型, effort]
created: 2026-10-25
updated: 2026-10-27
sources: []
related:
  - Claude-Skill-載入與可見範圍.md
  - ../mcp/Tool-與-Skill-的分工.md
---

# Claude Code 排程任務：指定模型與強度

> **一句話摘要：** 在 Code 分頁建立的排程任務，可以在它的 `SKILL.md` 開頭加 `model: haiku` 指定模型（實測有效）；加 `effort: low` 指定強度則**沒有效**，強度仍是預設的 medium。另外，**一般對話**的預設強度如果被固定住，是寫在 `~/.claude/settings.json` 的 `modelSettings`，刪掉那段就回到預設。

`#claude` `#claude-code` `#排程任務` `#模型` `#effort`

## 來源

另有 2 段私人 AI 對話作為來源，未公開。

另外參考了同一天稍早的另一個對話，那裡第一次討論這個問題、提出 `model: haiku` 的構想但沒有實測。

## 核心觀念

### 排程任務存在哪裡

| 在哪裡建立 | 存在哪裡 | 能改設定檔嗎 |
|---|---|---|
| **Code 分頁** | 本機 `C:\Users\<user>\.claude\scheduled-tasks\<任務名稱>\SKILL.md` | 能，直接編輯這個檔案 |
| **Chat 分頁** | 不在這台電腦上（推測存在帳號上） | 不能，只能用 Chat 分頁的介面 |

- Code 分頁的排程任務**借用 skill 的檔案格式**：開頭的前置資料（frontmatter）放名稱、說明等設定，下面是每次執行要做的事。
- 它**不會被當成一般 skill 載入**：一般 skill 只從 `~/.claude/skills/`、專案的 `.claude/skills/`、外掛和帳號載入，`scheduled-tasks\` 不在其中。只有排程功能在時間到時會去讀它。
- Chat 分頁的部分是推測：電腦上 Chat 分頁的排程紀錄檔（`local-agent-mode-sessions\...\scheduled-tasks.json`）是空的，最後修改是 9/26，但使用者當天確實在 Chat 分頁建了任務。

### 建立工具本身不能選模型

用 Claude 建立排程任務時，只能設定名稱、說明、執行內容、時間（每天幾點、只跑一次或只能手動）和要不要通知，**沒有模型和強度的選項**。沒有指定時，任務沿用 App 的預設，也就是輸入框旁模型選單上次選的模型。

### 實測結果

| 次數 | `SKILL.md` 開頭加了什麼 | 實際模型 | 實際強度 |
|---|---|---|---|
| 第 1 次 | `model: haiku` | `claude-haiku-5-5` | medium |
| 第 2 次 | `model: haiku`＋`effort: low` | `claude-haiku-5-5` | medium（沒變） |

當時 App 預設是 Opus 5.5，所以 `model:` 確實生效；`effort:` 則完全沒作用，連實際送給模型的請求裡都還是 medium。

**實用結論（排程任務）**：像「每天查一次網頁」這種輕量任務，用 `model: haiku` 就能省下大部分用量，強度停在 medium 影響不大。比起換模型，**把執行頻率設低**（例如一天一次）效果更明顯。

### 全域預設強度：settings.json 的 modelSettings

每個新對話一開始都是同一個偏高的強度（例如 xhigh），原因是使用者層級設定檔 `C:\Users\<user>\.claude\settings.json` 裡有這一段：

```json
"modelSettings": {
  "claude-opus-5-5": {
    "effortLevel": "xhigh"
  }
},
```

- `modelSettings` 依**模型 ID** 分開設定，上面這段只影響 Opus 5.5。
- **要回到預設**：把整段刪掉（含結尾逗號）。只對之後開的新對話有效，已經開著的對話維持原強度。
- 這個檔案是 Claude Code（Code 分頁和終端機）共用的；網頁版 claude.ai 的強度是另外的設定。
- 2026-10-27 已刪除這段，Opus 5.5 改回預設強度。

**確認「真的都是預設」要檢查的地方**（越上層越優先，任何一層有固定值都會蓋過預設）：

| 位置 | 看什麼 |
|---|---|
| 系統管理設定 `C:\Program Files\ClaudeCode\managed-settings.json` | 有沒有 effort 相關設定（這台電腦沒有這個檔） |
| 使用者設定 `~/.claude/settings.json`、`~/.claude/settings.local.json` | `modelSettings` 裡的 `effortLevel` |
| 各專案 `<專案>/.claude/settings*.json` | 同上 |
| 環境變數（目前、使用者、系統三層） | 名稱含 `EFFORT` 的變數 |
| `~/.claude/skills`、`~/.claude/agents` 的 `.md` 開頭 | `effort:` 欄位 |

`~/.claude.json` 裡也搜得到 effort 字樣，但那是 App 存的提示視窗文字和功能開關，不是強度設定，不用改。

### 怎麼確認實際用了哪個模型

不要只問模型「你是哪個模型」：模型對自己的回答不一定可靠，也看不到自己的強度設定。可靠的證據有兩個：

1. **App 記錄的對話設定**：在任何 Code 對話請 Claude 用 session 工具查詢那次執行，會回傳 `model` 和 `effort` 欄位，還會標明是由哪個排程任務啟動的。
2. **本機的對話紀錄檔**：每個 Code 對話在 `C:\Users\<user>\.claude\projects\<資料夾名稱>\<對話 ID>.jsonl` 存一份紀錄。用記事本搜尋：
   - `"model"`：每一則回覆是哪個模型產生的。
   - `"effort"`：實際送出的請求裡寫著 `output_config` 的 `effort` 值。

   `<資料夾名稱>` 是對話工作資料夾的路徑，把 `:`、`\` 換成 `-`。沒指定資料夾的對話，App 會自動為它建一個資料夾，紀錄檔一樣存在這裡。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| scheduled task | 排程任務 | 在指定時間（或手動按「立即執行」）自動開一個新對話、執行固定指令的功能。 |
| effort | 推理強度 | 模型回答前思考多深的設定（low、medium、high 等），越高越花用量。 |
| modelSettings | 模型個別設定 | `settings.json` 裡依模型 ID 分開寫的設定區，`effortLevel` 可固定該模型新對話的預設強度。 |
| frontmatter | 前置資料 | `SKILL.md` 最上方 `---` 包住的設定區，`model:` 就寫在這裡。 |
| transcript（.jsonl） | 對話紀錄檔 | Claude Code 每個對話的完整紀錄，一行一筆，含實際送出的請求參數。 |

## 操作流程

**讓 Code 分頁的排程任務改用 Haiku**

1. 在 **有指定資料夾的** Code 對話裡建立排程任務（原因見下方注意事項）。
2. 打開 `C:\Users\<user>\.claude\scheduled-tasks\<任務名稱>\SKILL.md`，在開頭設定區加一行：
   ```markdown
   ---
   name: model-setting-test
   description: 測試排程任務的 SKILL.md 裡 model: 欄位是否生效（只手動執行）
   model: haiku
   ---
   ```
3. 手動執行一次（側邊欄「排程」→ 該任務 →「立即執行」）。
4. 請 Claude 查那次執行的模型與強度，或自己搜尋紀錄檔裡的 `"model"`。

## 圖解

```mermaid
flowchart TD
  A[建立排程任務<br>建立工具沒有模型選項] --> B[SKILL.md 開頭加 model: haiku]
  B --> C[手動執行一次]
  C --> D{查實際設定}
  D -->|model| E[claude-haiku-5-5：生效]
  D -->|effort| F[medium：維持預設]
  B --> G[再加 effort: low]
  G --> H[再執行一次]
  H --> I[effort 仍是 medium：無效]
```

*圖說：* 這次的實驗流程。`model:` 改變了實際使用的模型；`effort:` 加了之後強度不變，所以目前沒有找到讓單一排程任務用 low 強度的方法。

## 心得與注意事項

- **在沒指定資料夾的對話裡建排程任務，任務會綁在那個對話的臨時資料夾**：任務本身（`SKILL.md`）和紀錄檔不會被刪，但刪掉那個對話時，臨時資料夾跟著消失，之後任務就跑不起來。要長期用的任務，請在有指定專案資料夾的對話裡建立。
- 排程任務只在 Claude App 開著時執行；時間到了 App 沒開，會等下次開啟時補跑。每次執行都是全新的對話，不記得之前的內容，所以指令要寫完整。
- 建立任務的對話如果是 Auto 權限模式，任務也會存成 Auto 模式，可以在 App 裡編輯任務改掉。
- 一開始的說法是「`model:` 有機會生效、強度不確定」，經過兩次實測才確定，**這類設定以實測為準**。
- 這次留了一個只能手動執行的測試任務「模型設定測試」（`model-setting-test`），不會自動執行；不需要時可以刪除。

## 相關筆記

- [Claude Skill 載入與可見範圍](Claude-Skill-載入與可見範圍.md)：一般 skill 從哪些位置載入，排程任務為什麼不在其中
- [Tool 與 Skill 的分工](../mcp/Tool-與-Skill-的分工.md)：來自同一個對話
- [Claude Code 權限規則：deny、ask 與自動模式](Claude-Code-權限規則-deny-ask-與自動模式.md)：同一份 `~/.claude/settings.json` 裡的權限規則、`autoMode` 與 hook

## 更新紀錄

- 2026-10-25：建立（來源：Claude 對話（標題未公開））
- 2026-10-27：新增「全域預設強度：settings.json 的 modelSettings」與設定分層檢查清單
