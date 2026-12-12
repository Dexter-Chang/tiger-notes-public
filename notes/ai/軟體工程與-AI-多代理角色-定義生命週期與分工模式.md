---
title: 軟體工程與 AI 多代理角色：定義、生命週期與分工模式
category: ai
tags: [軟體工程, multi-agent, AI-agent, SWEBOK, MetaGPT, ChatDev, SWE-bench]
created: 2026-12-10
updated: 2026-12-10
sources:
  - type: web
    title: "LLM-Based Multi-Agent Systems for Software Engineering (He et al. 2024)"
    url: https://arxiv.org/abs/2404.04834
    date: 2026-12-10
  - type: web
    title: "Large Language Model-Based Agents for Software Engineering: A Survey (Liu et al. 2024)"
    url: https://arxiv.org/abs/2409.02977
    date: 2026-12-10
related:
  - DeepSeek-Super-agent-Router-Worker-雙層與事件驅動架構.md
  - AI-評審的隔離與防偏誤-無痕對話VM與盲評.md
---

# 軟體工程與 AI 多代理角色：定義、生命週期與分工模式

> **一句話摘要：** 軟體工程是用工程紀律管理軟體的一生；AI 多代理系統大多模仿真實軟體團隊來分配角色（需求、設計、開發、品質保證等），分工能提高品質，但成本也會增加，而且研究集中在「寫程式」這一段。

`#軟體工程` `#multi-agent` `#AI-agent` `#SWEBOK`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 論文 | He et al. 2024，LLM 多代理軟體工程綜述 | 2026-12-10 | [arXiv:2404.04834](https://arxiv.org/abs/2404.04834) |
| 論文 | Liu et al. 2024，LLM 軟體工程代理綜述 | 2026-12-10 | [arXiv:2409.02977](https://arxiv.org/abs/2409.02977) |
| 論文 | Cai et al. 2025（預印本），94 篇論文的設計模式分析 | 2026-12-10 | [arXiv:2511.08475](https://arxiv.org/html/2511.08475v2) |
| 論文 | MetaGPT（ICLR 2024） | 2026-12-10 | [arXiv:2308.00352](https://arxiv.org/html/2308.00352v6) |
| 論文 | ChatDev（ACL 2024） | 2026-12-10 | [arXiv:2307.07924](https://arxiv.org/html/2307.07924v5) |
| 論文 | MapCoder（ACL 2024） | 2026-12-10 | [ACL Anthology](https://aclanthology.org/2024.acl-long.269) |
| 論文 | AgentVerse（ICLR 2024） | 2026-12-10 | [arXiv:2308.10848](https://arxiv.org/pdf/2308.10848) |
| 論文 | SWE-agent（NeurIPS 2024） | 2026-12-10 | [arXiv:2405.15793](https://arxiv.org/abs/2405.15793v3) |
| 論文 | Agentless | 2026-12-10 | [arXiv:2407.01489](https://arxiv.org/abs/2407.01489) |
| 論文 | AutoCodeRover | 2026-12-10 | [arXiv:2404.05427](https://arxiv.org/html/2404.05427v2) |
| 標準 | ISO/IEC/IEEE 12207:2017 範圍說明 | 2026-12-10 | [IEEE SA](https://standards.ieee.org/standard/12207-2017.html) |
| 知識體系 | SWEBOK Guide V4.0 主題 | 2026-12-10 | [IEEE Computer Society](https://www.computer.org/education/bodies-of-knowledge/software-engineering/topics) |

另有 1 段私人 AI 對話作為來源，未公開。

查證方式：這份筆記的內容來自 deep-research 研究流程。每條主張由 3 個代理交叉驗證，2 票反駁就剔除；流程沒涵蓋的部分（SWEBOK、SWE-agent 等）另外用網路搜尋補查。查不到原文的部分標「(未查證)」。

## 核心觀念

### 軟體工程是什麼

- 常被引用的 IEEE 定義：把**有系統、有紀律、可量化**的方法，應用在軟體的開發、運作與維護上。(未查證：沒有取得標準原文)
- ISO/IEC/IEEE 12207:2017 的範圍涵蓋軟體的**取得、供應、開發、運作、維護與汰除**。白話說，就是管理軟體的一生，不只是寫程式。這一版已由 2026 版取代。
- **SWEBOK Guide V4.0**（軟體工程知識體系）有 **18 個知識領域**，2025-09 小修後稱 V4.0a。V4 新增了三個領域：**軟體架構、軟體工程運作、軟體安全**。其他領域包括需求、設計、建構、測試、維護、組態管理、管理、流程、模型與方法、品質、專業實務，以及數學與工程基礎。(第 15、16 章名稱未查證)

### AI 代理怎麼分角色

Liu et al. 2024 把軟體工程代理的角色分成七大類：

| 類別 | 代表角色 | 對應的人類角色 |
|---|---|---|
| 管理 | CEO、專案經理、協調者（Orchestrator）、招募者、Scrum Master | 專案經理、Scrum Master |
| 需求分析 | 產品經理（產出 PRD 與 user stories） | 產品經理、商業分析師 |
| 設計 | 架構師、CTO | 系統架構師、技術主管 |
| 開發 | 工程師、資訊檢索者 | 軟體工程師 |
| 品質保證 | 審查者、測試者、除錯者、評估者 | Code reviewer、QA |
| 部署 | 撰寫部署計畫的代理 | DevOps／SRE |
| 助理 | 文件撰寫等輔助角色 | 技術文件撰寫者 |

- 開發者常分成 basic 與 senior 兩級，senior 負責給品質回饋，例如 ChatDev 的 CTO。
- 多數框架的角色是**預先定義**的；AgentVerse、AutoAgents 則會**依任務動態產生**角色。
- 一份分析 94 篇論文的研究（預印本）發現，「角色分工合作」是 16 種設計模式中最常用的一種。

### 四個代表框架

| 框架 | 角色 | 特色 |
|---|---|---|
| MetaGPT | PM、架構師、專案經理、工程師、QA | 把人類 SOP 寫成提示詞，以裝配線方式運作；代理之間交換**結構化文件**而非自由對話，透過發布／訂閱訊息池傳遞 |
| ChatDev | CEO、CTO、程式設計師、審查者、測試者 | 依瀑布式分成設計、寫程式、測試三階段；每個子任務由 instructor 與 assistant 兩個代理對話完成 |
| MapCoder | 檢索、規劃、寫程式、除錯 | 模擬人類寫程式的流程；以 GPT-4 為底層，HumanEval 93.9%（2024 年當時） |
| AgentVerse | 招募者、解題者、審查者、評估者 | 招募 → 決策 → 執行 → 評估四階段迭代；評估者可以由人類擔任 |

### 不分角色的修 bug 系統

這類系統用**一個代理搭配好用的工具**，或乾脆用**固定流程**：

- **SWE-agent**：替模型設計專用的操作介面 ACI（Agent-Computer Interface，代理與電腦之間的操作介面）。在 SWE-bench 完整測試集上，以 GPT-4 Turbo 解決 12.47%，先前的最佳結果是 3.8%。
- **Agentless**：完全不讓模型自己決定動作，固定走「定位 → 修復 → 驗證」三階段。SWE-bench Lite 從 v1 的 27.33% 進步到 v2 的 32.00%，每題約 $0.70。
- **AutoCodeRover**：依類別、方法等程式結構搜尋相關程式碼，SWE-bench Lite 22.33%。
- **OpenHands**：用可執行的程式碼當作動作（CodeAct），在常駐沙箱中執行。

**重點：多角色不一定比較好。** Agentless 用固定流程就能和代理式系統競爭。

### 常見的分工模式

1. **瀑布式鏈**：需求 → 設計 → 實作 → 測試依序交棒（ChatDev、MetaGPT）。
2. **垂直結構**：領導者派工並整合結果。所有端到端框架的整體流程都用這種結構，AgentVerse 也指出它較適合寫軟體。
3. **水平結構**：代理之間平等討論，適合發想。
4. **寫審迴圈**：寫程式的代理和審查、測試的代理反覆修訂。
5. **固定流程**：Agentless 式，用固定步驟換取穩定與低成本。
6. **動態招募**：依任務即時產生角色。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| ACI（Agent-Computer Interface） | 代理與電腦之間的操作介面 | SWE-agent 提出：替語言模型設計的指令與回饋格式，讓代理更容易操作檔案與程式。 |
| Agentless | 無代理修復法 | 不讓模型自己決定動作，固定走定位、修復、驗證三階段來修 bug。 |
| PRD（Product Requirements Document） | 產品需求文件 | 描述產品要做什麼的文件，MetaGPT 由 PM 代理產出。 |
| Role-Based Cooperation | 角色分工合作 | 替每個代理指派軟體工程角色，模仿真實團隊協作的設計模式。 |
| SDLC（Software Development Life Cycle） | 軟體開發生命週期 | 軟體從需求、設計、實作、測試、部署到維護的階段。 |
| SWE-bench | 軟體工程評測集 | 用真實 GitHub issue 測 AI 能否修好程式；Lite 是 300 題子集。 |
| SWEBOK | 軟體工程知識體系 | IEEE Computer Society 維護的軟體工程知識指南，V4.0 有 18 個知識領域。 |
| 垂直／水平結構 | — | 多代理的協作方式：垂直是領導者派工整合，水平是同儕平等討論。 |

## 圖解

```mermaid
flowchart LR
  U[使用者需求] --> PM[產品經理<br/>產出 PRD]
  PM --> AR[架構師<br/>介面與架構圖]
  AR --> PJ[專案經理<br/>任務清單]
  PJ --> EN[工程師<br/>寫程式]
  EN --> RV[審查者]
  EN --> QA[測試者]
  RV -- 審查意見 --> EN
  QA -- 錯誤清單 --> DB[除錯者]
  DB -- 修補 --> EN
  QA --> DP[部署代理]
  DP --> H{人類驗收}
```

*圖說：* 以 MetaGPT 的裝配線為骨架畫出的典型多代理軟體團隊流程。審查、測試、除錯會形成回到工程師的迴圈。部署代理和最後的人類驗收閘門是依綜述的角色分類與治理建議補上的，不是 MetaGPT 原本的角色。（補充，非單一來源內容）

## 實證數據與限制

- **分工能提高品質，但成本也會增加**：MetaGPT 的角色消融實驗中，只有工程師時可執行性 1.0（滿分 4）、修訂 10 次、$0.915；加入 4 個角色後可執行性 4.0、修訂 2.5 次、$1.385。這是作者在自建的小型基準上自評的結果。
- **ChatDev 自評**：在作者自建的 SRDD 資料集上，Quality 0.3953，MetaGPT 是 0.1523。資料集與指標都由作者自訂，不是獨立基準。
- **研究集中在寫程式**：程式碼生成占 47.9%，需求工程 3.2%，發布管理只有 1.1%。資安、部署、文件三類角色幾乎沒有實證。
- **人類在環**：在有人機協作的系統中，人類主要在規劃、需求、開發、評估四個階段介入。
- **已知限制**：遇到複雜專案時，溝通瓶頸和代理的記憶容量限制讓系統難以擴展；底層 LLM 也缺乏資安稽核等細緻的專業知識。
- **數據已過時**：多數數字是 2023～2024 年用 GPT-3.5／GPT-4 跑的，各系統的設定也不同，不能直接互相比較。

## 心得與注意事項

- 設計自己的多代理流程時，**先問任務需不需要那麼多角色**。Agentless 的結果提醒我們，固定流程往往更便宜、更穩定。
- 審查者和寫程式者最好用不同模型或不同設定，降低同源偏誤；這讓不同家族的模型互相審查是同一個思路。（補充，非來源內容）
- 對外動作（push、merge、部署）留給人類核准，代理在沙箱裡執行，每個角色只給完成工作需要的最小權限。研究流程沒有找到審核閘門的實證研究，這是實務建議。（補充，非來源內容）
- 研究流程中被否決的主張：「12207:2017 可作為各知識體系的**權威**生命週期參考」。證據不足，不要這樣引用。
- 看到「某框架在某評測上拿到 X%」時，先確認用的是哪個評測集（完整版、Lite 或 Verified）、哪個底層模型、哪一年。

## 相關筆記

- [DeepSeek Super-agent：Router／Worker 雙層與事件驅動架構](DeepSeek-Super-agent-Router-Worker-雙層與事件驅動架構.md)：Router 只派工、Worker 執行，就是這份筆記說的「垂直結構」
- [AI 評審的隔離與防偏誤：無痕對話、VM 與盲評](AI-評審的隔離與防偏誤-無痕對話VM與盲評.md)：審查者角色要怎麼和寫程式的角色隔開

## 更新紀錄

- 2026-12-10：建立（來源：Claude 對話（標題未公開）的 deep-research 研究報告，另補查 SWEBOK V4、SWE-agent、Agentless、AutoCodeRover）
