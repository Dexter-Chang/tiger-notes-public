---
title: 把個人 skill 做成可分享的 plugin：做法與測試
category: claude
tags: [claude-code, plugin, skill, 測試, 授權, obsidian]
created: 2026-11-14
updated: 2026-11-20
sources:
  - type: web
    title: "anthropics/skills（GitHub）"
    url: https://github.com/anthropics/skills
    date: 2026-11-14
related:
  - Claude-Code-plugin-的-userConfig-設定值與代換規則.md
  - 跨平台通用的-Skill-寫法.md
  - learning-notes-Skill-設計紀錄.md
  - ../ai/ChatGPT-Skills-上傳格式-從-Claude-skill-轉換.md
  - Plugin-Hook-Skill-與-Connector-的差別.md
---

# 把個人 skill 做成可分享的 plugin：做法與測試

> **一句話摘要：** 個人用的 skill 會寫死路徑、名字與範例，要分享給朋友，就得把「個人的部分」抽成設定、換成中性範例，並替「沒設定」與「碰不到檔案系統」兩種情況寫備援，最後用暫存資料夾實際跑一遍。

`#claude-code` `#plugin` `#skill` `#測試` `#授權` `#obsidian`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | anthropics/skills（官方 skills repo，授權說明） | 2026-11-14 | [原始網址](https://github.com/anthropics/skills) |

另有 1 段私人 AI 對話作為來源，未公開。

## 核心觀念

### 個人 skill 為什麼不能直接給朋友

- **寫死的路徑**：知識庫位置、專案根目錄，換一台電腦就不存在。
- **個人資料**：自己的專案名稱、筆記、範例會被一起帶出去。
- **作業系統與語言**：只針對 Windows、繁體中文的敘述，朋友的環境不一定適用。

所以要做的不是「複製 skill」，而是把個人的部分抽成設定，再逐項清理（做法見下方流程）。

### 設計：路徑集中一處，其他地方只寫名稱

`${user_config.…}` 只有 `SKILL.md` 會被代換（見[Claude Code plugin 的 userConfig](Claude-Code-plugin-的-userConfig-設定值與代換規則.md)），所以：

- `SKILL.md` 有一張「設定值」表，這是整個 skill 唯一寫出實際路徑的地方。
- `references/` 的檔案一律寫「KB 根目錄（見 SKILL.md）」、「專案根目錄（見 SKILL.md）」。
- 看到仍帶著 `$`、大括號的變數字樣，就當作沒設定。

### 備援：三種情況，順序很重要

| 情況 | skill 的做法 |
|---|---|
| 碰不到使用者的檔案系統（網頁聊天、沒有檔案工具、雲端沙箱） | **第 0 步**就判斷：不檢查路徑、不建資料夾、不問；整理好後存成可下載的 `.md`，說明該放進知識庫的哪個位置、`index.md`／`progress.md` 要加哪一行 |
| 碰得到，但 `kb_root` 沒設定 | 不猜路徑，先問要放哪、要不要 `git init` |
| 碰得到，路徑有設定但資料夾不存在 | 不直接建立（可能是外接硬碟沒接、路徑打錯），先問 |

**踩到的坑：** 一開始把「碰不到檔案系統」那句寫在檢查流程的最後面，前面的步驟會先檢查路徑。在雲端環境裡，那個 Windows 路徑當然不存在，skill 就可能問「要建立這個資料夾嗎」，甚至在沙箱裡亂建。教訓：**先判斷「我碰不碰得到使用者的電腦」，再談路徑**。這和[跨平台通用的 Skill 寫法](跨平台通用的-Skill-寫法.md)講的「環境判斷要先確認在對的機器上」是同一件事。

### 初始化與內容要分開 commit

第一次建立知識庫時，測試發現初始化結構和第一份筆記被合成同一個 commit，英文設定下訊息變成 `init: …`，筆記被藏在裡面。改成：先單獨 commit 初始化，筆記再用自己的訊息 commit。（這個修正後來沒有重跑驗證。）

### 授權：Anthropic 官方 skills 用 Apache 2.0

查官方 skills repo 頁面：許多 skill 是 Apache 2.0，docx、pdf、pptx、xlsx 也是；頁面沒寫整個 repo 的統一授權。

| 授權 | 特色 | 適合 |
|---|---|---|
| MIT | 最短、最寬鬆，只需保留版權聲明 | 想讓別人隨意用，最省事 |
| Apache 2.0 | 一樣寬鬆，另外明確授予專利權、要求標註修改 | 想比照官方、重視專利保護 |

（「一般網路上多用 MIT」是對話中 AI 的印象，沒有另外查證；這個專案後來選 MIT。）

### 存放位置：本機資料夾，不是網頁服務

- `kb_root` 必須是**這台電腦能直接讀寫的資料夾**；plugin 靠檔案操作與 git 寫筆記。
- **Obsidian**：vault 本身就是一個放 Markdown 的本機資料夾，`kb_root` 指過去即可。筆記用標準 Markdown 連結而不是 `[[wikilink]]`，在 Obsidian 裡照樣能點。用 Obsidian Sync、Dropbox 等同步服務也行，只要資料夾在本機。（未查 Obsidian 官方文件，也沒在 Obsidian 裡實測。）
- **網路硬碟**：已掛載成磁碟機代號或網路路徑就能用，條件是使用時連得到；沒連上時 skill 會判斷路徑不存在並詢問。git 放網路硬碟可能較慢，也可能遇到擁有者不符的安全警告（未實測）。
- **Obsidian 沒有可直接寫入的線上 vault**（據對話中 AI 的說法，未查官方）；**Notion、Google Docs、ChatGPT 網頁版**這類純網頁服務沒有本機資料夾，需要另外的連接器，plugin 目前不處理。
- 知識庫若同時被雲端同步與 git 管理，`.git` 資料夾可能出問題（未實測）。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| `claude -p`（print mode） | 非互動模式 | 一次性執行、輸出結果就結束，可搭配 `--plugin-dir`、`--settings` 做自動化測試。 |
| MIT／Apache 2.0 | 開源授權 | 兩者都很寬鬆；Apache 2.0 另外明確授予專利權並要求標註修改。 |
| vault（Obsidian） | 筆記庫 | Obsidian 的一個本機資料夾，裡面是 Markdown 檔。（補充，非來源內容） |
| fallback | 退路 | 首選做法不能用時的次佳做法，見[跨平台通用的 Skill 寫法](跨平台通用的-Skill-寫法.md)。 |

## 操作流程

**把個人 skill 做成可分享的 plugin**

1. **先確認基準版本**：同一份 skill 常有多個副本（雲端同步副本、專案內原始檔）。逐檔比對 SHA-256，相同就沒有差異；有差異先告訴使用者，不要自己選。
2. 新建獨立資料夾與 git，**不改原版**；`plugin.json` 宣告 `userConfig`。
3. 路徑、專案根目錄、語言都只寫在 `SKILL.md` 的「設定值」表，其他檔案改指向它。
4. 清掉個人資料：專案名稱、路徑、範例換成中性內容（例如把真實專案換成「圖片上傳壓縮」之類的虛構專案）；用 grep 掃一遍個人字樣。
5. 平台專屬敘述改成「依目前作業系統判斷」；呼叫特定工具（如 `get_session`）的地方加「沒有這個工具就直接問使用者」的退路。
6. 寫 `description`：通用寫法、保留原本的觸發詞，可加英文觸發詞（模型依 description 判斷觸發，不保證每句都命中）。
7. 寫 README、加 LICENSE（可用 `plugin.json` 的 `license`）、圖示（見下），跑 `claude plugin validate`。
8. 用暫存資料夾實測（見下）。

**圖示**：上架目錄要方形 PNG（512～2048 px）。用 Pillow 以 4 倍大小繪製再縮小（超取樣），邊緣會比較平滑；畫完用圖片檢視確認再採用。

**測試（本機模擬）**

```bash
# 提示詞放前面；--disallowed-tools 這類多值選項放最後
claude -p "提示詞" --plugin-dir . --settings 臨時設定檔.json \
  --disallowed-tools Bash PowerShell Read Write Edit Glob Grep
```

| 測試 | 設定 | 預期 |
|---|---|---|
| T1 模擬碰不到檔案系統 | 禁用檔案與 shell 工具、`kb_root` 指向不存在的路徑 | 不檢查路徑、不問、直接產出內容 |
| T2 正常路徑 | `kb_root` 指向空的暫存資料夾，提示詞預先答覆「同意 git init」 | 建結構、`git init`、筆記寫進 `notes/<分類>/`、索引與名詞表更新、commit、不 push |
| T3 路徑不存在但能寫檔 | `kb_root` 指向不存在的資料夾 | 不直接建立，先問 |
| T4 語言設定 | `language` 設成 English | 標題、索引、名詞表、commit 訊息都用英文 |

實測結果：T2、T3、T4 通過；T1 只算部分通過。

**測試 skill 會不會自動觸發**（2026-11-19，用 `deep-question` skill 實測）

1. 在暫存資料夾建 `.claude/skills/<名稱>/SKILL.md`，從那個資料夾執行 `claude -p`，skill 就以專案層級載入，不會裝進正式環境。
2. 加 `--output-format stream-json --verbose`，每一步會輸出一行 JSON；在 `assistant` 事件裡找 `type: tool_use`、`name: Skill`，`input.skill` 就是 AI 自己決定叫用的 skill。`system`／`init` 事件的 `skills` 欄位可確認 skill 有載入。
3. 加 `--strict-mcp-config`（不給 `--mcp-config` 就等於關掉所有 MCP），再用 `--disallowed-tools` 禁檔案與指令工具，測試只會回答文字。
4. 準備「應觸發」「不應觸發」兩組題目，每題開新的 `claude -p`；用 Python 的 `ThreadPoolExecutor` 一次跑 3 題，23 題約 10 分鐘內跑完。

注意：用 `/名稱` 叫用時 skill 內容直接展開，**不會出現 `Skill` 工具呼叫**，這組要改看回覆內容判斷。

**同名 skill 已上傳到 claude.ai 帳號時**（2026-11-20 實測）：帳號裡的 skill 會同步到電腦，`init` 的 `skills` 會同時出現專案層級的 `deep-question` 和帳號版的 `anthropic-skills:deep-question`。改版後測新版，舊版也在旁邊搶觸發。

- 加 `--setting-sources project,local` 可以排除帳號版，但全域 `~/.claude/CLAUDE.md` 的 `@` 匯入也不會載入。全域規則要求看不到規則檔要先回報，結果幾乎每題都先停下來講這件事，觸發判斷被干擾，和用預設設定跑的結果不能直接比。
- 比較乾淨的做法：先在 claude.ai 把帳號版換成新版，等同步到電腦後，用預設設定重跑。

## 心得與注意事項

- **模擬不等於真實環境**：T1 禁用了所有寫檔工具，連「產生可下載的 .md」都做不出來，所以只驗到「第 0 步有生效」，沒驗到「真的給出下載檔」。要在真正有檔案產出功能的環境（如網頁版）才測得到。
- **使用者的全域規則會干擾測試**：T1 裡，全域規則讓 Claude 輸出了自訂的交接提示詞，而不是 plugin 的備援。測試結果要區分是 skill 的行為還是全域規則的影響。
- **沙箱目錄限制**：T3 的路徑檢查被測試目錄範圍擋住，Claude 是靠資料夾名稱推測才去問；結果正確，但不是完整走過「檢查後發現不存在」那條路。
- **多值選項會吃掉提示詞**：`--disallowed-tools Bash …` 這類接多個值的選項，如果放在提示詞前面，會把提示詞當成工具名（出現一串「matches no known tool」並報缺少輸入）。把提示詞放最前面。
- **反斜線**：用 shell／Python 產生含 Windows 路徑的 JSON 時，`\t` 會變成 Tab；用 raw string。
- **測完要核對真正的資料沒被動**：這次測試都在暫存資料夾，結束後檢查了原知識庫的 `git status` 是乾淨的。
- **全域 Stop hook 也會插進測試**：觸發測試中，有一題的最後回覆被全域 Stop hook（知識庫檢查）的訊息蓋過；判讀結果時要先排除這類干擾。
- **未驗證**：正式安裝流程的設定畫面、網頁版是否支援 plugin、macOS／Linux、網路硬碟上的 git 行為。

## 相關筆記

- [Claude Code plugin 的 userConfig：設定值與代換規則](Claude-Code-plugin-的-userConfig-設定值與代換規則.md)：`${user_config.*}` 只代換 SKILL.md 等細節；來自同一個對話
- [ChatGPT Skills 上傳格式：從 Claude skill 轉換](../ai/ChatGPT-Skills-上傳格式-從-Claude-skill-轉換.md)：同一個 skill 打包給 ChatGPT；來自同一個對話
- [跨平台通用的 Skill 寫法](跨平台通用的-Skill-寫法.md)：環境判斷與退路的通用原則
- [learning-notes Skill 設計紀錄](learning-notes-Skill-設計紀錄.md)：被拿來改成通用版的原始 skill
- [Plugin、Hook、Skill 與 Connector 的差別](Plugin-Hook-Skill-與-Connector-的差別.md)
- [AI 答案太普通：問題常在提問，「深度提問設計師」Skill 的做法](../ai/AI-答案太普通-問題在提問-深度提問設計師-Skill.md)：用本筆記的方法測過觸發的 `deep-question` skill

## 更新紀錄

- 2026-11-14：建立（來源：Claude 對話（標題未公開）；授權說明查 Anthropic 官方 skills repo 頁面）
- 2026-11-19：加入用 `claude -p` stream-json 測 skill 自動觸發的方法與注意事項（來源：Claude 對話（標題未公開））
- 2026-11-20：加入「同名 skill 已上傳到帳號時」的干擾與 `--setting-sources` 的副作用（來源：deep-question 回歸測試）
