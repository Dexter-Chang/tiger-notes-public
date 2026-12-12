---
title: Claude Code 斜線指令的參數：怎麼查（以 /doctor prompt-audit 為例）
category: claude
tags: [claude-code, 斜線指令, doctor, prompt-audit, argument-hint]
created: 2026-11-17
updated: 2026-12-01
sources:
  - type: web
    title: "Claude Code Commands（官方）"
    url: https://code.claude.com/docs/en/commands
    date: 2026-11-17
  - type: web
    title: "Claude Code Skills（官方，Check your setup with /doctor 一節）"
    url: https://code.claude.com/docs/en/skills
    date: 2026-11-17
related:
  - Claude-Code-斜線指令參數總表.md
  - Plugin-Hook-Skill-與-Connector-的差別.md
  - Claude-Skill-載入與可見範圍.md
  - Claude-Code-終端機版更新-自動更新與更新紀錄欄位.md
---

# Claude Code 斜線指令的參數：怎麼查（以 /doctor prompt-audit 為例）

> **一句話摘要：** 輸入 `/doctor ` 後面不會跳出選項，是因為內建指令的參數不一定有自動補全；要查有哪些參數，看官方 Commands 頁的「語法欄」，例如 `/doctor [prompt-audit [path]]`。

`#claude-code` `#斜線指令` `#doctor` `#prompt-audit`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | Claude Code Commands | 2026-11-17 | [原始網址](https://code.claude.com/docs/en/commands) |
| 網頁 | Claude Code Skills | 2026-11-17 | [原始網址](https://code.claude.com/docs/en/skills) |

另有 1 段私人 AI 對話作為來源，未公開。

## 核心觀念

### 怎麼查一個指令能接什麼參數

1. **看官方 Commands 頁的表格**：每個指令的第一欄就是語法。方括號 `[ ]` 代表可省略。
   - `/doctor [prompt-audit [path]]` 的意思：可以單獨打 `/doctor`；也可以加 `prompt-audit`；`prompt-audit` 後面還可以再加一個 `path`。
2. **在對話框輸入 `/` 加字母**：能列出（過濾）有哪些指令，但**不保證**會列出指令後面的參數。
3. **自己寫的 skill**：可以在 SKILL.md 開頭加 `argument-hint`，打指令時會在自動補全顯示提示（例如 `[issue-number]`）。這個欄位是 skill 作者自己填的，內建指令的提示由官方決定。

### 為什麼 `/doctor ` 後面沒選項

官方文件只說「指令名稱後面的文字會變成參數」，沒有保證每個參數都出現在選單裡。`prompt-audit` 是靠看文件才知道的子功能，不是選單提示。為什麼這個指令不補全，官方沒寫（原因未確認）。

### /doctor 與 /doctor prompt-audit 的差別

| 打法 | 做什麼 | 版本需求 |
|---|---|---|
| `/doctor` | 檢查安裝、設定、擴充功能、`CLAUDE.md`；先回報發現，**確認後才修改** | 官方 skills 頁寫 v2.1.305 以上 |
| `/doctor prompt-audit` | 改成檢查 `CLAUDE.md`、skill 等設定裡「過時或互相衝突的指示」，不做一般檢查 | v2.1.283 以上 |
| `/checkup` | `/doctor` 的別名（Commands 頁） | 同上 |
| 終端機的 `claude doctor` | 不開對話，只做唯讀的安裝診斷 | — |

- 兩頁官方文件的版本數字不同：Commands 頁寫 prompt-audit 需 v2.1.283，Skills 頁寫 `/doctor` 本身需 v2.1.305。自己的版本用 `claude --version` 確認。
- `prompt-audit` 後面能不能加路徑：Commands 頁的語法有 `[path]`，Skills 頁那一節沒說明。第三方文章寫可以指定到某個 skill 檔，但這是第三方說法，未經官方說明確認。實測時沒有加 `path`（見下方「實測結果」），所以這項仍未確認。
- `prompt-audit` 會不會直接改檔：**實測確認不會**，預設只出報告和建議 diff（見下方）。

## 實測結果（2026-11-18，桌面 App Code 分頁）

直接輸入 `/doctor prompt-audit`（沒加路徑）的實際行為：

- **背後執行的是 `claude-api` 內建 skill 的 `prompt-audit` 子指令**，不是另一套獨立程式；畫面上會先展開那個 skill 的長篇說明。（補充：該說明所在的暫存資料夾名稱帶 `2.1.325`，與本機記錄的 2.1.309 不同，版本差異原因未確認。）
- **不互動、不中途發問**：把「範圍」與「目標模型」當假設寫在報告開頭就直接往下做。範圍預設是當前專案載入的指示檔（`CLAUDE.md`、匯入檔、skill、commands、subagents、規則檔）；使用者層的 `~/.claude` 也會審，但會標明「影響所有專案」。
- **交出兩份東西**：審查報告（每項有 `file:line`、模式、為什麼過時、信心高中低、建議動作）和建議 diff。**只有請求明講要套用（例如「幫我清理」）才會改檔**，這次沒改任何檔案。
- **刻意不讀** settings、`.mcp.json`、`~/.claude.json`、credentials，因為可能有金鑰。
- **會檢查指示檔裡寫的路徑是否還存在、兩份指示檔是否互相矛盾**；乾淨的設定會得到「建議 diff 為空」，這是正常結果，不是漏做。
- 實際跑在本知識庫的結果：整體乾淨，高信心項目只有兩處「文件對不上」（專案 `CLAUDE.md` 說改 `_skill/`，載入的舊版 skill 副本寫「`_skill/` 不要動」；同步副本比 repo 內的新版舊），其餘為低信心旗標，建議 diff 為空。

## 怎麼解讀報告

- **旗標（flag）不等於要改**：涉及授權規則、或檔案在專案外（例如 `~/.claude`）的項目，只會旗標、不提編輯，由使用者決定。
- 信心「高」是指被專案本身證實（路徑不存在、兩份檔案規則相反）；「低」只是看起來像舊寫法，不要照著刪。
- 重複但互相一致的內容（例如 `CLAUDE.md` 的「最低防線」與規則檔重複）會被保留，不算問題。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| argument-hint | 參數提示 | skill 的 frontmatter 欄位，在自動補全時顯示預期參數，不影響參數怎麼傳。 |
| prompt-audit | 提示詞稽核 | `/doctor` 的子功能，檢查設定裡過時或衝突的指示。 |

## 心得與注意事項

- 網路上看到的「指令加參數」寫法，先對照官方 Commands 頁，因為不同版本的參數會增減。
- 找不到官方說明的參數行為（會不會改檔、路徑怎麼寫），標「未確認」，先小範圍試，不要假設。

## 相關筆記

- [Claude Code 斜線指令參數總表](Claude-Code-斜線指令參數總表.md)：所有有參數的指令一覽
- [Plugin、Hook、Skill 與 Connector 的差別](Plugin-Hook-Skill-與-Connector-的差別.md)：`/doctor` 本身是內建的 bundled skill
- [Claude Skill 載入與可見範圍](Claude-Skill-載入與可見範圍.md)：斜線指令清單與 skill 的關係
- [Claude Code 終端機版更新：自動更新與 Last update attempt 欄位](Claude-Code-終端機版更新-自動更新與更新紀錄欄位.md)：`claude doctor` 更新欄位怎麼解讀

## 更新紀錄

- 2026-11-17：建立（來源：官方 Commands 與 Skills 頁、本機對話）
- 2026-11-18：補實測結果：背後是 claude-api skill 的 prompt-audit、不互動、預設只出報告與建議 diff、不會自己改檔；`[path]` 仍未實測
- 2026-12-01：加上相關筆記「Claude Code 終端機版更新」
