---
title: DeepSeek Super-agent：Router／Worker 雙層與事件驅動架構
category: ai
tags: [ai-agent, agent-harness, multi-agent, deepseek, 架構設計]
created: 2026-11-15
updated: 2026-12-10
sources:
  - type: web
    title: "從對話框到全天候協作者：解構 DeepSeek Harness「Super-agent」架構與企業落地真相"
    url: https://ai-coding.wiselychen.com/deepseek-harness-super-agent-architecture/
    date: 2026-11-15
  - type: web
    title: "deepseek-ai/dsh-superagent-prototype（GitHub README）"
    url: https://github.com/deepseek-ai/dsh-superagent-prototype
    date: 2026-11-15
related:
  - 軟體工程與-AI-多代理角色-定義生命週期與分工模式.md
  - Agent-Harness-模型外面那層軟體會不會消失.md
  - GSW-生成式語意工作區-RAG-的情節記憶加強版.md
  - Claude-指揮-Codex-用-codex-exec-做唯讀派工.md
  - ../claude/Claude-Code-Remote-Control-從外面用家裡電腦.md
  - Hermes-Agent-記憶與-Skill-機制-常駐記憶檔-歷史搜尋與核准設定.md
  - 把工作交給-AI-能交什麼-怎麼交辦-先自動化哪件.md
---

# DeepSeek Super-agent：Router／Worker 雙層與事件驅動架構

> **一句話摘要：** 同時跑很多個 AI 任務時，瓶頸是人的注意力，不是模型；DeepSeek 的解法是把「跟人溝通、派工」的 Router 和「實際動手」的 Worker 拆成兩層，用事件觸發取代人下指令，代價是 token 用量變成 2～4 倍。

`#ai-agent` `#agent-harness` `#multi-agent` `#deepseek` `#架構設計`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁（二手解讀） | Wisely Chen〈從對話框到全天候協作者：解構 DeepSeek Harness「Super-agent」架構與企業落地真相〉 | 文章 2026-11-05，閱讀 2026-11-15 | [原始網址](https://ai-coding.wiselychen.com/deepseek-harness-super-agent-architecture/) |
| 網頁（原型程式碼） | deepseek-ai/dsh-superagent-prototype README | 2026-11-15 | [GitHub](https://github.com/deepseek-ai/dsh-superagent-prototype) |

另有 1 段私人 AI 對話作為來源，未公開。

**原始論文**：DeepSeek Harness 團隊〈Exploring Super-agent Design: Towards a More Autonomous Agent System〉，各報導寫 2026-10-31 或 11-01 發表。**我沒找到論文原文的網址**，二手文章只連到 [X 帳號首頁](https://x.com/DeepSeekHarness)。下面的數字都轉引自二手文章，**未對原文核對**。

其他參考：[INSIDE 報導](https://www.inside.com.tw/article/42792-deepseek-super-agent-router-worker-ai-agent)、[SCMP 報導](https://scmp.com/tech/article/3372884/deepseek-unveils-ai-super-agent-coding-race-openai-anthropic)；二手文章列為延伸閱讀的 [HarnessMM（arXiv:2610.32813）](https://arxiv.org/abs/2610.32813) 是另一篇研究（重用已確定的決策來省 token），不是 Super-agent 的一部分。

## 核心觀念

### 問題：多工時卡的是人

- 一次只做一件事時，瓶頸是**模型夠不夠聰明**；同時做很多件事時，瓶頸變成**人的注意力**。論文估計一個人大約只顧得了 **3～5 個 session**。
- 現在的 coding agent（CLI、編輯器外掛）多半綁在**單一 session**：長任務會卡住前台、電腦關機任務就斷。
- 論文要的四種特質：**連續**（跨 Slack、PR、Email 都是同一個有記憶的 agent）、**高並發**（前台不被後台卡住）、**主動**（看到事件自己動，不等人下指令）、**常駐自癒**（雲端迴圈和本機脫鉤，外部監控自動修復）。

### 架構重點

| 元件 | 做什麼 | 為什麼這樣設計 |
|---|---|---|
| **Router（路由層）** | 長期存在，接所有管道的訊息，掌握全局記憶，負責派工 | **沒有工具、不執行**（連 Bash 都沒有），所以可以用便宜、反應快的小模型 |
| **Worker（工作者層）** | 每個任務一個隔離 session，帶完整工具與強模型 | **不直接跟人說話**：中間的推理和錯誤不外送，只交摘要給 Router 代發 |
| **事件觸發** | 輸入改成事件流：聊天、PR 留言、CI 失敗、行事曆提醒 | 先用程式規則篩（**Fast Path**：來源群組、白名單、權限），大部分閒聊在呼叫模型前就丟掉；剩下的才交給模型判斷（**Slow Path**） |
| **Pass-through（直通）** | Worker 建好後直接訂閱它負責的 PR 或討論串，後續訊息不經 Router | 拿掉它，Router 決策次數多約 30%、token 多約 37% |
| **批次處理** | 突發的多個事件在下一輪合併成一次請求 | 事件從每分鐘 1 個增到 40 個時，每個決策的平均耗時從 6.4 秒降到 1.6 秒 |
| **上下文三招** | **Inline**：馬上會用到的直接放進 context；**Spill**：長資料放外部，只留指標；**Chain of Recall**：每個事件、討論串、Worker 都有全域 ID，需要時沿著 ID 一層層查 | 把 context window 當快取用，借用虛擬記憶體的想法 |
| **非同步迴圈** | 動作拆成 `start()`（立刻回 Started）與 `stop()`，完成時以新事件回來 | 傳統 ReAct 迴圈是「等工具做完才能說話」，這樣前台可以繼續對話、插隊 |
| **通道分級** | 即時群聊限 100 字、只報結論；PR、Email 才寫重現步驟與測試證據 | 依讀者的注意力成本決定寫多長 |
| **BYOM** | 雲端 agent 迴圈透過本機輕量 daemon 在工程師電腦上執行指令 | 能用到本機沒 commit 的程式碼、內網、特殊硬體；daemon 本身不存狀態 |
| **Watchdog** | 另一個 LLM 定期檢查 Worker 有沒有實質進展 | 抓「反覆讀同一個檔又刪掉」這類空轉，和偏離目標（goal drift）；只看心跳沒有意義 |

### 實驗結果（轉引，未核對原文）

300 個混合事件（閒聊、追問、取消、CI 訊息，約 20 個真實需求），每種架構跑 5 次取平均：

| 架構 | p50（分） | p95（分） | Cache-read token |
|---|---|---|---|
| Super-agent 完整版 | 12.4 | 15.7 | 23.2M |
| 拿掉 Pass-through | 12.6 | 15.5 | 31.8M |
| 單 session＋要求委派的提示詞 | 13.8 | 29.0 | 10.8M |
| 單 session＋中立提示詞 | 20.4 | 29.5 | 6.1M |

讀法：

- **只靠提示詞叫模型「把工作交出去」不可靠**：中立提示詞下模型 5 次都自己動手，被新訊息打斷；強制委派也還有 1 次自己做，拖出長尾。雙層架構是**從系統上拿走 Router 的執行權**，p95 才穩。
- **快是用 token 換的**：完整版是兩種單 session 的 2.1 倍與 3.8 倍。

### 原型的實際狀況

- `dsh-superagent-prototype`：MIT 授權、TypeScript／Node 生態（從設定檔推測），**README 明寫是研究原型、不是 DeepSeek 正式產品**。2026-11-15 查得 HEAD `8c32a9d`，頁面顯示只有 1 個 commit。
- README 首頁描述的是「針對單一 GitHub repo 的主動式 coding agent」：監聽 GitHub（可選接 Feishu）、開工作項目、在獨立 session 執行、回原對話（例如開 PR），網頁面板列出要人處理的事。
- README 首頁**沒提到** Router／Worker、Pass-through、BYOM、Watchdog 這些用語；報導說論文的部分設計是未來方向，原型還沒做。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| Super-agent | 超級代理 | DeepSeek 提出的常駐、事件驅動、能同時處理多任務的 agent 系統設計。 |
| Router／Worker | 路由層／工作者層 | 雙層架構：Router 只溝通與派工、沒有工具；Worker 隔離執行、不直接對人。 |
| Fast Path／Slow Path | 快速路徑／慢速路徑 | 事件先用程式規則篩（快、便宜），通過的才給模型判斷（慢、花錢）。 |
| Pass-through | 直通 | Worker 直接訂閱自己負責的討論串，後續訊息不經 Router 轉手。 |
| Chain of Recall | 引用鏈回溯 | 用全域 ID 把事件、討論串、Worker、PR 串成引用圖，需要時沿圖查找。 |
| Spill | 溢出到外部 | 長資料存在 context 之外，context 只留指標。 |
| BYOM（Bring Your Own Machine） | 自帶機器 | 雲端 agent 透過本機 daemon，在使用者自己的電腦上執行指令。 |
| Watchdog | 看門狗（語意監控） | 用另一個 LLM 檢查 Worker 是否空轉或偏離目標，不只是檢查有沒有在跑。 |
| goal drift | 目標漂移 | agent 做著做著偏離原本任務的現象。 |
| p50／p95 | 中位數／第 95 百分位 | 一半的任務在 p50 內完成；95% 的任務在 p95 內完成，用來看「最慢的那批」。 |

## 圖解

```mermaid
flowchart LR
  E[事件：聊天、PR 留言、CI 失敗] --> F{Fast Path<br/>程式規則}
  F -- 丟棄 --> X[不處理]
  F -- 通過 --> R[Router<br/>小模型、無工具]
  R -- 派工 --> W1[Worker A<br/>隔離 session、完整工具]
  R -- 派工 --> W2[Worker B]
  W1 -- 摘要 --> R
  W2 -- 摘要 --> R
  R -- 依通道分級回報 --> H[人]
  E -. 已訂閱的討論串直通 .-> W1
  WD[Watchdog<br/>另一個 LLM] -. 巡檢進展 .-> W1
  WD -. 巡檢進展 .-> W2
```

*圖說：* 事件先經程式規則過濾，再由沒有工具的 Router 決定派給哪個 Worker；Worker 只把摘要交回 Router，由 Router 依管道決定怎麼回報給人。已經有 Worker 負責的討論串，後續訊息直通該 Worker（虛線）。Watchdog 從旁檢查 Worker 有沒有實質進展。圖是依二手文章描述重畫，原型實際做到哪些尚未確認。

## 心得與注意事項

- **對個人 AI 專案的意義**（對話中的判斷，非來源內容）：
  - 跟我的需求清單重疊多：Intake、Context／Memory、Agent execution、Human checkpoints、Governance、Evaluation、Build-vs-Buy。
  - 是「統一協調層＋現成 Harness」這種分層設計的一個公開例子：Router 不執行，Worker 可以換成不同的 harness。
  - 找不到論文時，原型文件只能支撐原型本身的主張，不能拿來證明二手文章寫的機制已經實作。
- **BYOM 和我的規則衝突**：它就是「雲端大腦遠端操作本機」，正好違反「雲端 session 不得操作使用者電腦」。二手文章也警告：雲端 agent 一直吃不受信任的輸入（公開群聊、PR 留言），容易被提示詞注入（prompt injection），被攻破後連著的開發機都變跳板；建議「憑證盲化」（模型看不到明文金鑰）和 daemon 指令白名單。只能當對照，不能當可採用的方向。
- **成本**：token 是單 session 的 2～4 倍。個人 AI 是個人用、單一使用者，事件量遠比團隊少，要重新算值不值得；Fast Path 和小模型 Router 是省錢的關鍵。
- **長期記憶沒解決**：Chain of Recall 適合幾天到幾週的範圍，報導說 DeepSeek 自己也承認長期記憶、多 agent 協作、安全隱私還在探索。記憶那條線要對照 [GSW](GSW-生成式語意工作區-RAG-的情節記憶加強版.md)。
- **跟我現在的做法有共通點**：「Worker 不直接對人、只交摘要」很像我用腳本派工給 Codex、只收報告的做法；「通道分級」也和 LINE 通知要精簡、PR 才寫細節的習慣一致。
- **查證狀態**：原型存在已確認；論文原文找不到，所有數字只是轉引。二手文章裡的資安分析、50 人團隊帳單推演是作者自己的判斷。重要結論引用前要先找到原文。

## 原文對照

二手文章是中文、原型 README 為英文。原型 README 的定位說明（依工具讀取結果，未逐字對照原始頁面）：

> "Research prototype for reference only, not an official DeepSeek product."
> 僅供參考的研究原型，不是 DeepSeek 正式產品。

## 相關筆記

- [軟體工程與 AI 多代理角色：定義、生命週期與分工模式](軟體工程與-AI-多代理角色-定義生命週期與分工模式.md)：Router／Worker 就是多代理軟體團隊的「垂直結構」；那份整理各種角色分工與實證
- [Agent Harness：模型外面那層軟體會不會消失](Agent-Harness-模型外面那層軟體會不會消失.md)：harness 的「在哪裡跑、能碰什麼、花多少錢」，Super-agent 是這三件事的一種具體設計
- [GSW 生成式語意工作區：RAG 的情節記憶加強版](GSW-生成式語意工作區-RAG-的情節記憶加強版.md)：補 Super-agent 沒解決的長期記憶
- [Claude 指揮 Codex：用 codex exec 做唯讀派工](Claude-指揮-Codex-用-codex-exec-做唯讀派工.md)：「派工者不動手、執行者只交報告」的實際例子
- [Claude Code Remote Control：從外面用家裡電腦](../claude/Claude-Code-Remote-Control-從外面用家裡電腦.md)：BYOM 類「遠端操作本機」的風險與我的規則
- [Hermes Agent 的記憶與 Skill 機制：常駐記憶檔、歷史搜尋與核准設定](Hermes-Agent-記憶與-Skill-機制-常駐記憶檔-歷史搜尋與核准設定.md)：它的指令核准與黑名單可和 Watchdog 監控的做法對照
- [把工作交給 AI：能交什麼、怎麼交辦、先自動化哪件](把工作交給-AI-能交什麼-怎麼交辦-先自動化哪件.md)：幕僚角色先過濾問題，和 Router 只派工的想法相近

## 更新紀錄

- 2026-11-15：建立（來源：Wisely Chen 解讀文、dsh-superagent-prototype README、Claude 對話（標題未公開））
- 2026-11-15：補上正式登錄結果與 Governance 修訂重點（來源：同一對話中轉貼的 Governance 回報）
- 2026-11-20：加入 Hermes Agent 筆記的相關連結
- 2026-11-29：相關筆記加上〈把工作交給 AI：能交什麼、怎麼交辦、先自動化哪件〉
- 2026-12-10：相關筆記加上〈軟體工程與 AI 多代理角色：定義、生命週期與分工模式〉
