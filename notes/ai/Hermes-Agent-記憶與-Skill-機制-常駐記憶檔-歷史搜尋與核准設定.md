---
title: Hermes Agent 的記憶與 Skill 機制：常駐記憶檔、歷史搜尋與核准設定
category: ai
tags: [ai-agent, hermes-agent, agent-memory, skill, agent-harness]
created: 2026-11-20
updated: 2026-12-09
sources:
  - type: web
    title: "Hermes Agent 官方文件（index、memory、skills、security、configuring-models 五頁）"
    url: https://hermes-agent.nousresearch.com/docs
    date: 2026-11-20
related:
  - AI-agent-記憶層做法-檔案搜尋整理與-Obsidian-的位置.md
  - AI-任務交接要保住的狀態-HSC-Bench-與四項資訊.md
  - 雲端託管-Agent-的取捨-以-Grok-Bot-為例.md
  - Agent-Harness-模型外面那層軟體會不會消失.md
  - DeepSeek-Super-agent-Router-Worker-雙層與事件驅動架構.md
  - GSW-生成式語意工作區-RAG-的情節記憶加強版.md
  - 讓-AI-懂你的記憶系統-三層記憶-六種記憶與說明書.md
---

# Hermes Agent 的記憶與 Skill 機制：常駐記憶檔、歷史搜尋與核准設定

> **一句話摘要：** Hermes Agent 的「記憶」不是單一容量：每次都放進提示詞的常駐記憶檔很小（約 2,200／1,375 字元），但歷史對話可全文搜尋、外部記憶服務可並用；agent 能自己寫記憶與 skill，是否先審後寫由開關決定，預設不審。

`#ai-agent` `#hermes-agent` `#agent-memory` `#skill` `#agent-harness`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁（供應商自述） | Hermes Agent 官方文件：index、memory、skills、security、configuring-models | 2026-11-20 | [官方文件](https://hermes-agent.nousresearch.com/docs) |

另有 1 段私人 AI 對話作為來源，未公開。

> **讀取範圍與證據強度：** 以上全是 Nous Research 自己的文件（供應商自述）。memory、configuring-models 兩頁讀到全文；skills 只讀到前約 4 萬字元（全文約 7.1 萬）、security 只讀到前約 4 萬字元（全文約 8.9 萬），其餘是工具摘要。**沒讀到**：Memory Providers、Curator、local-models 三頁，GitHub 原始碼與發布頁。我沒有安裝或實測過 Hermes。授權 MIT（各頁頁尾自述）、模型無關是文件自述。

## 核心觀念

### 記憶分成「常駐」和「可查詢」兩種

使用者最容易誤會的點：Hermes 內建記憶檔很小，但不等於它「只記得這麼一點」。它把記憶分成性質不同的幾塊：

- **常駐記憶（每次都在提示詞裡）**：兩個檔案放在 `~/.hermes/memories/`。
  - `MEMORY.md`：agent 自己的筆記，上限 2,200 字元。
  - `USER.md`：使用者的檔案，上限 1,375 字元。
  - 兩個檔案在每次 session 開始時**整份**放進系統提示詞。所以才刻意設小：它每一輪都占提示詞空間。
- **可查詢記憶（要用時才去找）**：所有歷史對話存在本機 SQLite 資料庫（`~/.hermes/state.db`），用 FTS5 全文檢索，agent 用 `session_search` 工具查，沒有上面那種小上限。
- **外部記憶服務（provider）**：可以和內建檔案並用。文件列出 RetainDB、ByteRover 為內建支援，Honcho、Hindsight、Supermemory、Mem0、OpenViking、Holographic 可用 `hermes plugins install` 安裝；設定用 `hermes memory setup`。各 provider 的資料存哪裡，我沒讀到（NOT FOUND）。
- **Skill（程序性記憶）**：記的是「怎麼做事」的流程，不是事實，見下一節。

```mermaid
flowchart TB
  P[每次 session 的系統提示詞]
  M[MEMORY.md 2,200 字元<br/>USER.md 1,375 字元]
  S[(歷史對話 SQLite + FTS5)]
  X[外部記憶 provider<br/>Mem0、Honcho 等]
  K[skills 資料夾<br/>SKILL.md]
  M -->|session 開始時整份注入<br/>凍結快照| P
  S -.->|session_search 需要時才查| P
  X -.->|provider 提供的查詢| P
  K -.->|相符的 skill 才載入| P
```

*圖說：* 實線是「每次都放進提示詞」，只有兩個小檔案；虛線是「需要時才去找」，容量不受那兩個上限限制。圖中的 provider 與 skill 載入時機，是依文件摘要畫的簡化版（部分頁面只讀到工具摘要）。

### 常駐記憶檔怎麼運作

- **凍結快照**：session 開始時讀進提示詞的是當下的內容。這一輪中 agent 改了檔案，**檔案立刻更新，但提示詞要到下一個 session 才看得到新內容**。
- **只能 add、patch、remove**：agent 透過 `memory` 工具寫入，動作有新增、以子字串為準的修補、刪除；**沒有讀取動作、也沒有整段取代**（因為內容本來就在提示詞裡）。
- **滿了不自動整理**：寫入超過上限會回錯誤，要 agent 自己合併、精簡條目。
- **自動寫入**：agent 會主動存偏好、環境事實、使用者的糾正；每個回合後還有一個背景的「自我改進檢討」可能再寫記憶或 skill。完全相同的條目會被擋掉，內容會掃描注入與外洩的樣式。
- **可選的先審後寫**：設定 `memory.write_approval`（預設 `false`）改成 `true` 後，寫入先暫存，用 `/memory pending`、`/memory approve`、`/memory reject` 審核。

### Skill：agent 自己累積的做事流程

- agent 用 `skill_manage` 工具建立、修改、刪除 skill；系統提示詞會要它把不簡單的流程存起來。你也可以自己寫 `SKILL.md`、從 hub 或網址安裝、用 `/learn` 從資料做出 skill。
- 存放在 `~/.hermes/skills/`，格式是 `SKILL.md` 加 YAML frontmatter，文件說與 agentskills.io 的標準相容（所以和 Claude 的 skill 格式相近，但相容程度我沒驗證）。
- **預設可以自己寫**：`skills.write_approval` 預設 `false`。改成 `true` 後，寫入先放在 `~/.hermes/pending/skills/`，用 `/skills pending`、`/skills diff`、`/skills approve`、`/skills reject` 審核。
- 從 hub 安裝的 skill 會做安全掃描，信任等級分 builtin／official、trusted、community。另有「Curator」做背景維護，細節那頁我沒讀到。

### 指令核准與邊界（security 頁，只讀前半）

| 項目 | 文件說的做法 |
|---|---|
| 核准模式 `approvals.mode` | `smart`（預設）：由輔助模型評估風險，低風險自動放行、危險的拒絕、不確定的才問你；`manual`：危險指令一律問；`off`：不問（等同 `--yolo`） |
| 回應選項 | CLI：once、session、always（存進 `command_allowlist`）、deny（預設）；訊息通道回 yes／no；逾時 300 秒，逾時視為拒絕 |
| 硬性黑名單 | 一律擋，連 YOLO 也擋：`rm -rf /`、fork bomb、對磁碟的 `dd`、Windows 的 `format C:`、`Format-Volume`、`Clear-Disk`、`Restart-Computer`／`Stop-Computer` 等 |
| 自訂拒絕規則 | `approvals.deny`（glob 樣式），在 YOLO 與 `off` 之前就生效 |
| 容器後端 | docker、modal、daytona、vercel_sandbox 會**略過**危險指令檢查，理由是容器本身就是邊界；local 後端沒有隔離 |
| 檔案寫入保護 | `write_file` 和 `patch` 一律不准寫 `~/.ssh/`、`.env`、`~/.aws/` 等；但文件自己說終端機工具仍碰得到這些路徑，所以這只是縱深防禦，不是沙箱 |
| 訊息通道 | 預設拒絕，要設每個平台的授權名單，或用 1 小時內有效的配對碼 |
| 網路 | 預設擋 SSRF（`security.allow_private_urls: false`） |

### 資料放哪裡

預設都在本機 `~/.hermes/`：`.env`（API 金鑰）、`config.yaml`、`memories/`、`skills/`、`state.db`、`cron/jobs.json` 等。**但模型呼叫會把提示詞送到你設定的模型供應商**；文件也提醒，模型名稱帶 `-contributor` 後綴的，可能拿你的提示詞去訓練。支援的供應商文件提到 Nous Portal、OpenRouter、OpenAI、Anthropic、x-ai、DeepSeek、MiniMax、Ollama，以及自訂的 OpenAI 相容端點（完整清單我沒讀到）。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| Hermes Agent | Hermes 代理 | Nous Research 的開源 agent（MIT），主打持久記憶、自建 skill、多平台訊息閘道。 |
| frozen snapshot | 凍結快照 | session 開始時把記憶檔整份讀進提示詞；中途改檔案，要到下個 session 才看得到。 |
| FTS5 | SQLite 全文檢索 | SQLite 內建的全文搜尋功能；Hermes 用它搜尋歷史對話。 |
| memory provider | 外部記憶服務 | 與內建記憶檔並用的第三方記憶（Mem0、Honcho 等）。 |
| write_approval | 寫入核准開關 | 設定項；開啟後 agent 要寫記憶或 skill，先暫存等人審核；兩者預設都是關。 |
| approval mode | 核准模式 | 決定危險指令要不要問人：smart／manual／off。 |
| hardline blocklist | 硬性黑名單 | 一律擋下的毀滅性指令清單，連 YOLO 模式也擋。 |
| gateway | 訊息閘道 | 讓同一個 agent 透過 Telegram、Discord、Slack 等平台收發訊息的常駐程式（`hermes gateway`）。 |

## 設計個人 AI 時的參考（補充，非來源內容）

- **「常駐記憶很小」值得拿來當設計對照。** 如果要的是長期記憶、可攜，Hermes 的做法提醒一件事：要區分「每次都要帶著走的少量核心資訊」和「需要時才查的大量歷史」，兩者容量與成本完全不同。
- **把自己的 AI 放在這類 Harness 上還沒有實測。** 若走這條，長期記憶多半要放在外部記憶服務或自己的資料庫，再接進去，而不是塞進那兩個小檔案。
- **預設太寬鬆，和嚴格的治理要求落差大。** 記憶與 skill 的寫入預設都不用審、指令核准預設是「由模型自己判斷風險」。若評估時採用，這些預設都要先改（至少 `write_approval` 開啟）。這是我的判斷，不是文件的建議。

## 心得與注意事項

- **供應商自述不等於實測。** 文件說「預設 smart 模式」「硬性黑名單一律擋」，實際行為我沒驗證過；要用到正式決定前，得由非起草者獨立核驗。
- **兩個數字別誤讀：** 2,200 與 1,375 是兩個常駐記憶**檔案**的字元上限，不是 Hermes 能記住的總量。我在對話一開始就把它寫成「記憶容量極小」，被你追問後才發現太籠統，已改成區分常駐與可查詢。
- **gateway 與排程我只看過搜尋摘要。** 平台數量各頁說法不同（15+ 或 21+），要用的話以最新文件為準。
- 對話中我最初的比較有三處不準確，查證後已更正：Hermes 並非「靠使用者自己把關」（有核准模式與黑名單）；記憶並非全綁自家（可接外部 provider）；也不能說它整體記憶很小。

## 相關筆記

- [AI 任務交接要保住的狀態：HSC-Bench 與四項資訊](AI-任務交接要保住的狀態-HSC-Bench-與四項資訊.md)：常駐記憶加日誌用在交接時，要寫清楚的四項
- [雲端託管 Agent 的取捨：以 Grok Bot 為例](雲端託管-Agent-的取捨-以-Grok-Bot-為例.md)：同一次對話的另一個對照案例：Hermes 偏本機自管、Grok Bot 是供應商託管
- [Agent Harness：模型外面那層軟體會不會消失](Agent-Harness-模型外面那層軟體會不會消失.md)：Hermes 就是一種現成的 harness；「在哪裡跑、能碰什麼、花多少錢」的框架
- [DeepSeek Super-agent：Router／Worker 雙層與事件驅動架構](DeepSeek-Super-agent-Router-Worker-雙層與事件驅動架構.md)：另一個 agent 架構，Hermes 的核准機制可和它的 Watchdog 設計對照
- [GSW 生成式語意工作區：RAG 的情節記憶加強版](GSW-生成式語意工作區-RAG-的情節記憶加強版.md)：長期記憶的另一種做法，和 Hermes 的「常駐檔＋全文搜尋」對照
- [讓 AI 懂你的記憶系統：三層記憶、六種記憶與說明書](讓-AI-懂你的記憶系統-三層記憶-六種記憶與說明書.md)：課程講者的三層記憶與說明書做法，和常駐記憶加可搜尋歷史可互相對照
- [AI agent 記憶層做法：檔案、搜尋、整理與 Obsidian 的位置](AI-agent-記憶層做法-檔案搜尋整理與-Obsidian-的位置.md)：七種記憶做法的全貌，常駐小檔＋搜尋是其中兩種

## 更新紀錄

- 2026-11-20：建立（來源：Hermes Agent 官方文件五頁、Claude 對話（標題未公開））
- 2026-11-28：加相關筆記連結（來源：Claude 對話（標題未公開））
- 2026-11-29：相關筆記加上〈讓 AI 懂你的記憶系統：三層記憶、六種記憶與說明書〉
- 2026-12-09：相關筆記加上〈AI agent 記憶層做法：檔案、搜尋、整理與 Obsidian 的位置〉
