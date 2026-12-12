---
title: FastAPI 接綠界付款通知：中文變亂碼導致驗證碼不符
category: python
tags: [fastapi, starlette, ecpay, 綠界, 編碼, utf-8, webhook, 除錯]
created: 2026-12-09
updated: 2026-12-09
sources: []
related:
  - ../deploy/Railway-部署-GitHub-自動部署-Dockerfile-與自訂網域.md
  - pandas-3-字串欄位的缺值變-NaN-not-判斷失效.md
---

# FastAPI 接綠界付款通知：中文變亂碼導致驗證碼不符

> **一句話摘要：** 綠界的付款通知把中文（`RtnMsg` 交易成功）用未經網址編碼的 UTF-8 送來，Starlette 的 `request.form()` 用 Latin-1 解讀成亂碼，CheckMacValue 因此對不上；改成讀原始內容、自己用 UTF-8 解析就好了。

`#fastapi` `#starlette` `#ecpay` `#編碼` `#webhook` `#除錯`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

## 核心觀念

### 綠界付款後的兩條回傳路線

| 路線 | 誰送 | 用途 | demo 的處理 |
|---|---|---|---|
| `OrderResultURL` | 使用者的瀏覽器 | 付款完把人導回結果頁 | 標成「瀏覽器已返回、等伺服器確認」 |
| `ReturnURL` | **綠界的伺服器** | 正式通知付款結果，附 CheckMacValue | 驗證通過才改成 `paid`，要回 `1|OK` |

瀏覽器那條不可信（使用者可以偽造），所以只有伺服器通知驗證通過才算付款成功。

### CheckMacValue 是什麼

綠界和商店之間的**簽章**：把所有欄位依名稱排序、前後加上 HashKey／HashIV、網址編碼後轉小寫，再做 SHA256。收到通知時用同一把金鑰重算一次，相同才相信「真的是綠界送的、內容沒被改」。它和付款時輸入的 OTP（確認卡主本人）是兩回事。**任何一個欄位的值差一個字，結果就完全不同。**

### 這次的根本原因

- 綠界通知裡 `RtnMsg` 的值是「交易成功」，以**未經網址編碼的 UTF-8 原始位元組**放在表單內容中（不是 `%E4%BA%A4…`）。
- Starlette（FastAPI 底層）的 `request.form()` 解析 `application/x-www-form-urlencoded` 時，把未編碼的位元組當 Latin-1 解讀，中文變成 `äº¤æ\x98\x93æ\x88\x90å\x8a\x9f`。
- demo 拿亂碼算驗證碼 → 和綠界的不同 → 回 400 → 訂單永遠停在 `payment_processing`。

### 修法

```python
from urllib.parse import parse_qsl

body = await request.body()
form_data = dict(parse_qsl(body.decode("utf-8", errors="replace"), keep_blank_values=True))
```

- 自己讀原始內容並明確用 UTF-8 解碼；已網址編碼與未編碼的中文都能正確解析。
- `keep_blank_values=True` 一定要加：綠界會送很多空欄位（`StoreID=` 等），它們也參與驗證碼計算，被丟掉一樣會對不上。

## 除錯過程（怎麼找到的）

1. **先確認問題在哪一段**：demo 頁顯示瀏覽器已返回（Browser return: Received），但狀態停在 `payment_processing`；Railway Deploy Logs 篩 `webhooks` 看到綠界的 `POST …/webhooks/ecpay/return` 回 400，確定是通知被擋。
2. **排除金鑰與演算法**：用綠界 QueryTradeInfo（查詢訂單）API 拿到綠界簽好的真實資料，demo 的函式算出的驗證碼一致 → 金鑰、排序、編碼規則都對。
3. **本機模擬卻抓不到**：自己組的測試資料中文是網址編碼過的，框架解析正常；而且「自己簽、自己驗」本來就一定會過，模擬不出和第三方之間的差異。
4. **加診斷紀錄**：驗證失敗時記下所有欄位、雙方驗證碼（遮蔽 Email、不記金鑰），再付一次款，紀錄裡看到 `RtnMsg` 是亂碼。
5. **用實際資料證實**：把 `RtnMsg` 換回「交易成功」重算，等於綠界提供的值；用亂碼算，正好等於 demo 自己算出的錯誤值。本機用舊解析方式處理同樣內容，也重現一模一樣的亂碼。
6. 修正後加測試（未編碼 UTF-8、網址編碼、錯誤驗證碼三種），再付一次款，狀態變成 `paid`、`rtn_msg` 為「交易成功」。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| CheckMacValue | 綠界檢查碼 | 綠界與商店之間用共用金鑰算出的簽章，用來確認通知真偽與內容完整。 |
| ReturnURL | 付款結果通知網址 | 綠界伺服器付款完成後主動 POST 結果的網址，商店要回 `1|OK`。 |
| mojibake | 亂碼 | 文字用 A 編碼存、卻用 B 編碼讀，例如 UTF-8 被當 Latin-1 讀。 |
| Latin-1（ISO-8859-1） | 西歐字元編碼 | 一個位元組對一個字元，任何位元組都「讀得出來」，所以錯讀時不會報錯、只會變亂碼。 |

## 心得與注意事項

- **對外部服務的整合，只測「頁面打得開」不夠**：這個 demo 首頁、建立訂單、付款頁全都正常，問題只在付款後第三方回呼的那一步，要實際走完一次付款才看得到。
- **驗證失敗卻什麼都不記錄，等於沒有線索**：webhook 被拒時至少要記錄欄位與雙方算出的值（敏感欄位遮蔽、不記金鑰），否則只能猜。
- **「自己簽、自己驗」的測試抓不到對方的格式差異**：要拿第三方真實送來的資料（或官方查詢 API 的回應）來比對。
- **Latin-1 錯讀不會拋例外**：任何位元組都能被 Latin-1 解成字元，所以不會當掉，只會默默算錯；和 [pandas 3 缺值變 NaN](pandas-3-字串欄位的缺值變-NaN-not-判斷失效.md) 一樣是「沒當掉但結果錯了」。
- 綠界通知裡的 `RtnMsg` 是中文「交易成功」；使用者瀏覽器返回時（OrderResultURL）demo 記到的則是英文 `Succeeded`（兩者來源不同，這次觀察到的現象）。

## 相關筆記

- [Railway 部署：GitHub 自動部署、Dockerfile 與自訂網域](../deploy/Railway-部署-GitHub-自動部署-Dockerfile-與自訂網域.md)：同一個 demo 先前因 `PUBLIC_BASE_URL` 沒設，回傳網址指向 127.0.0.1
- [pandas 3 字串欄位的缺值變 NaN：not 判斷失效](pandas-3-字串欄位的缺值變-NaN-not-判斷失效.md)：同樣是程式沒當掉、結果卻錯的例子

## 更新紀錄

- 2026-12-09：建立（來源：Claude 對話（標題未公開））
