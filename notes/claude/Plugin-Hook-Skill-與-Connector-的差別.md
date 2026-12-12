---
title: Plugin、Hook、Skill 與 Connector 的差別
category: claude
tags: [claude-code, plugin, hook, skill, mcp, connector, mod]
created: 2026-10-29
updated: 2026-11-23
sources: []
related:
  - Claude-Code-hook-結束碼與-Stop-hook-實測.md
  - Claude-Skill-載入與可見範圍.md
  - Claude-Code-權限規則-deny-ask-與自動模式.md
  - learning-notes-Skill-設計紀錄.md
  - ../mcp/Tool-與-Skill-的分工.md
  - ../mcp/MCP-基礎-Server-用戶端與-Connector.md
  - Claude-桌面版-11-項更新-session-管理-Artifacts-與-Mods.md
  - Claude-Code-斜線指令參數總表.md
  - Claude-Code-斜線指令的參數-怎麼查-doctor-prompt-audit.md
  - Claude-對話與-Code-的分工-記憶與權限不共用.md
  - ../line/LINE-Developers-帳號架構-商用ID-Provider-與-Channel.md
  - Claude-Code-skill-停用與隱藏-skillOverrides-與-disable-model-invocation.md
---

# Plugin、Hook、Skill 與 Connector 的差別

> **一句話摘要：** **plugin** 是包裝，裡面可以裝 **hook**（在固定時間點自動執行的程式）、**skill**（Claude 用得到才讀的說明書）等元件；**connector／MCP** 則是讓 Claude 連到外部工具。每次寫程式都會出現的「★ 說明」區塊，來自自製 plugin `explanatory-zh` 裡的一個 SessionStart hook。

`#claude-code` `#plugin` `#hook` `#skill` `#mcp` `#connector`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

實例是直接查看電腦上的檔案確認的：`~/.claude/settings.json`、`~/.claude/local-plugins/` 底下的 `explanatory-zh` 外掛原始檔。

## 核心觀念

### 四種東西各是什麼

| 名稱 | 是什麼 | 什麼時候作用 | 我電腦上的例子 |
|---|---|---|---|
| **Plugin（外掛）** | 一個**包裝**，把 hook、skill、斜線指令、subagent、MCP server 等元件打包在一起，可以一次安裝、一次開關 | 本身不做事，作用的是裡面的元件 | `explanatory-zh`、`hookify`（都在自己的市集 `<user>-local`） |
| **Hook（鉤子）** | **在固定時間點自動執行的程式**，由 Claude Code 本身觸發，不是 Claude 決定要不要跑 | 特定事件發生時，例如開新對話（SessionStart）、每次工具執行前（PreToolUse） | `explanatory-zh` 的 SessionStart、`settings.json` 裡的 `custom-hook.py`、`custom-hook.py` |
| **Skill（技能）** | **一份做事說明書**（`SKILL.md`），Claude 平常只看到名稱和觸發時機，判斷用得到時才讀全文 | Claude 判斷任務符合時，或使用者用 `/名稱` 叫用 | `learning-notes`、`youtube-download` |
| **Connector／MCP server** | 讓 Claude **連到外部工具或服務**；MCP server 提供工具，Connector 是 claude.ai 帳號層級接上遠端 MCP server 的方式 | Claude 呼叫工具時 | 本機 MCP server `local-toolbox`；claude.ai 上接的 Connector |

最容易搞混的是 hook 和 skill：

- **hook 一定會跑**：事件發生就由程式執行，Claude 沒有選擇權。適合「每次都要做」「一定要擋」的事，例如 push 前檢查、每個對話開頭加指示。
- **skill 由 Claude 判斷**：讀了才照做，沒讀就不會發生。適合「某類工作該怎麼做」的流程，例如整理筆記的步驟。

### Plugin 怎麼安裝、怎麼找到

Plugin 是透過**市集（marketplace）**安裝的。市集可以在網路上，也可以就是電腦上的一個資料夾：

```text
~/.claude/local-plugins/                 ← 市集根目錄（<user>-local）
├─ .claude-plugin/marketplace.json       ← 市集清單：有哪些外掛、各在哪個資料夾
└─ plugins/
   ├─ hookify/
   └─ explanatory-zh/
      ├─ .claude-plugin/plugin.json      ← 外掛名稱、版本、說明
      └─ hooks/
         ├─ hooks.json                   ← 登記要在哪個事件跑什麼程式
         └─ session_start.py             ← 實際執行的程式
```

`~/.claude/settings.json` 裡有兩個地方相關：

```json
"enabledPlugins": {
  "hookify@<user>-local": true,
  "explanatory-zh@<user>-local": true
},
"extraKnownMarketplaces": {
  "<user>-local": {
    "source": { "source": "directory", "path": "C:\\Users\\<user>\\.claude\\local-plugins" }
  }
}
```

- `extraKnownMarketplaces`：告訴 Claude Code 有一個叫 `<user>-local` 的市集，來源是本機資料夾。
- `enabledPlugins`：用「外掛名稱@市集名稱」開關外掛，`true` 是開、`false` 是關。
- 安裝後，Claude Code 會另外複製一份到快取 `~/.claude/plugins/cache/<user>-local/explanatory-zh/0.1.0/`，實際執行的是快取裡那份。

Hook 不一定要包在 plugin 裡：直接寫在 `settings.json` 的 `hooks` 區也可以，例如 `custom-hook.py` 就是這樣。包成 plugin 的好處是可以整組開關、搬到別台電腦，或分享給別人。

### 實例：`explanatory-zh` 怎麼產生「★ 說明」區塊

這是 10/25 用 Anthropic 官方的 `explanatory-output-style` 外掛改成的繁中版，多加了「在專案中的角色」和「關聯」兩個面向。運作分三步：

1. `hooks/hooks.json` 登記一個 **SessionStart** hook：每次開新對話，執行 `python -X utf8 "${CLAUDE_PLUGIN_ROOT}/hooks/session_start.py"`。`${CLAUDE_PLUGIN_ROOT}` 會換成這個外掛所在的資料夾。
2. `session_start.py` 只做一件事：印出一段 JSON，把「邊做邊解釋」的指示放在 `hookSpecificOutput.additionalContext`。
   ```python
   print(json.dumps({
       "hookSpecificOutput": {
           "hookEventName": "SessionStart",
           "additionalContext": INSTRUCTIONS,
       }
   }))
   ```
3. Claude Code 把 `additionalContext` 的文字加進對話開頭，Claude 一開始就讀到這段指示，所以寫程式或改程式的前後會附上「★ 說明」區塊（程式觀念／在專案中的角色／關聯）。

重點：**不是另外跑一個 AI 來產生說明**，而是在對話開頭多塞一段指示，讓同一個 Claude 邊做邊講。只有碰到程式碼的工作才會出現；純改規則文字或回答問題就不一定有。

（補充，非來源內容）Claude Code 另外有「輸出風格（output style）」設定，也能達到類似效果。這個對話的 session 資訊顯示 `outputStyle` 是 `default`，可以確認說明區塊來自 hook，不是輸出風格。

### 說明區塊和筆記的關係

- **說明區塊本身不會寫進檔案**：`explanatory-zh` 的指示寫明「說明只放在對話中，不要寫進程式碼或檔案」。
- **說明的內容會變成筆記素材**：把知識寫進筆記靠的是另外的規則。個人規則檔 的「主動更新筆記」規定「學到的知識包含 Claude 自己的解釋」，在完成功能、測試結束、回答完觀念問題、更新進度紀錄時檢查。
- **會改寫，不會照抄**：`learning-notes` skill 會把內容拆開，放進筆記對應的段落（核心觀念、名詞解析、心得）。
- **通用觀念放主題筆記**，只跟某個專案有關的說明放那個專案的進度紀錄或不留；全新主題直接新建筆記（2026-11-07 起，原本要先問）。
- **檢查筆記時要逐一看過說明區塊**：每個重點判斷該進筆記、進度紀錄，或不留，不只靠回顧整段工作（2026-11-07 起）。

### Plugin 會自己判斷、自己執行嗎？

不會。plugin 只是包裝，**誰來決定要不要做，看裡面裝的是哪一種元件**：

| plugin 裡裝的 | 誰決定要不要做 | 例子 |
|---|---|---|
| hook | Claude Code 程式本身：事件一發生就跑，Claude 擋不了 | `explanatory-zh` 每次開對話都加指示 |
| skill | Claude 判斷任務符合才讀 | `hookify` 裡的 `writing-rules` |
| 斜線指令 | 使用者打 `/名稱` 才跑 | `/hookify:list` |
| MCP server 的工具 | Claude 判斷需要時呼叫 | — |

所以 `explanatory-zh` 「每次都出現」是因為它裝的是 hook，不是因為 plugin 會自己判斷。如果把同一段指示改寫成 skill，Claude 就可能判斷「這次不需要」而略過。

### Mod 和一般 plugin 的差別

Claude App 裡的 **mod** 本身就是一種 plugin：外殼一樣是 `.claude-plugin/plugin.json` 加上 `hooks/hooks.json`，也一樣可以透過市集分享。差在 hook 的寫法和能力（2026-10-29 查 `plugin-authoring` skill 的說明確認；官方註明這套 API 還在搶先體驗階段，版本之間會變動）：

| | 一般 plugin 的 hook（command hook） | mod（function hook） |
|---|---|---|
| 寫法 | 任何語言的外部程式（例如 Python），從 stdin 收事件、印出 JSON | 一個 TypeScript／JavaScript 模組，`export const register = (on) => { on('事件', hook) }` |
| 在哪裡跑 | Claude Code 另外啟動一個程式 | 在 Claude Code 裡面跑，透過 `$` 呼叫介面、模型、工具、檔案等 |
| 能做什麼 | 在固定事件加指示、擋下或放行工具呼叫 | 除了這些，還能改寫提示詞或系統提示詞（`prompt.compose`）、改寫工具呼叫內容、**畫介面**（聊天旁的面板、輸入框上方的橫條、狀態列、跳出提示）、註冊斜線指令和給 Claude 用的新工具、在不同對話間保存資料 |
| 改完怎麼生效 | 開新對話 | 第一次要使用者按「Turn them on」同意；之後改檔案，該回合結束就重新載入 |
| 適用範圍 | 終端機 CLI、桌面 App 都能用，最穩定 | 需要新版 Claude Code；畫面元件要看在哪個介面（terminal、desktop、vscode、mobile） |

### `explanatory-zh` 改用 mod 寫會怎樣

- **做到一樣的效果**：在 `prompt.compose` 事件把「邊做邊解釋」指示加成系統提示詞的一段，和現在用 SessionStart 的 `additionalContext` 結果差不多。
- **多出來的可能**：聊天旁開一個「說明」面板集中顯示、加一個斜線指令隨時開關說明模式、狀態列顯示「說明模式：開」。
- **代價**：要寫 TypeScript；API 還在變，Claude Code 更新後可能要跟著改；現在的 Python 版十幾行就穩定能用。
- **結論**：只是「每次對話加一段指示」，現在的 plugin 已經夠用；想要面板、開關指令這類**介面上的東西**，才值得改成 mod。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| plugin | 外掛 | 把 hook、skill、斜線指令、subagent、MCP server 打包在一起的單位，可整組安裝、開關。 |
| marketplace | 外掛市集 | 列出可安裝外掛的清單（`marketplace.json`），可以在網路上，也可以是本機資料夾。 |
| hook | 鉤子程式 | 在固定事件自動執行的程式，由 Claude Code 觸發，Claude 不能選擇不跑。 |
| SessionStart hook | 開對話時的鉤子 | 每次開新對話時執行的 hook，常用來把額外指示加進對話開頭。 |
| additionalContext | 額外背景說明 | hook 回傳的 JSON 欄位，裡面的文字會加進 Claude 讀到的內容。 |
| output style | 輸出風格 | Claude Code 調整回覆方式的設定；和用 hook 加指示是兩種不同做法。 |
| mod | 模組外掛 | Claude App 的一種 plugin，hook 用 TypeScript 函式寫在 Claude Code 內部執行，可以畫面板、改提示詞、註冊指令與工具。 |
| command hook／function hook | 指令式／函式式鉤子 | 前者是外部程式（一般 plugin 和 `settings.json` 用的），後者是 mod 用的 TypeScript 函式。 |

## 操作流程

### 暫時關掉 `explanatory-zh`

1. 打開 `C:\Users\<user>\.claude\settings.json`。
2. 把 `"explanatory-zh@<user>-local": true` 改成 `false`。
3. 開新對話才會生效，目前的對話不受影響（指示已經在開頭加進去了）。

### 修改說明的格式或重點

1. 改 `C:\Users\<user>\.claude\local-plugins\plugins\explanatory-zh\hooks\session_start.py` 裡的 `INSTRUCTIONS` 文字。
2. 實際執行的是快取 `~/.claude/plugins/cache/<user>-local/explanatory-zh/0.1.0/` 裡那份，改完原始檔可能要更新或重新安裝外掛才會生效（未實測）。
3. 開新對話確認新的格式有出現。

## 圖解

```mermaid
flowchart TD
  A[開新對話] --> B[Claude Code 觸發 SessionStart 事件]
  B --> C[執行 explanatory-zh 的 session_start.py]
  C --> D[回傳 additionalContext：邊做邊解釋指示]
  D --> E[Claude 在對話開頭讀到指示]
  E --> F[寫程式時附上 ★ 說明區塊<br>只在對話中]
  F --> G{到了檢查時機<br>且有對應筆記？}
  G -- 是 --> H[learning-notes 改寫成筆記內容]
  G -- 全新主題 --> I[直接新建筆記]
```

*圖說：* 上半段是 plugin 裡的 hook 怎麼讓 Claude 開始寫說明區塊；下半段是說明區塊的內容怎麼變成筆記。說明區塊本身停在對話裡，寫進筆記的是 `learning-notes` 依自己的格式改寫過的版本。

## 心得與注意事項

- **看到「Claude 每次都會做某件事」，先想是不是 hook**：skill 要 Claude 判斷才會用，不會每次都出現；每個對話都固定出現的行為，多半是 SessionStart hook 或 `CLAUDE.md` 的規則。
- **查來源的方法**：在 `~/.claude` 底下用 grep 搜那段行為的關鍵字（這次搜「邊做邊解釋」），就能找到是哪個外掛的哪個檔案。
- **Connector 和本機 MCP server 不是同一件事**：對話中一開始把 `local-toolbox` 列在「連結器（Connector）／MCP」同一格。精確說法是：`local-toolbox` 是本機 MCP server；Connector 專指 claude.ai 帳號層級接上遠端 MCP server 的方式。詳見 [MCP 基礎](../mcp/MCP-基礎-Server-用戶端與-Connector.md)。
- **改規則或外掛都要開新對話才生效**：hook 和 `CLAUDE.md` 都是在對話開頭載入，對話進行中改了不會回頭套用。
- 本筆記關於 plugin 能包哪些元件、hook 事件名稱的說法，來自 Claude 在對話中的解釋，沒有另外對照官方文件；`explanatory-zh` 的檔案結構和內容則是實際查看檔案確認的。

## 相關筆記

- [Claude Code hook 結束碼與 Stop hook 實測](Claude-Code-hook-結束碼與-Stop-hook-實測.md)：exit code 約定與 Stop hook 實測
- [Claude Skill 載入與可見範圍](Claude-Skill-載入與可見範圍.md)：skill 在哪些環境看得到、什麼時候載入
- [Claude Code 權限規則：deny、ask 與自動模式](Claude-Code-權限規則-deny-ask-與自動模式.md)：直接寫在 `settings.json` 的 PreToolUse hook（`custom-hook.py`）實例
- [learning-notes Skill 設計紀錄](learning-notes-Skill-設計紀錄.md)：說明區塊的內容怎麼被整理成筆記
- [Tool 與 Skill 的分工](../mcp/Tool-與-Skill-的分工.md)：tool 和 skill 各負責什麼
- [MCP 基礎：Server、用戶端與 Connector](../mcp/MCP-基礎-Server-用戶端與-Connector.md)：MCP server 和 Connector 的差別
- [Claude 桌面版 11 項更新：session 管理、Artifacts 與 Mods](Claude-桌面版-11-項更新-session-管理-Artifacts-與-Mods.md)：影片介紹的 mods 與桌面版 session 管理更新
- [Claude Code plugin 的 userConfig：設定值與代換規則](Claude-Code-plugin-的-userConfig-設定值與代換規則.md)：自己寫 plugin 時怎麼讓使用者填設定、值被代換到哪裡
- [把個人 skill 做成可分享的 plugin：做法與測試](把個人-skill-做成可分享的-plugin-做法與測試.md)：把 skill 包成可分享 plugin 的實例
- [Claude Code 斜線指令參數總表（v2.1.309 時點）](Claude-Code-斜線指令參數總表.md)
- [Claude Code 斜線指令的參數：怎麼查（以 /doctor prompt-audit 為例）](Claude-Code-斜線指令的參數-怎麼查-doctor-prompt-audit.md)
- [Claude 對話與 Code 的分工：記憶與權限為什麼不共用](Claude-對話與-Code-的分工-記憶與權限不共用.md)
- [LINE Developers 帳號架構：商用 ID、Provider 與 Channel](../line/LINE-Developers-帳號架構-商用ID-Provider-與-Channel.md)
- [Claude Code skill 停用與隱藏：skillOverrides 與 disable-model-invocation](Claude-Code-skill-停用與隱藏-skillOverrides-與-disable-model-invocation.md)：停用或隱藏 skill 的設定；plugin 的 skill 不受 `skillOverrides` 管

## 更新紀錄

- 2026-11-23：相關筆記加上「skill 停用與隱藏」的連結
- 2026-11-14：相關筆記補上兩則 plugin 製作筆記的連結
- 2026-11-07：全新主題改成直接新建；檢查筆記時要逐一看過說明區塊
- 2026-10-29：補「plugin 會不會自己判斷」「mod 和一般 plugin 的差別」「explanatory-zh 改用 mod 寫會怎樣」（來源：後續 Claude 對話，查 `plugin-authoring` skill 說明）
- 2026-10-29：建立（來源：Claude 對話（標題未公開），並實際查看 `explanatory-zh` 外掛檔案）
