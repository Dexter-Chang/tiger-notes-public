---
title: AI agent 記憶層做法：檔案、搜尋、整理與 Obsidian 的位置
category: ai
tags: [記憶, agent, obsidian, dreaming, llm-wiki]
created: 2026-12-09
updated: 2026-12-09
sources:
  - type: web
    title: "The components of agent memory（Anthropic Engineering）"
    url: https://www.anthropic.com/engineering/components-of-agent-memory
    date: 2026-12-09
  - type: web
    title: "llm-wiki（Karpathy gist）"
    url: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
    date: 2026-12-09
  - type: web
    title: "How Claude remembers your project（Claude Code 官方文件）"
    url: https://code.claude.com/docs/en/memory
    date: 2026-12-09
  - type: web
    title: "obsidian-mind README"
    url: https://github.com/breferrari/obsidian-mind
    date: 2026-12-09
  - type: web
    title: "Benchmarking AI Agent Memory: Is a Filesystem All You Need?（Letta）"
    url: https://www.letta.com/blog/benchmarking-ai-agent-memory
    date: 2026-12-09
related:
  - ../network/FolderSync-經-Tailscale-用-SMB-自動上傳到電腦.md
  - Hermes-Agent-記憶與-Skill-機制-常駐記憶檔-歷史搜尋與核准設定.md
  - 讓-AI-懂你的記憶系統-三層記憶-六種記憶與說明書.md
  - GSW-生成式語意工作區-RAG-的情節記憶加強版.md
---

# AI agent 記憶層做法：檔案、搜尋、整理與 Obsidian 的位置

> **一句話摘要：** 個人 agent 的記憶，目前證據最強的是「純文字檔＋搜尋」，再加上定期把紀錄**整理成主題頁**（Anthropic 叫 dreaming）；Obsidian 適合當人看記憶的窗口，不適合當 AI 的必要依賴。

`#記憶` `#agent` `#obsidian` `#dreaming` `#llm-wiki`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | Anthropic〈The components of agent memory〉（2026-11-06 發表，讀全文） | 2026-12-09 | [原始網址](https://www.anthropic.com/engineering/components-of-agent-memory) |
| 網頁 | Karpathy〈llm-wiki〉gist（2026-04-04，讀前段，其餘為留言摘要） | 2026-12-09 | [原始網址](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) |
| 網頁 | Claude Code 官方文件：記憶（auto memory 部分為摘要） | 2026-12-09 | [原始網址](https://code.claude.com/docs/en/memory) |
| 網頁 | obsidian-mind README（前段讀原文） | 2026-12-09 | [原始網址](https://github.com/breferrari/obsidian-mind) |
| 網頁 | Letta：檔案系統記憶基準測試（只讀搜尋摘要） | 2026-12-09 | [原始網址](https://www.letta.com/blog/benchmarking-ai-agent-memory) |

另有 1 段私人 AI 對話作為來源，未公開。

完整的研究報告未公開。

## 核心觀念

### 業界七種記憶做法

| 做法 | 代表 | 一句話 |
|---|---|---|
| 常駐小檔 | Claude Code `CLAUDE.md`／`MEMORY.md`、Hermes Agent | 每次開場就載入；Claude Code 的 `MEMORY.md` 只載前 200 行或 25 KB，所以只當索引 |
| 紀錄＋搜尋 | Letta Filesystem、Anthropic 的 transcripts | 原始紀錄存著，要用時 grep |
| 自動抽事實＋向量庫 | Mem0 | LLM 抽出事實，和舊的比對後決定新增、更新、刪除或不動 |
| 有時間軸的知識圖 | Zep／Graphiti | 每個事實記「何時成立、何時失效」 |
| 模型自己改記憶＋背景整理 | Letta（前身 MemGPT） | sleep-time agent 在閒置時整理主 agent 的記憶 |
| 編譯式 wiki | Karpathy LLM Wiki | 原始資料不動，LLM 維護主題頁，schema 檔規定怎麼維護 |
| Obsidian vault | obsidian-mind、Basic Memory、Obsidian 官方 skills | Markdown 資料夾＋plugin／MCP 寫入檢索，Obsidian 給人看 |

### Anthropic 的四層記憶與 dreaming

由下到上：**對話紀錄**（可搜尋）→ **記憶筆記**（AI 自己寫）→ **整理後的形態**（例如 wiki）→ **每次注入的 context**。dreaming 是離線整理，把內容在層與層之間搬、合併、修正。

```mermaid
flowchart BT
  A[對話紀錄<br/>可搜尋] --> B[記憶筆記<br/>AI 自己寫]
  B --> C[整理後的形態<br/>例如 wiki、主題頁]
  C --> D[每次注入的 context<br/>小、只放索引]
  E((dreaming<br/>離線整理)) -.搬移、合併、修正.-> B
  E -.-> C
  E -.-> D
```

*圖說：* Anthropic 文章的四層，由下往上越來越精簡；dreaming 在背後把下層的內容整理到上層，也會回頭用原始紀錄修正錯的筆記。（圖是依文章內容重畫）

文章裡值得記的結果（Anthropic 自己的評測）：

- 大語料上 dreaming 後，**wiki＋搜尋答對 61%，只用搜尋 53%**，每題還省約 2 萬 token。
- **記憶少而精比較好**：舊模型寫了 413 個檔表現差，新模型只寫 9 個檔＋一份總檔表現好。
- **輕指引勝過硬規則**：告訴 AI「記憶是做什麼用的」就好；硬規定「只記失敗」反而讓效果下降。
- 一則寫錯的記憶，經 dreaming 對照原始紀錄後被修正，任務才成功。

### Karpathy 的 LLM Wiki

- 三層：**原始資料**（AI 只讀不改）、**wiki**（AI 擁有、維護）、**schema**（`CLAUDE.md`／`AGENTS.md`，規定怎麼維護）。
- 三個動作：**Ingest**（加一份資料，可能改 10～15 頁）、**Query**（好答案回存成新頁）、**Lint**（找矛盾、過時、孤兒頁）。
- `index.md` 當目錄、`log.md` 只追加。
- 約百份來源、數百頁內，用 index 就夠，**不需要向量搜尋**。
- Obsidian 的角色是「IDE」：人用它看 AI 寫的 wiki。

### Obsidian 該放的位置

- **適合**：圖譜與反向連結（找樞紐頁、孤兒頁）、Bases 把 frontmatter 當表格看、Web Clipper 收集原始資料、手機看記憶。
- **不適合當必要依賴**：官方 CLI（1.12 版，2026-02）要 Obsidian 桌面版開著才能用，雲端與無頭環境跑不了；MCP 方案要每家 AI 各自設定；`[[wikilink]]` 不是標準 Markdown。
- **做法**：檔案維持標準 Markdown 連結＋frontmatter，Obsidian 直接打開資料夾就能用，AI 那邊完全不依賴它。這個知識庫本來就是這樣寫的，可以直接用 Obsidian 打開試看（`.obsidian/` 不進 git）。

### 記憶要測什麼：LongMemEval 五項能力

抽取資訊、跨 session 推理、**時間推理**、**知識更新**（舊決定被改過，要答新的）、**該說不知道時說不知道**。只測「找不找得到」會漏掉知識更新這一項（LoCoMo 就不測）。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| dreaming | 記憶整理（做夢） | Anthropic 的說法：agent 離線時把紀錄整理、合併、修正成較精簡的記憶，比喻人睡覺時整理記憶。 |
| LLM Wiki | LLM 維護的 wiki | Karpathy 提出的模式：原始資料不動，由 LLM 編譯並維護一套主題頁，人用 Obsidian 看。 |
| sleep-time agent | 閒置時整理記憶的代理 | Letta 的設計：主 agent 閒置時，另一個 agent 在背景整理它的記憶。 |
| temporal knowledge graph | 時間知識圖 | 每個事實帶有效期間的知識圖，可以問「某個時間點當時是怎樣」，代表是 Zep／Graphiti。 |
| LongMemEval | 長期記憶評測 | ICLR 2025 的基準，測五種記憶能力，含知識更新與該說不知道。 |
| LoCoMo | 長對話記憶評測 | 常被拿來比記憶系統的基準，偏重從對話紀錄找資料，不測知識更新。 |
| memory poisoning | 記憶投毒 | 把惡意內容寫進 agent 的長期記憶，之後每個 session 都會受影響；只要成功寫入一次。 |

## 操作流程：用 Obsidian 打開這個知識庫（補充，非來源內容）

Obsidian 的「vault（筆記庫）」就是電腦上一個普通資料夾。打開一個資料夾當 vault，Obsidian 只是讀裡面的 `.md` 檔來顯示，不會搬動或改寫它們。

1. **設定已經先放好**：知識庫裡有 `.obsidian/app.json`（2026-12-09 建立），內容是：
   - `useMarkdownLinks: true`：新增連結時用標準 Markdown 寫法 `[文字](路徑)`，不用 Obsidian 特有的 `[[...]]`。這樣 Claude、Codex、GitHub 都看得懂。
   - `newLinkFormat: "relative"`：連結寫成「從這份筆記出發的相對路徑」，和知識庫現有的寫法一樣。
   - `alwaysUpdateLinks: true`：在 Obsidian 裡改檔名時，自動更新指向它的連結。
   - `attachmentFolderPath: "assets"`：貼上的圖片放進 `assets/`。
   - `userIgnoreFilters`：搜尋時略過 `_skill/dist/`（打包檔）。
   
   `.obsidian/` 已加進 `.gitignore`，不會被 commit。
2. **打開**（繁體中文介面把 vault 翻成「儲存庫」，以下用 1.12.7 版的實際用詞，2026-12-09 實測）：開 Obsidian → 點左下角的儲存庫名稱 → 管理儲存庫畫面 →「開啟資料夾為儲存庫」右邊的「開啟」（不是紫色的「建立」，那是開新的空資料夾）→ 選 `C:\Projects\<project>`。之後在同一個畫面的左側清單切換舊儲存庫和知識庫。
3. **確認設定**：左下角齒輪 →「檔案與連結」→「連結」區塊：「內部連結格式」是「插入對應目前檔案的相對路徑」、「始終更新內部連結」是開、「使用 [[Wikilinks]]」是**關**。
4. **可以看的東西**：
   - 左側檔案列表：照資料夾瀏覽 `notes/`、`records/`。
   - 關聯圖（Graph view，左側欄的圖示或 `Ctrl+G`）：筆記之間的連結關係，沒有線連到的是孤兒筆記。
   - 反向連結（Backlinks，右側欄）：哪些筆記連到目前這份。
   - 全文搜尋：`Ctrl+Shift+F`。
5. **只看不改比較安全**：知識庫由 learning-notes skill 維護，並由 `check_kb.py` 檢查格式。在 Obsidian 手動改了內容，下次請 Claude commit 前跑一次檢查。

**平常的運作**：照舊請 Claude 用 learning-notes 建筆記、commit；Obsidian 只負責讀。Obsidian 會偵測資料夾裡的檔案變動，Claude 寫完的新筆記不用重開就會出現。

**在手機上看**（2026-12-09 整理，未實測）：

| 方式 | 怎麼運作 | 費用 | 限制 |
|---|---|---|---|
| Obsidian Sync | 電腦和手機的 Obsidian 都登入同一個帳號，同步這個儲存庫 | 官方 Sync 方案，第三方整理約每月 US$4（年繳），以官方價格頁為準 | 同步是 Obsidian App 在跑，電腦上的 Obsidian 要開著，Claude 寫的新筆記才會傳上去；資料端對端加密；官方說明以 `.` 開頭的資料夾（含 `.git`）不同步，所以不會弄壞 git |
| FolderSync 單向下載＋手機 Obsidian（使用者 2026-12-09 選這個；設定步驟見 [FolderSync 筆記第七段](../network/FolderSync-經-Tailscale-用-SMB-自動上傳到電腦.md)） | 手機的 FolderSync 經 Tailscale 從電腦的分享資料夾下載到手機，手機 Obsidian 打開那個資料夾 | 免費（工具已經有） | 電腦要開機、不能睡眠；要另外把知識庫設成 Windows 分享資料夾；只設「電腦 → 手機」單向，避免手機改動倒灌 |
| GitHub 私人 repo | 知識庫推到 GitHub，手機用 GitHub App 看 | 免費 | 知識庫目前沒有 remote，要加 remote、push 都要先經使用者同意；資料在 GitHub 上不是端對端加密；Mermaid 圖在手機上能不能顯示未確認 |

`records/` 裡有私人紀錄，放到任何雲端前要先想清楚。

不要把知識庫搬進 OneDrive：git repo 放在同步資料夾裡，容易產生衝突副本，`.git` 也可能被同步弄壞。

## 心得與注意事項

- **「越複雜越好」沒有證據**：Letta 只給 grep、開檔這些檔案工具，在 LoCoMo 拿 74.0%，高於 Mem0 當時自報的 68.5%。不過這是 Letta 自己的實驗，Mem0 後來自報更高分但沒有重跑對比，只能說「檔案＋搜尋不輸」，不能說一定贏。
- **依日期排的日誌，時間久了會變成矛盾的堆積**：同一件事改過幾次決定，grep 會全部找出來。解法是另有按主題排、標明「有效／已被取代」的頁面。
- **寫入記憶要有人把關**：記憶投毒研究（2026 年多篇預印本）指出，一次寫入就能長期影響行為。整理的結果先進「待審」、人同意才進常駐記憶，就是現成的防線。
- 多數 Obsidian 記憶專案的星數、功能數只來自 GitHub 自述，沒有獨立評測。

## 相關筆記

- [Hermes Agent 的記憶與 Skill 機制](Hermes-Agent-記憶與-Skill-機制-常駐記憶檔-歷史搜尋與核准設定.md)：常駐小檔＋可搜尋歷史，是本筆記七種做法的第一、二種
- [讓 AI 懂你的記憶系統：三層記憶、六種記憶與說明書](讓-AI-懂你的記憶系統-三層記憶-六種記憶與說明書.md)：課程講的分層與收工整理，可和 dreaming 對照
- [GSW 生成式語意工作區：RAG 的情節記憶加強版](GSW-生成式語意工作區-RAG-的情節記憶加強版.md)：把事情整理成情節的另一種整理形態
- [FolderSync 經 Tailscale 用 SMB 自動上傳到電腦](../network/FolderSync-經-Tailscale-用-SMB-自動上傳到電腦.md)：手機看知識庫的設定步驟（第七段）

## 更新紀錄

- 2026-12-09：建立（來源：Anthropic、Karpathy、Claude Code 文件、obsidian-mind、Letta；Claude 對話（標題未公開））
- 2026-12-09：加「用 Obsidian 打開這個知識庫」操作流程與預設的 `.obsidian/app.json` 說明（同一個對話）；之後依使用者截圖改成繁體中文介面的實際用詞，並確認預設設定有生效；加平常運作方式與手機看的三種方式
- 2026-12-09：使用者選 FolderSync 方式，連到 FolderSync 筆記的設定步驟
