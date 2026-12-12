---
title: 副檔名 .gs 是什麼語言：Google Apps Script 與其他同名格式
category: javascript
tags: [javascript, google-apps-script, gas, clasp, 副檔名]
created: 2026-12-07
updated: 2026-12-08
sources:
  - type: web
    title: "google/clasp（GitHub README）"
    url: https://github.com/google/clasp
    date: 2026-12-07
  - type: web
    title: "Use the command line interface with clasp（Apps Script 官方指南）"
    url: https://developers.google.com/apps-script/guides/clasp
    date: 2026-12-07
  - type: web
    title: "Gosu (programming language)（Wikipedia）"
    url: https://en.wikipedia.org/wiki/Gosu_(programming_language)
    date: 2026-12-07
  - type: web
    title: "Genie Programming Language（Vala 官方文件）"
    url: https://docs.vala.dev/genie/
    date: 2026-12-07
  - type: web
    title: "glslang README（Khronos 參考編譯器）"
    url: https://github.com/KhronosGroup/glslang
    date: 2026-12-07
  - type: web
    title: "V8 runtime overview（Apps Script 官方文件）"
    url: https://developers.google.com/apps-script/guides/v8-runtime
    date: 2026-12-07
  - type: web
    title: "Properties Service（Apps Script 官方文件）"
    url: https://developers.google.com/apps-script/guides/properties
    date: 2026-12-07
related:
  - Google-Apps-Script-串-Gemini-表單送出自動分類與寄信.md
---

# 副檔名 .gs 是什麼語言：Google Apps Script 與其他同名格式

> **一句話摘要：** 看到 `.gs` 檔，十之八九是 Google Apps Script（語法就是 JavaScript，跑在 Google 的伺服器上）；但 Gosu、Genie 等語言也用 `.gs`，要看檔案內容才能確定。

`#javascript` `#google-apps-script` `#gas` `#clasp` `#副檔名`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁（查證用） | google/clasp README | 2026-12-07 | [GitHub](https://github.com/google/clasp) |
| 網頁（查證用） | Apps Script 官方 clasp 指南 | 2026-12-07 | [官方文件](https://developers.google.com/apps-script/guides/clasp) |
| 網頁（查證用） | Gosu（Wikipedia） | 2026-12-07 | [Wikipedia](https://en.wikipedia.org/wiki/Gosu_(programming_language)) |
| 網頁（查證用） | Genie 教學（Vala 官方文件） | 2026-12-07 | [docs.vala.dev](https://docs.vala.dev/genie/) |
| 網頁（查證用） | glslang README | 2026-12-07 | [GitHub](https://github.com/KhronosGroup/glslang) |
| 網頁（查證用） | Apps Script V8 執行環境 | 2026-12-07 | [官方文件](https://developers.google.com/apps-script/guides/v8-runtime) |
| 網頁（查證用） | Apps Script Properties 服務 | 2026-12-07 | [官方文件](https://developers.google.com/apps-script/guides/properties) |

另有 1 段私人 AI 對話作為來源，未公開。

> 主要內容來自使用者貼上的 Gemini 回覆；表中網頁是建立筆記時另外查證用的來源，查證後的更正寫在「心得與注意事項」。

## 核心觀念

### 最常見：Google Apps Script（GAS）

- **是什麼**：Google 的雲端腳本平台，用來自動化或串接 Google Workspace 服務（試算表、文件、表單、Gmail、雲端硬碟、日曆等）。
- **語言**：`.gs` 檔的內容**就是 JavaScript**，只是不在瀏覽器、也不在自己電腦上跑，而是在 **Google 的伺服器**上執行。
- **怎麼開發**：
  - 直接在瀏覽器的 Apps Script 線上編輯器寫（從試算表「擴充功能 → Apps Script」打開最常見）。
  - 或用官方命令列工具 **clasp** 把專案拉到本機，用 VS Code 等編輯器寫，再推回雲端。

### 其他也用 `.gs` 的語言

| 語言 | 是什麼 | `.gs` 的角色 |
|---|---|---|
| Gosu | 跑在 JVM（Java 虛擬機）上的靜態型別語言，由 Guidewire 開發，常見於保險業的 Guidewire 系統 | **類別（class）檔**用 `.gs`；程式檔是 `.gsp`，另有 `.gsx`（擴充）、`.gst`（範本） |
| Genie | Vala 編譯器支援的另一種寫法，語法像 Python（用縮排分區塊），主要寫 GNOME 桌面程式 | Genie 原始碼**規定**用 `.gs`，`valac hello.gs` 直接編譯；可和 Vala 的 `.vala` 混在同一專案 |
| GLSL | OpenGL 的著色器（shader）語言，3D 繪圖用 | **不是標準用法**：官方參考編譯器 glslang 認的幾何著色器副檔名是 `.geom`，`.gs` 只是少數專案自訂的習慣 |

副檔名資料庫還列了一些現在很少見的格式：[fileinfo.com](https://fileinfo.com/extension/gs) 列了 GemStone 文件、Geosoft montaj（地球物理軟體）腳本；[file-extensions.org](https://www.file-extensions.org/gs-file-extension) 另外列了 Gofer（早期與 Haskell 相關、已停止發展的直譯器）原始碼與 eXplorist GPS 航點檔。這兩個都是第三方網站，不是官方來源。

### 怎麼判斷手上的 `.gs` 是哪一種（補充，非來源內容）

看來源和內容最快：

- **從 Google 雲端、試算表、clasp 專案來的** → Apps Script。內容常見 `SpreadsheetApp`、`GmailApp`、`DriveApp`、`UrlFetchApp`，或 `onOpen()`、`doGet()` 這類觸發函式。
- **有大括號、`package`、`uses java.…`、`var x : String`** → Gosu。
- **沒有大括號、靠縮排，有 `init` 進入點** → Genie。
- **開頭有 `#version`、`layout(...) in;`、`EmitVertex()`** → GLSL 幾何著色器。

```mermaid
flowchart TD
  A[拿到一個 .gs 檔] --> B{從 Google 試算表<br>或 clasp 專案來的?}
  B -- 是 --> GAS[Google Apps Script<br>JavaScript]
  B -- 不確定 --> C{內容有 SpreadsheetApp<br>GmailApp 等?}
  C -- 有 --> GAS
  C -- 沒有 --> D{開頭有 #version<br>或 EmitVertex?}
  D -- 有 --> GLSL[GLSL 幾何著色器]
  D -- 沒有 --> E{靠縮排分區塊<br>有 init?}
  E -- 是 --> GENIE[Genie]
  E -- 否, 有大括號與 uses java --> GOSU[Gosu]
```

*圖說：* 判斷 `.gs` 檔是哪種語言的順序：先看來源，再看內容裡的特徵字。整張圖是筆記補充的整理，不是 AI 回覆或官方文件的內容。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| Google Apps Script（GAS） | Google 應用程式指令碼 | Google 的雲端腳本平台，用 JavaScript 自動化 Google 試算表、Gmail 等服務，檔案副檔名 `.gs`。 |
| clasp | Apps Script 命令列工具 | Google 官方的 CLI，讓 Apps Script 專案能在本機用編輯器開發，再推回雲端。 |
| Gosu | Gosu 語言 | Guidewire 開發、跑在 JVM 上的靜態型別語言；類別檔用 `.gs`。 |
| Genie | Genie 語言 | Vala 編譯器支援的類 Python 寫法，原始碼副檔名規定為 `.gs`。 |
| GLSL（OpenGL Shading Language） | OpenGL 著色器語言 | 寫 GPU 著色器的語言；幾何著色器標準副檔名是 `.geom`，`.gs` 只是部分專案的習慣。 |

## Apps Script 的 JavaScript 和一般 JavaScript 的差別（補充，非來源內容）

2026-12-07 對照官方文件 [V8 執行環境](https://developers.google.com/apps-script/guides/v8-runtime) 與 [Properties 服務](https://developers.google.com/apps-script/guides/properties) 查證：

- **執行環境是 V8**（Chrome、Node.js 用的同一套引擎），可以用 `let`、`const`、箭頭函式、class 等新語法。
- **但它既不是瀏覽器、也不是 Node.js**：官方明列沒有 `window`、`navigator`、Node 的 `process`，也沒有 `fetch`、`setTimeout`、`setInterval`。要做畫面得另寫 HTML 檔，由 HtmlService 提供（這句未查證）。
- **連外部網址用 `UrlFetchApp.fetch(url, params)`**，不是 `fetch()`。
- **不支援 ES 模組**（`import`／`export`）：所有 `.gs` 檔共用同一個全域範圍。要用別人的程式碼，用 Apps Script 的「程式庫」（library）機制，或先打包成單一檔案。官方沒有直接提到 npm 或 `require`，但沒有 Node 環境，也就不能直接 `npm install` 來用。
- **金鑰可以放「指令碼屬性」**（Script Properties），不要寫死在 `.gs` 裡。官方說指令碼屬性適合放整個應用程式共用的設定，舉的例子就是外部資料庫的帳號密碼；但它由**這個腳本的所有使用者共用**，官方頁也沒有另外給安全警告，所以只放這個專案自己的金鑰，並把金鑰權限開到最小。

## 心得與注意事項

- **AI 回覆裡需要更正或補充的地方**（2026-12-07 查證）：
  - GLSL：AI 說「部分專案會以 `.gs` 代表幾何著色器」，這句本身沒錯，但容易誤會成慣例。官方參考編譯器 glslang 依副檔名判斷著色器種類，認的是 `.geom`，不是 `.gs`。
  - Gosu：AI 沒講清楚 `.gs` 只是**類別檔**；Gosu 程式檔用 `.gsp`。
  - Apps Script：「用 `.gs` 是為了和前端 `.js` 區隔」是 AI 的說法。查過 V8、總覽、Properties 三頁官方文件都沒有解釋副檔名的由來，官方只稱這些檔案為「script files」（未查證）。
  - 副檔名資料庫：建立筆記時寫成「fileinfo.com 列了 Gofer」，查證後 Gofer 其實只出現在 file-extensions.org，已改正。
- **clasp 在本機預設存成 `.js`**（[clasp README](https://github.com/google/clasp) 查證）：`.clasp.json` 的 `scriptExtensions` 預設 `[".js", ".gs"]`，README 寫明「pull 時用清單裡第一個副檔名寫檔」，所以 `clasp pull` 下來預設是 `.js`。推回雲端後線上編輯器仍顯示 `.gs`（未查證）。舊設定 `fileExtension` 在 README 標為 deprecated，但沒寫由哪個取代。
- **clasp 3.x 的變化**（同一份 README）：不再幫你把 TypeScript 轉成 JavaScript，要自己用 Rollup 之類的打包工具先轉；需要 Node.js 22 以上；README 也預告 clasp 預設的 OAuth 用戶端會在 2027-03-01 停用，之後登入方式可能要改。
- Gemini 的回覆沒附任何來源連結；上表的查證來源都是建立筆記時另外找的。

## 相關筆記

- [Google Apps Script 串 Gemini：表單送出自動分類與寄信](Google-Apps-Script-串-Gemini-表單送出自動分類與寄信.md)：同一個 Apps Script 小案例的實際做法與實測結果

## 更新紀錄

- 2026-12-07：建立（來源：使用者貼上的 AI 回覆，平台與對話名稱未提供；另查證 clasp、Gosu、Genie、glslang 來源，更正 GLSL 與 Gosu 的說法）
- 2026-12-07：補上來源平台（Gemini（標題未公開））；對照 Apps Script 官方文件與 clasp README 逐條查證，補 V8 限制（無 ES 模組、無 fetch／setTimeout）、指令碼屬性的共用範圍、clasp 3.x 變化，改正副檔名資料庫的出處
- 2026-12-08：相關筆記加入「Google Apps Script 串 Gemini：表單送出自動分類與寄信」（來源：Claude 對話（標題未公開））
