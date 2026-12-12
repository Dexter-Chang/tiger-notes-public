---
title: Claude Code plugin 的 userConfig：設定值與代換規則
category: claude
tags: [claude-code, plugin, userConfig, skill, validate]
created: 2026-11-14
updated: 2026-11-14
sources:
  - type: web
    title: "Plugin manifest reference"
    url: https://code.claude.com/docs/en/plugins-reference
    date: 2026-11-14
related:
  - 把個人-skill-做成可分享的-plugin-做法與測試.md
  - Plugin-Hook-Skill-與-Connector-的差別.md
  - Claude-Skill-載入與可見範圍.md
  - ../ai/ChatGPT-Skills-上傳格式-從-Claude-skill-轉換.md
---

# Claude Code plugin 的 userConfig：設定值與代換規則

> **一句話摘要：** plugin 可以用 `userConfig` 宣告「安裝時要問使用者的設定」，值再用 `${user_config.鍵名}` 寫進 skill 內容裡；但實測只有 `SKILL.md` 會被代換，`references/` 底下的檔案不會，沒填的欄位也不會自動套用預設值。

`#claude-code` `#plugin` `#userConfig` `#skill` `#validate`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | Plugin manifest reference（官方） | 2026-11-14 | [原始網址](https://code.claude.com/docs/en/plugins-reference) |

另有 1 段私人 AI 對話作為來源，未公開。

> 「官方文件」部分是對話中讀官方頁面整理的重點；「實測」部分是在 Claude Code 2.1.309、Windows 11 上，用暫存資料夾與臨時設定檔跑出來的結果。

## 核心觀念

### plugin 是什麼、manifest 放哪

plugin 是把 skill、hook、指令等打包在一起的單位（見[Plugin、Hook、Skill 與 Connector 的差別](Plugin-Hook-Skill-與-Connector-的差別.md)）。描述檔放在 `.claude-plugin/plugin.json`，其他檔案（`skills/`、`hooks/`…）放在 plugin 根目錄，**不要**放進 `.claude-plugin/`。

- 只有 `name` 是必填；用 kebab-case（小寫單字用 `-` 連接）。
- 名稱有保留規則：以 `claude-`、`anthropic-` 等開頭，或剛好是 `claude`、`anthropic` 等，`validate` 會報錯；名稱裡出現 `claude`、`anthropic` 當完整單字，會報警告。
- 沒認得的頂層欄位會被忽略（`validate` 給警告）；但 `userConfig` 的選項物件裡有未知欄位會**直接報錯、plugin 載不起來**。

### userConfig 的欄位

`userConfig` 是「鍵名 → 選項」的對照，鍵名用字母、數字、底線，不能數字開頭。

| 選項欄位 | 必填 | 說明 |
|---|---|---|
| `type` | 是 | `string`、`number`、`boolean`、`directory`、`file` 之一 |
| `title` | 是 | 設定畫面上的標籤 |
| `description` | 是 | 標籤下方的說明文字 |
| `required` | 否 | 為 `true` 時設定畫面不接受空值 |
| `default` | 否 | 使用者什麼都沒填時的值（見下方「實測」，代換時不一定生效） |
| `options`／`multiple` | 否 | 限定可選值；允許多選（需要較新的 Claude Code 版本） |
| `sensitive` | 否 | 遮蔽輸入，改存到系統的安全儲存，不寫進 `settings.json` |
| `min`／`max` | 否 | `number` 的上下限 |

非敏感的值存在使用者 `settings.json` 的 `pluginConfigs`；敏感值存在平台的安全憑證庫。

### 怎麼把值用進 plugin

| 寫法 | 在哪裡有效 |
|---|---|
| `${user_config.KEY}` | MCP／LSP 設定、exec 形式 hook 的 `args`、**skill 與 agent 的內容**（只代換非敏感值） |
| `CLAUDE_PLUGIN_OPTION_<KEY>` | 匯出到 hook 程序的環境變數，`<KEY>` 轉大寫 |

shell 形式的 hook 指令、monitor 指令不能直接用 `${user_config.*}`（會報錯），因為代換後的值會被 shell 重新解析；要改用 exec 形式加 `args`，或讀環境變數。

### 實測：代換到底發生在哪（Windows、Claude Code 2.1.309）

做法：把 plugin 複製到暫存資料夾，在 `references/` 檔尾放一行探針，用 `claude -p --plugin-dir . --settings 臨時設定檔` 載入，請 Claude 逐字貼出內容。

| 項目 | 結果 |
|---|---|
| `SKILL.md` 內的 `${user_config.kb_root}` | **會代換** |
| Windows 路徑格式 | **反斜線**（例如 `C:\Users\…\my kb`），含空格原樣保留，所以放進指令時要加雙引號。官方文件說「多數情況是正斜線」，實測在 skill 內容裡不是 |
| `references/*.md` 內的 `${user_config.*}` | **不會代換**，原樣顯示為字面文字 |
| 沒設定的欄位（連同只靠 `default` 的欄位） | 實測**沒有**被換成預設值，而是留下字面的 `${user_config.…}` |
| 有設定的 `language`（設成 English） | 會代換，skill 讀到 English |
| `required: true` 的欄位沒填 | 以 `--plugin-dir` 載入時**仍可載入**；正式安裝時的設定畫面是否擋人，沒驗證 |

這代表：**路徑與設定值只能寫在 `SKILL.md`**；其他檔案要寫「見 SKILL.md」。而且 SKILL.md 要自己處理「看到變數字樣就是沒設定」的情況。

```mermaid
flowchart TD
  A[使用者填的設定值<br>存在 pluginConfigs] --> B{載入 plugin 時}
  B -->|SKILL.md 內容| C[代換成實際值<br>Windows 為反斜線]
  B -->|references 下的檔案| D[不代換<br>原樣顯示 ${…}]
  B -->|沒填的欄位| E[不代換、也不套 default<br>留下字面變數]
```

*圖說：* 設定值只會在載入 `SKILL.md` 時被換進去；references 與沒填的欄位都保留字面變數。（圖是依實測結果整理，非官方文件圖。）

### claude plugin validate 與上架目錄檢查

`claude plugin validate <資料夾>` 有三種結果：通過、通過但有警告、失敗；`--strict` 把警告當失敗。它另外會列出「Anthropic 的 plugin 目錄」會拒絕的項目，這些**不影響通過**，要用 `--profile directory` 才會讓它們變成失敗：

- 缺 `README.md`（至少約 40 字說明用途與設定）。
- 缺授權：加 `LICENSE` 檔，或在 `plugin.json` 設 `license`（SPDX 代號，如 `MIT`）。
- 缺圖示：方形 PNG（512～2048 px、小於 2 MB），放 `.claude-plugin/icon.png` 或在 `plugin.json` 設 `icon`。圖示只在第一次儲存或提交時被採用，之後改不會更新。
- README 沒有「從 marketplace 安裝」的那一行（要先有 GitHub repo 的 `<owner>/<repo>`）。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| `userConfig` | 外掛使用者設定 | `plugin.json` 裡宣告「要問使用者哪些設定」的欄位。 |
| `${user_config.KEY}` | 設定值代換 | 在 skill／agent 內容等地方被換成使用者填的值；references 檔實測不會代換。 |
| `pluginConfigs` | 設定值儲存 | `settings.json` 裡存使用者在 plugin 設定畫面填的值，敏感值另存安全儲存。 |
| `CLAUDE_PLUGIN_OPTION_<KEY>` | hook 的設定值環境變數 | 每個選項匯出到 hook 程序的環境變數，`KEY` 轉大寫。 |
| `--plugin-dir` | 從資料夾載入 plugin | 不安裝、直接把某個資料夾當 plugin 載入，方便開發測試。 |
| `claude plugin validate` | 驗證 plugin | 檢查 manifest、skill 是否合法，附上目錄上架的額外檢查。 |
| kebab-case | 連字號命名 | 小寫單字用 `-` 連接，plugin 的 `name` 規定使用。 |

## 操作流程

1. 在 `plugin.json` 寫 `userConfig`，每個選項都要有 `type`、`title`、`description`。
2. 在 `SKILL.md` 用 `${user_config.KEY}` 引用，**只寫在這一個檔案**；其他檔案寫「見 SKILL.md」。
3. 在 SKILL.md 寫明「值是空白或仍帶著 `$` 與大括號的變數字樣，就當作沒設定」，並給出沒設定時的做法。
4. `claude plugin validate .` 檢查。
5. 用臨時設定檔測試，不動自己的 `settings.json`：
   ```bash
   # 臨時設定檔內容：{"pluginConfigs":{"<plugin名>@inline":{"options":{"鍵名":"值"}}}}
   claude -p "提示詞" --plugin-dir . --settings 臨時設定檔.json
   ```
   （`<plugin名>@inline` 這個鍵名是實測有效的寫法，官方設定參考頁這次沒查到 `pluginConfigs` 的格式；補充，非來源內容。）

## 心得與注意事項

- 「代換只發生在 SKILL.md」是實測結論，官方文件只寫「skill 內容」，沒明講 references；若日後版本改變，要重測。
- 沒填就留下字面變數，所以**不能假設 `default` 一定生效**：SKILL.md 要自己寫預設行為。
- 產生臨時設定檔時小心反斜線：用 shell 或 Python 字串寫 Windows 路徑，`\t` 會變成 Tab、`\k` 會被吃掉。用 raw string（`r"…"`）或先檢查輸出。
- 官方文件說的「正斜線」和實測的「反斜線」不一致，路徑代換的格式以實測為準，且指令中的路徑一律加雙引號。

## 相關筆記

- [把個人 skill 做成可分享的 plugin：做法與測試](把個人-skill-做成可分享的-plugin-做法與測試.md)：這份規則的實際應用；來自同一個對話
- [ChatGPT Skills 上傳格式：從 Claude skill 轉換](../ai/ChatGPT-Skills-上傳格式-從-Claude-skill-轉換.md)：ChatGPT 沒有 userConfig，變數要先換掉；來自同一個對話
- [Plugin、Hook、Skill 與 Connector 的差別](Plugin-Hook-Skill-與-Connector-的差別.md)：plugin 是什麼、hook 與 skill 的差別
- [Claude Skill 載入與可見範圍](Claude-Skill-載入與可見範圍.md)：skill 載入的時機與可見範圍

## 更新紀錄

- 2026-11-14：建立（來源：官方 plugin manifest 參考，以及 Claude 對話（標題未公開）的實測）
