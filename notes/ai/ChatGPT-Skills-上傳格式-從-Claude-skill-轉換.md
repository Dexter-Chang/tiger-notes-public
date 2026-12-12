---
title: ChatGPT Skills 上傳格式：從 Claude skill 轉換
category: ai
tags: [chatgpt, skill, agent-skills, zip, 跨平台, 打包]
created: 2026-11-14
updated: 2026-12-07
sources:
  - type: web
    title: "Skills（OpenAI API 文件）"
    url: https://developers.openai.com/api/docs/guides/tools-skills
    date: 2026-11-14
  - type: web
    title: "Plugin submission errors（OpenAI）"
    url: https://developers.openai.com/plugins/deploy/submission-errors
    date: 2026-11-14
  - type: web
    title: "Codex Created a skill, can I get ChatGPT to use it?（OpenAI 社群討論串）"
    url: https://community.openai.com/t/codex-created-a-skill-can-i-get-chatgpt-to-use-it/1408796
    date: 2026-11-14
related:
  - Skill-跨-Harness-可攜與評測-載入位置與固定驗收.md
  - ../claude/把個人-skill-做成可分享的-plugin-做法與測試.md
  - ../claude/Claude-Code-plugin-的-userConfig-設定值與代換規則.md
  - ../claude/跨平台通用的-Skill-寫法.md
---

# ChatGPT Skills 上傳格式：從 Claude skill 轉換

> **一句話摘要：** ChatGPT（與 OpenAI API）的 skill 和 Claude 的長得很像：都是含 `SKILL.md` 的資料夾；上傳時打成 zip，裡面只能有一個頂層資料夾、恰好一個 `SKILL.md`。但 ChatGPT 沒有 plugin 的設定機制，所以要先把 `${user_config.*}` 這類變數換掉。

`#chatgpt` `#skill` `#agent-skills` `#zip` `#跨平台`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | Skills（OpenAI API 文件） | 2026-11-14 | [原始網址](https://developers.openai.com/api/docs/guides/tools-skills) |
| 網頁 | Plugin submission errors（OpenAI） | 2026-11-14 | [原始網址](https://developers.openai.com/plugins/deploy/submission-errors) |
| 網頁（社群，非官方） | Codex Created a skill, can I get ChatGPT to use it? | 2026-11-14 | [原始網址](https://community.openai.com/t/codex-created-a-skill-can-i-get-chatgpt-to-use-it/1408796) |

另有 1 段私人 AI 對話作為來源，未公開。

> 官方規則來自對話中的網路搜尋結果摘要，沒有逐頁讀完文件；搜尋結果也提醒 API 文件已有一段時間，限制數字使用前應再對照現行說明。ChatGPT 網頁版的上傳位置只找到社群說法，沒有官方說明。

## 核心觀念

### 格式：和 Claude 的 skill 幾乎同一種

- skill 是一個資料夾，裡面有 `SKILL.md`（frontmatter 寫 `name`、`description`，下面寫流程），可附其他檔案。frontmatter 依 **Agent Skills 規格**驗證，所以 Claude 與 OpenAI 用的是同一種格式。
- 上傳用 zip：**只能有一個頂層資料夾**，一個 skill 包裡**恰好一個** `SKILL.md`（檔名大小寫不拘）。
- 限制（API 文件）：zip 最大 50 MB、每個 skill 版本最多 500 個檔、單檔解壓後最大 25 MB。
- 描述長度：外掛提交文件寫 `description` 不可超過 1,024 字元，且 `name`、`description` 不可為空。

### 網頁版怎麼上傳（非官方說法）

社群討論串說：可把 skill 打成 zip，到 ChatGPT →「Plugins」→「Skills」→「Create」→「Upload from your computer」上傳，**前提是你的帳號有開放這個功能**；另外 Codex 與 ChatGPT 的 skill 不會自動同步。這是社群回覆，選單名稱可能因帳號而異，以畫面實際看到的為準。另有第三方文章說 ChatGPT 讀不到本機環境變數，所以依賴環境變數的 skill 可能不能用（第三方說法，未查證）。

### 從 Claude plugin 轉成 ChatGPT 版要處理什麼

| 項目 | 處理方式 |
|---|---|
| plugin 的 `${user_config.*}` | ChatGPT 沒有 userConfig，變數不會被代換、會以字面留在檔案裡。**打包時把變數換成「未設定」**，讓 SKILL.md 的備援（沒設定就問或走下載）生效 |
| 只有 `SKILL.md` 與 `references/` 需要帶走 | `plugin.json`、圖示、README 不用放進 skill zip |
| 資料夾名稱 | 與 frontmatter 的 `name` 一致（本例 `learning-notes`） |
| zip 內的路徑分隔 | 一律正斜線；用 Python `zipfile` 寫，不要用 Windows 檔案總管壓縮 |
| Claude 專屬的工具名稱（`WebFetch`、`get_session`…） | ChatGPT 沒有，預期模型會自己改用能做的方式；貼網址讀不到內容算已知差異 |
| 原始檔 | **不改**；置換只在 zip 內發生 |

```mermaid
flowchart LR
  A[Claude plugin<br>skills/learning-notes/] --> B[複製資料夾]
  B --> C[SKILL.md 內 ${user_config.*}<br>換成「未設定」]
  C --> D[用正斜線寫 zip<br>單一頂層資料夾]
  D --> E[檢查：1 個頂層資料夾<br>1 個 SKILL.md、無殘留 ${]
  E --> F[上傳到 ChatGPT]
```

*圖說：* 從 Claude plugin 的 skill 資料夾產生 ChatGPT 用 zip 的流程；置換變數與檢查都在打包腳本裡做。（圖是依本次做法整理，非官方流程。）

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| Agent Skills 規格 | skill 開放格式 | 用資料夾加 `SKILL.md`（frontmatter 含 `name`、`description`）描述 skill 的格式；Claude 與 OpenAI 的 skill 都依它驗證。 |
| SKILL.md | skill 說明書 | skill 的主檔，開頭寫名稱與觸發時機，下面寫步驟。 |
| frontmatter | 前置資料 | `SKILL.md` 最上方 `---` 包住的區塊。 |

## 操作流程

1. 先量 `description` 字元數，確認不超過 1,024：

   ```bash
   python -I -c "import re,io;s=io.open('SKILL.md',encoding='utf-8').read();print(len(re.search(r'^description: (.*)$',s,re.M).group(1)))"
   ```
2. 寫打包腳本（以下為重點步驟，非完整程式）：
   - 複製 `skills/<名稱>/` 全部檔案；
   - 對 `SKILL.md` 把 `${user_config.…}` 換成「未設定」；
   - 用 `zipfile` 寫入，路徑格式 `<名稱>/<相對路徑>`（正斜線）；
   - 輸出檔已存在就停下來，不覆寫（想重打包就換新檔名）。
3. 檢查 zip：頂層資料夾只有 1 個、`SKILL.md` 只有 1 個、檔案內沒有殘留 `${`。
4. 在 ChatGPT 網頁版上傳並測試：
   - 說「整理成筆記」貼一小段內容，看是否直接產出**可下載的 .md**，而不是問要存哪個資料夾；
   - 看有沒有說明該放進知識庫的哪個位置；
   - 試中英文觸發詞，確認是否命中（觸發由模型依 description 判斷，不保證命中）。

## 心得與注意事項

- 實測（2026-12-07，kb-notes v0.1.2～v0.1.3）：
  - **不會自動觸發**：只貼內容說「整理成筆記」，ChatGPT 給的是自己的一般整理；要在對話框用 `@kb-notes` 指定才會照 skill 做（deep-question 也是如此）。
  - 使用者貼上的內容，ChatGPT 會當成「自己這個對話的內容」，不問來源還自己編對話名稱；SKILL.md 寫明「貼上的內容一律要問來源、不得自己編名稱」後才改善。
  - 完整 .md 用**四個反引號**當外層時，裡面的 Mermaid 區塊不會把它切斷（Gemini 介面會切斷，見相關筆記）。
  - 它能另外附可下載的 .md 檔，也會照原版規則另產對話原文檔（`sources/…`）。
- 上傳選單名稱仍以實際畫面為準。
- 把變數換成「未設定」而不是直接刪除，是為了讓 SKILL.md 原本的「沒設定就當作未設定」邏輯接得上；如果直接留著 `${…}`，ChatGPT 可能把它當成真的路徑文字。（對話中的設計判斷，非官方做法。）
- 同一份 skill 要支援多個平台時，備援邏輯放在 SKILL.md 本身，比針對每個平台改檔案更不容易出錯，見[跨平台通用的 Skill 寫法](../claude/跨平台通用的-Skill-寫法.md)。

## 相關筆記

- [Skill 跨 Harness 可攜與評測：載入位置與固定驗收](Skill-跨-Harness-可攜與評測-載入位置與固定驗收.md)：各 harness 的 skill 載入位置（Codex 讀 `.agents/skills/`）與固定驗收
- [把個人 skill 做成可分享的 plugin：做法與測試](../claude/把個人-skill-做成可分享的-plugin-做法與測試.md)：這個 skill 的來源與備援設計；來自同一個對話
- [Claude Code plugin 的 userConfig：設定值與代換規則](../claude/Claude-Code-plugin-的-userConfig-設定值與代換規則.md)：為什麼變數在 ChatGPT 不會被代換；來自同一個對話
- [跨平台通用的 Skill 寫法](../claude/跨平台通用的-Skill-寫法.md)：一份 skill 在不同環境都能跑的通用原則
- [Gemini 網頁版技能：Gem 轉技能與從 Claude skill 上傳](Gemini-技能-Gem-轉換與從-Claude-skill-上傳.md)：同一個 skill 的 Gemini 版做法；`scripts/build_dist.py` 也能重打 ChatGPT 版

## 更新紀錄

- 2026-11-14：建立（來源：OpenAI 官方 Skills 文件與外掛提交說明的搜尋結果、OpenAI 社群討論串，以及 Claude 對話（標題未公開）的打包作業）
- 2026-11-28：加相關筆記連結（來源：Claude 對話（標題未公開））
- 2026-12-07：加 Gemini 版筆記連結（來源：Claude 對話（標題未公開））
- 2026-12-07：補 ChatGPT 實測結果：要用 @ 指定、貼上內容要問來源、四個反引號外層可用（來源：同一個對話）
