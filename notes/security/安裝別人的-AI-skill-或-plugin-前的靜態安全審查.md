---
title: 安裝別人的 AI skill 或 plugin 前的靜態安全審查
category: security
tags: [security, skill, plugin, prompt-injection, supply-chain, claude-code]
created: 2026-12-11
updated: 2026-12-11
sources: []
related:
  - 安全掃描四工具-安裝與第一次使用注意.md
  - UserScript-與擴充功能靜態審查-MV3-注入世界-供應鏈與權限邊界.md
---

# 安裝別人的 AI skill 或 plugin 前的靜態安全審查

> **一句話摘要：** AI skill 的指示檔本身就是攻擊面；先看有沒有會自動執行的東西，再讀指示檔、掃隱藏字元、比對內附套件與打包檔，最後看安裝步驟會另外抓什麼。

`#security` `#skill` `#plugin` `#prompt-injection` `#supply-chain`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

AI 引用的資料：[Claude Code 官方：Plugin security and trust](https://code.claude.com/docs/en/plugins/security)、[Install and manage plugins](https://code.claude.com/docs/en/discover-plugins)

## 核心觀念

### 風險分三層

| 層 | 看什麼 | 為什麼危險 |
|---|---|---|
| 安裝就會生效 | hook、MCP server、`postinstall` | 不用再問 AI，程式就會跑 |
| AI 會照做 | `SKILL.md`、references、agents 設定 | 文字就是指令，惡意內容不必是程式 |
| 照步驟才會發生 | 安裝指令、建置腳本另外下載的套件 | repo 乾淨，不代表抓回來的東西乾淨 |

### 審查只對那個 commit 有效

- 官方文件提醒：plugin 能以使用者的權限執行任意程式；開了自動更新，審查過的檔案之後可能改變。
- 第三方市集的自動更新預設關閉，Anthropic 官方市集預設開啟。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| prompt injection | 提示詞注入 | 文件裡夾帶的文字，誘導 AI 做使用者沒要求的事。 |
| vendored dependency | 內附的第三方套件 | 直接把別人的程式複製進 repo；要和官方版本比雜湊，確認沒被改過。 |
| C2PA | 內容來源憑證 | 寫在圖片裡的來源紀錄，例如標明由 AI 產生；在 PNG 裡是 `caBX` 區塊。 |

## 操作流程

1. 抓到全新的暫存資料夾，停用 git hook 與符號連結，只讀不執行：
   ```bash
   git -c core.hooksPath=/dev/null -c core.symlinks=false clone <網址> repo
   ```
2. 盤點會自動執行的東西：`hooks.json`、`.mcp.json`、`package.json` 的 `scripts`、`.github/workflows`。
3. 全文讀 `SKILL.md` 和 references，找「不要告訴使用者」「不用詢問」、讀取金鑰、下載後執行等字句。
4. 掃隱藏字元（零寬字元、雙向控制字元、Unicode tag 字元）與 Markdown 的 HTML 註解。
5. 搜尋對外連線、`eval`、啟動子程序、刪檔、讀環境變數的程式碼，逐一看用途。
6. 內附套件和 npm 官方同版本比 SHA-256。
7. 打包過的檔案（壓縮成一行的 JS）從原始碼重新打包比對，不要只靠關鍵字搜尋。
8. 檢查圖片、影片檔尾有沒有多接資料；用 Gitleaks 掃 git 歷史、Semgrep 掃程式碼。

## 心得與注意事項

- **打包工具版本不同，輸出不會逐字相同。** 這次用 esbuild 0.21.5 重打包 0.25 的產物，把三個字以內的變數名統一後，只剩 24 行差異，都是等價寫法（例如 `3*8` 變成 `24`）。
- **雜湊不同先看是不是換行字元。** Release 檔比 repo 的檔多 4,927 bytes，剛好等於行數；換成 CRLF 後 SHA-256 就相同。
- `python -I` 會忽略 `PYTHONUTF8` 環境變數，繁中 Windows 要改用 `python -X utf8 -I`。
- 靜態審查沒發現問題，不等於保證安全；沒做動態執行就要講明。

## 相關筆記

- [安全掃描四工具：安裝與第一次使用注意](安全掃描四工具-安裝與第一次使用注意.md)：Gitleaks、Semgrep 的用法
- [UserScript 與擴充功能靜態審查：MV3 注入世界、供應鏈與權限邊界](UserScript-與擴充功能靜態審查-MV3-注入世界-供應鏈與權限邊界.md)：瀏覽器擴充功能的審查重點

## 更新紀錄

- 2026-12-11：建立（來源：Claude 對話（標題未公開））
