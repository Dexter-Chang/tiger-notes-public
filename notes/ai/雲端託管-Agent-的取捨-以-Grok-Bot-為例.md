---
title: 雲端託管 Agent 的取捨：以 Grok Bot 為例
category: ai
tags: [ai-agent, grok-bot, 雲端託管, 隔離, 資料主權]
created: 2026-11-20
updated: 2026-11-20
sources:
  - type: web
    title: "Introducing Grok Bot（xAI 官方公告，2026-08-11）"
    url: https://x.ai/news/introducing-grok-bot
    date: 2026-11-20
  - type: web
    title: "Grok Bot 產品頁（xAI）"
    url: https://x.ai/bot
    date: 2026-11-20
  - type: web
    title: "Grok Bot 1.0（xAI 官方公告，2026-11-11）"
    url: https://x.ai/news/grok-bot-1-0
    date: 2026-11-20
  - type: web
    title: "SpaceXAI Launches Grok Bot Messenger with AI Agents（ForkLog，頁面標示 AI 翻譯）"
    url: https://forklog.com/en/spacexai-launches-grok-bot-messenger-with-ai-agents/
    date: 2026-11-20
  - type: web
    title: "What Is Grok Bot?（Atomic Bot 部落格，競品行銷頁）"
    url: https://atomicbot.ai/blog/what-is-grok-bot
    date: 2026-11-20
related:
  - Hermes-Agent-記憶與-Skill-機制-常駐記憶檔-歷史搜尋與核准設定.md
  - Agent-Harness-模型外面那層軟體會不會消失.md
---

# 雲端託管 Agent 的取捨：以 Grok Bot 為例

> **一句話摘要：** Grok Bot 是供應商在雲端替你養一台電腦、讓 agent 登入你的工具代你操作；方便，但「誰握有你的登入、隔離單位是什麼、資料留多久」這幾件事官方頁面沒講清楚，甚至互相矛盾。

`#ai-agent` `#grok-bot` `#雲端託管` `#隔離` `#資料主權`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 官方公告 | Introducing Grok Bot（2026-08-11） | 2026-11-20 讀取 | [x.ai](https://x.ai/news/introducing-grok-bot) |
| 官方頁 | Grok Bot 產品頁（含 FAQ、定價） | 2026-11-20 讀取 | [x.ai/bot](https://x.ai/bot) |
| 官方公告 | Grok Bot 1.0（2026-11-11） | 2026-11-20 讀取 | [x.ai](https://x.ai/news/grok-bot-1-0) |
| 第三方報導 | ForkLog（AI 翻譯） | 2026-11-20 | [原文](https://forklog.com/en/spacexai-launches-grok-bot-messenger-with-ai-agents/) |
| 競品行銷頁 | Atomic Bot：What Is Grok Bot? | 2026-11-20 | [原文](https://atomicbot.ai/blog/what-is-grok-bot) |

另有 1 段私人 AI 對話作為來源，未公開。

> **讀取範圍：** 三個 x.ai 頁面都是由網頁讀取工具抓取（非瀏覽器逐字閱讀）。x.ai 的 security 頁、企業 FAQ、資料處理附錄三頁回 HTTP 403，**沒讀到**，所以資料留存、刪除、隔離的官方細節是缺的。我沒有註冊、購買或試用 Grok Bot。

## 核心觀念

### Grok Bot 是什麼（官方說法）

- 是一群「全天候在線」的 agent：你交代任務，它在雲端自己的電腦上登入你用的工具、像你一樣操作，做完把結果交回來，**只有需要你核准時才來問你**。使用者關電腦也會繼續跑。
- **時間線：** 2026-08-11 以 beta 推出；2026-11-11 官方發布 1.0（產品頁寫「已離開 beta」）。所以報導裡的「付費 beta」說法已經過時。
- **方案與價格：** 產品頁個人方案為 Premium 每月 $30、Super $100、Ultra $200（Super 約 Premium 用量的 3.5 倍、Ultra 約 12 倍）；超出每週用量按 token 成本另計。Team 方案價格頁面沒顯示。八月公告用的是另一套方案名稱（SuperGrok、Cursor 各級方案），兩邊沒對照，企業版從「候補名單」變成「已開放」。
- **記憶：** 官方說 Bot 會記得對話、保存記憶；留存多久沒寫。

### 官方頁面自己就互相矛盾：VM 到底共用嗎？

對話最初的疑問是「每個 agent 一台 VM，還是全部共用一台」，這在不同來源說法不一：

| 來源 | 說法 |
|---|---|
| 官方公告（2026-08-11） | 同一頁有兩句：一句說 Bot 有自己的電腦，另一句說 Bot 在雲端「共用」一台自己的電腦 |
| 官方產品頁 | 每個 Bot 有自己的電腦 |
| 官方 1.0 公告 | 沒寫電腦架構 |
| ForkLog（第三方） | 每個 agent 一台雲端 VM |
| Atomic Bot（競品行銷頁） | 同一使用者的所有 Bot 共用一台持久電腦，檔案、瀏覽器 session、app 登入都共用，隔離以「使用者」為單位；並引述官方 FAQ 與一句「不要把不同 Bot 當成安全邊界」 |

結論：**未確定。** Atomic Bot 引述的那些官方句子，我這次讀的官方頁面都沒找到（官方頁面也沒有「Bot 是不是安全邊界」的說法）；可能是文件版本不同、在我沒讀到的 security 頁裡，也可能是轉述有誤。在讀到官方 security 頁之前，不要把「共用一台」或「各自一台」當成事實。

### 雲端託管 agent 的取捨框架（補充，非來源內容）

下面是我整理的判斷框架，用來比較「供應商託管」和「自己掌控」兩種做法，不是來源內容：

| 要問的問題 | Grok Bot 官方頁面能確認的 | 沒寫的 |
|---|---|---|
| 誰握有你的登入？ | 「登入一次，它就像你一樣用你的 app 和網站」；1.0 說登入處理更順 | 憑證怎麼存、怎麼限縮範圍、怎麼撤銷 |
| 隔離單位是什麼？ | 1.0：「Bot 尊重每個人的權限」；企業可設 DLP、憑證、代理、網路控制 | 不同 Bot 之間是不是安全邊界 |
| 什麼時候要問你？ | 只在需要核准時、敏感動作前會問；敏感動作可經「Auto Review」 | 哪些動作算敏感的完整清單 |
| 資料留多久、刪了會怎樣？ | 電腦傳輸與儲存加密、可退出訓練 | 留存期限；刪 Bot 時那台電腦的檔案與瀏覽器登入會不會一起清掉 |
| 用什麼模型？可以選嗎？ | — | 模型名稱、使用者能不能選（Atomic Bot 說沒有選擇權，ForkLog 與官方頁都沒寫） |
| 有沒有稽核紀錄？ | 1.0 有團隊用量分析 | 動作稽核日誌（第三方說「即將推出」，官方頁沒寫） |

*對照 Hermes Agent：* Hermes 預設把資料放在你自己電腦的 `~/.hermes/`，指令核准、黑名單、記憶寫入開關都是你自己設定的（見 [Hermes 的記憶與 Skill 機制](Hermes-Agent-記憶與-Skill-機制-常駐記憶檔-歷史搜尋與核准設定.md)）；代價是你要自己顧安全與維運。託管版把維運省掉，同時把上面這些問題的答案交給供應商。

```mermaid
flowchart LR
  U[你] -->|交代任務| B[Grok Bot]
  B -->|在供應商的雲端電腦上<br/>用你的登入操作| T[你的 app 與網站]
  B -->|敏感動作前| A{需要你核准？}
  A -->|是| U
  B -->|做完的結果| U
```

*圖說：* 資料流從你出發，經供應商的雲端電腦到你的各種工具，再把結果交回你。「登入」與「雲端電腦上的檔案與瀏覽器 session」放在供應商那一側，這是和自架（本機）agent 最大的差別；核准點是唯一讓你介入的地方。圖是依官方「只有需要你核准時才回來找你」的描述畫的簡化版。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| Grok Bot | Grok Bot（雲端 agent 產品） | SpaceXAI 的雲端 agent：在供應商的雲端電腦上登入你的工具代你操作；2026-08 beta、2026-11-11 發布 1.0。 |
| vendor-hosted agent | 供應商託管 agent | agent 跑在供應商的雲端、登入與資料也放在供應商那邊，相對於自己電腦上跑的 agent。 |
| isolation boundary | 隔離邊界 | 兩個東西之間「一個出事不會影響另一個」的界線；要問清楚是以使用者、以 agent 還是以工作為單位。 |
| audit log | 稽核日誌 | 記錄 agent 每個動作的紀錄，事後可以追查做了什麼；和用量分析不同。 |
| Auto Review | 自動審查 | Grok Bot 產品頁 FAQ 提到：敏感動作執行前可以先經過的審查步驟（細節未寫）。 |

## 自己做 AI 助理時的啟示（補充，非來源內容）

- Grok Bot 驗證「雲端常駐、代操作軟體」是有人付費的方向，而且已經正式發行。個人專案不必和它比功能。
- 它的取捨正好是可以區隔的地方：**憑證與資料在誰手上、隔離單位、能否換模型、留存與刪除、稽核**。這些是評估雲端託管型方案時該逐項問的問題；現在的答案多半是「官方沒寫」。
- Grok Bot 不是操作你的電腦，而是在**它的**電腦上用你的登入操作；**把真實登入放到供應商那邊**這點要另外審。

## 原文對照

依工具讀取結果，未逐字對照原始頁面：

> "Bots have their own computer."
> Bot 有自己的電腦。（官方公告 2026-08-11）

> "Bots share a computer of their own in the cloud"
> Bot 共用一台自己的雲端電腦。（同一篇公告的另一句）

> "Every Bot has its own computer"
> 每個 Bot 都有自己的電腦。（產品頁）

## 心得與注意事項

- **官方頁面也會互相矛盾，而且會隨時間變。** 同一篇公告內就有「有自己的電腦」和「共用一台」兩種說法；beta 時的資料到 11/11 就變了（1.0、方案名稱、價格、企業版開放）。用到新產品資料時，一定要記下**讀取日期**和**每個說法出自哪一頁**。
- **競品行銷頁可以當線索，不能當事實。** 「不要把 Bot 當安全邊界」那句警告我只在競品頁看到、官方頁沒找到；寫決策時要標「未驗證」。
- **我自己上一輪的說法也要更正：** 對話中我曾說「付費 beta」，那是 8 月報導的狀態，現在已是 1.0；也曾說 Grok Bot「綁 xAI 自家模型」，查無證據，官方頁沒講模型名稱與是否可選。
- **還沒查到的：** security 頁、企業 FAQ、資料處理附錄（403）；資料留存與刪除；模型；稽核。要補查要請使用者從瀏覽器看，或另想辦法。
- 官方頁面的用字同時出現「SpaceXSI」與 Cursor 相關連結，我只照實記錄、沒釐清它們的關係。

## 相關筆記

- [Hermes Agent 的記憶與 Skill 機制：常駐記憶檔、歷史搜尋與核准設定](Hermes-Agent-記憶與-Skill-機制-常駐記憶檔-歷史搜尋與核准設定.md)：同一次對話的另一個對照案例，偏本機自管
- [Agent Harness：模型外面那層軟體會不會消失](Agent-Harness-模型外面那層軟體會不會消失.md)：這篇已有 Grok Bot 的架構與官方公告來源；本篇補上資料歸屬與隔離這個角度

## 更新紀錄

- 2026-11-20：建立（來源：x.ai 三個官方頁、ForkLog、Atomic Bot、Claude 對話（標題未公開））
