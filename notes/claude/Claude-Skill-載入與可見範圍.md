---
title: Claude Skill 載入與可見範圍
category: claude
tags: [claude, skill, claude-code, 桌面App, 網頁版]
created: 2026-10-25
updated: 2026-12-07
sources: []
related:
  - Plugin-Hook-Skill-與-Connector-的差別.md
  - learning-notes-Skill-設計紀錄.md
  - 跨平台通用的-Skill-寫法.md
  - Claude-Code-Remote-Control-從外面用家裡電腦.md
  - Claude-Code-排程任務-指定模型與強度.md
  - Claude-桌面版-11-項更新-session-管理-Artifacts-與-Mods.md
  - Claude-對話與-Code-的分工-記憶與權限不共用.md
  - Claude-Code-plugin-的-userConfig-設定值與代換規則.md
  - Claude-Code-斜線指令的參數-怎麼查-doctor-prompt-audit.md
  - Claude-Code-skill-停用與隱藏-skillOverrides-與-disable-model-invocation.md
---

# Claude Skill 載入與可見範圍

> **一句話摘要：** 新增的 skill 某個對話看不看得到，取決於 skill **存在哪裡**，以及那個對話**需不需要重新啟動**；舊對話不會永久看不到。要網頁版、手機也看得到，就要上傳到 **claude.ai 帳號**，裝在電腦上的網頁版永遠看不到。

`#claude` `#skill` `#claude-code` `#桌面App` `#網頁版`

## 來源

另有 2 段私人 AI 對話作為來源，未公開。

**AI 引用的資料：** [Using skills in Claude（Claude Help Center）](https://support.claude.com/en/articles/12512180-using-skills-in-claude)

## 核心觀念

### skill 是什麼
skill 是一個資料夾，核心是一份說明書 `SKILL.md`，有時再加上腳本或參考檔。Claude 讀了說明書就照著做，所以它本質上是「寫好的工作流程」，不是安裝進去的程式。

### 對話什麼時候讀到 skill 清單
每個對話背後有一個執行程序。**skill 清單是在這個程序啟動時讀進來的。**之後清單會不會自動更新，要看 skill 存在哪裡：

| skill 存在哪裡 | 正在進行的對話 | 重新開啟／新對話 |
|---|---|---|
| `~/.claude/skills/`（使用者層級，所有對話共用） | 通常**下一則訊息**就看得到（自動重新載入） | 看得到 |
| 某專案的 `.claude/skills/`（專案層級） | 只有在**那個專案資料夾**裡的對話看得到 | 只有該專案的對話看得到 |
| 上傳到 claude.ai 帳號 | **可能看不到**，要重新開啟 | 看得到 |

- 上傳到 claude.ai 的 skill，桌面 App 會同步到本機，Code 分頁的對話就是從同步位置載入。**位置會隨 App 版本改變**：
  - 2026-12-07 觀察：自己上傳的 skill 改放在 `%APPDATA%\Claude\rpm\<帳號 id>\<id>\plugin_<plugin id>\skills\<skill 名稱>\`，每個 skill 包成一個 plugin（`convertedSkill`），同一層的 `manifest.json` 列出名稱與 `updatedAt`（「My Uploads」）。skill 清單顯示為 `<skill 名稱>:<skill 名稱>`，例如 `learning-notes:learning-notes`。
  - 這時 `local-agent-mode-sessions\skills-plugin\…\skills\` 只剩 Anthropic 內建的 skill（清單顯示 `anthropic-skills:` 開頭）。
  - 2026-10-26 實測時，自己上傳的 skill 也放在 `skills-plugin` 底下，顯示為 `anthropic-skills:` 開頭。
  - 找不到時，用 `find "%APPDATA%\Claude" -path "*skills/<skill 名稱>/SKILL.md"` 找出實際位置，以對話開頭顯示的 skill 基底資料夾為準。
  - **同步不一定自動跟上**（2026-12-07 實測）：claude.ai 上已經是 v5，App 在上傳後 5 分鐘、20 分鐘重抓 `manifest.json`，`updatedAt` 都還是舊版；完整結束 App（系統匣「結束」）再開，2 分鐘內就同步成新版，5 個檔與原始檔逐字相同。上傳後比對不到新版時，先重開 App，不要手動複製檔案。
- 電腦上另外還有一個 `~/.claude/skills/synced/` 資料夾，裡面也有帳號 skill 的副本，但**它不一定會跟著更新**（實測上傳新版後它還停在前一天的版本），不能拿來判斷電腦上用的是哪一版。
- 「已經開著的對話要重新開啟」的意思：讓那個對話的執行程序結束、再重新啟動。**對話內容會保留**，只是換一個新程序接著聊，啟動時會重讀最新的 skill 清單。
- 更新只在使用者傳下一則訊息時發生，Claude 不會在沒有訊息時自己察覺變化。
- 加入後只是「從此能用」，舊對話之前的回覆不會因此改變。

### 舊對話臨時要用新 skill
不必等它正式載入：把 skill 的**資料夾路徑**（或 zip 檔）交給舊對話，明確叫它「讀這份 `SKILL.md` 照著做」。效果接近正式的 skill，差別是：

- 輸入 `/` 不會出現，也不會自動判斷該不該用，每次都要明講。
- 對話很長、前面內容被壓縮後，可能要再提醒一次。

### 跨平台：網頁版、手機、電腦各看得到哪些 skill

上面的表格講的是「電腦上的對話什麼時候讀到 skill」。如果還要考慮網頁版和手機，關鍵是：**skill 跟著帳號走，還是只存在這台電腦上。**

| 安裝在哪裡 | 怎麼裝 | 網頁版／手機 | 桌面 App 的 Chat | 電腦上的 Code session |
|---|---|---|---|---|
| **claude.ai 帳號** | 設定頁上傳 zip（網頁版或桌面 App 都可以） | 看得到 | 看得到 | 看得到（顯示為 `anthropic-skills:` 開頭） |
| **電腦上的 `~/.claude/skills/`** | 在 Code 分頁「安裝」、或自己放檔案 | **看不到** | 看不到 | 看得到 |

- 就算 skill 只是一套固定步驟、完全不碰電腦裡的東西，**裝在電腦上的網頁版一樣看不到**，因為網頁版不會去讀你電腦上的檔案。
- 從網頁版上傳和從桌面 App 一般對話上傳，**效果完全一樣**，都是存進帳號。唯一不算的是 Code 分頁：在那裡「安裝」只是放進本機資料夾。
- 所以想要一份到處都能用：**寫好後不要裝在本機，打包成 zip 上傳到帳號。**同時裝兩份同名的，觸發時容易混淆，改版也要改兩份。

### 看得到 ≠ 能執行

同一份帳號裡的 skill，在不同地方**執行的位置不同**：

| 在哪裡用 | 實際執行的地方 | 能碰你的電腦嗎 |
|---|---|---|
| 網頁版、手機、桌面 App 的 Chat | Anthropic 的**雲端沙箱**（Linux 容器，需要開啟「程式碼執行」功能） | 不能 |
| 桌面 App 的 Code 分頁（含用 Remote Control 從外面連回來的 session） | 你的電腦 | 能 |

所以會用到電腦上程式的 skill（例如用 yt-dlp 下載影片），在網頁版看得到，但跑起來會失敗。要讓同一份 skill 在兩邊都不壞，寫法見[跨平台通用的 Skill 寫法](跨平台通用的-Skill-寫法.md)。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| Skill | 技能 | 一個含 `SKILL.md` 的資料夾，教 Claude 用固定流程完成某類工作。 |
| SKILL.md | skill 說明書 | skill 的主檔，開頭寫名稱與觸發時機，下面寫步驟。 |
| session | 對話（執行程序） | 每個對話背後執行的程式；skill 清單在它啟動時讀入。 |
| hot reload | 自動重新載入 | 檔案改了不用重開程式就生效。使用者層級的 skill 支援。 |
| user-level skill | 使用者層級 skill | 放在 `~/.claude/skills/`，這台電腦上所有對話都看得到。 |
| project-level skill | 專案層級 skill | 放在某專案的 `.claude/skills/`，只有該專案的對話看得到。 |
| synced skills | 同步的 skill | claude.ai 帳號裡的 skill，由桌面 App 同步到本機，Code 分頁從這裡載入；位置會隨 App 版本改變（2026-12-07 在 `%APPDATA%\Claude\rpm\` 底下）。 |
| slash command | 斜線指令 | 在對話框輸入 `/` 會跳出的清單，可以直接叫出 skill。 |
| context compaction | 對話壓縮 | 對話太長時，前段內容被自動濃縮成摘要，細節可能流失。 |
| code execution sandbox | 雲端沙箱（程式碼執行環境） | 網頁版、手機對話執行 skill 的 Linux 容器，碰不到使用者的電腦，每次對話都是新的。 |

## 操作流程

**確認某個對話有沒有載入 skill**

1. 在對話框輸入 `/`，看清單裡有沒有那個 skill 的名稱。
2. 或直接問：「目前有哪些 skill 可以用？」

**讓對話重新載入 skill**

- 終端機版（CLI）：輸入 `/exit` 離開，再接續最近一次對話：
  ```bash
  claude --continue
  ```
  或用 `claude --resume` 從清單挑一個舊對話。
- 桌面 App：切到別的對話再切回來，程序通常還在跑，不一定會重新載入。**最可靠的是開新對話。**

**在舊對話裡臨時使用新 skill**

1. 確認 skill 檔案存在**不會被刪的位置**（不要放在臨時資料夾）。
2. 對舊對話說：
   > 請讀 `C:\路徑\skill名稱\SKILL.md`，照裡面的步驟幫我做 ○○。
3. 如果 skill 附有腳本，要給**整個資料夾**的路徑，不能只給 `SKILL.md`。

**把 skill 上傳到帳號（網頁版、手機都看得到）**

1. 把 skill 資料夾打包成 zip，**資料夾要在 zip 的最外層**（例如 `youtube-download/SKILL.md`）。`name` 用小寫英文、數字和連字號。
2. 用網頁版或桌面 App 打開 claude.ai，左下角帳號 → **Customize（自訂）→ Skills**。不同時期的介面可能放在 Settings → Capabilities 或 Features 底下。
3. 如果已經有同名的舊版，**先刪掉**：官方文件沒說明同名上傳是覆蓋還是變成兩份。
4. 點 **Upload skill**，選 zip，確認開關是開啟的。
5. 驗證：開新對話問「你看得到 ○○ skill 嗎？它的描述是什麼？」，描述是新版的就成功了。
6. 想確認**電腦上**用的是不是新版，請 Claude 找出同步位置（見上方「核心觀念」，2026-12-07 起在 `%APPDATA%\Claude\rpm\…\skills\<skill 名稱>\`），和你手上的原始檔逐檔比對，並看同層 `manifest.json` 的 `updatedAt`。不要看 `~/.claude/skills/synced/`，那裡可能是舊的。

需要 Pro 以上方案並開啟「程式碼執行」功能。

## 圖解

```mermaid
flowchart TD
  A[新增了一個 skill] --> B{存在哪裡？}
  B -->|~/.claude/skills/| C[正在進行的對話：下一則訊息就看得到]
  B -->|某專案 .claude/skills/| D[只有該專案資料夾裡的對話看得到]
  B -->|上傳到 claude.ai 帳號| E{對話是新開的嗎？}
  E -->|是| F[看得到，可用 / 叫出]
  E -->|否| G[重新開啟對話或開新對話]
  G --> F
  E -->|只是臨時要用| H[給它 SKILL.md 路徑，明確叫它照做]
```

*圖說：* 先看 skill 存放位置。使用者層級的會自動生效；專案層級的只限該專案；claude.ai 帳號裡的要新對話或重開才載入，等不及就把說明書路徑直接交給對話。

```mermaid
flowchart LR
  A[claude.ai 帳號裡的 skill] --> W[網頁版／手機／桌面 Chat<br>在雲端沙箱執行]
  A --> C[電腦上的 Code session<br>在你的電腦執行]
  L[電腦上 ~/.claude/skills/ 的 skill] --> C
  L -. 看不到 .-> W
```

*圖說：* 帳號裡的 skill 每個地方都看得到，但網頁版、手機是在雲端執行，碰不到電腦；裝在電腦上的 skill 只有電腦上的 Code session 看得到。

## 心得與注意事項

- **不要自己再複製一份到 `~/.claude/skills/`** 想讓它馬上生效：之後會跟帳號同步下來的同名版本衝突，改一份另一份不會跟著變。
- **不要手動改 App 同步下來的資料夾**（`skills-plugin` 和 `~/.claude/skills/synced/` 都是）：那是 App 管理的，下次同步可能被覆蓋。只讀不改。
- **同步位置是實測找到的**（2026-10-26）：網頁版上傳新版後，`skills-plugin` 裡的那份幾分鐘內就更新，而且和原始檔逐字相同；正在進行的對話不用重開，skill 清單就顯示新版說明。同一時間，`~/.claude/skills/synced/` 還停在前一天的版本。一開始只查 `synced`，誤判成「還沒同步」。
- 桌面 App 裡沒選資料夾就開始的對話，檔案存在 App 的**臨時資料夾**，刪掉對話時會一起刪掉。要長期使用的 skill 或檔案，存到固定位置（例如 `C:\Projects\<project>`）。
- 「正在進行的對話自動看到使用者層級 skill」是依 Claude Code 的設計推論，這次對話中**尚未實際測試**；若要求證，可在另一個對話新增 skill 後回來問。
- 「帳號裡的 skill 會同步到電腦上的 Code session」**已實際確認**：在 Code session 的 skill 清單裡，看得到在網頁版上傳的 `anthropic-skills:youtube-download` 等 skill。
- 上傳頁面的位置、方案限制來自 Claude Help Center，介面可能改版；找不到時以帳號設定頁實際看到的為準。

## 相關筆記

- [learning-notes Skill 設計紀錄](learning-notes-Skill-設計紀錄.md)：來自同一個對話，後半段討論的主題
- [跨平台通用的 Skill 寫法](跨平台通用的-Skill-寫法.md)：一份 skill 在網頁版和電腦上都能跑的寫法
- [Claude Code Remote Control：從外面用家裡電腦](Claude-Code-Remote-Control-從外面用家裡電腦.md)：在外面也能用到「在電腦上執行」的那一欄
- [Claude Code 排程任務：指定模型與強度](Claude-Code-排程任務-指定模型與強度.md)：排程任務借用 SKILL.md 格式，但不會被當成一般 skill 載入
- [Plugin、Hook、Skill 與 Connector 的差別](Plugin-Hook-Skill-與-Connector-的差別.md)：skill、plugin、hook、connector 各是什麼，怎麼分辨
- [Claude 桌面版 11 項更新：session 管理、Artifacts 與 Mods](Claude-桌面版-11-項更新-session-管理-Artifacts-與-Mods.md)：`/skill-doctor`、context 卡片與 session 管理更新
- [Claude 對話與 Code 的分工：記憶與權限為什麼不共用](Claude-對話與-Code-的分工-記憶與權限不共用.md)：記憶同樣分帳號層與資料夾層，和 skill 的可見範圍是同一類摩擦
- [Claude Code plugin 的 userConfig：設定值與代換規則](Claude-Code-plugin-的-userConfig-設定值與代換規則.md)
- [Claude Code 斜線指令的參數：怎麼查（以 /doctor prompt-audit 為例）](Claude-Code-斜線指令的參數-怎麼查-doctor-prompt-audit.md)
- [Claude Code skill 停用與隱藏：skillOverrides 與 disable-model-invocation](Claude-Code-skill-停用與隱藏-skillOverrides-與-disable-model-invocation.md)：想讓某個 skill（含帳號同步下來的）不載入或不自動使用時怎麼設定

## 更新紀錄

- 2026-10-25：建立（來源：Claude 對話（標題未公開））
- 2026-10-25：加入網頁版／手機／電腦的可見範圍、看得到不等於能執行、上傳到帳號的步驟（來源：Claude 對話（標題未公開））
- 2026-10-27：修正帳號 skill 在電腦上的同步位置（實際是 `skills-plugin`，不是 `~/.claude/skills/synced/`），加入確認電腦上版本的方法（來源：Claude 對話（標題未公開））
- 2026-11-06：在相關筆記加上「Claude 對話與 Code 的分工」的連結（記憶與 skill 的可見範圍是同一類摩擦）
- 2026-11-23：在相關筆記加上「skill 停用與隱藏」的連結（同步 skill 可用 `skillOverrides` 停用，已實測）
- 2026-12-07：更新同步位置：自己上傳的 skill 改放 `%APPDATA%\Claude\rpm\…\plugin_<id>\skills\`，`skills-plugin` 只剩內建 skill；上傳後沒自動同步、重開 App 才同步（來源：Claude Code 對話（標題未公開））
