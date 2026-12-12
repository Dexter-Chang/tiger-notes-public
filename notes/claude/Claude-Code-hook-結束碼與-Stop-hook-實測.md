---
title: Claude Code hook 結束碼與 Stop hook 實測
category: claude
tags: [claude-code, hook, stop-hook, exit-code, 知識庫]
created: 2026-11-18
updated: 2026-11-23
sources:
  - type: web
    title: "Claude Code Hooks reference"
    url: https://code.claude.com/docs/en/hooks
    date: 2026-11-18
  - type: web
    title: "Claude Code Hooks reference（Markdown 原文版，Stop 段落）"
    url: https://code.claude.com/docs/en/hooks.md
    date: 2026-11-23
related:
  - Plugin-Hook-Skill-與-Connector-的差別.md
  - Claude-Code-權限規則-deny-ask-與自動模式.md
  - ../engineering/文件型專案健檢-狀態漂移與單一事實來源.md
---

# Claude Code hook 結束碼與 Stop hook 實測

> **一句話摘要：** hook 的結束碼有明確約定：exit 2 硬擋、exit 0 加 JSON 才能「詢問」、exit 1 只是非阻擋錯誤；Stop hook 在 Claude 收工時跑，exit 2 會把 Claude 退回去繼續做，要靠 `stop_hook_active` 防止無限迴圈。這份知識庫的 `stop_check_kb.py` 已實測有效。

`#claude-code` `#hook` `#stop-hook` `#exit-code`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | Claude Code Hooks reference | 2026-11-18 | [原始網址](https://code.claude.com/docs/en/hooks) |
| 網頁 | Claude Code Hooks reference（Markdown 原文版，Stop 段落） | 2026-11-23 | [原始網址](https://code.claude.com/docs/en/hooks.md) |
| 本機原始碼 | hookify plugin 0.1.0 | 2026-11-23 | `~/.claude/plugins/cache/<user>-local/hookify/0.1.0/` |

另有 1 段私人 AI 對話作為來源，未公開。

## 核心觀念

### 結束碼的三種意義

| 結束碼 | 效果 | 適合用在 |
|---|---|---|
| 0 | 放行；若 stdout 印 JSON `permissionDecision: "ask"`，會改成跳出詢問 | 要讓使用者確認 |
| 2 | **阻擋**；stderr 的文字會交給 Claude 當原因 | 要硬擋動作 |
| 其他（含 1） | 非阻擋錯誤，動作照常進行 | 一般腳本的失敗，不能拿來擋 |

一般腳本習慣「0 成功、1 失敗」，但登記在 `settings.json` 的 hook 腳本要擋就必須用 2，否則形同沒擋。

### Stop hook

- 在 Claude **準備結束一輪**時觸發。exit 2 的意思是「不准收工」：Claude 繼續工作，stderr 就是給它的新指示。
- 輸入的 JSON 含 `stop_hook_active`：當 Claude Code 已經是「因為 Stop hook 擋住才繼續」時為 `true`。hook 看到 `true` 就該放行，否則條件永遠不成立時會一直擋。
- 系統另有保險：連續被 Stop hook 擋 8 次後，下一次的擋住會被覆蓋、強制結束（環境變數 `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` 可調）。
- `onFailure: "block"` 對 Stop **無效**：Stop 的 exit 2 本來就是叫 Claude 回去工作，hook 自己壞掉時擋住只會讓 Claude 卡死。所以 hook 腳本要自己處理：被檢查的程式當掉時放行並在 stderr 留警告。

### Stop hook 的輸入與輸出細節（2026-11-23 查證官方原文）

- **輸入欄位**：共通欄位（`session_id`、`transcript_path`、`cwd`、`permission_mode`、`hook_event_name`）之外，Stop 另有 `stop_hook_active`、`last_assistant_message`、`background_tasks`、`session_crons`。
- **`last_assistant_message`**：Claude 最後一則回覆的文字內容。要檢查「剛剛回了什麼」就用它，不要去解析 `transcript_path`：官方明說 Stop 觸發時 transcript 檔**不保證已寫入最後一則訊息**，讀 transcript 可能拿到更早的內容。
  - 它只是「最後一段」文字；Claude 在工具呼叫之前寫的那段正文不在裡面（依欄位說明推論，未實測）。
- **`background_tasks`、`session_crons`**：讓 hook 分辨「真的做完了」和「暫停等背景工作或排程叫醒」。
- **兩種讓 Claude 繼續的輸出**：

| 輸出 | 效果 | 顯示方式 |
|---|---|---|
| exit 2 + stderr，或 JSON `{"decision":"block","reason":"…"}` | 不准收工，原因交給 Claude 當下一步指示（兩者路徑相同） | hook 錯誤 |
| JSON `hookSpecificOutput.additionalContext` | **一樣會讓對話繼續一輪**，Claude 依內容行動 | 「Stop hook feedback」，不顯示錯誤 |

  所以 `additionalContext` 不是「只提醒、不續行」的選項；兩者都受 `stop_hook_active` 與連續上限保護。
- **連續上限的細節**：stop hook 連續讓同一輪繼續 8 次後，第 9 次的擋住被覆蓋、結束這一輪；**Claude 只要呼叫任何工具，計數就歸零**。
- **Stop 不支援 matcher**（寫了會被默默忽略）；**`if` 欄位只在工具事件生效**，Stop 上設了 `if` 的 hook 永遠不會執行。要限定範圍只能在腳本裡自己判斷（例如看 `cwd`）。
- 使用者中斷不會觸發 Stop；API 錯誤改觸發 `StopFailure`。
- 除了 command，Stop 也能用 `type: "prompt"`（送給模型做單輪判斷，回傳 `ok`／`reason`）或 `type: "agent"`（實驗性，可用 Read、Grep 等工具）。代價是**每次收工都多一次模型呼叫**；`/goal` 指令就是內建的 prompt 型 Stop hook。

### 同時登記好幾支 Stop hook 時

- 官方說法：`stop_hook_active` 只表示「這一輪已經是因為 Stop hook 才繼續」，**不分是哪一支 hook 擋的**；同一個事件的多支 hook 會**平行執行**。
- 推論（未實測）：登記了 A、B 兩支 Stop hook，A 擋下後 Claude 續寫，續寫完收工時 B 看到的是 `true`。照「看到 `true` 就放行」的寫法，B 這時只能放行或提醒使用者，不能再擋。也就是說，**每支 hook 只在「第一次收工」時擋得住**，在別支 hook 擋下後的續寫裡出現的問題會漏掉。
- 這份知識庫的 `stop_check_kb.py` 與規劃中的第二支 Stop hook 就是這種組合，設計時要把它列為已知漏洞。

### Stop hook 會不會耗額度

- **command 型 hook 在本機跑，不呼叫模型，本身不耗訂閱額度**。在腳本裡做字串比對、排除某些情況，都是免費的。
- 會耗額度的是「擋下之後」：Claude 被退回、多跑一輪才耗額度。要 Claude 補的東西越短（例如只補一行），多花的越少。誤擋一次就多花一輪，所以誤擋率要壓低。
- prompt 型、agent 型 hook 則是**每次收工都多一次模型呼叫**，不管最後有沒有擋。

### 用 hookify 做 Stop 規則的限制（讀 0.1.0 原始碼）

hookify 是用 `.local.md` 規則檔產生 hook 的 plugin，本身已登記 Stop hook。但拿來做「檢查最後回覆」這類規則有幾個限制：

1. **規則檔只對目前專案有效**：用相對路徑 `.claude/hookify.*.local.md` 找檔，依 Claude Code 當下的工作資料夾而定，做不到全域規則。
2. **Stop 只能比對 `transcript`（整份 transcript 檔）或 `reason`**，沒有 `last_assistant_message`。比對整份 transcript 的話，舊訊息出現過一次就會每次都觸發。
3. **沒有處理 `stop_hook_active`**：條件一直成立時，會擋到官方連續上限才停。
4. 條件是 regex 的 AND 組合，表達不了「每個區塊之前要有某段文字」這類結構判斷。

適合 hookify 的是「工具指令出現某字串就警告或擋」這類單純規則；需要結構判斷或全域生效時，自己寫 command hook 腳本較合適。

## 實測紀錄（2026-11-18）

目標：確認 `~/.claude/settings.json` 登記的 `stop_check_kb.py` 真的在跑。

1. 唯讀確認 `settings.json` 的 `hooks.Stop` 已登記，指令路徑存在。
2. 用 `git add -N`（intent-to-add，只登記「打算新增」）加入一個壞連結、不在 index、缺 frontmatter 的暫存筆記。因為 `check_kb.py` 只看 `git ls-files`，**未追蹤的檔案不會被檢查**，這是第一次沒觸發的原因。
3. 結束一輪後收到 Stop hook 退回：訊息列出 3 個錯誤，並附「若不是你造成的就不要修、回報使用者」。
4. 還原（`git rm --cached` 加刪檔）後，`check_kb.py` 回到 0 錯誤；用 `{"stop_hook_active": true}` 餵給 hook 確認放行。

## 心得與注意事項

- `/hooks` 是終端機對話框，Code 桌面 App 用不了；確認 hook 有沒有載入，最可靠的是真的觸發一次。
- 測試用的壞狀態要用「可還原的小改動」，且先想清楚檢查程式看什麼（這次是 git 追蹤清單）。
- hook 是全域登記的，別的專案的對話收工也會被這個檢查擋；所以退回訊息特別寫明「不是你造成的就別修，回報使用者」。

## 相關筆記

- [Plugin、Hook、Skill 與 Connector 的差別](Plugin-Hook-Skill-與-Connector-的差別.md)：hook 是什麼、跟 skill 的差別
- [Claude Code 權限規則：deny、ask 與自動模式](Claude-Code-權限規則-deny-ask-與自動模式.md)：硬擋與詢問的另一種機制
- [文件型專案健檢：狀態漂移與單一事實來源](../engineering/文件型專案健檢-狀態漂移與單一事實來源.md)：`check_kb.py` 為什麼存在

## 更新紀錄

- 2026-11-18：建立（來源：官方 Hooks 文件與本機實測）
- 2026-11-23：增補 Stop 輸入欄位（`last_assistant_message` 等）、`additionalContext` 也會續行、連續上限遇工具呼叫歸零、Stop 不支援 matcher 與 `if`、prompt／agent 型 Stop hook，以及 hookify 做 Stop 規則的限制（來源：官方 `hooks.md` 原文、hookify 原始碼）；同日再補「多支 Stop hook 共用 `stop_hook_active`」與「Stop hook 會不會耗額度」（來源：本對話的設計討論）
