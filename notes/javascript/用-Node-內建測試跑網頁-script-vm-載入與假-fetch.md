---
title: 用 Node 內建測試跑網頁 script：vm 載入與假 fetch
category: javascript
tags: [javascript, node, 測試, node-test, vm, fetch]
created: 2026-12-01
updated: 2026-12-01
sources: []
related:
  - ../engineering/離線同步與重試-較新者為準-刪除標記與冪等.md
---

# 用 Node 內建測試跑網頁 script：vm 載入與假 fetch

> **一句話摘要：** 沒有打包工具、也不想裝 Jest 時，可以用 Node 內建的 `node:test` 加 `vm` 直接載入網頁的 `.js` 檔，換上假的 DOM 和 `fetch`，由測試決定伺服器什麼時候回應，就測得到「送出途中又修改」這類時序問題。

`#javascript` `#node` `#測試`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

例子來自 `C:\Projects\<project>` 的 `tests/js/`（`harness.mjs`、`app-sync.test.mjs`、`expenses-sync.test.mjs`），測的是 `static/app.js` 與 `static/expenses.js` 的同步邏輯。環境：Node v24.21.0。

## 核心觀念

### 為什麼用 vm，而不是 import

網頁的 script 是給瀏覽器 `<script src>` 用的普通檔案，不是模組：沒有 `export`，一載入就會操作 `document`、`localStorage`、呼叫 `fetch`。直接 `import` 會因為找不到 `document` 而出錯。

`vm`（Node 內建模組）可以建立一個**獨立的全域環境**（context），由你決定裡面有哪些全域物件：

- 放假的 `document`（`getElementById` 回傳假元素）、`localStorage`（一個 `Map`）、`window`、`navigator`。
- 放假的 `fetch`：每次呼叫都先記下來、回傳一個**還沒完成的 Promise**，測試再呼叫 `respond(狀態碼, 內容)` 讓它完成。這樣就能在「請求送出、回應還沒回來」的那一刻插手。
- `setTimeout`、`setInterval` 換成什麼都不做，避免測試跑完還有計時器在跑，也讓流程只在測試呼叫時才前進。

### 照 HTML 的順序載入多個檔案

同一個 context 裡用 `vm.runInContext` 依序執行多個檔案，就像 HTML 裡依序放好幾個 `<script>`：前一個檔案頂層的 `const`、`let`、`function`，後面的檔案看得到。

頂層的 `let days`、`let pending` 不會變成 `globalThis` 的屬性，外面讀不到。做法是最後再執行一小段「匯出用」的程式，用 getter 把要檢查的變數掛出來：

```js
globalThis.t = {
  get days() { return days; }, get pending() { return pending; },
  update, sync,
};
```

用 getter 是因為 `days` 可能被整個重新指定，直接存當下的值會拿到舊的。

### 假元素用 Proxy 接住所有屬性

頁面一載入就會 `render()`，碰到一堆 `classList.add`、`appendChild`、`addEventListener`。逐一實作太多，改用 `Proxy`：常用屬性（`value`、`textContent`、`classList`）給真的實作，其他沒定義的屬性一律回傳「什麼都不做、回傳另一個假元素」的函式。缺什麼就補什麼（這次補了 `querySelectorAll` 回空陣列）。

### 驗證「測試抓得到問題」

測試全過不代表有測到東西。這次讓 harness 支援環境變數 `STATIC_DIR`，指向一個放了**修改前版本**的資料夾，跑同一套測試：舊版首頁 4 項、記帳 4 項失敗，新版全過，才證明測試真的會抓到漏送與卡住佇列。

## 操作流程

1. 測試檔用 `.mjs`，開頭 `import { test } from "node:test"`、`import assert from "node:assert/strict"`，不用裝任何套件。
2. 執行（Node 24 要給檔案樣式，給資料夾會被當成模組路徑而失敗）：
   ```powershell
   node --test "tests/js/*.test.mjs"
   ```
3. 對照舊版（先把舊檔取出到暫存資料夾）：
   ```bash
   git show HEAD:static/app.js > "$O/app.js"
   STATIC_DIR="$O" node --test "tests/js/app-sync.test.mjs"
   ```

## 圖解

```mermaid
sequenceDiagram
  participant T as 測試
  participant P as app.js（vm 裡）
  participant F as 假 fetch
  T->>P: 載入（pending 裡有今天）
  P->>F: PUT 今天
  Note over F: Promise 先不完成
  T->>P: update()：使用者又打一個勾
  T->>F: respond(200, 舊內容)
  P->>F: GET 最近 30 天
  T->>F: respond(200)
  T->>P: 檢查 pending 仍有今天
```

*圖說：* 測「送出途中又修改」的流程。關鍵是假 fetch 的回應由測試控制，才能把 `update()` 插在請求和回應之間。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| `node:test` | Node 內建測試框架 | Node 18 起內建，`node --test` 執行，不用裝 Jest、Mocha。 |
| `vm` | 虛擬機模組 | Node 內建，建立獨立的全域環境來執行一段程式。 |
| context | 執行環境 | `vm` 建立的一組全域物件；裡面的程式只看得到你放進去的東西。 |
| realm | 領域 | 一套獨立的內建物件（`Object`、`Array` 等）；不同 realm 建立的物件原型不同。 |
| Proxy | 代理物件 | 攔截對物件的讀寫，可以對「沒定義的屬性」回傳預設值。 |
| test double | 測試替身 | 測試時用來取代真東西的假物件，例如假 fetch、假 DOM。 |

## 心得與注意事項

- **vm 裡的物件和外面的「長得一樣」也會判不相等**：`assert.deepStrictEqual` 會比原型，vm context 的 `Object.prototype` 和測試檔的不是同一個，結果出現「Values have same structure but are not reference-equal」。比對前用 `JSON.parse(JSON.stringify(x))` 轉成一般物件。
- 等非同步流程前進，用「等到下一個符合條件的 fetch 出現」比用「第幾個 fetch」穩：頁面啟動時可能還有別的請求（例如首頁的記帳徽章），順序會變。
- `vm` 不是安全邊界，只適合跑自己的程式碼；不要拿來執行不信任的內容（補充，非來源內容，依 Node 官方文件的說明）。
- 這種測法測的是邏輯，不是畫面；Service Worker、版面在手機上的樣子仍要實機看。

## 相關筆記

- [離線同步與重試：較新者為準、刪除標記與冪等](../engineering/離線同步與重試-較新者為準-刪除標記與冪等.md)：這套測試驗證的就是那份筆記講的「送出途中又修改」與「永久失敗卡住佇列」；來自同一個對話

## 更新紀錄

- 2026-12-01：建立（來源：Claude Code（標題未公開））
