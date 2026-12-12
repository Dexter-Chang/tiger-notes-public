---
title: UserScript 與擴充功能靜態審查：MV3 注入世界、供應鏈與權限邊界
category: security
tags: [security, userscript, violentmonkey, chrome-extension, mv3, supply-chain]
created: 2026-12-01
updated: 2026-12-11
sources: []
related:
  - 安裝別人的-AI-skill-或-plugin-前的靜態安全審查.md
  - 安全掃描四工具-安裝與第一次使用注意.md
  - CSP-弱點-缺少標頭與使用不安全關鍵字的差別.md
  - ../ai/Antigravity-沙箱與跨目錄操作-工作區外讀寫-git-C-限制與-PATH-更新.md
  - ../ai/ChatGPT-對話匯出與-Tinta-檢視-圖片獨立存檔-互動卡片退回純文字與快捷鍵.md
---

# UserScript 與擴充功能靜態審查：MV3 注入世界、供應鏈與權限邊界

> **一句話摘要：** 靜態審查瀏覽器擴充功能與 UserScript 時，除了掃惡意語法，更要看 MV3 注入世界與網站 CSP 的退回行為、打包檔是否混入未防護的原型查找、CDN `@require` 雜湊與分支自動更新風險，以及區分建置期與執行期漏洞。

`#security` `#userscript` `#violentmonkey` `#chrome-extension` `#mv3` `#supply-chain`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

## 核心觀念

### 1. Manifest V3 的腳本注入世界與 CSP 退回行為

在 Chrome Manifest V3 架構下，Violentmonkey（實測 `v2.50.0`）透過 `chrome.userScripts.register` 將執行環境註冊在預設的 `USER_SCRIPT` 隔離世界（並透過 `configureWorld` 為該隔離世界設定獨立 CSP），並未直接指定 `world: "MAIN"`。當 UserScript 未寫 `@inject-into`（預設 `auto`）時：

- 擴充功能會先嘗試在主世界（`PAGE`）插入內嵌 `<script>` 橋接。
- 若目標網站（如 `chatgpt.com`）的 HTTP `Content-Security-Policy` 禁止無 `nonce` 內嵌腳本，`pageInjectable` 偵測為 `false`，腳本會**自動退回 `CONTENT`（`USER_SCRIPT` 隔離世界）執行**。
- **實際影響：** 隔離世界與網頁共用同一個 DOM，也能帶同源 Cookie 發出相對路徑 `fetch('/backend-api/...')`；但它的 `unsafeWindow` 是隔離世界的 `globalThis`，**攔截不到網頁主世界自己發出的 `window.fetch`**（例如 ChatGPT Exporter 靠覆寫 `unsafeWindow.fetch` 擷取臨時對話串流 ID 的功能就會失效）。

### 2. 主世界注入腳本的原型污染（Prototype Pollution）防線

注入到網頁主世界的擴充功能程式碼（如 `injected-web.js`）與不可信網頁共用 `Object.prototype`。Violentmonkey 特地維護一份保存乾淨原生函式的 vault，避免呼叫網頁可竄改的方法；但本次比對 `v2.50.0` 原始碼與發行檔時發現：

- 原始碼 `logs.js` 寫了 `const { post } = bridge` 解構跨模組匯入物件，導致 Webpack 在打包後的 `injected-web.js` 自動塞入一段命名空間輔助函式，直接呼叫未保護的 `Object.prototype.hasOwnProperty.call` 與 `Object.defineProperty`。
- 這說明**不能只看原始碼有沒有寫危險函式，必須同步拆檢編譯後的發行檔**，才能抓出打包工具自動注入的執行期輔助碼（上游後續在 `v2.50.1` 改掉解構並新增 Webpack 外掛禁止此類輔助碼）。

### 3. UserScript 常見的兩條供應鏈破口

本次審查 `chatgpt-exporter`（`v2.40.1`）時，腳本本體零惡意行為，但供應鏈與安裝管道有三個典型陷阱：

1. **安裝連結指向可變動分支且預設開啟自動更新：** 官方 README 安裝鈕常指向 `raw.githubusercontent.com/.../master/dist/*.user.js`，而 CI 工作流程又引用未鎖定 SHA 的 `ad-m/github-push-action@master` 直接推回 `master`。一旦上游 Action 遭入侵，所有開啟自動更新的使用者都會拉到被竄改的腳本。
2. **Release Tag 打在建置產物更新之前：** 自動發版流程先在來源提交打上 `userscript-v2.40.1` 標籤，下一個 CI 提交才把新編譯的 `dist/chatgpt.user.js` 推上 `master`，導致直接抓 Tag 網址反而拿到舊版 `2.40.0`。
3. **外部 CDN `@require` 缺少 SRI 雜湊，且 Violentmonkey 不驗證遠端 `#sha256=`：** 標頭引用 `cdn.jsdelivr.net` 雖鎖定版號，但沒加雜湊；進一步追查 Violentmonkey 原始碼（`src/background/utils/url.js:73`、`storage-fetch.js`）更證實：**`#sha256=...` 僅在 Tampermonkey／Greasemonkey 有效，Violentmonkey 並未實作遠端 `@require` 雜湊校驗**（瀏覽器 `fetch()` 會直接忽略 `#` 後面的片段）。在 Violentmonkey 要真正鎖死依賴，應直接把驗證過 SHA-256 的相依套件原封不動內嵌進腳本開頭（因 `preinject-prepare.js:222-243` 本就會把 `@require` 與主程式串在同一個 `(define,module,exports)=>{...}` 區塊內），並在標頭寫入 `@downloadURL none` 與 `@updateURL none`，讓 `src/common/script.js:98-104` 在引擎層直接標記為不可自動更新。

### 4. 擴充功能內建 MCP／本地橋接的授權粒度落差

審查內建 AI 代理連線功能（如 Violentmonkey `v2.50.0` 的 MCP 支援）時，要核對「介面顯示的授權範圍」與「底層 handler 實際檢查的條件」是否一致：

- 介面提供勾選「允許存取哪些瀏覽器分頁（Tab Grants）」，容易讓人誤以為代理被限制在指定分頁內。
- 實際追查 `mcp.js` 發現：分頁檢查只保護讀取分頁清單與日誌等觀察工具；**列出、讀取、新增／覆寫、啟停、刪除 UserScript 五個工具完全不檢查分頁授權**。一旦使用者在設定頁按下 `Approve` 核准連線，代理若遭間接提示詞注入，就能寫入一支 `@match <all_urls>` 的腳本接管整個瀏覽器。

### 5. 掃描相依套件時區分「開發建置期」與「執行期發行檔」

用 OSV-Scanner 與 Trivy 掃描前端／擴充功能專案的 `pnpm-lock.yaml` 時，常會掃出數十筆 `cross-spawn`、`vite`、`happy-dom`、`undici` 等漏洞：

- 用 Trivy 預設模式（僅掃 `dependencies`）與 `--include-dev-deps` 對照，並核對打包設定（如 `vite.config.ts`），可確認這些套件是否只存在於 `devDependencies`。
- 若漏洞全數落在建置與測試工具、未打包進最終 `.zip` 或 `.user.js`，對「只安裝發行檔的使用者」執行期風險為零；但**審查者在 Windows 本機就絕不能隨便跑受審專案的 `pnpm install` 或 `pnpm test`**，否則反而把建置期漏洞引進自己電腦。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| UserScript | 使用者指令碼 | 透過腳本管理器（如 Violentmonkey、Tampermonkey）注入特定網站執行的自訂 JavaScript 腳本，開頭以 `// ==UserScript==` 區塊宣告權限與適用網址。 |
| `USER_SCRIPT` world | 使用者指令碼隔離世界 | Chrome Manifest V3 供腳本管理器使用的執行環境，與網頁共用 DOM，但 JavaScript 全域物件與網頁主世界隔離。 |
| prototype pollution | 原型污染 | 惡意程式修改 `Object.prototype` 等基礎原型屬性，干擾同一執行環境內其他程式的屬性查找或執行流程。 |
| SRI（Subresource Integrity） | 子資源完整性 | 在載入外部腳本或樣式時附上內容雜湊值（如 `sha256-...` 或 `sha384-...`），內容不符就拒絕使用。 |

## 操作流程

不碰私人瀏覽器設定檔、不跑受審程式碼的第一階段靜態審查與安全安裝作法：

1. **隔離準備與雜湊固定：** 將本機已下載的擴充功能副本複製到獨立工作區子目錄，另外下載官方原始碼與固定 Commit SHA 的發行檔（連同所有 `@require` 外部腳本），全部算妥 SHA-256。
2. **雙層靜態掃描：** 除了掃 `src/` 原始碼，對編譯後的擴充功能目錄、`.user.js` 與 `.github/workflows/` 再跑一次 Semgrep（補齊自訂語法如 Babel `::` 造成的解析死角，並抓出打包器額外塞入的程式碼與可變動 Action 標籤）。
3. **內嵌外部相依套件、寫死 `@updateURL none` 並離線安裝：** 審查通過後，將已驗證 SHA-256 的外部 `@require` 套件內嵌至本機 `.user.js`、移除遠端 `@require` 並加上 `@downloadURL none`／`@updateURL none`，從引擎層切斷遠端 `master` 分支與 CDN 變動鏈路。
4. **從瀏覽器層收緊擴充功能網站範圍：** 若通用腳本管理器預設宣告 `<all_urls>`，到 `chrome://extensions` 將「網站存取權」改為「在特定網站上」（例如只開 `https://chatgpt.com/*`），並永不在正式帳號瀏覽器核准非預期的 MCP 連線。

## 圖解

```mermaid
flowchart TD
  A[UserScript 預設 @inject-into auto] --> B{目標網站 CSP 是否允許內嵌 script？}
  B -->|允許| C[進入 PAGE 主世界執行]
  B -->|阻擋無 nonce 內嵌 script| D[自動退回 USER_SCRIPT 隔離世界執行]
  C --> E[可讀寫 DOM、帶同源 Cookie 呼叫 API、可攔截頁面 window.fetch]
  D --> F[可讀寫 DOM、帶同源 Cookie 呼叫 API，但攔截不到頁面主世界的 window.fetch]
```

*圖說：* 在 Violentmonkey MV3 `v2.50.0` 下，當網站 CSP 擋下內嵌腳本時，腳本會自動退回隔離世界；一般同源 API 讀取與 DOM 按鈕注入都能正常運作，只有依賴覆寫頁面主世界 `window.fetch` 的功能會受影響。

## 心得與注意事項

- **靜態審查通過不等於完成動態驗證。** 網站線上的即時 HTTP CSP 標頭與前端 DOM 結構不會寫在擴充功能原始碼裡，第一階段靜態審查完，仍要在全新空白 `--user-data-dir` 測試設定檔做第二階段動態驗證。
- **看匯出類腳本時，要把「按鈕並排的破壞性功能」一起看進去。** 即使「匯出」函式本身 100% 唯讀 `GET`，若批量視窗把紅色的封存／刪除按鈕放在匯出按鈕旁邊，也要當成操作風險提醒使用者防呆。

## 相關筆記

- [安全掃描四工具：安裝與第一次使用注意](安全掃描四工具-安裝與第一次使用注意.md)：Semgrep、Gitleaks、OSV-Scanner、Trivy 的用途與 `PYTHONUTF8` 設定
- [CSP 弱點：缺少標頭與使用不安全關鍵字的差別](CSP-弱點-缺少標頭與使用不安全關鍵字的差別.md)：網站 CSP 標頭如何限制內嵌腳本與 `eval`
- [Antigravity 沙箱與跨目錄操作：工作區外讀寫、git -C 限制與 PATH 更新](../ai/Antigravity-沙箱與跨目錄操作-工作區外讀寫-git-C-限制與-PATH-更新.md)：在獨立審查工作區進行本機副本雜湊比對與跨目錄更新知識庫的做法
- [ChatGPT 對話匯出與 Tinta 檢視：圖片獨立存檔、互動卡片退回純文字與快捷鍵](../ai/ChatGPT-對話匯出與-Tinta-檢視-圖片獨立存檔-互動卡片退回純文字與快捷鍵.md)：來自同一個對話，整理實際安裝後的 `@icon` 紅字排除、圖片獨立打包 `.zip` 設定與互動卡片匯出純文字限制
- [安裝別人的 AI skill 或 plugin 前的靜態安全審查](安裝別人的-AI-skill-或-plugin-前的靜態安全審查.md)：審查 AI skill／plugin repo 的步驟

## 更新紀錄

- 2026-12-01：建立（來源：Antigravity 對話（標題未公開））
- 2026-12-03：相關筆記加上〈ChatGPT 對話匯出與 Tinta 檢視：圖片獨立存檔、互動卡片退回純文字與快捷鍵〉
- 2026-12-11：相關筆記加上〈安裝別人的 AI skill 或 plugin 前的靜態安全審查〉
