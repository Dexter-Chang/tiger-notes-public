---
title: 投遞用乾淨 AI 對話紀錄：Claude Code 乾淨環境與去識別化
category: security
tags: [Claude Code, 個資, 去識別化, session 紀錄]
created: 2026-12-11
updated: 2026-12-13
sources: []
related:
  - ../ai/AI-評審的隔離與防偏誤-無痕對話VM與盲評.md
  - 私人筆記公開前的去識別化-單向匯出-allowlist-與事後掃描.md
---

# 投遞用乾淨 AI 對話紀錄：Claude Code 乾淨環境與去識別化

> **一句話摘要：** 平常的 Claude Code session 紀錄檔會帶著你的 CLAUDE.md、記憶、信箱、路徑與思考內容；要交給別人審查，必須從「環境」就弄乾淨，事後去識別化只是補充。

`#求職` `#ClaudeCode` `#個資` `#去識別化`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 官方文件 | [env-vars](https://code.claude.com/docs/en/env-vars)、[sessions](https://code.claude.com/docs/en/sessions)、[claude-directory](https://code.claude.com/docs/en/claude-directory)、[headless](https://code.claude.com/docs/en/headless)、[authentication](https://code.claude.com/docs/en/authentication) | 2026-12-11 查 | 官方 |

另有 1 段私人 AI 對話作為來源，未公開。

## 核心觀念

### 平常的 session 紀錄裡有什麼（實測，本機一個 2.7 MB 的 session）
- 位置：`~\.claude\projects\<專案路徑>\<session-id>.jsonl`，每行一個 JSON，不加密。
- 個資來源分四類：開工自動載入的 CLAUDE.md 與規則檔、工具回傳（讀檔、讀網頁）、使用者打的字、AI 的呼叫與回覆。**自動載入與工具回傳加起來是大宗，使用者自己打的只佔一小部分。**
- 帳號資訊（信箱）會經系統附帶的 context 進紀錄；用已登入的瀏覽器讀網頁，頁面上的姓名、瀏覽記錄也會進紀錄。
- **思考區塊有文字內容**（實測 36 個區塊、約 1.8 萬字元，不是只有簽章）；官方文件沒寫匯出是否含思考。
- 掃金鑰：用正規表示式掃常見金鑰格式；長 base64 的命中是思考區塊的簽章欄位，不是金鑰。

### 乾淨環境的做法（官方文件＋實測）
- `CLAUDE_CONFIG_DIR`：指到新資料夾後，設定與紀錄（`projects`）都改放新位置（實測 `claude auth status` 顯示的設定與紀錄目錄都變了）。新目錄要重新登入。
- `CLAUDE_CODE_DISABLE_CLAUDE_MDS=1`：不載入任何 CLAUDE.md（user、project 與 auto memory）。
- `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`：關 auto memory。
- `CLAUDE_CODE_DISABLE_GIT_INSTRUCTIONS=1`：移除 git 指示與 git status 快照（官方 env-vars 頁；settings 頁描述不一致，以 env-vars 頁為準）。
- `--bare`：略過 hooks、auto memory、CLAUDE.md 自動探索等，但**只認 API key，不用訂閱登入**，所以不適合用訂閱的人。
- `CLAUDE_CODE_SKIP_PROMPT_HISTORY=1` 會完全不寫紀錄；要交紀錄時**不能開**。
- 紀錄預設保留 30 天（`cleanupPeriodDays`）；要交出全部 session 時，要先調長。

### 去識別化的原則
- 只做一致的取代（例如 `[姓名]`、`[路徑]`），留一份取代清單；不要刪除失敗與重試的段落，公司規範要原始過程。
- 匯出的檔案優先於公開分享連結（事後不好遮蔽、不好撤回）。
- `/export` 輸出純文字（v2.1.327 起帶檔名不覆蓋既有檔）；JSONL 格式官方說是內部格式、版本間會變。

## 操作流程
1. 設環境變數：`CLAUDE_CONFIG_DIR` 指到專用資料夾，加上三個 DISABLE 變數；在中性路徑（不含本名）建專案並 `git init`、`user.email` 設 noreply。
2. 不用桌面 App，改用終端機的 `claude`；不開已登入的瀏覽器分頁。
3. 先跑一次短測試，掃紀錄檔看個資字串與金鑰；零命中再做正式題目。
4. 正式題目：真實會卡關的小任務，用假資料；保留完整過程。
5. 交出前再掃一次、取代、留清單。

## 未驗證／待測
- 全域 CLAUDE.md 是否跟著 `CLAUDE_CONFIG_DIR` 移動：官方沒寫，要實測（看 `/memory` 路徑與第一次紀錄檔）。
- 帳號信箱在乾淨環境是否仍進紀錄：要實測。
- 終端機 `/export`（純文字）是否含思考區塊：官方沒寫，要在終端機實測。
- 已測：桌面 App 的「匯出」（`session-export-*.zip`，放在 Downloads）**含思考區塊文字**（主對話 40 個區塊全有文字），也含子代理紀錄與工具輸出檔，個資照樣在裡面；所以用 App 匯出交件前一樣要掃描與取代，且要決定要不要讓對方看到思考內容。

## 用桌面 App 還是終端機（2026-12-11 查官方 [desktop 頁](https://code.claude.com/docs/en/desktop) 原文核對）
- 官方寫：`CLAUDE_CONFIG_DIR` 要設在「設定 dev server 變數的地方」（Windows 是使用者或系統環境變數），再**結束並重開 Desktop**；放在已儲存的本機 environment 無效。
- 代表：App 沒有「只對這一個 session 改設定目錄」的做法，改了就是整個 App 都換目錄與登入，會影響平常使用。
- 所以投遞用乾淨環境建議用終端機（變數只在那個視窗有效）；App 路線要動系統環境變數、重開、重新登入，不建議。
- App 是否把帳號信箱放進 context：官方沒寫；實測本機 App session 環境有 `CLAUDE_CODE_USER_EMAIL`。

## 相關筆記
- [私人筆記公開前的去識別化：單向匯出、allowlist 與事後掃描](私人筆記公開前的去識別化-單向匯出-allowlist-與事後掃描.md)：把私人筆記公開前的去識別化匯出流程
- [AI 評審的隔離與防偏誤：無痕對話、VM 與盲評](../ai/AI-評審的隔離與防偏誤-無痕對話VM與盲評.md)

## 更新紀錄
- 2026-12-11：建立（來源：Claude Code（標題未公開））
- 2026-12-13：相關筆記加上「私人筆記公開前的去識別化：單向匯出、allowlist 與事後掃描」
