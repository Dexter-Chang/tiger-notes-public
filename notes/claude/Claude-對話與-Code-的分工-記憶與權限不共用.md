---
title: Claude 對話與 Code 的分工：記憶與權限為什麼不共用
category: claude
tags: [claude, claude-code, 記憶, 權限, 設計取捨]
created: 2026-11-06
updated: 2026-12-07
sources:
  - type: web
    title: "Import and export your memory from Claude"
    url: https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude
    date: 2026-11-05
  - type: web
    title: "Use Claude's chat search and memory to build on previous context"
    url: https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context
    date: 2026-11-05
  - type: web
    title: "How Claude remembers your project - Claude Code Docs"
    url: https://docs.claude.com/en/docs/claude-code/memory
    date: 2026-11-05
related:
  - Claude-Skill-載入與可見範圍.md
  - Claude-Code-權限規則-deny-ask-與自動模式.md
  - Claude-Code-Remote-Control-從外面用家裡電腦.md
  - Plugin-Hook-Skill-與-Connector-的差別.md
  - CLAUDE-md-的-path-匯入-載入機制與限制.md
  - Claude-Projects-與-Claude-Code-專案開發的差別.md
---

# Claude 對話與 Code 的分工：記憶與權限為什麼不共用

> **一句話摘要：** 網頁／手機的 Chat 和電腦上的 Claude Code 是兩個不同環境：能碰的東西、出錯的代價、記憶都不一樣；所以你在 claude.ai 匯入的長期記憶，Claude Code 讀不到。

`#claude` `#claude-code` `#記憶` `#權限`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | Import and export your memory from Claude | 2026-11-05 | [原始網址](https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude) |
| 網頁 | Use Claude's chat search and memory… | 2026-11-05 | [原始網址](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) |
| 網頁 | How Claude remembers your project（Claude Code Docs） | 2026-11-05 | [原始網址](https://docs.claude.com/en/docs/claude-code/memory) |

另有 1 段私人 AI 對話作為來源，未公開。

> 三個網頁只讀到搜尋結果的摘要，沒有逐頁讀完全文；細節（例如 Claude Code 記憶是否真的依資料夾分開）請點連結查證。另有第三方部落格說兩者不互通，那不是官方說法，筆記不採為依據。

## 核心觀念

### Code 不是 Chat 的超集合

直覺上「Chat 能做的 Code 都能做，還多了寫程式」，所以分兩個似乎多餘。但兩者差在**能碰什麼**和**出錯的代價**：

| | Chat（網頁、手機） | Code |
|---|---|---|
| 能碰的範圍 | 對話框、上傳的檔案、連接器 | 電腦上的檔案、指令、git、瀏覽器 |
| 出錯的代價 | 低，頂多答案不好 | 高，可能改壞檔案、誤刪、誤推送 |
| 權限 | 幾乎不需要 | 要設 allow／ask／deny、用 hook 把關 |
| 記憶 | claude.ai 的帳號記憶 | 資料夾裡的 `CLAUDE.md` 與檔案記憶 |
| 隨身性 | 手機隨時開 | 要靠 Remote Control 或雲端 session |
| 適合 | 想事情、查資料、寫文章、決策討論 | 動手改檔案、跑指令、做專案 |

為什麼不全用 Code：

1. **安全邊界**：能刪檔、推送的 agent 不該每次閒聊都帶著這些能力，把「只聊天」獨立出來等於預設最小權限。
2. **情境不同**：通勤時用手機問問題，不需要也不該讓它碰電腦。
3. **背景負擔**：Code 每個對話都會載入全域規則、知識庫目錄、進度總覽，聊一句閒話也背著一大包背景。

### 記憶有好幾套，彼此分開

```mermaid
flowchart TB
  A[claude.ai 帳號記憶<br/>含從 ChatGPT 匯入的內容] --> W[網頁 / 桌面版 / 手機 Chat]
  A -.共用.-> C[雲端 Cowork]
  B[Claude Code 檔案記憶<br/>與 CLAUDE.md] --> D[電腦上的 Claude Code]
  A -. 不互通 .- B
```

*圖說：* 左邊是帳號層的記憶，網頁、桌面版、手機都用它，雲端 Cowork 也共用；右邊是 Claude Code 自己的檔案式記憶，存在電腦上。兩邊之間沒有自動同步（依官方說明與本次查證；第三方文章也提到「共用記憶層」目前只是功能需求）。

- **claude.ai 記憶**：官方說明預設在網頁、桌面版、手機版開啟；每個 project 有自己的記憶；可從別家 AI 匯入記憶，但官方標示匯入仍是實驗性質，且 Claude 偏重工作相關內容，不一定保留與工作無關的個人細節。
- **Claude Code 記憶**：官方文件說明它有自己的 auto memory，記錄偏好、你給的糾正、無法從程式碼推得的專案背景；跟 claude.ai 記憶分開。
- **實際影響**：你在 claude.ai 匯入的長期記憶，Claude Code 看不到；所以 Code 不一定知道你的帳號、個人背景。

### 這次對話中暴露的實例

- Claude 看到 remote 網址帶 `Dexter-Chang`，就**推測**成舊副帳號，實際上那是主帳號，因為 Code 裡沒有這筆記憶。
- 使用者以為個人背景這類資訊「每個 agent 都該知道」。實際上在知識庫資料夾開的對話有這筆（先前存在該資料夾的記憶），在其他資料夾開的對話**很可能沒有**（依檔案路徑推斷，未逐字查證官方文件）。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| claude.ai 記憶 | 帳號層長期記憶 | 網頁、桌面版、手機 Chat 使用；可匯入其他 AI 的記憶。 |
| auto memory | Claude Code 自動記憶 | Claude Code 把偏好、糾正、專案背景存成檔案的機制，與 claude.ai 記憶分開。 |
| Cowork | 雲端協作模式 | 與 Chat 共用帳號記憶；官方說本機執行的 Cowork 不使用記憶。 |
| 全域 CLAUDE.md | 全域指示檔 | 放在使用者資料夾，所有專案的 Code 對話都會載入。 |

## 操作流程

想讓 Code 知道 claude.ai 裡已有的長期記憶，有三條路（補充，非全為來源內容）：

1. **匯出再匯入**：從 claude.ai 匯出記憶（見上方匯出說明），再用 `import-memory` skill 轉成 Claude Code 的記憶檔。缺點是一次性複製，之後兩邊不同步；匯出檔可能含私人內容，寫入前先自己看過。
2. **關鍵事實寫進全域 `CLAUDE.md`**：每個專案都會載入，適合帳號名稱、個人背景這類長期不變、每次都該知道的資訊。
3. **維持現狀**：靠知識庫的目錄與進度總覽當長期資料來源。

## 心得與注意事項

- **記憶不是「跨 agent 通用」的**。分辨三件事：這筆記憶存在哪一套、哪個環境會載入、載入範圍是帳號還是資料夾。
- Claude Code 的記憶**可能依資料夾分開**：本次是從記憶檔路徑（`projects\<資料夾>\memory`）推斷，官方文件只看到摘要，尚未逐字確認，需要時再查。
- 沒有被記下來的事實，Claude 容易**從線索亂推**（例如把帳號角色從網址猜成舊帳號）。遇到帳號、關係、角色這類事，寧可問，不要猜。
- 這個分工不是完美設計：官方自己也在合併（Cowork 與 Chat 共用記憶、Code 有桌面版分頁與雲端 session），使用者仍要記兩套記憶與兩套 skill 可見範圍。
- 實務分工：想事情、做決定、問觀念用 Chat；改檔案、更新筆記與進度、操作專案用 Code；兩者都需要時，先在 Chat 討論定案，再用交接文字交給 Code。

## 相關筆記

- [Claude Skill 載入與可見範圍](Claude-Skill-載入與可見範圍.md)：skill 同樣有「網頁／手機／電腦各看得到什麼」的差異，和記憶分開是同一類摩擦
- [Claude Code 權限規則：deny、ask 與自動模式](Claude-Code-權限規則-deny-ask-與自動模式.md)：Code 為什麼需要權限規則和 hook
- [Claude Code Remote Control：從外面用家裡電腦](Claude-Code-Remote-Control-從外面用家裡電腦.md)：補上 Code 的「隨身性」
- [Plugin、Hook、Skill 與 Connector 的差別](Plugin-Hook-Skill-與-Connector-的差別.md)：Code 可擴充的各種機制
- [CLAUDE.md 的 @path 匯入：載入機制與限制](CLAUDE-md-的-path-匯入-載入機制與限制.md)
- [Claude Projects 與 Claude Code 專案開發的差別](Claude-Projects-與-Claude-Code-專案開發的差別.md)：Chat 這一側的 Projects 工作區和 Code 專案開發怎麼對照

## 更新紀錄

- 2026-11-06：建立（來源：Claude 對話（標題未公開），並對照 Anthropic 官方說明的搜尋摘要）
- 2026-12-07：相關筆記加上「Claude Projects 與 Claude Code 專案開發的差別」
