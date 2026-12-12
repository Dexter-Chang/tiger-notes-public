---
title: Tool 與 Skill 的分工
category: mcp
tags: [mcp, skill, tool, 設計, claude-code]
created: 2026-10-25
updated: 2026-10-25
sources: []
related:
  - ../claude/Plugin-Hook-Skill-與-Connector-的差別.md
  - MCP-基礎-Server-用戶端與-Connector.md
  - local-mcp-toolbox-本機-MCP-工具箱實作紀錄.md
  - ../claude/跨平台通用的-Skill-寫法.md
  - ../claude/Claude-Code-排程任務-指定模型與強度.md
  - ../ai/Agent-Harness-模型外面那層軟體會不會消失.md
---

# Tool 與 Skill 的分工

> **一句話摘要：** 有明確對錯標準的檢查或動作，寫成 **tool**（由程式判斷、每次一樣）；「什麼時候該做」寫在 **skill**（給 Claude 的說明書）。tool 內部的共用功能只有 server 裡的程式用得到，Claude 看不到。

`#mcp` `#skill` `#tool` `#設計` `#claude-code`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

實例來自 `C:\Projects\<project>`（見[實作紀錄](local-mcp-toolbox-本機-MCP-工具箱實作紀錄.md)）：把影音檔驗證做成共用功能與 `verify_media` 工具的過程。

## 核心觀念

### 三層：誰看得到、誰能用

| 層 | 是什麼 | 誰能用 | 例子 |
|---|---|---|---|
| **內部函式** | server 程式裡的一段功能 | **只有 server 裡其他 tool 的程式** | `media.verify_file()` |
| **tool** | 包成 Claude 看得到的「按鈕」 | **Claude**（有連上這個 MCP server 的對話） | `download_video`、`verify_media` |
| **skill** | 寫給 Claude 的說明書 | **Claude**（載入了這個 skill 的對話） | `youtube-download` |

用洗衣店比喻：內部函式是後場的**檢查機器**，後場每條流程（下載、轉檔）處理完都能把東西放進去檢查；tool 是**櫃台窗口**，客人（Claude）只能透過窗口提出要求；skill 是**店員手冊**，寫著遇到什麼情況該走哪個窗口。

### 沒有東西會「自動」用上共用功能

| 情況 | 會自動驗證嗎 | 要做什麼 |
|---|---|---|
| Claude 用 `download_video` 下載 | 會 | 不用做什麼，tool 程式裡已經呼叫驗證 |
| 在工具箱裡新增另一個下載 tool | 寫好後就會 | 寫 tool 時在程式裡呼叫 `media.verify_file()`，只要寫一次 |
| Claude 或 skill 不經工具箱自己下載（例如直接跑 PowerShell） | 不會 | skill 裡寫「下載完呼叫 `verify_media`」，或寫驗證指令當備案 |

- 新增 tool 時，Claude Code 會讀專案的 `CLAUDE.md`，那裡記錄了共用功能，所以它**很可能**會主動使用；保險起見，提需求時直接說「下載完要用 media.py 驗證」。
- Claude 看得到 tool 的說明，有時會自己想到要用，但**不保證每次都會**；要可靠，就在 skill 裡寫明。

### 寫成 tool 還是 skill

| | 做成 tool | 寫成 skill（讓 Claude 自己打指令） |
|---|---|---|
| 判斷方式 | 程式判斷，每次標準都一樣 | Claude 讀指令輸出自己判斷，可能這次嚴、下次鬆 |
| 細節 | 例外狀況（例如內嵌縮圖不算影像）寫在程式裡 | 每個細節都要寫進說明，還要靠 Claude 照做 |
| 需要的環境 | 有連到這個 MCP server 就能用 | Claude 必須能在你的電腦上執行指令 |
| 結果格式 | 固定 | 每次可能不同 |

**原則**：「怎麼做」交給 tool，「什麼時候做」寫在 skill。skill 裡原本的指令可以留著，當作連不到 tool 時的退路（fallback）。

### 新增 tool 的實際步驟

1. 開一個新的 Code 對話，**資料夾選 MCP server 的程式碼資料夾**（例如 `C:\Projects\<project>`）。
2. 說清楚功能，例如「新增一個 tool，給路徑就檢查影音檔」。
3. 改完要**重新啟動 server**，正在跑的 server 不會自己換成新程式。
4. 開一個新對話測試：用戶端連上時才會取得最新的工具清單。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| tool（MCP） | 工具 | MCP server 提供、Claude 看得到並能呼叫的功能，有名稱、說明和參數。 |
| Skill | 技能 | 寫給 Claude 的說明書，告訴它遇到某類需求時該怎麼做。 |
| function | 函式 | 程式裡一段有名字、可以被其他程式呼叫的功能；tool 背後就是函式，但不是每個函式都是 tool。 |
| fallback | 退路 | 首選做法不能用時改用的次佳做法。 |

## 圖解

```mermaid
flowchart LR
  U[使用者] --> C[Claude]
  K[skill 說明書<br>什麼時候做] -.指示.-> C
  C -->|呼叫| T1[download_video]
  C -->|呼叫| T2[verify_media]
  subgraph S[MCP server 內部]
    T1 --> F[media.verify_file<br>內部函式]
    T2 --> F
    T3[未來的其他下載 tool] -.寫程式時呼叫.-> F
  end
```

*圖說：* Claude 只能碰到 tool（`download_video`、`verify_media`），碰不到 server 內部的 `media.verify_file`。同一個內部函式被多個 tool 共用；skill 只負責告訴 Claude 什麼時候該呼叫哪個 tool。「未來的其他下載 tool」是示意，目前還不存在。

## 心得與注意事項

- 一開始容易以為「把功能獨立出來，所有 tool、skill、Claude 都會自動去用」。實際上**程式裡的共用**（tool 呼叫內部函式）和**給 Claude 用**（做成 tool＋skill 裡寫明）是兩件事，各自要做。
- 決定要不要多做一個 tool，先看**多常用到**：偶爾才需要，請 Claude 直接打指令就夠了；常常需要、或想在只能用 tool 的地方使用，才值得做。
- 驗證這種有明確標準的工作，交給程式比交給 Claude 判斷穩定。

## 相關筆記

- [MCP 基礎：Server、用戶端與 Connector](MCP-基礎-Server-用戶端與-Connector.md)：tool 是什麼、用戶端怎麼取得工具清單
- [local-mcp-toolbox：本機 MCP 工具箱實作紀錄](local-mcp-toolbox-本機-MCP-工具箱實作紀錄.md)：這次分工的實際程式
- [跨平台通用的 Skill 寫法](../claude/跨平台通用的-Skill-寫法.md)：skill 裡如何安排有 tool／沒有 tool 的不同路線
- [Claude Code 排程任務：指定模型與強度](../claude/Claude-Code-排程任務-指定模型與強度.md)：來自同一個對話
- [Agent Harness：模型外面那層軟體會不會消失](../ai/Agent-Harness-模型外面那層軟體會不會消失.md)：tool 和 skill 都是 harness 的一部分，harness 整體怎麼演變
- [Plugin、Hook、Skill 與 Connector 的差別](../claude/Plugin-Hook-Skill-與-Connector-的差別.md)：tool、skill 之外，再加上 plugin 和 hook 的分工

## 更新紀錄

- 2026-10-25：建立（來源：Claude 對話（標題未公開））
