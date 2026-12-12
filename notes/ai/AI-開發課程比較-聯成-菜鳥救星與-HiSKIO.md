---
title: AI 開發課程比較：聯成、菜鳥救星與 HiSKIO
category: ai
tags: [ai, 課程, agent, harness, rag, claude-code, mcp, 學習規劃]
created: 2026-11-14
updated: 2026-11-14
sources:
  - type: web
    title: "聯成電腦學員專區：多元技能課程"
    url: https://member.lccnet.com.tw/Elearn/Elearn
    date: 2026-10-21
  - type: web
    title: "菜鳥救星（Schooler）影音課程"
    url: https://live.rookiesavior.net/Courses?type=broadcast
    date: 2026-11-11
  - type: web
    title: "Loop × Harness：AI 駕馭深度實戰（HiSKIO 2565）"
    url: https://hiskio.com/courses/2565
    date: 2026-10-24
  - type: web
    title: "Claude Code 深度應用：打造 AI 時代百倍產能的工程師工作流（HiSKIO 2475）"
    url: https://hiskio.com/courses/2475
    date: 2026-10-24
  - type: web
    title: "張維元｜RAG 精準搜尋實戰（HiSKIO 2533）"
    url: https://hiskio.com/courses/2533
    date: 2026-10-24
  - type: web
    title: "Claude Code 實戰：12 小時打造會自己賺錢的 AI SaaS（HiSKIO 2540）"
    url: https://hiskio.com/courses/2540
    date: 2026-10-24
related:
  - Agent-Harness-模型外面那層軟體會不會消失.md
---

# AI 開發課程比較：聯成、菜鳥救星與 HiSKIO

> **一句話摘要：** 沒有任何一門課會交給你「一句話從需求跑到上線」的現成流水線；每門課只補其中幾個零件，選課要看「它補哪一段、和已有的課重不重疊」，把零件串起來是自己的工作。

`#課程` `#agent` `#harness` `#rag` `#claude-code`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | 聯成學員專區多元技能課程 | 2026-10-21 | [學員專區](https://member.lccnet.com.tw/Elearn/Elearn) |
| 網頁 | 菜鳥救星影音課程 | 2026-11-11 | [課程列表](https://live.rookiesavior.net/Courses?type=broadcast) |
| 網頁 | HiSKIO 四門課程頁 | 2026-10-24 | [2565](https://hiskio.com/courses/2565)・[2475](https://hiskio.com/courses/2475)・[2533](https://hiskio.com/courses/2533)・[2540](https://hiskio.com/courses/2540) |

另有 1 段私人 AI 對話作為來源，未公開。

> 課程內容都是依課程頁的大綱與簡介判斷，沒有實際播放影片；教學品質無法從大綱保證。HiSKIO 2475 的部分另外參考講師對課前問題的回覆。

## 核心觀念

### 選課的判斷方式

- **先看它補哪一段**：把想做到的事（例如「一句話交代、AI 做到上線」）拆成環節，再看每門課涵蓋哪幾個環節，而不是看課名。
- **再看重疊度**：觀念重疊不代表可以二選一；要分清楚是「同一件事講兩次」，還是「一門講原理、一門給能直接用的設定」。
- **最後看學習方式合不合**：同樣內容，資訊密度高、大量研究數據的課，和圖解、照設定檔就能跑通的課，對「一次一小步」的學法效果差很多。
- **募資倒數不可信**：HiSKIO 課程頁的募資倒數多次重新開始，不能當成真正截止時間。

### 三個平台

| 平台 | 規模 | 費用與權限 | 備註 |
|---|---|---|---|
| 聯成學員專區「多元技能課程」 | 121 門影音課 | 全部標示免費；部分課要第三方工具費用（Cursor、Claude／OpenAI API、Gemini） | 5 門「AI應用規劃師」沒有歸到任何分類，只能翻全部課程或用連結 |
| 菜鳥救星（Schooler）影音課 | 22 頁去重後 255 門（144 門語言課、111 門技術與職場課） | 課程頁公開不必登入；外語課標示 Plus+ 會員專屬 | 聯成學員專區的建議課 17 門中有 16 門也在這裡（760 Codex 不在） |
| HiSKIO | 付費課 | 單買或募資價；不限時間觀看 | 合購方案很多，不建議為了折扣一起買 |

### 「一句話到上線」各環節由哪門課補

| 流程環節 | Claude Code 深度應用（HiSKIO 2475） | 指揮AI團隊（聯成 762） | Loop × Harness（HiSKIO 2565） |
|---|---|---|---|
| 拆需求、定計畫 | Plan Mode | 規格驅動、任務相依圖，比較深 | 標準卡、規格範本 |
| 規則檔 | CLAUDE.md | 分層記憶、AGENTS.md | 專案憲法 |
| 自動測試 | **Playwright MCP 瀏覽器測試、Hook 自動跑 lint 與測試、Sub-Agent 平行 E2E，附完整設定檔** | Hook 機制講得深，偏原理 | 評估集、獨立評審（驗產出品質，不是程式測試） |
| 上線後監控 | **Sentry MCP** | 無 | 無 |
| 部署 | 自訂指令包成一鍵部署到 Vercel | 改講 CI | 無 |
| 多項功能依序做、逐項驗收 | 不教（講師自承要自己組） | Agent Teams 任務相依、驗證閘門 | 驗收關卡、跑幾輪一定停 |
| 審查與安全 | Hook 資安預檢 | CI 審查、Claude × Codex 互審、Sandbox 權限 | 權限防護 |

### 各組比較的結論

- **762 指揮AI團隊 vs Loop × Harness：互補多於重疊。** 重疊在規則檔、定義「做對」、獨立審查、權限與成本、多 AI 分工、人工把關。762 獨有 Claude Code／Codex 底層機制（context 失效、prefix cache、Hook 退出碼、worktree、Dynamic Workflow）、GitHub Actions 審查、供應鏈攻擊與 prompt injection；Harness 獨有評估集＋Rubric、失敗分析表、Loop 長時間運轉設計，而且不綁工具。
- **762 vs 2475：第 2、4、5 章大多重疊，762 更深。** 2475 的獨特價值是第 3 章（Playwright、Sentry MCP）和完整可照做的設定檔；圖解、節奏平緩。
- **聯成 578 LlamaIndex × RAG vs HiSKIO RAG 精準搜尋（2533）：不同講師、不同重點。** 重疊在切分與檢索基礎、Rerank、量化評估、知識圖譜。578 獨有 FAISS／Qdrant 持久化、多種進階檢索器、CLIP 圖片檢索、MLflow；2533 獨有 Agentic Search、使用者回饋自我學習、A/B 實驗方法、Embedding 與向量資料庫的成本取捨。
- **HiSKIO Claude Code 實戰 SaaS（2540）：聯成完全沒有對應課。** 教金流（Stripe、綠界）、三種收費模式、正式上線、找付費用戶；金流串接本質是 API／webhook 整合。代價是自營 SaaS 的長期維護，以及建議訂 Claude Max。
- **菜鳥救星 Claude x Obsidian 第二大腦 vs 聯成 759 Claude Agent 實戰入門：** 和 759 第 5–8 堂重疊，但更深：三層知識庫、CLAUDE.md、Skills 製作、MCP 與連接器取捨、例行工作、AGENTS.md 與 Skills 跨工具共用。
- **聯成「AI應用規劃師」5 門：** 內容是 Power BI、Leonardo、Canva、Excel 等工具操作，比較接近 iPAS 初級，和中級考科（人工智慧技術應用與規劃＋大數據或機器學習擇一）對不上。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| Plan Mode | 計畫模式 | Claude Code 先拆需求、列出計畫，確認後才動手改檔案的模式。 |
| Playwright MCP | 瀏覽器操作 MCP | 讓 AI 透過 MCP 自己開瀏覽器、點擊與檢查畫面，用來做端對端測試。 |
| Sentry MCP | 錯誤監控 MCP | 讓 AI 讀取 Sentry 收集的線上錯誤紀錄，上線後發現問題再回頭修。 |
| E2E test（end-to-end test） | 端對端測試 | 從使用者角度實際操作整個流程（例如開頁、登入、送出）來驗證功能。 |
| Sub-Agent | 子代理 | 主 agent 派出去處理單一任務的分身，有自己的 context 與權限，可平行執行。 |
| Agent Teams | 代理團隊 | Claude Code 讓多個隊友 agent 共用任務清單、處理任務相依與完成驗收的機制。 |
| evaluation set（golden set） | 評估集（黃金考題） | 一組固定考題，每次改動都重考一次，用來確認沒有越改越糟。 |
| rubric | 評分表 | 把「好」拆成可打分的等級，讓品質能用數字比較。 |
| Hard Stop | 停損線 | 規定 Loop 跑幾輪、花多少就一定停，避免空轉燒錢。 |
| RAGAS | RAG 評估框架 | 用忠實度、相關性、上下文召回等指標量化 RAG 回答品質的工具。 |
| rerank | 重排 | 先粗略檢索一批結果，再用另一個模型重新排序，提高最相關結果的排名。 |
| Agentic Search | 代理式搜尋 | 讓 agent 多步推理、自己決定下一次要查什麼的搜尋方式。 |

## 圖解

```mermaid
flowchart LR
  A[一句話需求] --> B[拆需求與計畫]
  B --> C[規則檔與記憶]
  C --> D[實作與分工]
  D --> E[自動測試]
  E --> F[部署]
  F --> G[上線後監控]
  E -. 測試失敗、lint 錯誤 .-> D
  G -. 線上錯誤 .-> D
  D --> H{逐項驗收與停止條件}
  H -- 需求不明、金鑰權限、架構取捨、最終驗收 --> I[交給人判斷]
  B --- c1[762 規格驅動／Harness 標準卡／2475 Plan Mode]
  E --- c2[2475 Playwright MCP、Hook、Sub-Agent]
  G --- c3[2475 Sentry MCP]
  H --- c4[762 驗證閘門／Harness 驗收關卡與 Hard Stop]
```

*圖說：* 把「一句話到上線」拆成環節，下方灰框標出哪門課補哪一段。虛線是 AI 能自己修的迴圈（有明確錯誤訊息時）；菱形是人工把關的分界，來自 2475 講師的回覆。「誰串起整條線」這件事沒有任何一門課教，是自己的個人 AI 專案要做的部分（圖的結構為對話中的整理，非課程原文）。

## 心得與注意事項

- **人工把關的分界可以直接沿用**：講師建議「有明確錯誤訊息的問題（測試失敗、lint、建置錯誤）讓 AI 自己修；需求不明、外部服務權限或金鑰、架構取捨、上線前最終驗收交給人」。這和我「高風險操作需核准」的原則一致，可寫進停止條件。
- **工具綁定程度不同**：2475、762 綁 Claude Code（MCP 設定可搬到其他支援 MCP 的工具，Hook、Sub-Agent 是 Claude Code 專屬寫法）；Loop × Harness 不綁工具。我的方向是不綁單一工具，所以方法論課優先於工具課。
- **課程頁的字樣可能過時**：菜鳥救星英語面試課的介紹頁寫「課程內容準備中」，但進教室後已有 10 堂影片；聯成 762 第 11 堂原本標「即將上線」，10/24 已上線。判斷前最好進教室確認。
- **課程範例不要直接當作品**：照課程做出的原版和老師範例太像、也可能有著作權問題；改造成自己的情境後才放公開 repo。
- **以上比較是 AI 依大綱整理的判斷**：課程內容的實際深度、講師節奏，要看過試看或第一堂才知道；HiSKIO 評價數也不多（Harness 只有 1 則）。

## 相關筆記

- [Agent Harness：模型外面那層軟體會不會消失](Agent-Harness-模型外面那層軟體會不會消失.md)：Harness、Loop 是什麼，以及當初評估 Loop × Harness 課程的背景

## 更新紀錄

- 2026-11-14：建立（來源：Claude 對話（標題未公開）、聯成／菜鳥救星／HiSKIO 課程頁）
