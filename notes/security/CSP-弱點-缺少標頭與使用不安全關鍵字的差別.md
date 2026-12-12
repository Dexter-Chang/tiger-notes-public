---
title: CSP 弱點：缺少標頭與使用不安全關鍵字的差別
category: security
tags: [security, csp, http-header, xss, 弱點掃描]
created: 2026-11-17
updated: 2026-12-09
sources: []
related:
  - ../network/IP-反查網域與-PTR-紀錄查詢.md
  - TLS-版本檢測-Windows-上用-curl-與-Nmap.md
  - 本機-server-只綁-127.0.0.1-還不夠-簡單請求與-DNS-rebinding.md
  - ../deploy/Streamlit-改成靜態網站-分享預覽標籤-Caddy-與兩階段建置.md
---

# CSP 弱點：缺少標頭與使用不安全關鍵字的差別

> **一句話摘要：** 「Missing Content-Security-Policy HTTP Header」是**根本沒送 CSP**；「R0279 CSP Uses Unsafe Keyword Value(s)」是**有送 CSP，但裡面寫了 `'unsafe-inline'`、`'unsafe-eval'`** 把防護打開了。兩者同屬 HTTP 安全標頭，但成立條件與修法不同，報告裡要分開寫。

`#security` `#csp` `#http-header` `#xss` `#弱點掃描`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

**AI 引用的資料：** 對話引用了 MDN 等頁面，但分享頁只有按鈕、沒有網址。官方說明可查 MDN 的 CSP 頁：<https://developer.mozilla.org/zh-TW/docs/Web/HTTP/CSP>（Claude 補充）。

## 核心觀念

### 兩種弱點比較

| 比較 | Missing CSP Header | R0279 CSP Uses Unsafe Keyword Value(s) |
|---|---|---|
| CSP 標頭存在嗎 | **不存在** | **存在** |
| 問題 | 伺服器回應沒有 `Content-Security-Policy` | 政策裡允許了不安全的行為 |
| 典型特徵 | Response Headers 找不到 CSP | 出現 `'unsafe-inline'`、`'unsafe-eval'` |
| 影響 | 少了一層防護 | 防護被削弱 |
| 修法 | **新增** CSP | **修改**既有 CSP，拿掉 unsafe 關鍵字、限縮來源 |
| 報告分類 | 安全標頭缺失 | 安全標頭設定不當 |

兩者都會讓 XSS 的風險變高，但**光有這兩項不能證明網站真的有可利用的 XSS**。

### 判讀範例

假設網站回應的標頭是（示範值）：

```http
Content-Security-Policy: default-src 'self' 'unsafe-inline' 'unsafe-eval'
```

| 設定值 | 意思 | 問題 |
|---|---|---|
| `'self'` | 只允許同一個來源 | 本身沒問題，問題在後面兩個關鍵字 |
| `'unsafe-inline'` | 允許頁面內嵌的 `<script>`、`style` | 被注入的內嵌腳本也能執行 |
| `'unsafe-eval'` | 允許 `eval()` 等把字串當程式執行 | 惡意字串可能被執行 |

所以：Missing CSP **不成立**（標頭存在）；R0279 **成立**。

### 修法方向

較嚴格的基本範例：

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self'; object-src 'none'; base-uri 'self'
```

但**不能直接套**：原本用內嵌腳本、第三方 CDN、動態執行程式碼的功能會壞掉。建議順序：

1. 用 **nonce 或 hash** 只放行必要的內嵌腳本，取代 `'unsafe-inline'`。
2. 先用 `Content-Security-Policy-Report-Only` 標頭試跑（只回報、不阻擋），觀察會擋到什麼。
3. 確認沒問題再改成正式的 `Content-Security-Policy`。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| CSP（Content-Security-Policy） | 內容安全政策 | 伺服器用 HTTP 標頭告訴瀏覽器：哪些來源的腳本、樣式、圖片可以載入或執行。 |
| XSS（Cross-Site Scripting） | 跨網站指令碼攻擊 | 攻擊者把惡意腳本注入網頁，在其他使用者的瀏覽器執行。 |
| `'unsafe-inline'` | 允許內嵌 | CSP 關鍵字，允許頁面中直接寫的腳本與樣式。 |
| `'unsafe-eval'` | 允許 eval | CSP 關鍵字，允許 `eval()`、`new Function()` 等把字串當程式。 |
| nonce | 一次性隨機值 | 每次回應產生的隨機字串，只有帶相同 nonce 的內嵌腳本可以執行。 |
| Report-Only | 僅回報模式 | `Content-Security-Policy-Report-Only` 標頭，違規只記錄不阻擋，用來試新政策。 |

## 操作流程

在 PowerShell 看網站有沒有送 CSP（補充，非來源內容）：

```powershell
curl.exe -sI https://www.example.com/ | Select-String -Pattern "content-security-policy"
```

沒有輸出 → 可能屬於 Missing CSP；有輸出且含 `unsafe-inline`／`unsafe-eval` → 屬於 R0279。

## 心得與注意事項

- 不要因為都跟 CSP 有關就合併成一項；兩者可放在同一個「HTTP Security Headers」大類下，但弱點名稱與修法要分開寫。
- 掃描截圖只代表**截圖當時**的設定，正式報告要重新抓一次。
- `R0279` 是掃描工具給的規則編號，看起來像 Invicti（前身 Netsparker）的編號格式（未查證）。
- 這份是 ChatGPT 的說明，CSP 的基本概念與 MDN 一致；重要判斷可點 MDN 連結查證。

## 相關筆記

- [本機 server 只綁 127.0.0.1 還不夠：瀏覽器簡單請求與 DNS rebinding](本機-server-只綁-127.0.0.1-還不夠-簡單請求與-DNS-rebinding.md)：同樣是瀏覽器端的安全機制，這份講網頁能對本機服務送出什麼請求
- [IP 反查網域與 PTR 紀錄查詢](../network/IP-反查網域與-PTR-紀錄查詢.md)：用 IP 找對應網域的方法
- [TLS 版本檢測：Windows 上用 curl 與 Nmap 確認網站仍啟用舊版 TLS](TLS-版本檢測-Windows-上用-curl-與-Nmap.md)：TLS 舊版協定與加密套件的檢查方法
- [Streamlit 改成靜態網站：分享預覽標籤、Caddy 與兩階段建置](../deploy/Streamlit-改成靜態網站-分享預覽標籤-Caddy-與兩階段建置.md)：CSP 擋行內 style 的實例

## 更新紀錄

- 2026-11-17：建立（來源：ChatGPT 對話（標題未公開）前半段）
- 2026-12-09：加入相關筆記「Streamlit 改成靜態網站：分享預覽標籤、Caddy 與兩階段建置」
