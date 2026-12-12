---
title: Claude Code 輸出樣式：內建樣式、自訂樣式檔與 keep-coding-instructions
category: claude
tags: [claude-code, output-style, 設定, 輸出樣式]
created: 2026-11-26
updated: 2026-11-26
sources:
  - type: web
    title: "Output styles - Claude Code 官方文件"
    url: https://code.claude.com/docs/en/output-styles
    date: 2026-11-26
related:
  - ../claude/Plugin-Hook-Skill-與-Connector-的差別.md
  - ../claude/Claude-Code-斜線指令參數總表.md
  - ../claude/Claude-Code-hook-結束碼與-Stop-hook-實測.md
---

# Claude Code 輸出樣式：內建樣式、自訂樣式檔與 keep-coding-instructions

> **一句話摘要：** 輸出樣式是改變 Claude 回覆風格的**設定值**，不是 hook；它有 4 種內建樣式，也能用 Markdown 檔自訂。兩者都可能讓說明重複，要留一個。

`#claude-code` `#output-style` `#設定`

## 核心觀念

### 輸出樣式是設定，不是 hook

- 樣式存在設定檔的 `outputStyle` 欄位（使用者層級在 `~/.claude/settings.json`，和終端機 CLI 共用）。
- 選了樣式後，每次請求都會套用，不需要執行腳本。
- 相對地，**hook** 是每次對話開頭（SessionStart）執行一支腳本，把文字注入上下文。

所以「Explanatory 樣式」和「官方 explanatory-output-style 外掛」雖然效果相近，機制不同：前者是內建設定，後者是 hook。

### 內建的四種樣式

| 樣式 | 作用 |
|---|---|
| `Proactive` | 收到任務就開始做，例行決定自己做合理假設，不一直問；除非要求，不切換到規劃模式。 |
| `Concise` | 回覆先講結果，省略前言、旁白與總結。需要 Claude Code v2.1.237 以上。 |
| `Explanatory` | 在對話中加入簡短的 `Insight` 區塊，解釋程式碼背後的選擇；說明只留在對話，不寫成檔案註解。 |
| `Learning` | 同樣有 `Insight` 區塊，另外在真正有設計決定的地方留 `TODO(human)`，讓使用者自己寫。 |

- 設定值**區分大小寫**：必須寫 `Explanatory`，寫成 `explanatory` 會退回 `default`。
- `default` 表示不套用任何樣式。

### 舊指令與舊 Explanatory 的變遷

- `/output-style` 指令於 v2.1.73 標記為棄用，v2.1.91 移除。現在改用 `/config` 的 Output style 選單，或直接設定 `outputStyle`。
- 舊的 Explanatory 風格改由官方外掛 `explanatory-output-style`（1.0.1）以 SessionStart hook 重現；外掛描述寫明是模仿「已棄用的 Explanatory 輸出風格」。

### 自訂樣式檔

檔案是 Markdown：上方 YAML 欄位，下方是給 Claude 的指示。

```markdown
---
name: Diagrams first
description: Lead every explanation with a diagram
keep-coding-instructions: true
---

When explaining code, architecture, or data flow, start with a Mermaid diagram showing the structure, then explain in prose.
```

欄位都是選填：

| 欄位 | 作用 | 預設 |
|---|---|---|
| `name` | 在 `/config` 選單顯示的名稱 | 檔名 |
| `description` | 在選單顯示的說明 | 無 |
| `keep-coding-instructions` | 是否保留內建軟體工程指示區段 | `false` |
| `force-for-plugin` | 僅限外掛提供的樣式；外掛啟用時自動套用 | `false` |

- 存放位置：使用者層級 `~/.claude/output-styles`；專案層級 `.claude/output-styles`（從工作目錄往上到 repo 根目錄都會找，同名以最近的為準）；外掛可在 `output-styles/` 內附樣式。
- **欄位拼錯會被靜默忽略**；YAML 格式錯誤時，樣式仍會載入（以檔名當名稱、沒有任何欄位），用 `claude --debug` 才看得到解析錯誤。

### keep-coding-instructions 的功能

- 只對**自訂樣式檔**有意義；內建的四種樣式不需要設定它。
- 預設 `false`：套用自訂樣式時，內建的軟體工程指示區段會被換掉。
- 設為 `true`：內建的軟體工程指示保留，和你的樣式並存。

（補充，非來源內容）「內建軟體工程指示」是 Claude Code 系統層的指示（寫程式、改程式、測試等通用做法），由 Anthropic 撰寫、每次請求都會帶上。它**不是**使用者的 prompt，也不是 CLAUDE.md；後兩者是使用者自己的上下文，不受這個欄位影響。

## 查看與切換

| 方法 | 作用 |
|---|---|
| 終端機 `/output-style`（不加參數） | 列出所有樣式並標出目前的一個 |
| 終端機 `/config` → Output style | 選單中看目前值並切換 |
| `/output-style <名稱>` | 直接切換，例如 `/output-style concise`；非互動模式與 Agent SDK 也可用 |
| 設定檔 `outputStyle` | 使用者層級預設在 `~/.claude/settings.json`；專案的 `.claude/settings.local.json` 可覆寫 |

- 切換後從下一則訊息生效；自訂樣式檔在終端機啟動時才讀取，建立或修改後要重開 Claude Code。
- 桌面 App 的 Code 分頁沒有終端機選單，可用 App 的設定工具讀取或設定內建樣式（自訂樣式要在 Settings → Claude Code 選）。

## 心得與注意事項

- **兩套說明會重複**：內建 `Explanatory` 加上 hook 型外掛（官方 explanatory-output-style 或本機改寫版），同時開啟時說明指示會被注入兩次。只留一個。
- **額度**：樣式指示與 hook 注入的文字都會進上下文，每回合都會帶上（有 prompt cache 時重複部分計費較低）。只留一個可以少掉一份指示的 token，但量不大；長對話與大量讀檔通常影響更大。
- **語言**：內建樣式的指示是英文。模型通常會跟著對話語言回覆，但內建的 `Explanatory` 繁中輸出**尚未實測**，區塊標題可能保留英文 `Insight`。要確認，可選一次 `Explanatory`，問一個寫程式的問題看輸出。
- **自訂樣式的欄位要拼對**：`keep-coding-instructions` 打錯不會報錯，只會悄悄回到預設 `false`，寫程式的指示就沒了。

## 未確定事項

- 官方外掛 `explanatory-output-style` 目前是否有比 1.0.1 更新的版本：未查到。
- 「官方外掛是舊 Explanatory 風格的替代品」這點，來源主要是第三方網站（claudedigest、mintlify），官方文件只確認指令移除與 `/config` 路徑。

## 相關筆記

- [Plugin、Hook、Skill 與 Connector 的差別](Plugin-Hook-Skill-與-Connector-的差別.md)：hook 每次都會跑、skill 由 Claude 判斷，輸出樣式屬於設定值。
- [Claude Code 斜線指令參數總表](Claude-Code-斜線指令參數總表.md)：`/output-style` 等指令的參數與作用。
- [Claude Code hook 結束碼與 Stop hook 實測](Claude-Code-hook-結束碼與-Stop-hook-實測.md)：SessionStart 之外其他 hook 的行為。

## 更新紀錄

- 2026-11-26：建立（來源：Claude Code 官方輸出樣式文件；對話中的比對：官方與本機 explanatory 外掛、`keep-coding-instructions` 功能）
