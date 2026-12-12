---
title: ChatGPT 對話匯出與 Tinta 檢視：圖片獨立存檔、互動卡片退回純文字與快捷鍵
category: ai
tags: [chatgpt, markdown, mermaid, tinta, userscript, 匯出]
created: 2026-12-03
updated: 2026-12-03
sources: []
related:
  - ../security/UserScript-與擴充功能靜態審查-MV3-注入世界-供應鏈與權限邊界.md
---

# ChatGPT 對話匯出與 Tinta 檢視：圖片獨立存檔、互動卡片退回純文字與快捷鍵

> **一句話摘要：** 用 ChatGPT Exporter 匯出對話時，把圖片設定改為「另存為獨立檔案 (.zip)」才能拿到真正的圖檔；若網頁上的流程卡片在 Tinta 沒顯示成圖，是因為底層是互動卡片的純文字備援稿而非 Mermaid 語法（在 Tinta 按 `E` 即可切原始碼確認）。

`#chatgpt` `#markdown` `#mermaid` `#tinta` `#userscript` `#匯出`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

AI 引用的資料：[pionxzh/chatgpt-exporter](https://github.com/pionxzh/chatgpt-exporter)、[oipoistar/tinta](https://github.com/oipoistar/tinta)

## 核心觀念

### 1. 「截圖」與「匯出對話內圖片原檔」的差別

在 ChatGPT Exporter（實測 `v2.40.1`）匯出選單與設定裡，處理圖片的機制分成三種，預設行為常讓人誤以為「不能匯出圖片」：

| 匯出方式或設定 | 實際產出 | 常見現象與限制 |
|---|---|---|
| 選單點「截圖（Screenshot）」 | 整串聊天畫面的 `.png` 圖檔（過長時自動分段） | 像手機拍長截圖一樣把文字框與圖片一起拍下來，不是把對話裡的圖片單獨抽成檔案。 |
| 選單點「複製文字（Copy Text）」 | 純文字剪貼簿內容 | 圖片位置固定換成 `[image]` 字樣。 |
| 設定「圖片」維持預設 `嵌入檔案 (base64)` | 單一 `.md` 檔，內含超長 `![image](data:image/png;base64,...)` | 圖片其實有寫進 `.md`，但許多編輯器或檢視器遇到數百萬字元的 Data URL（Base64 內嵌網址）會無法渲染，看起來就像沒匯出圖片。 |
| 設定「圖片」改為 **`另存為獨立檔案 (.zip)`** | 自動打包成 `.zip`（內含 `.md` 與 `assets/image-<雜湊>.png`） | **最實用的備份方式**：只要對話裡有圖片就會自動包成壓縮檔，文字檔乾淨、圖片也是真正的獨立原檔（無圖對話則維持單純下載 `.md`）。 |

此外，追查原始碼（`src/api.ts:628`）發現一個時間分界：OpenAI 在 2026 年初將圖片內部資產指標由舊版 `file-service://...` 改為 `sediment://...`（內部圖片指標），目前腳本只會抓取 `sediment://` 開頭的新格式圖片；若是更早期的舊對話，匯出 `.md` 時抓不到原圖，改用選單裡的「截圖」保留畫面最穩。

### 2. 為什麼 ChatGPT 網頁上的流程圖，匯出 `.md` 後在 Tinta 沒顯示成圖？

當匯出的 `.md` 用 Tinta（原生 Markdown 與 Mermaid 檢視器）打開卻沒看到圖表時，先區分「ChatGPT 在網頁上到底是用什麼畫的」：

1. **ChatGPT 用內建「互動視覺元件」排版（最常見原因）：**
   新版 ChatGPT 整理階段分工或架構時，常使用 OpenAI 自家的前端互動卡片（底層為 `model_dil_v2` 標記，如 `<box>` 元件），而不是寫 Mermaid 語法。匯出成 `.md` 時，腳本（`src/api.ts:1189`）取出的是官方附在訊息裡的 `fallbackMarkdown`（純文字備援稿）——裡面只有粗體標題與純文字段落，**完全沒有 ```` ```mermaid ```` 程式碼區塊**，因此 Tinta 照實顯示為純文字，並非 Tinta 故障。
2. **ChatGPT 寫了標準 ```` ```mermaid ```` 區塊：**
   ChatGPT Exporter 的 Markdown 轉換器會原封不動保留 ```` ```mermaid ... ``` ````。若原始碼裡確定有 `mermaid` 標籤卻仍未繪出，則是因為 Tinta 採用原生 C++ 自行實作的 Mermaid 解析器（非內嵌瀏覽器），對未加雙引號的半形括號（如 `A[設定 (進階)]`，應改寫為 `A["設定 (進階)"]`）或非標準 `<br>` 標籤較為嚴格。

*（截圖未公開：在 Tinta 按 E 檢視匯出 .md 原始碼，可見該段為純文字備援稿而非 Mermaid 區塊）*

*圖說：* 在 Tinta 切到原始碼模式檢視匯出的 `.md` 第 636～650 行，可以看到網頁上原本看似流程方塊的「五、後續分工」，底層匯出內容其實只有 `**Antigravity**` 等粗體與文字段落，並沒有 `mermaid` 語法。

### 3. 離線安裝腳本出現「取得資源時發生錯誤！」的原因

在 Violentmonkey 安裝已內嵌相依套件的離線版腳本時，若列表出現紅框與「取得資源時發生錯誤！」（且左側無圖示），追查 Violentmonkey `db.js:768` 可知：即使沒有任何遠端 `@require`，只要標頭留著 `// @icon https://chatgpt.com/favicon.ico`，擴充功能仍會在背景嘗試抓取該圖示，一旦被 `chatgpt.com` 的 Cloudflare 防護擋下（回傳 403）就會顯示此紅字。這完全不影響腳本執行，只要進編輯器刪掉 `@icon` 那一行（或改用 `data:image/svg+xml;base64,...` 內嵌圖示）即可消除。

![Violentmonkey 因背景抓取 @icon 被擋而顯示取得資源時發生錯誤](../../assets/ChatGPT-對話匯出與-Tinta-檢視-圖片獨立存檔-互動卡片退回純文字與快捷鍵/violentmonkey-icon-fetch-error.png)

*圖說：* 腳本右側顯示 `824k` 且開關已啟用，代表程式碼已完整載入；紅字與左側空白圖示僅因背景抓取 `chatgpt.com/favicon.ico` 失敗所致，移除遠端 `@icon` 行後紅字即消失。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| Data URL | Base64 內嵌網址 | 以 `data:<類型>;base64,...` 開頭，把圖片或程式碼直接轉成文字塞進網頁或文件裡的寫法，不需另外連網抓檔。 |
| `sediment://` | ChatGPT 新版圖片指標 | ChatGPT API 在對話紀錄裡標記上傳或生成圖片的內部資源編號前置詞（取代早期的 `file-service://`）。 |
| `fallbackMarkdown` | 純文字備援稿 | ChatGPT 使用前端互動卡片（`model_dil_v2`）回覆時，同時附在詮釋資料裡供純文字環境使用的純 Markdown 內容，不含互動元件與 Mermaid 圖表碼。 |
| Tinta | Windows 原生 Markdown 檢視器 | 以 C++ 與 Direct2D 撰寫的輕量級 Windows `.md`／`.mmd` 檢視與編輯工具（`oipoistar/tinta`），內建原生 Mermaid 渲染器。 |

## 操作流程

### 1. 設定 ChatGPT Exporter 將圖片匯出為獨立檔案

1. 在 `https://chatgpt.com/` 左下角移到 **`Export`** 按鈕 → 點選 **「設定」**。
2. 找到 **「圖片」** 下拉選單，由 `嵌入檔案 (base64)` 改為 **`另存為獨立檔案 (.zip)`**，點右下角 **「保存」**。
3. 日後匯出含圖對話時，解壓縮下載的 `.zip` 即可取得 `.md` 與 `assets/` 圖檔資料夾。

### 2. 在 Tinta 檢查圖表原始碼與讓 ChatGPT 產出可繪製的流程圖

1. **在 Tinta 查看原始碼：** 打開 `.md` 檔後，直接按單一英文字母鍵 **`E`**（舊版為 `Ctrl + E`，Vim 快捷鍵配置則為 `:`；注意 **`Ctrl + P` 在 Tinta 是列印／PDF 預覽**，不是切換原始碼）。
2. **讓 ChatGPT 產出匯出後 Tinta 能直接畫的圖：** 提問時明確加上一句：
   ```text
   請用標準 ```mermaid 語法畫流程圖（節點文字含括號時請加雙引號），不要用互動卡片排版。
   ```
3. **保留既有對話裡的互動卡片畫面：** 若舊對話已經是用互動卡片畫好，直接點 `Export` → **「截圖」** 存成 `.png` 留底。

## 圖解

```mermaid
flowchart TD
  A["ChatGPT 網頁上的圖表或圖片"] --> B{"內容在底層是什麼類型？"}
  B -->|"上傳或生成的圖片 (sediment://)"| C["匯出設定改為：另存為獨立檔案 (.zip)"]
  C --> D["解壓縮取得 .md 與 assets/ 獨立圖檔"]
  B -->|"標準 ```mermaid 程式碼區塊"| E["匯出 .md 原樣保留，Tinta 直接畫成圖"]
  B -->|"互動視覺卡片 (model_dil_v2)"| F["匯出 .md 只剩 fallbackMarkdown 純文字"]
  F --> G["舊對話改點「截圖」存 PNG；新對話請模型改寫 mermaid"]
```

*圖說：* 同樣在 ChatGPT 畫面上看到的視覺內容，底層分成圖片資產、標準 Mermaid 程式碼與互動視覺卡片三種，對應不同的匯出與檢視方式。

## 心得與注意事項

- **軟體快捷鍵不要套用別套工具的習慣猜測。** 在 VS Code 裡預覽切換常聯想到 `Ctrl + Shift + V` 或其他組合鍵，但在 Tinta 按 `Ctrl + P` 是列印格式切換，切編輯模式在預設 Windows 配置下其實只要按單鍵 `E`（可在 `oipoistar/tinta` 官方說明或設定頁 `Keyboard Shortcuts` 查證）。
- **看到匯出檔沒圖時，先看原始碼再懷疑檢視器。** 這次在 Tinta 裡按 `E` 一看原始碼只有粗體字段落，馬上就能確定是上游輸出互動卡片備援稿，不用白費力氣調整 Tinta 設定。

## 相關筆記

- [UserScript 與擴充功能靜態審查：MV3 注入世界、供應鏈與權限邊界](../security/UserScript-與擴充功能靜態審查-MV3-注入世界-供應鏈與權限邊界.md)：來自同一個對話，整理 Violentmonkey 與 ChatGPT Exporter 的靜態審查、離線內嵌封裝與權限收緊做法

## 更新紀錄

- 2026-12-03：建立（來源：Antigravity 對話（標題未公開））
