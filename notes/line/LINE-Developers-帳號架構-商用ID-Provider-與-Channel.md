---
title: LINE Developers 帳號架構：商用 ID、Provider 與 Channel
category: line
tags: [line, provider, channel, 官方帳號]
created: 2026-11-02
updated: 2026-11-02
sources:
  - type: web
    title: "Messaging API pricing（LINE Developers）"
    url: https://developers.line.biz/en/docs/messaging-api/pricing/
    date: 2026-11-02
  - type: web
    title: "Messaging API getting started（LINE Developers）"
    url: https://developers.line.biz/en/docs/messaging-api/getting-started/
    date: 2026-11-02
  - type: web
    title: "LINE Developers Console overview"
    url: https://developers.line.biz/en/docs/〈通知發送專案〉-console/overview
    date: 2026-11-02
  - type: web
    title: "Log in to the LINE Developers Console（登入與帳號類型）"
    url: https://developers.line.biz/en/docs/〈通知發送專案〉-console/login-account/
    date: 2026-11-02
  - type: web
    title: "Provider design basics to check before creating a channel"
    url: https://developers.line.biz/en/tips/2026/06/25/provider-design-basics/
    date: 2026-11-02
  - type: web
    title: "LINE 官方帳號 2026 方案調整（LINE for Business 台灣）"
    url: https://tw.linebiz.com/column/LINEOA-2026-Price-Plan/
    date: 2026-11-02
  - type: web
    title: "LINE Notify service has been terminated as of March 31, 2025"
    url: https://developers.line.biz/en/news/tags/end-of-life/1/
    date: 2026-11-02
related:
  - ../claude/Plugin-Hook-Skill-與-Connector-的差別.md
---

# LINE Developers 帳號架構：商用 ID、Provider 與 Channel

> **一句話摘要：** 商用 ID 代表你這個人，Provider 代表對外提供服務的人或組織，Channel 才是實際的 Bot 或登入功能；要用 Messaging API 必須先有官方帳號，而且開啟時選的 Provider 之後不能更換。

`#line` `#provider` `#channel` `#官方帳號`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 官方文件 | Messaging API pricing | 2026-11-02 | [原始網址](https://developers.line.biz/en/docs/messaging-api/pricing/) |
| 官方文件 | Messaging API getting started | 2026-11-02 | [原始網址](https://developers.line.biz/en/docs/messaging-api/getting-started/) |
| 官方文件 | LINE Developers Console overview | 2026-11-02 | [原始網址](https://developers.line.biz/en/docs/〈通知發送專案〉-console/overview) |
| 官方文件 | Log in to the LINE Developers Console | 2026-11-02 | [原始網址](https://developers.line.biz/en/docs/〈通知發送專案〉-console/login-account/) |
| 官方文件 | Provider design basics | 2026-11-02 | [原始網址](https://developers.line.biz/en/tips/2026/06/25/provider-design-basics/) |
| 官方公告 | LINE Notify 服務終止（2025/04/01 發布） | 2026-11-02 | [原始網址](https://developers.line.biz/en/news/tags/end-of-life/1/) |

另有 2 段私人 AI 對話作為來源，未公開。

> **查證狀態：** 2026-11-02 先在對話中由 Claude 憑一般知識回答，之後同一天對照上面的 LINE 官方文件逐項查證（查證方式：WebSearch 加 WebFetch，官方頁面內容由小型模型摘要回傳，不是逐字閱讀全文）。每個項目標示三種狀態：**官方確認**、**第三方說法**（只有非官方網站提到）、**仍未確認**（官方文件沒寫、也沒找到可靠來源）。查證時發現對話中有幾句說錯或不精確，見最後的「對話中說錯的地方」。

## 核心觀念

### 四個層級各代表什麼

```mermaid
flowchart TD
  A["LINE 帳號"] --> B["商用 ID（Business ID）<br/>與開發者帳號一對一，不能更換"]
  B --> C1["Provider：個人測試<br/>最多 10 個"]
  B --> C2["Provider：○○工作室"]
  C1 --> D1["Channel：Messaging API"]
  C1 --> D2["Channel：LINE Login"]
  E["官方帳號（Official Account）<br/>使用者加好友的帳號"] -- "在 OA Manager 啟用 Messaging API<br/>並選定 Provider（之後不能更換）" --> D1
```

*圖說：* 從上往下是「人 → 服務提供者 → 功能」。官方帳號是另一條線：要用 Messaging API，必須先建官方帳號，再在官方帳號後台啟用 Messaging API，啟用時選定由哪個 Provider 管理，Channel 就長在那個 Provider 底下。圖是依官方文件的說明整理，不是 LINE 官方圖。

- **商用 ID（LINE Business ID）**：登入 Developers Console 的帳號。**官方確認：** 開發者帳號與商用 ID「一對一」連結，商用 ID 之後不能更換；刪除商用 ID 就無法再登入該開發者帳號。商用 ID、LINE 帳號、開發者帳號三者的名稱與 email 各自管理，可以不同。
- **Developer name（開發者名稱）**：第一次建立開發者帳號時填的名稱。**官方確認：** 建立時要填；**仍未確認：** 之後怎麼改（官方頁面沒說）。
- **Provider（提供者）**：Console 裡最上層的資料夾，代表「對外提供這個服務的人或組織」，官方建議「一個服務提供者開一個 Provider」。
- **Channel**：Provider 底下實際的功能，例如 Messaging API、LINE Login。
- **官方帳號（Official Account）**：面向一般使用者、可被加為好友的 LINE 帳號，分未認證與認證兩種。

### 誰看得到什麼

| 資訊 | 一般使用者 | 同團隊成員 | 依據 |
|---|---|---|---|
| 商用 ID 的姓名 | 看不到（推論） | 看得到（推論） | **仍未確認**：官方文件只說名稱「各自管理」，沒寫誰看得到 |
| Provider 名稱 | 看得到（使用者授權畫面） | 看得到 | **官方確認**：名稱會顯示在使用者授權畫面，所以不該用暫時的名稱 |
| 官方帳號名稱 | 看得到（好友清單、對話） | 看得到 | 一般常識 |

### 使用者 ID 以 Provider 為單位

**官方確認：** 同一個人在同一個 Provider 底下，不論哪種 Channel（LINE Login、Messaging API）ID 都相同；在不同 Provider 底下，ID 不同。要互相連動的 Channel（例如官方帳號的「加好友選項」要連 LINE Login）必須放在同一個 Provider。即使 ID 相同，也不代表可以隨意合併不同服務的使用者資料，依 LINE 使用者資料政策原則上禁止（除非公開 provider 頁面並符合條款）。

### 數量上限（官方確認）

| 項目 | 上限 |
|---|---|
| 每位開發者的 Provider 數 | 10 個 |
| 同一 Provider 下、你有 Admin 權限的 Channel 數 | 100 個 |
| 一個 LINE Official Account Manager 登入帳號的官方帳號數 | 100 個（OA 說明中心寫的是每個商用 ID 最多 100 個，含認證與未認證） |

### 訊息額度與台灣方案

**官方確認（開發者文件）：** 每月有訊息額度，計算單位是「發送給幾個人」（一次發給 3 人算 3 則，封鎖或不存在的人不算）；加購時是「選官方帳號，再選訂閱方案」，所以方案是掛在官方帳號上選購。開發者文件的價格頁只列「依國家或地區」的連結，沒有台灣數字。

**官方確認（台灣 LINE for Business 官網，2026/09/01 發布，價格 2026/11/01 起生效，未稅）：**

| 方案 | 月費 | 每月免費則數 | 超量加購 |
|---|---|---|---|
| 輕用量 | 0 元（不變） | 200 則 | 不能加購 |
| 中用量 | 800 → 1,000 元 | 3,000 則 | 不能加購，要升級 |
| 高用量 | 1,200 → 1,400 元 | 6,000 則 | 前 5 萬則每則 0.2 元，之後 0.15 元 |

來源：[LINE 官方帳號 2026 方案調整](https://tw.linebiz.com/column/LINEOA-2026-Price-Plan/)（查證方式同上，由小模型摘要）。

**官方確認（開發者文件 pricing 頁，2026-11-02 補查）：** push、multicast、broadcast、narrowcast 計入則數；reply 不計入。所以用 Push API 推播給自己，每則都會用掉 200 則額度中的 1 則。

**仍未確認：**
- 額度是不是「每個官方帳號各一份」。台灣頁面只說多帳號需求請洽客服；目前是由「方案掛在官方帳號」推論，沒有逐字確認（ChatGPT 也是這樣說，同樣沒有引原文）。
- 之後可到官方帳號後台看方案頁，或用 API「查本月額度／已發則數」確認。

推播的實際做法（Token、好友條件、`sender` 換名）見 [LINE Messaging API 推播](LINE-Messaging-API-推播-Token-好友條件與官方帳號設定.md)。

**教訓：** 「依國家而定」的資訊，只看全球英文官方文件會漏掉；要另外查台灣當地官網（已寫進工作習慣）。

### 哪些以後能改、哪些不能

| 項目 | 能不能改 | 依據 |
|---|---|---|
| 商用 ID | **不能更換**（開發者帳號與它一對一） | 官方確認 |
| 一個 LINE 帳號能連幾個商用 ID | **只能連一個**；可解除連結，但需要商用 ID 已設定 email 與密碼 | 官方確認 |
| Channel 屬於哪個 Provider | **不能搬到另一個 Provider** | 官方確認 |
| 官方帳號由哪個 Provider 管理 | **指定後不能更改或取消指定** | 官方確認 |
| 認證 Provider 的名稱 | 要送 LY Corporation 審核才能改 | 官方確認 |
| 一般（未認證）Provider 名稱 | 可能能在 Console 的 Provider 設定頁用 Edit 按鈕改 | **第三方說法**（搜尋結果摘要，官方 overview 頁面沒寫，仍未確認） |
| 商用 ID 姓名、Developer name | 怎麼改、能不能改 | **仍未確認**（官方登入頁只說建立時要填） |
| 官方帳號名稱 | 未認證帳號可改但改完要等 7 天才能再改；認證帳號不能自行改 | **第三方說法**（台灣科技部落格），官方說明中心搜尋不到 |

### 什麼時候需要真實身分

- **一般開發（Messaging API、LINE Login）**：官方登入頁說可用 LINE 帳號、商用帳號（Business ID 的 email 與密碼）或日本限定的 Yahoo! JAPAN ID 登入，沒有要求提供證件（**官方確認**登入方式；沒要求證件是「官方頁面未提」的推論）。
- **認證帳號、LINE Pay、廣告等**：需要公司或店家登記資料。**仍未確認**官方細節（對話中的說法是一般認知，未逐項查證）。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| LINE Business ID | 商用 ID | 登入 Developers Console 與 Official Account Manager 的管理帳號，與開發者帳號一對一，不能更換。 |
| Developer name | 開發者名稱 | 第一次建立開發者帳號時填寫的名稱。 |
| Provider | 提供者 | Console 最上層的資料夾，代表對外提供服務的人或組織；每位開發者最多 10 個；名稱顯示在使用者授權畫面。 |
| Channel | 頻道（功能單元） | Provider 底下實際的功能，例如 Messaging API 或 LINE Login；建好後不能搬到別的 Provider。 |
| Messaging API | 訊息 API | 讓程式收發 LINE 訊息、推播的介面；必須先有官方帳號，再從官方帳號後台啟用，Console 已不能直接建立。 |
| LINE Official Account（官方帳號） | LINE 官方帳號 | 面向一般使用者、可被加為好友的 LINE 帳號，分未認證與認證兩種。 |
| 認證帳號 | 藍盾牌官方帳號 | 送公司或店家登記資料通過審核的 LINE 官方帳號（第三方文章還提到認證帳號不能自行改名，未查證）。 |

## 操作流程

建立順序（依官方 Messaging API 入門頁修正）：

1. 用 LINE 帳號建立商用 ID，姓名照填即可；建立開發者帳號時填 Developer name。
2. 在 LINE Official Account Manager 建官方帳號。「公司名稱」是選填，個人建立的未認證帳號可以留白；它和 Provider 名稱是不同設定（實測，2026-11-02 我的官方帳號）。
3. 在官方帳號後台啟用 Messaging API，**此時要選定（或新建）由哪個 Provider 管理，選定後不能更改**。選既有 Provider 需要你在那個 Provider 有 Admin 角色。
4. 回 Developers Console 取得 Channel 的設定值（例如 Channel access token）。
5. 自己加這個官方帳號為好友，取得自己的 User ID，推播提醒給自己。

所以 **Provider 的名稱與歸屬要在第 3 步之前想好**，因為它會顯示在授權畫面，且官方帳號的 Provider 指定後不能更換。

## 心得與注意事項

- **商用 ID 姓名不用想太多**，但「商用 ID 不能更換、一個 LINE 帳號只能連一個商用 ID」要有心理準備：若用個人 LINE 帳號建，之後公司用的 Console 帳號比較可能要另外用不同的 LINE 帳號或 email 登入（官方只確認「一個 LINE 帳號只能連一個商用 ID」，能不能用 email 另建一個獨立的商用 ID，這次沒有查到明確說法，仍未確認）。
- **成立工作室或公司時**：另外建新的 Provider，測試的 Channel 不能轉移，要另建一組。同一個品牌的多個 Bot 或登入功能放同一個 Provider。
- **LINE Notify 已結束**（官方確認）：LINE 公告 LINE Notify 於 2025 年 3 月 31 日終止，自 4 月 1 日起所有功能不能使用；所以自己收提醒要走 Messaging API。官方公告內容在這次查證中被截斷，「推薦改用 Messaging API」是出自日本與台灣媒體的報導，不是我讀到的官方原文。
- **免費訊息額度**：台灣輕用量方案每月只有 200 則免費，詳見上面「訊息額度與台灣方案」。
- **分類提醒（生活、求職）**：Messaging API Channel 與官方帳號綁在一起（由官方建立流程推論，尚未在畫面確認），Channel 是開發者後台概念，使用者看不到。想在 LINE 裡分開靜音要多開官方帳號；只想分類內容，可在同一個 Channel 用訊息標籤或 Flex 訊息，由程式分流。Provider 底下 Channel 上限 100 個，個人用途碰不到，是給多品牌、多服務的團隊用（用途為推論）。
- **仍未確認、實際操作時要看的項目**：商用 ID 姓名與 Developer name 能不能改；一般 Provider 名稱能不能改；官方帳號名稱的修改限制；商用 ID 姓名同團隊成員看不看得到。

## 對話中說錯的地方

2026-11-02 對話中，Claude 憑記憶回答，查證後發現下列說法不準確或與官方不符，已在上面更正：

1. **「Provider 可以先填暫時的名稱，之後再改」**：官方頁面說 Provider 名稱會顯示在使用者授權畫面，所以不該用暫時的名稱；改名的方式官方沒寫（認證 Provider 要審核）。
2. **建立順序**：對話中說「官方帳號、Provider 的順序可以彈性」，實際上要先建官方帳號，Provider 是在啟用 Messaging API 時指定，而且之後不能更換。
3. **「可以另外建第二個商用 ID」**：官方只確認一個 LINE 帳號只能連一個商用 ID，沒有確認能否另外建；不能當成已確認的做法。
4. **官方帳號名稱修改限制**：對話中說「不確定」，查證後只有第三方說法（未認證帳號每 7 天可改一次），官方沒有查到。
5. **數量上限**：對話中說「不確定」，查證後官方確認：每位開發者 10 個 Provider。

## 相關筆記

- [LINE Messaging API 推播：Token、好友條件與官方帳號設定](LINE-Messaging-API-推播-Token-好友條件與官方帳號設定.md)：照這份的架構實際建好 我的官方帳號 之後，推播給自己的做法與官方帳號設定
- [Plugin、Hook、Skill 與 Connector 的差別](../claude/Plugin-Hook-Skill-與-Connector-的差別.md)：之後若讓 Claude 或 MCP 去呼叫 LINE Messaging API，可以對照 connector 與 MCP 的概念（弱相關）

## 更新紀錄

- 2026-11-02：建立（來源：Claude 對話（標題未公開））
- 2026-11-02：對照 LINE 官方文件查證，更正建立順序與 Provider 名稱的說法，新增數量上限、不可更換項目與查證狀態（來源：LINE Developers 官方文件）
- 2026-11-02：新增台灣方案與額度（來源：LINE for Business 台灣官網）、分類提醒與 Channel 數量上限的說明；商用 ID 與 Developer name 已建好，Provider 定名 `Dexter`
- 2026-11-02：補上 push 計入額度、reply 不計入（官方 pricing 頁）、建官方帳號時公司名稱可留白；實際建立的 Provider 是 `Dexter Chang`（不是先前紀錄的 `Dexter`），官方帳號為 我的官方帳號（來源：ChatGPT 對話（標題未公開））
