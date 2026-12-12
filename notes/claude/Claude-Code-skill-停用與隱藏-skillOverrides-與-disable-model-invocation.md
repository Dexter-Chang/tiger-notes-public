---
title: Claude Code skill 停用與隱藏：skillOverrides 與 disable-model-invocation
category: claude
tags: [claude, claude-code, skill, skillOverrides, settings, codex]
created: 2026-11-23
updated: 2026-11-23
sources:
  - type: web
    title: "Claude Code 官方文件：Skills"
    url: https://code.claude.com/docs/en/skills
    date: 2026-11-23
  - type: web
    title: "Claude Code 官方文件：Settings"
    url: https://code.claude.com/docs/en/settings
    date: 2026-11-23
  - type: web
    title: "Claude Code 官方文件：Settings reference"
    url: https://code.claude.com/docs/en/settings-reference
    date: 2026-11-23
related:
  - Claude-Skill-載入與可見範圍.md
  - Claude-Code-權限規則-deny-ask-與自動模式.md
  - Plugin-Hook-Skill-與-Connector-的差別.md
---

# Claude Code skill 停用與隱藏：skillOverrides 與 disable-model-invocation

> **一句話摘要：** Codex 的兩個 skill 開關在 Claude Code 都有對應：`disable-model-invocation: true`（不讓 Claude 自己選用）和 `skillOverrides` 設 `"off"`（整個停用）；實測 `"off"` 對雲端同步下來的 skill 也有效，清單會隱藏、硬呼叫會被擋。**版本：Claude Code 2.1.309，實測日 2026-11-23**，官方改行為時以此為比對基準。

`#claude` `#claude-code` `#skill` `#skillOverrides` `#settings` `#codex`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | Claude Code 官方文件：Skills | 2026-11-23 | [原始網址](https://code.claude.com/docs/en/skills) |
| 網頁 | Claude Code 官方文件：Settings | 2026-11-23 | [原始網址](https://code.claude.com/docs/en/settings) |
| 網頁 | Claude Code 官方文件：Settings reference | 2026-11-23 | [原始網址](https://code.claude.com/docs/en/settings-reference) |

另有 1 段私人 AI 對話作為來源，未公開。

> 本筆記沒有另存對話原文。實測的設定與工具回傳的錯誤訊息都記在下方「實測紀錄」。
>
> **文件讀取範圍的限制：** 抓取工具對長頁面只讀到前段原文，`skillOverrides` 與 `Skill(名稱)` deny 的細節落在工具摘要區。標「（摘要）」的是摘要引述、不是逐字原文，以官方頁面為準；標「（實測）」的是本機測出來的。

## 核心觀念

### 起點：Codex 的兩個開關

| Codex 設定 | 寫在哪 | 控制什麼 |
|---|---|---|
| `allow_implicit_invocation` | skill 的 `agents/openai.yaml` | 要不要由 Codex 自己選用 |
| `enabled` | 本機 Codex 的 `config.toml` | 這個 skill 是否可用 |

### Claude Code 的對應

| Codex | Claude Code | 控制什麼 |
|---|---|---|
| `allow_implicit_invocation: false` | SKILL.md frontmatter 的 `disable-model-invocation: true` | Claude 不自己選用，只有你輸入 `/名稱` 才會跑 |
| `enabled = false` | `skillOverrides` 設 `"off"`，或 `permissions` 的 `Skill(名稱)` deny 規則 | 整個停用，不刪檔案 |

### 不讓 Claude 自動使用（frontmatter 欄位）

- `disable-model-invocation: true`（摘要）：使用者仍可 `/名稱` 呼叫，Claude 不能自行呼叫。官方表格寫它的描述**不進入 context**，所以還能省一點 context；Codex 的 `allow_implicit_invocation` 沒有這個說法。
- `user-invocable: false`（摘要）：方向相反，使用者不能呼叫、不顯示在 `/` 選單，只有 Claude 能用，描述仍進 context。

### 整個停用（settings 設定）：skillOverrides

用設定檔控制 skill 的可見性，不必改 SKILL.md（摘要）：

```json
{
  "skillOverrides": {
    "legacy-context": "name-only",
    "deploy": "off"
  }
}
```

| 值 | 列給 Claude 的內容 | `/` 選單 |
|---|---|---|
| `"on"`（未列出者預設） | 名稱＋描述 | 顯示 |
| `"name-only"` | 只有名稱 | 顯示 |
| `"user-invocable-only"` | 隱藏 | 顯示（`/skills` 標為 `user-only`） |
| `"off"` | 隱藏 | 隱藏；也從 Remote Control 與 Agent SDK 的指令清單隱藏 |

- `"user-invocable-only"` 的效果等於 `disable-model-invocation: true`，只是改由設定檔控制。
- 別名規則（摘要）：可用內建 skill 的別名當鍵（例如 `checkup` 是 `/doctor` 的別名），只能「更限制」不能「更開放」；user／project／local 設定只比對 skill 名稱，不比對別名。
- **plugin 的 skill 不受影響**（摘要），要用 `/plugin` 管理。
- `/skills` 選單也能切換：反白 skill、按 `Space` 循環狀態、按 `Esc` 存檔，寫入專案的 `.claude/settings.local.json`（摘要）。

### 設定檔分層與優先順序

`skillOverrides` 在 settings-reference 總表的 Scope 是 "Any file"（摘要），四種檔案都能寫。以下優先順序是 Settings 頁的原文：

| 優先 | 檔案 | 範圍 |
|---|---|---|
| 1（最高） | Managed（`managed-settings.json` 等） | 整台電腦，使用者不能覆蓋 |
| 2 | 命令列 `--settings` | 該次啟動 |
| 3 | `.claude\settings.local.json` | 你、這個專案，不進 git |
| 4 | `.claude\settings.json` | 這個專案，進 git，團隊共用 |
| 5（最低） | `~/.claude/settings.json`（Windows：`%USERPROFILE%\.claude`） | 你、所有專案 |

- 原文：同一個鍵出現在多處時，用最高層設定的值；列表型的鍵（如 `permissions.allow`）是合併而不是覆蓋。
- **文件沒寫的：** `skillOverrides` 是「以 skill 名稱為子鍵的物件」，不同層對同一個 skill 設不同值時誰贏、物件是逐項合併還是整包覆蓋，文件都沒說。「較高層勝出」只是推論，**未實測**。

### skillOverrides 與 `Skill(名稱)` deny 規則的差別

- `skillOverrides` 管「看不看得到」，有 `name-only` 等中間狀態。
- `Skill(名稱)` deny 是權限層的規則，寫在 `permissions.deny`（Scope 也是 "Any file"）。語法（摘要）：`Skill(name)` 精確比對、`Skill(name *)` 前綴比對、`Skill` 停用全部。
- deny 的涵蓋範圍（摘要）：別名（`Skill(review)` 也擋 `/code-review`）、巢狀名稱（`Skill(deploy)` 也擋 `apps/web:deploy`）、同步 skill 的 `anthropic-skills:` 名稱。
- **文件沒寫的：** deny 之後 skill 會不會從清單與選單消失；與 `skillOverrides` 同時存在時的互動。本次**沒有測 deny 規則**。

### 其他相關開關（摘要）

- `disableBundledSkills: true`：關閉所有內建 skill；也可在 `skillOverrides` 把單一內建 skill 設 `"off"`。
- `syncClaudeAiSkills: false`（Scope：user、local 或 managed）：停止同步 claude.ai 的 skill，已同步的會移到 `~/.claude/skills/.trash/`。
- claude.ai 同步 skill 的停用，文件明寫是到 claude.ai 帳號把它關掉；只刪本機資料夾，下次同步會再下載回來。

## 實測紀錄

**測試目的：** 文件沒寫 `skillOverrides` 是否作用於雲端同步下來的 skill。

**環境：** Claude Code **2.1.309**、Windows 11、2026-11-23。測試對象是同步 skill `my-skill`（本機副本在 `~/.claude/skills/synced/…`，清單顯示為 `anthropic-skills:my-skill`）。

**做法：** 在暫存空專案放 `.claude/settings.local.json`，用 `claude -p` 詢問清單並要求呼叫 skill；**沒有動使用者層的 `settings.json`**。每組只跑一次。

| 組別 | 設定的鍵（值皆 `"off"`） | 測試 | 結果 |
|---|---|---|---|
| 基準 | 無 | 列清單、呼叫 | 清單看得到；短名與前綴名呼叫都成功載入 |
| A | `my-skill` | 列清單 | 看不到（模型回答 NONE） |
| A | 同上 | 用短名硬呼叫 | **被擋** |
| A | 同上 | 用前綴名硬呼叫 | **被擋** |
| B | `my-skill:my-skill`（前綴寫錯） | 列清單、呼叫 | 看得到、呼叫成功（設定沒生效，因為鍵寫錯） |
| C | `anthropic-skills:my-skill` | 列清單 | 看不到（NONE） |

被擋時工具回傳的錯誤訊息（工具原文）：

```
<tool_use_error>Skill my-skill is disabled for model invocation in skillOverrides settings</tool_use_error>
```

**結論（實測）：**

- 同步 skill 受 `skillOverrides` 管；`"off"` 不只隱藏清單，硬呼叫也會被擋。
- 鍵用短名或 `anthropic-skills:` 前綴名都有效，但前綴要寫對；短名一個鍵就連前綴名的呼叫一起擋。
- 清單隱藏這一項是模型自己說「看不到」，不是設定檔的直接證據；「呼叫被擋」才是工具回傳的原文證據。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| skillOverrides | skill 可見性覆寫 | settings 裡的設定，以 skill 名稱為鍵、值為 `on`／`name-only`／`user-invocable-only`／`off`，不改 SKILL.md 就能控制 skill 的可見性。 |
| disable-model-invocation | 禁止模型自行呼叫 | skill frontmatter 欄位，設 `true` 時 Claude 不自己選用，只能由使用者 `/名稱` 呼叫，描述也不進 context。 |
| user-invocable | 使用者可呼叫 | skill frontmatter 欄位，設 `false` 時只有 Claude 能用，不出現在 `/` 選單。 |
| allow_implicit_invocation | 允許隱式呼叫 | Codex skill 的設定（`agents/openai.yaml`），控制要不要由 Codex 自己選用。 |
| managed settings | 受管設定 | 管理員部署的最高層設定檔，使用者不能覆蓋。 |

## 心得與注意事項

- **想讓某 skill 只在手動叫用時才跑：** 最單純是在 SKILL.md 加 `disable-model-invocation: true`，設定跟著 skill 走；不想改 skill 本身，才用 `skillOverrides` 的 `"user-invocable-only"`。
- **skillOverrides 要寫對鍵名：** 一開始我寫成 `my-skill:my-skill`，結果設定無效，容易誤以為「前綴鍵不能用」。實際是前綴寫錯；清單顯示的名稱是 `anthropic-skills:…`。
- **`/skills` 選單寫的是專案本機層：** 換一個專案資料夾要重設。想全專案生效，要手動寫進使用者層 `settings.json`。
- **使用者層沒測：** 本次只測專案本機層，使用者層預期同樣有效（同一個設定），但**未實測**。使用者層 `settings.json` 有自訂的權限規則與 hook，修改要先經使用者同意。
- **官方更新後要重測：** 這些行為（尤其同步 skill、鍵名比對、錯誤訊息）文件沒有明文保證。升級 Claude Code 後，可用同樣做法（暫存空專案＋`.claude/settings.local.json`＋`claude -p`）重跑一次。
- 尚未驗證的清單：不同層衝突誰贏、`Skill(名稱)` deny 的可見性、使用者層是否有效、`user-invocable-only` 與 `name-only` 的實際行為。

## 相關筆記

- [Claude Skill 載入與可見範圍](Claude-Skill-載入與可見範圍.md)：skill 放在哪、什麼時候讀到，以及帳號 skill 的同步位置
- [Claude Code 權限規則：deny、ask 與自動模式](Claude-Code-權限規則-deny-ask-與自動模式.md)：`Skill(名稱)` deny 規則所屬的權限機制，deny → ask → allow 的比對順序
- [Plugin、Hook、Skill 與 Connector 的差別](Plugin-Hook-Skill-與-Connector-的差別.md)：plugin 的 skill 不受 `skillOverrides` 管，要用 `/plugin`

## 更新紀錄

- 2026-11-23：建立（來源：Claude 對話（標題未公開）；官方 Skills／Settings／Settings reference 頁；實測於 Claude Code 2.1.309）
