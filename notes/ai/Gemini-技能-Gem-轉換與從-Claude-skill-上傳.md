---
title: Gemini 網頁版技能：Gem 轉技能與從 Claude skill 上傳
category: ai
tags: [gemini, skill, gem, agent-skills, zip, 跨平台, 打包]
created: 2026-12-07
updated: 2026-12-07
sources:
  - type: web
    title: "Create & manage skills for Gemini Apps（Gemini Apps 說明）"
    url: https://support.google.com/gemini/answer/17094296?hl=zh-Hant&co=GENIE.Platform%3DDesktop
    date: 2026-12-07
  - type: web
    title: "About the transition from Gems to skills（Gemini Apps 說明）"
    url: https://support.google.com/gemini/answer/18560919?hl=zh-Hant
    date: 2026-12-07
  - type: web
    title: "Use Gems in Gemini Apps（Gemini Apps 說明）"
    url: https://support.google.com/gemini/answer/15146780?hl=zh-Hant&co=GENIE.Platform%3DDesktop
    date: 2026-12-07
  - type: web
    title: "Attach & analyze files in Gemini Apps（Gemini Apps 說明）"
    url: https://support.google.com/gemini/answer/14903178?hl=en&co=GENIE.Platform%3DDesktop
    date: 2026-12-07
  - type: web
    title: "Use Gemini Apps（Gemini Apps 說明）"
    url: https://support.google.com/gemini/answer/13275745?hl=zh-Hant&co=GENIE.Platform%3DDesktop
    date: 2026-12-07
  - type: web
    title: "Manage your tasks & workflows in Gemini Apps（Gemini Apps 說明）"
    url: https://support.google.com/gemini/answer/17094507?hl=en&co=GENIE.Platform%3DDesktop
    date: 2026-12-07
  - type: web
    title: "About the transition from Gems to skills（Google Workspace 管理員說明）"
    url: https://knowledge.workspace.google.com/admin/generative-ai/gemini-app/about-the-transition-to-skills
    date: 2026-12-07
related:
  - ChatGPT-Skills-上傳格式-從-Claude-skill-轉換.md
  - Skill-跨-Harness-可攜與評測-載入位置與固定驗收.md
  - ../claude/跨平台通用的-Skill-寫法.md
---

# Gemini 網頁版技能：Gem 轉技能與從 Claude skill 上傳

> **一句話摘要：** Gemini 網頁版從 2026 年 10 月起有「技能」（skills），格式和 Claude 一樣是含 `SKILL.md` 的資料夾，可以直接上傳 `.zip`；個人帳號的 Gem 已在 2026-11-17 變唯讀、12-17 移除，所以要給 Gemini 用的 skill 應該做成技能，不要再做 Gem。

`#gemini` `#skill` `#gem` `#agent-skills` `#跨平台`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁（官方） | 建立及管理 Gemini 系列應用程式的技能 | 2026-12-07 | [原始網址](https://support.google.com/gemini/answer/17094296?hl=zh-Hant&co=GENIE.Platform%3DDesktop) |
| 網頁（官方） | 關於從 Gem 轉換為技能 | 2026-12-07 | [原始網址](https://support.google.com/gemini/answer/18560919?hl=zh-Hant) |
| 網頁（官方） | 在 Gemini 系列應用程式中使用 Gem | 2026-12-07 | [原始網址](https://support.google.com/gemini/answer/15146780?hl=zh-Hant&co=GENIE.Platform%3DDesktop) |
| 網頁（官方） | Attach & analyze files in Gemini Apps | 2026-12-07 | [原始網址](https://support.google.com/gemini/answer/14903178?hl=en&co=GENIE.Platform%3DDesktop) |
| 網頁（官方） | 使用 Gemini 系列應用程式（在對話中生成檔案） | 2026-12-07 | [原始網址](https://support.google.com/gemini/answer/13275745?hl=zh-Hant&co=GENIE.Platform%3DDesktop) |
| 網頁（官方） | Manage your tasks & workflows in Gemini Apps | 2026-12-07 | [原始網址](https://support.google.com/gemini/answer/17094507?hl=en&co=GENIE.Platform%3DDesktop) |
| 網頁（官方，Workspace 管理員） | About the transition from Gems to skills | 2026-12-07 | [原始網址](https://knowledge.workspace.google.com/admin/generative-ai/gemini-app/about-the-transition-to-skills) |

另有 1 段私人 AI 對話作為來源，未公開。

> 繁體中文說明頁是 AI 翻譯（頁尾有註記），沒有被導回英文版；台灣在地頁就是同一組 `hl=zh-Hant` 頁面。頁面內容由查詢工具讀取後摘要，數字與短句有對照原頁，但沒有逐字讀完全部頁面。

## 核心觀念

### Gem 已經被技能取代（個人帳號）

| 日期 | 個人 Google 帳戶（18 歲以上） |
|---|---|
| 2026-10-13 起 | 技能開始在 Gemini 應用程式推出（Workspace 管理員頁的日期） |
| 2026-11-17 | Gem 自動轉成技能，Gem 變成唯讀：看得到但不能使用、編輯或新建 |
| 2026-12-17 | Gem 從 Gemini 應用程式移除；要保留 Gem 的檔案要在這天前下載 |

- 未滿 18 歲的個人帳戶「日後」才轉換；Workspace 商業版、企業版約 2027 年 3 月，教育版約 2027 年 6 月。
- 轉換時檔案會留下原本的名稱、說明、指示與知識檔，但超過 100 MB 會從最大的檔案開始移除；音訊、影片、壓縮檔、`.doc`／`.xls`／`.ppt` 不會轉移。
- **官方兩頁說法不一致**：Workspace 管理員頁寫 11/17 起 Gem 移到設定、「仍可建立、編輯、使用」，沒有提 12/17；Gemini 說明中心的轉換頁則寫個人帳號 11/17 唯讀、12/17 移除。個人帳號以 Gemini 說明中心為準。

### 技能的格式：就是 Agent Skills

- 使用開放的 `SKILL.md` 格式（Markdown）；根目錄必須有 `SKILL.md`。
- 上傳三種方式：單一 `SKILL.md`、包含 `SKILL.md` 的資料夾、或 `.zip`。
- **參考檔只能在上傳技能時一起上傳**；之後要更新檔案，要整個技能（含參考檔）重新上傳。
- 限制：所有上傳檔案合計不得超過 **100 MB**；技能數量不限，但**同時最多啟用 100 個**；SKILL.md 裡的技能名稱要**全小寫、用連字號分隔**（例如 `my-new-skill`）。
- 參考檔支援 `.md`、`.txt`、`.json`、`.yaml`、`.pdf`、`.docx`、`.py`、`.js` 等；不支援 `.doc`／`.xls`／`.ppt`、音訊影片、壓縮檔（指技能內的參考檔）、`.ts`、`.sql` 等。`.DS_Store`、`.pyc` 這類隱藏二進位檔可能讓上傳失敗。
- 指令碼（script）不能連網路、不能對外部網站做動作。
- 官方頁**沒寫**：description 或指示的字數上限、檔案個數上限、需要哪個付費方案、國家或語言限制（未查證）。
- 技能可以下載成 `.zip`；分享目前只能在網頁版，由擁有者或有編輯權的人分享。

### 怎麼觸發

- 手動：對話框輸入 `/`（已更新捷徑的帳號改用 `@`）再選技能。
- 自動：Gemini 會依任務的情境與意圖，自動使用**已啟用**的技能；在說明裡寫清楚「什麼情況要用這個技能」。

### 誰能用

- 年滿 18 歲、登入個人 Google 帳戶；支援 Gemini 網頁版、行動 App、Mac 版 App。
- 公司與學校帳戶「很快會開放」（Gemini 說明中心）；但 Workspace 管理員頁寫「所有 Workspace 版本、所有年齡」都可用，兩頁說法不同。
- 「活動記錄」（Keep Activity）關閉時技能仍能用，但不能存取 Google 日曆、雲端硬碟等 Workspace 服務。

### 碰不到使用者的電腦，但能產生檔案

- 官方頁沒有任何一處說 Gem 或技能能讀寫使用者自己電腦上的檔案（未查證，視為不能）。所以要寫入本機知識庫的 skill，在 Gemini 只能走「產出檔案、使用者自己放進去」的備援。
- Gemini 可以在對話中生成檔案，格式包含 Markdown；大多數格式可以直接下載到裝置或匯出到 Google 雲端硬碟。在「任務」裡，Markdown 與純文字檔會顯示在 Canvas，可在頂端按「Export」選 `.md` 匯出。
- **但轉換頁寫 Canvas 不能和技能一起用**（原本 Gem 的預設工具 Canvas、Deep Research 等在技能中無法使用）。所以技能裡「產出可下載 .md」不一定做得到，要準備第二層備援：把完整內容放進程式碼區塊讓使用者複製存檔。

### 在 Gemini 交付 .md：程式碼區塊會被切段（實測）

2026-12-07 用 kb-notes 技能實測六輪，得到這些結論（皆為實測觀察，非官方說明）：

| 做法 | 結果 |
|---|---|
| 讓 Gemini 產生檔案 | 自動開 Canvas，並改用它自己的格式，frontmatter 與範本區塊不見 |
| 完整 .md 放進程式碼區塊，裡面有 ```` ```mermaid ```` | 外層在 Mermaid 處被切斷，使用者要分段複製 |
| 要求外層改用 4 個反引號或 `~~~` | Gemini 仍固定用 ```` ```markdown ```` 當外層，指示改不動 |
| 外層反引號、內層改用 `~~~mermaid` | Gemini 有照寫，但介面仍在 `~~~` 處切段（推測它的顯示不完全照標準 Markdown） |
| 不包區塊、用整則回覆的「複製」 | 不切段，但複製的是由畫面轉回的 Markdown：frontmatter 的清單變 `* type:`、縮排消失（YAML 失效），巢狀清單被攤平 |
| **完整 .md 內不放任何區塊**（圖解用文字箭頭、指令用行內程式碼），Mermaid 另給 | **一次複製整份、frontmatter 正確**（採用） |

另外兩個關鍵：
- **最重要的規則要放在 SKILL.md 最前面**。長篇 SKILL.md 放在後面的規則，Gemini 載入了也沒照做；把精簡要點移到正文開頭後才照流程走（先問來源、查證、照範本）。
- 查證要寫明「能搜尋就一定要實際搜尋」，否則它可能直接全部標「(未查證)」。

### 從 Claude plugin 的 skill 轉成 Gemini 技能

| 項目 | 處理方式 |
|---|---|
| `${user_config.*}` | Gemini 沒有 plugin 設定機制，打包時換成「未設定」，讓 SKILL.md 的「沒設定」備援接手（同 ChatGPT 版） |
| 帶走的檔案 | `SKILL.md` 與 `references/`；`plugin.json`、圖示、README 不放 |
| `name` | 要全小寫加連字號，`kb-notes` 符合 |
| 參考檔副檔名 | 全部是 `.md`，在支援清單內 |
| 交付方式 | 寫在原始 SKILL.md 最前面的「碰不到使用者電腦時」段落（kb-notes v0.1.2 起三平台共用，Gemini 專用的寫法以但書列出）；打包只做變數替換 |
| 打包方式 | 用 Python `zipfile` 寫、路徑用正斜線、單一頂層資料夾；不含隱藏檔 |

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| Gem | Gem（自訂 Gemini） | Gemini 舊的自訂助理功能：名稱、指示加知識檔。個人帳號 2026-11-17 起轉為技能，12-17 移除。 |
| Gemini 技能（skills） | 技能 | Gemini 應用程式裡用 `SKILL.md` 格式定義的可重複使用流程，可手動用 `/`（或 `@`）叫用，也會被自動使用。 |
| Canvas | 畫布 | Gemini 裡可直接編輯文件或程式碼的編輯區，Markdown 檔可從這裡匯出成 `.md`；官方寫明不能和技能一起使用。 |
| Agent Skills 規格 | skill 開放格式 | 用資料夾加 `SKILL.md` 描述 skill 的開放格式；Claude、OpenAI、Gemini 技能都採用。 |

## 操作流程

### 打包（kb-notes 的做法）

```bash
python -I scripts/build_dist.py gemini
# 輸出 dist/kb-notes-gemini.zip；已存在就停止，要重打用 --out 指定新檔名
```

腳本會檢查：只有一個頂層資料夾、恰好一個根目錄 `SKILL.md`、沒有殘留 `${`、`name` 格式、副檔名在允許清單、總大小不超過 100 MB、Gemini 備援句已寫入。

### 在 Gemini 網頁版上傳（依官方說明的選單名稱）

1. 打開 gemini.google.com，登入個人帳號。
2. 側欄點「自訂」圖示（看不到就先點「更多」），再點頂端的「技能」。
3. 點「建立」→「上傳」，選 `.zip`（或選含 `SKILL.md` 的資料夾），按「開啟」，再按「上傳」、「建立」。
4. **一定要安裝技能**：上傳或「取代技能」之後，到技能頁點技能 →「⋯」→「安裝」（或卡片上的「＋」）。沒安裝時 `@` 清單會顯示「這項技能已停用」，手動和自動都不會生效。測試前先打 `@` 確認沒有「已停用」字樣。
5. 實際畫面（2026-12-07，使用者截圖）：上傳後要再按頂端「建立」才會存，存好後頂端顯示「已儲存」。技能頁右上「⋯」選單的項目是「立即使用、使用 Gemini 編輯、分享技能、下載、取代技能、解除安裝、刪除」，**沒有官方說明寫的「啟用／停用」**；選單出現「解除安裝」表示已安裝，推測介面已把「啟用」改叫「安裝」（推測，未經官方確認）。技能列表上推薦範本右邊的「＋」就是安裝。
6. 實測（2026-12-07）：用「取代技能」換上新版 zip 後，技能會變成**停用**（`@` 清單顯示「這項技能已停用」），要再啟用才會生效；換版後先打 `@` 看一下狀態再測。

```mermaid
flowchart LR
  A[skills/kb-notes/] --> B[build_dist.py gemini]
  B --> C[變數換成「未設定」<br>補程式碼區塊備援]
  C --> D[kb-notes-gemini.zip]
  D --> E[Gemini：自訂 → 技能<br>建立 → 上傳]
  E --> F{產出 .md}
  F -->|能下載| G[下載後放進 KB]
  F -->|不能下載| H[從程式碼區塊複製存檔]
```

*圖說：* 從 Claude plugin 的 skill 產生 Gemini 技能 zip、上傳，到筆記回到本機知識庫的流程。最後兩條分支是本次設計的備援，不是官方流程。

## 心得與注意事項

- 原本計畫做成「Gem 指示＋知識檔」，查官方說明才發現 Gem 已經停止建立；**和時間有關的平台功能一定要查當下的官方頁**，不要靠印象。
- Gemini、ChatGPT、Claude 的 skill 現在是同一種格式，所以三個平台可以共用一支打包腳本，差別只在少數文字（例如下載備援）。
- 官方說明中心和 Workspace 管理員頁對日期與適用對象說法不同，引用時要寫清楚是哪一頁。
- 實測（2026-12-07）：第一版的長篇 SKILL.md，Gemini 有載入（畫面顯示「Skills: kb-notes」）卻只給一般整理；在正文最前面加精簡要點、description 開頭拿掉「電腦上」「git」後，自動與手動都會照流程先問來源。**給 Gemini 的技能，最重要的規則要放在最前面**。能不能下載 .md 仍待確認。

## 相關筆記

- [ChatGPT Skills 上傳格式：從 Claude skill 轉換](ChatGPT-Skills-上傳格式-從-Claude-skill-轉換.md)：同一個 skill 的 ChatGPT 版做法，可對照
- [Skill 跨 Harness 可攜與評測：載入位置與固定驗收](Skill-跨-Harness-可攜與評測-載入位置與固定驗收.md)：SKILL.md 格式通用、各家載入位置不同
- [跨平台通用的 Skill 寫法](../claude/跨平台通用的-Skill-寫法.md)：碰不到電腦時的備援要寫在 skill 本身

## 更新紀錄

- 2026-12-07：建立（來源：Gemini Apps 說明中心與 Google Workspace 管理員說明的官方頁，以及 Claude 對話（標題未公開）的打包作業）
- 2026-12-07：補實際畫面的選單名稱（安裝／解除安裝）（來源：同一個對話中使用者的截圖）
- 2026-12-07：補實測結果：取代技能後變停用、要點放最前面才照做（來源：同一個對話）
- 2026-12-07：補「交付 .md 會被切段」六輪實測與最終做法（來源：同一個對話）
