---
title: Claude in Chrome 的 javascript_tool：非同步結果與確認請求是否送出
category: browser
tags: [claude-in-chrome, javascript, async, fetch, resource-timing, 瀏覽器自動化]
created: 2026-12-10
updated: 2026-12-10
sources:
  - type: web
    title: "Request: cache property（MDN）"
    url: https://developer.mozilla.org/en-US/docs/Web/API/Request/cache
    date: 2026-12-10
  - type: web
    title: "PerformanceResourceTiming: transferSize（MDN）"
    url: https://developer.mozilla.org/en-US/docs/Web/API/PerformanceResourceTiming/transferSize
    date: 2026-12-10
  - type: web
    title: "PerformanceResourceTiming: responseStatus（MDN）"
    url: https://developer.mozilla.org/en-US/docs/Web/API/PerformanceResourceTiming/responseStatus
    date: 2026-12-10
related:
  - 瀏覽器自動化被網站擋下-專用profile-真實Edge與外掛的差別.md
  - ../engineering/改比對規則前先用歷史資料試算新舊差異.md
---

# Claude in Chrome 的 javascript_tool：非同步結果與確認請求是否送出

> **一句話摘要：** 在 `javascript_tool` 裡把程式包成 `(async () => {...})()`，工具不會等它跑完、只回傳 `{}`，但裡面的請求照樣送出；要用最外層 `await`。想確認請求到底有沒有送出，看頁面的資源計時紀錄（Resource Timing）。

`#claude-in-chrome` `#javascript` `#async` `#fetch` `#resource-timing` `#瀏覽器自動化`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | Request: cache property（MDN） | 2026-12-10 | [原始網址](https://developer.mozilla.org/en-US/docs/Web/API/Request/cache) |
| 網頁 | PerformanceResourceTiming: transferSize（MDN） | 2026-12-10 | [原始網址](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceResourceTiming/transferSize) |
| 網頁 | PerformanceResourceTiming: responseStatus（MDN） | 2026-12-10 | [原始網址](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceResourceTiming/responseStatus) |

另有 1 段私人 AI 對話作為來源，未公開。

## 核心觀念

### 工具只回傳「最後一個運算式」的值，不會替你等 Promise

`javascript_tool` 會回傳程式最後一個運算式的值，最外層寫的 `await` 會等。但 `(async () => {...})()` 的值是一個 **Promise（承諾：之後才會有結果的物件）**，工具把它當成一般物件序列化，就得到 `{}`。（實測，2026-12-10）

- 結果遺失，**不代表程式沒跑**：Promise 一建立，裡面的 `fetch` 就已經送出。這次在某網站的列表頁就是這樣：使用者核准的 1 次請求送出了（HTTP 200、約 26 KB），內容卻沒拿到，只好再請使用者核准一次。
- 兩種正確寫法：
  ```js
  // 寫法一：最外層直接 await
  const r = await fetch('/api/...', {credentials: 'same-origin'});
  const j = await r.json();
  JSON.stringify(Object.keys(j))

  // 寫法二：結果先存進變數，最後一行單獨寫變數名（專案裡的擷取腳本用這種）
  const __r = await (async () => { /* ... */ return JSON.stringify(out); })();
  __r
  ```
- 要求使用者核准「只送 1 次」的請求時，先確認寫法正確再送，因為送出後就收不回來。

### 確認請求到底有沒有送出：看資源計時紀錄

頁面發出的每個請求，瀏覽器都會留下一筆計時紀錄，讀這些紀錄本身不會送出新請求：

```js
JSON.stringify(performance.getEntriesByType('resource')
  .filter(e => e.name.includes('/api/目標路徑'))
  .map(e => ({t: Math.round(e.startTime), init: e.initiatorType,
              status: e.responseStatus, transfer: e.transferSize,
              reqStart: Math.round(e.requestStart)})))
```

| 欄位 | 意思 |
|---|---|
| `initiatorType` | 誰發的：頁面自己的程式常是 `xmlhttprequest`，自己寫的 `fetch` 是 `fetch` |
| `transferSize` | 實際傳輸的位元組數；**0** 表示沒有連到伺服器，例如直接從本機快取取得（[MDN](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceResourceTiming/transferSize)）。跨網域又沒有 `Timing-Allow-Origin` 標頭時一律是 0，不能拿來判斷 |
| `responseStatus` | HTTP 狀態碼；CORS 檢查失敗時是 0（[MDN](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceResourceTiming/responseStatus)）。不是所有瀏覽器都支援 |
| `requestStart` | 開始送出請求的時間；**0** 表示根本沒送出（實測） |

這次的實測結果：頁面自己載入時那一筆和我的 `fetch` 那一筆，都是狀態 200、傳輸 26,499 位元組，證明我那 1 次請求確實送出了。

### 只查快取、不連網路：`cache: 'only-if-cached'`

想重讀剛才的回應又不想再送請求時，可以用：

```js
await fetch(url, {cache: 'only-if-cached', mode: 'same-origin', credentials: 'same-origin'})
```

- 只在瀏覽器的 HTTP 快取裡找，**不會連網路**；找不到時，規格上回 504，Chrome 則是丟出 `TypeError: Failed to fetch`（[MDN](https://developer.mozilla.org/en-US/docs/Web/API/Request/cache)）。
- 只能搭配 `mode: 'same-origin'`（同網域）使用。
- 這次 104 的 API 回應沒有進快取，所以失敗。但失敗那一筆的計時紀錄是狀態 0、傳輸 0、`requestStart` 0、耗時 1 毫秒，可以據此確認沒有多送請求。（實測）

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| Promise | 承諾物件 | 代表「之後才會有結果」的物件；要用 `await` 或 `.then()` 才拿得到結果。 |
| IIFE（Immediately Invoked Function Expression） | 立即執行函式 | 定義完馬上呼叫的函式，例如 `(() => {...})()`；加了 `async` 就會回傳 Promise。 |
| top-level await | 最外層 await | 不包在函式裡、直接在最外層寫的 `await`；`javascript_tool` 支援，會等它完成。 |
| Resource Timing | 資源計時 | 瀏覽器為每個請求記錄的時間與大小資訊，用 `performance.getEntriesByType('resource')` 讀取。 |
| only-if-cached | 只用快取 | `fetch` 的快取模式之一：只從 HTTP 快取取回應，不連網路，只能同網域使用。 |

## 心得與注意事項

- **失誤紀錄：** 這次自己寫的診斷程式沒照專案擷取腳本的寫法（`const __r = await (...); __r`），浪費了使用者核准的 1 次請求。專案腳本那樣寫是有原因的，自己臨時寫的程式要照同一個模式。
- 發現結果遺失時，先查計時紀錄確認請求有沒有送出，再如實回報，不要假設「沒拿到結果就等於沒送」。
- 要重試前，先試只查快取這種不連網路的方法；行不通再請使用者核准下一次請求。

## 相關筆記

- [瀏覽器自動化被網站擋下：專用 profile、真實 Edge 與外掛的差別](瀏覽器自動化被網站擋下-專用profile-真實Edge與外掛的差別.md)：同樣是 Claude in Chrome 操作網站的經驗
- [改比對規則前先用歷史資料試算新舊差異](../engineering/改比對規則前先用歷史資料試算新舊差異.md)：來自同一個對話

## 更新紀錄

- 2026-12-10：建立（來源：Claude 對話（標題未公開），MDN 三頁查證）
