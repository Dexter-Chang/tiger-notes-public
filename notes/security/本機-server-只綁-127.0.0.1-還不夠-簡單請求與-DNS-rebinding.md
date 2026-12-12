---
title: 本機 server 只綁 127.0.0.1 還不夠：瀏覽器簡單請求與 DNS rebinding
category: security
tags: [本機服務, CORS, CSRF, DNS-rebinding, Host-標頭, 瀏覽器]
created: 2026-11-17
updated: 2026-12-07
sources:
  - type: web
    title: "跨來源資源共享（CORS）"
    url: https://developer.mozilla.org/zh-TW/docs/Web/HTTP/Guides/CORS
    date: 2026-11-17
  - type: web
    title: "DNS重新綁定攻擊"
    url: https://zh.wikipedia.org/zh-tw/DNS重新绑定攻击
    date: 2026-11-17
related:
  - ../automation/n8n-第一次上手-Docker-本機架設與-AI-寫的流程檔除錯.md
  - ../engineering/離線同步與重試-較新者為準-刪除標記與冪等.md
  - CSP-弱點-缺少標頭與使用不安全關鍵字的差別.md
  - ../network/Tailscale-設定總覽-電腦與手機.md
---

# 本機 server 只綁 127.0.0.1 還不夠：瀏覽器簡單請求與 DNS rebinding

> **一句話摘要：** 只綁 `127.0.0.1` 擋得住別台電腦，擋不住「這台電腦上的瀏覽器」：你打開的任何網頁都能叫瀏覽器對本機 server 送請求。沒有帳號密碼的本機服務，至少要檢查 `Content-Type` 和 `Host`。

`#本機服務` `#CORS` `#CSRF` `#DNS-rebinding` `#Host-標頭`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | 跨來源資源共享（CORS）（MDN） | 2026-11-17 | [原始網址](https://developer.mozilla.org/zh-TW/docs/Web/HTTP/Guides/CORS) |
| 網頁 | DNS重新綁定攻擊（維基百科，非官方規格） | 2026-11-17 | [原始網址](https://zh.wikipedia.org/zh-tw/DNS重新绑定攻击) |

另有 2 段私人 AI 對話作為來源，未公開。

例子來自 `C:\Projects\<project>` 的 `server.py`（每日紀錄與記帳，綁 `127.0.0.1:<app-port>`，沒有任何驗證，對外只透過 `tailscale serve`）。這是 2026-11-17 掃描時發現的缺口（報告 B4），**2026-12-01 已實作**下面「修法」的兩個檢查，實作與實測見「2026-12-01 實作」一節。

## 核心觀念

### 綁 127.0.0.1 擋的是「誰連得進來」，不是「誰能叫瀏覽器幫忙送」

`127.0.0.1` 只有這台電腦自己連得到，所以別台電腦無法直接連。但瀏覽器就跑在這台電腦上：你打開任何一個網頁，那個網頁的 JavaScript 都可以叫瀏覽器對 `http://127.0.0.1:<app-port>/…` 送請求。對 server 來說，這個請求和你自己開頁面送的看起來一樣，都是從本機來的。

瀏覽器有同源政策（same-origin policy）管這件事，但它管的主要是**能不能讀回應**，不是**請求能不能送出去**。

### 簡單請求（simple request）：不先問、直接送

跨來源的請求分兩種（依 MDN）：

| 種類 | 條件 | 瀏覽器怎麼做 |
|---|---|---|
| 簡單請求 | 方法是 `GET`、`HEAD`、`POST`，而且 `Content-Type` 只能是 `application/x-www-form-urlencoded`、`multipart/form-data`、`text/plain` 其中之一 | **直接送出**；server 沒有回允許的標頭時，網頁讀不到回應，但請求已經被處理了 |
| 需要預檢的請求 | 其他情況，例如 `PUT`、`DELETE`，或 `Content-Type: application/json` | 先送一個 `OPTIONS` 預檢（preflight），server 說可以才送真正的請求 |

「簡單請求會送達、只是回應不給網頁讀」這一句，MDN 頁面沒有逐字寫出，是從它對簡單請求與回應共享的描述整理出來的；下面的實測可以佐證請求確實被處理。

所以對一個「收到 POST 就寫資料、又不看 `Content-Type`」的本機 server，惡意網頁可以用 `text/plain` 送一個 POST，內容放 JSON 文字。瀏覽器不會預檢，server 照樣解析並寫入。對方看不到回應，但資料已經寫進去了。這種「借使用者的瀏覽器送出使用者不知情的請求」就是 CSRF（跨站請求偽造）。

### 2026-11-17 實測

在暫存資料夾啟動專案的 `server.Handler`，用 Python 模擬瀏覽器會送的請求：

| 請求 | 結果 | 意思 |
|---|---|---|
| `POST /api/items`，`Content-Type: text/plain`，`Host: evil.example` | 200，寫入一筆記帳 | 簡單請求會成功寫入 |
| `OPTIONS /api/items/abc`（模擬 PUT 的預檢） | 501 | server 沒有實作 OPTIONS，所以瀏覽器不會送出跨來源的 PUT、DELETE |
| `GET /api/items?…`，`Host: evil.example` | 200，回傳資料 | server 不檢查 `Host` |

結論：PUT 和 DELETE 剛好被「沒實作 OPTIONS」擋住，POST 沒有被擋。這個保護是碰巧得到的，不是設計出來的；哪天為了別的理由加上 OPTIONS 的處理，保護就消失。

限制：這是用 Python 直接送請求，確認的是 server 的反應；沒有用真的瀏覽器和惡意網頁測一次。

### DNS rebinding：讓瀏覽器以為在跟同一個網站講話

上面的攻擊只能寫、不能讀。DNS rebinding（DNS 重新綁定）可以連讀都做到（依維基百科條目）：

1. 攻擊者控制一個網域和它的 DNS，把回應的有效時間設得很短。
2. 你打開那個網域的網頁，第一次查到的是攻擊者的伺服器，拿到惡意程式碼。
3. 程式碼再對**同一個網域**送請求。這時再查一次 DNS，攻擊者改回 `127.0.0.1`。
4. 瀏覽器認為還是同一個來源，所以允許讀回應，但請求實際上送到你的本機 server。

這時請求的 `Host` 標頭是攻擊者的網域，不是 `127.0.0.1:<app-port>`。所以 server 只要**拒絕 `Host` 不在自己清單裡的請求**，就擋得住。這也是維基百科條目列出的防護之一（頁面只有一句，沒有展開）。

### 修法：兩個便宜的檢查

1. **寫入類請求要求 `Content-Type: application/json`**，不符合就回 415。網頁要送這個類型就一定會先預檢，而 server 不回應預檢，請求就送不出來。自己的用戶端（網頁的 `fetch`、截圖監看程式）都要確認有帶這個標頭。
2. **所有請求檢查 `Host` 是否在允許清單**。以這個專案來說是 `127.0.0.1:<app-port>`、`localhost:<app-port>`，加上 `tailscale serve` 轉進來時的名稱。

不建議為此加帳號密碼：對只有自己裝置連得到的個人服務，是多餘的負擔；上面兩個檢查就補上了瀏覽器這一面的缺口。

### 2026-12-01 實作（〈某個自己的專案〉）

- **實測 `Host`：** 暫時在 server log 印出 `Host`，用手機開一次網頁。`tailscale serve` **原樣轉送**手機的 `Host`，是 `mypc.tailnet-example.ts.net:<serve-port>`（對外名稱加對外埠號，不是 `127.0.0.1:<app-port>`）；本機的截圖監看程式是 `127.0.0.1:<app-port>`。允許清單就是這三個：`127.0.0.1:<app-port>`、`localhost:<app-port>`、`mypc.tailnet-example.ts.net:<serve-port>`，比對前轉小寫。
- **檢查範圍：** `Host` 檢查套用在所有請求（含網頁檔案、HEAD），不符回 403；POST、PUT、DELETE 的 `Content-Type` 要以 `application/json` 開頭（允許後面接 `; charset=utf-8`），不符回 415。PUT、DELETE 本來就一定會預檢，也一起檢查，就不再依賴「server 剛好沒實作 OPTIONS」。
- **呼叫端要先補：** 網頁的 DELETE 原本沒帶 `Content-Type`；Python 的 `urllib.request.Request` 帶了 `data` 卻沒指定類型時，會**自動補上 `application/x-www-form-urlencoded`**，也就是簡單請求允許的類型，server 一開始檢查就會被擋。
- **被拒的請求也要把內容讀掉：** Python 的 `http.server` 回應後就關連線；Windows 上連線裡還有沒讀的資料就關閉時，會送 RST（強制中斷），對方可能只看到「連線被重設」、收不到 403／415。回錯誤前先依 `Content-Length` 把內容讀掉。
- **測試：** 測試的 server 開在隨機埠，`setUp` 把允許清單換成那個埠，另寫一個測試釘住正式清單內容；JS 測試的假 `fetch` 記下 headers，確認每個寫入都有帶。

### 上線順序的坑：常駐程式要先換新版

截圖監看程式是排程啟動的常駐程式，程式碼只在啟動時載入，改了檔案不重啟就還是舊版。如果先讓 server 開始檢查，舊版監看程式送的表單格式會被回 415，它會把這當成「這張圖處理失敗」，三次後把截圖移到 `_處理失敗`。正確順序：

1. 先改呼叫端（監看程式、網頁），確認新版對舊 server 也相容。
2. 重啟常駐的呼叫端，讓它用上新版。
3. 最後才重啟 server 啟用檢查，並用 curl 與手機實際操作驗證。

網頁那一端也有類似的小縫：手機若在新版上線前就離線開著舊頁面，恢復連線後才同步刪除，那筆會因為沒帶標頭被拒。上線後在手機重新整理一次，讓 Service Worker 換成新版即可。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| same-origin policy | 同源政策 | 瀏覽器的規則：網頁只能讀「協定、主機、連接埠都相同」的來源的回應。 |
| CORS | 跨來源資源共享 | server 用回應標頭告訴瀏覽器「允許哪些來源讀我的回應」的機制。 |
| simple request | 簡單請求 | 符合特定方法與 `Content-Type` 的跨來源請求，瀏覽器不預檢、直接送。 |
| preflight | 預檢請求 | 瀏覽器在送真正的請求前，先用 `OPTIONS` 問 server 允不允許。 |
| CSRF | 跨站請求偽造 | 惡意網頁借使用者的瀏覽器，對另一個網站送出使用者不知情的請求。 |
| DNS rebinding | DNS 重新綁定 | 攻擊者中途把自己網域的 DNS 改指向內部位址，讓瀏覽器把內部服務當成同一個來源。 |
| `Host` 標頭 | 主機標頭 | 請求裡寫明「我要找哪個主機名稱」的欄位；server 可以用它拒絕不認得的名稱。 |

## 操作流程

檢查自己寫的本機 server 有沒有這個缺口：

1. 找出所有會寫入資料的路徑，看程式有沒有檢查 `Content-Type`。
2. 用 curl 模擬簡單請求（把埠號和路徑換成自己的）：
   ```bash
   curl -i -X POST -H "Content-Type: text/plain" -d '{"test":1}' http://127.0.0.1:<app-port>/api/items
   ```
   回 2xx 或是因為欄位不對才回 400，都代表 server 有在解析內容，缺口存在；回 415 才是擋住了。（補充，非來源內容：實測時用的是 Python 的 `urllib`，這個 curl 指令是等效寫法，沒有另外跑過。）
3. 模擬假的 `Host`：
   ```bash
   curl -i -H "Host: evil.example" "http://127.0.0.1:<app-port>/api/health"
   ```
   回 200 代表沒有檢查 `Host`。
4. 加上檢查前，**先確認正常流量的 `Host` 實際長什麼樣**。經過 `tailscale serve` 之類的轉送時，`Host` 可能是對外的名稱，也可能被改寫，要印出來看一次再寫允許清單，否則會把自己的手機擋掉。這個專案 2026-12-01 實測：`tailscale serve` 原樣轉送，值是 `mypc.tailnet-example.ts.net:<serve-port>`。
5. 加上檢查後，再跑一次第 2、3 步：`text/plain` 的 POST 要回 415、假的 `Host` 要回 403；正常請求與手機實際操作要照常。〈某個自己的專案〉 2026-12-01 用 curl 驗過這四種情況。

## 圖解

```mermaid
sequenceDiagram
  participant W as 惡意網頁（在你的瀏覽器裡）
  participant B as 瀏覽器
  participant S as 本機 server 127.0.0.1
  W->>B: fetch POST，Content-Type text/plain
  Note over B: 簡單請求，不預檢
  B->>S: POST /api/items
  S-->>B: 200，資料已寫入
  Note over B: 沒有允許標頭，回應不給網頁讀
  W->>B: fetch PUT，Content-Type application/json
  B->>S: OPTIONS 預檢
  S-->>B: 501
  Note over B: 預檢沒過，PUT 不會送出
```

*圖說：* 上半是簡單請求，瀏覽器直接送出，server 已經寫入，網頁只是讀不到回應。下半是需要預檢的請求，server 不回應預檢，真正的請求就不會送出。圖中的狀態碼是 2026-11-17 對 〈某個自己的專案〉 的實測結果。

## 心得與注意事項

- **「只有本機連得到」容易讓人以為不用再想安全**。真正的邊界要把瀏覽器算進去：瀏覽器是一個會替任何網頁送請求的本機程式。
- **碰巧的保護不算保護**：PUT、DELETE 被擋，只是因為 Python 的 `http.server` 沒有實作 `OPTIONS`。要把它變成明確的檢查並寫測試，之後改程式才不會不小心拿掉。
- 實際風險不高（要在這台電腦的瀏覽器打開惡意網頁，對方還要知道埠號和 API 格式），但修法很便宜。
- 允許清單綁死了埠號和 tailnet 名稱：之後改 `tailscale serve` 的埠或換 tailnet，要一起改清單，否則手機會被擋（回 403）。
- 這份筆記的說法有三個層次，重要的事可以點來源查證：MDN 的 CORS 頁面（簡單請求的條件、預檢）是瀏覽器廠商維護的文件；DNS rebinding 只查了維基百科，不是官方規格；「簡單請求會被 server 處理」是實測加上對 MDN 的整理。
- 現代瀏覽器正在逐步限制公開網站對內部網路的請求（補充，非來源內容；各瀏覽器目前做到哪裡沒有查證），不要依賴它，server 自己檢查才可靠。

## 相關筆記

- [離線同步與重試：較新者為準、刪除標記與冪等](../engineering/離線同步與重試-較新者為準-刪除標記與冪等.md)：同一次掃描、同一個 server，講資料同步與檔案讀寫這一面
- [CSP 弱點：缺少標頭與使用不安全關鍵字的差別](CSP-弱點-缺少標頭與使用不安全關鍵字的差別.md)：同樣是瀏覽器端的安全機制，CSP 管網頁能載入什麼，這份講網頁能對別人送什麼
- [Tailscale 設定總覽：電腦與手機](../network/Tailscale-設定總覽-電腦與手機.md)：這個 server 對外的唯一通道 `tailscale serve`
- [n8n 第一次上手：Docker 本機架設與 AI 寫的流程檔除錯](../automation/n8n-第一次上手-Docker-本機架設與-AI-寫的流程檔除錯.md)：本機 n8n 容器也只綁 127.0.0.1，同樣適用這份講的限制

## 更新紀錄

- 2026-11-17：建立（來源：Claude Code（標題未公開），並對照 MDN 與維基百科）
- 2026-12-01：B4 已實作：補上實測到的 `Host` 值、檢查範圍、`urllib` 自動補表單類型、Windows 未讀內容送 RST、上線順序的坑與驗證步驟（來源：Claude Code（標題未公開））
- 2026-12-07：相關筆記加上 n8n 本機架設筆記
