---
title: Claude Code 自動載入的 git 狀態與 includeGitInstructions
category: claude
tags: [claude-code, git, context, settings, 隔離]
created: 2026-11-26
updated: 2026-11-28
sources:
  - type: web
    title: "Claude Code settings reference：includeGitInstructions"
    url: https://code.claude.com/docs/en/settings-reference#includegitinstructions
    date: 2026-11-26
  - type: web
    title: "Claude Code environment variables"
    url: https://code.claude.com/docs/en/env-vars
    date: 2026-11-26
  - type: web
    title: "How Claude Code works"
    url: https://code.claude.com/docs/en/how-claude-code-works
    date: 2026-11-26
related:
  - CLAUDE-md-的-path-匯入-載入機制與限制.md
  - Claude-Code-權限規則-deny-ask-與自動模式.md
  - ../git/Git-核心觀念-快照與三種狀態.md
---

# Claude Code 自動載入的 git 狀態與 includeGitInstructions

> **一句話摘要：** Claude Code 在對話開始時會讀一份 git 狀態快照（分支、`git status`、最近的 commit）放進 context，所以 commit 訊息會被之後每個對話看到；設定 `includeGitInstructions: false` 或環境變數 `CLAUDE_CODE_DISABLE_GIT_INSTRUCTIONS=1` 可以拿掉它。

`#claude-code` `#git` `#context` `#settings` `#隔離`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | Claude Code settings reference（`includeGitInstructions` 條目） | 2026-11-26 | [原始網址](https://code.claude.com/docs/en/settings-reference#includegitinstructions) |
| 網頁 | Claude Code environment variables | 2026-11-26 | [原始網址](https://code.claude.com/docs/en/env-vars) |
| 網頁 | How Claude Code works（What Claude can access） | 2026-11-26 | [原始網址](https://code.claude.com/docs/en/how-claude-code-works) |

另有 1 段私人 AI 對話作為來源，未公開。

官方文件內容以 Claude Code 2.1.309 當時的版本為準（2026-11-26 用 curl 取得原始 Markdown 核對）。

## 核心觀念

### Claude Code 自己加進 context 的兩樣 git 東西

官方說 Claude Code 會給模型兩項跟 git 有關的 context：

1. **內建的 commit 與 PR 寫法指引**：放在 Bash 工具的說明裡，教模型怎麼寫 commit、怎麼開 pull request。
2. **git 狀態快照（git status snapshot）**：內容是目前分支、主分支、`git status` 的輸出、最近的 commit。**在對話開始時讀一次**。

重點是第 2 項：

- 它是**快照**，對話開始那一刻的狀態，之後不會自動更新（官方寫「reads it when a conversation starts」）。
- **最近的 commit 包含 commit 訊息**。在 〈研究專案〉 這次對話實際看到帶了 5 筆（官方沒寫幾筆，這是觀察，不是保證）。
- 所以：在某個資料夾開 Claude Code，最近幾筆 commit 訊息會從第一則訊息起就在模型的 context 裡，**不管你有沒有叫它看**。

### 怎麼關掉

| 方式 | 寫法 | 範圍 |
|---|---|---|
| 設定檔 | `"includeGitInstructions": false` | 任何設定層級都可以寫（使用者、專案、本機），預設 `true` |
| 環境變數 | `CLAUDE_CODE_DISABLE_GIT_INSTRUCTIONS=1` | 單一 session，**優先於設定檔** |

- 設成 `false` 會**兩項一起拿掉**（commit／PR 指引和快照），沒辦法只拿掉其中一項。
- 官方提到的使用情境：你有自己的 git 工作流程 skill 時。
- **雲端 session 本來就不帶快照**（官方寫在 `true` 的說明裡）。
- 非互動模式（`claude -p`）或 Agent SDK 如果**替換**了 system prompt（`--system-prompt`、`--system-prompt-file`、自訂 `--agent`），即使設定是 `true` 也不會有快照；想保留就改用 `--append-system-prompt`。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| git status snapshot | git 狀態快照 | Claude Code 在對話開始時讀一次的 git 狀態：分支、主分支、`git status`、最近 commit。 |
| includeGitInstructions | （設定名稱） | Claude Code 設定，`false` 時不帶入內建 commit／PR 指引與 git 狀態快照，預設 `true`。 |
| CLAUDE_CODE_DISABLE_GIT_INSTRUCTIONS | （環境變數） | 設成 `1` 效果同上，只對單一 session，優先於設定檔。 |
| system prompt | 系統提示詞 | 模型每次回答前先讀的固定指示；Claude Code 的完整內容官方沒有公開。 |

## 圖解

```mermaid
flowchart LR
  A[在資料夾開 Claude Code] --> B{includeGitInstructions}
  B -- true 預設 --> C[讀 git 狀態快照<br/>分支、status、最近 commit 訊息]
  B -- false 或環境變數=1 --> D[不帶快照<br/>也不帶 commit/PR 指引]
  C --> E[模型第一則回覆前<br/>就看得到 commit 訊息]
```

*圖說：* 預設情況下，commit 訊息會跟著快照進到每個新對話的 context。關掉設定之後兩項都不帶。雲端 session 與替換了 system prompt 的 `-p` 執行，即使是 `true` 也沒有快照（圖中省略）。

## 實際應用：〈研究專案〉 為什麼限制 commit 訊息（補充，非來源內容）

- 〈研究專案〉 的研究流程（匿名化、盲評、非起草者獨立查證）依賴「某些角色看不到某些內容」。
- 如果 commit 訊息寫了研究結論、評分、哪個模型較好、匿名對照，之後在這個資料夾開的任何 Claude Code 對話都會一開始就看到，隔離就破了。
- git 歷史改不掉（`rebase` 等改寫指令在這個專案已禁止），所以只能**事前預防**。
- 2026-11-26 使用者決定：研究期間 commit 訊息只寫編號，到 DR6 COMPLETE 才解除。
- 防線分三層，強度不同：
  1. **文字規則**（主防線）：commit 訊息只寫類型、範圍、編號。
  2. **commit-msg hook**：只能檢查格式，判斷不了語意；hook 可被 `--no-verify` 跳過，也不在 bundle 裡。
  3. **`includeGitInstructions: false`**：讓 Claude Code 不帶快照。好處小（訊息本來就只寫編號），代價是少了分支與工作區狀態，也少了內建 commit 指引。

## 心得與注意事項

- **快照不是即時狀態**：對話中途有人 commit 或改檔，快照不會變；要知道現況就實際跑 `git status`。
- **官方沒寫最近 commit 的筆數**，不要依賴「只會載入 5 筆」；往後版本可能改變。
- 官方文件也說 Claude Code 的 system prompt 沒有公開，所以其他自動加入的內容只能看文件描述，不能完整核對。
- 這個設定只管 Claude Code。Codex、使用者自己在終端機看 `git log`，都不受影響；隔離還是要靠「commit 訊息本來就不寫敏感內容」。
- 查證過程：先請子代理讀官方頁，摘要與原文有落差（只拿到摘要）；最後用 `curl` 下載官方原始 Markdown 再 `grep` 條目，才拿到逐字原文。重要設定要對原文，不要只信摘要。

## 原文對照

> "Your git state. Current branch, uncommitted changes, and recent commit history."
> 你的 git 狀態：目前分支、尚未 commit 的變更、最近的 commit 歷史。（How Claude Code works）

> "Claude Code reads it when a conversation starts."
> Claude Code 在對話開始時讀取它（指 git 狀態快照）。（settings reference）

> "Cloud sessions never include the snapshot"
> 雲端 session 永遠不帶這份快照。（settings reference）

## 相關筆記

- [AI 評審的隔離與防偏誤：無痕對話、VM 與盲評](../ai/AI-評審的隔離與防偏誤-無痕對話VM與盲評.md)：機器層之外，帳號層（connectors、同步 skill）也會帶內容進對話
- [CLAUDE.md 的 @path 匯入：載入機制與限制](CLAUDE-md-的-path-匯入-載入機制與限制.md)：另一種「每個對話都自動載入」的內容
- [Claude Code 權限規則：deny、ask 與自動模式](Claude-Code-權限規則-deny-ask-與自動模式.md)：〈研究專案〉 的 git 指令 ask／deny 防線
- [Git 核心觀念：快照與三種狀態](../git/Git-核心觀念-快照與三種狀態.md)：〈研究專案〉 納管 git 的背景

## 更新紀錄

- 2026-11-26：建立（來源：Claude Code 官方 settings reference、env-vars、How Claude Code works；Claude 對話（標題未公開））
- 2026-11-28：加入相關筆記連結「AI 評審的隔離與防偏誤」
