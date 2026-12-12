---
title: Cloudflare Email Routing：用網域設轉寄信箱
category: network
tags: [network, dns, email, cloudflare, mx, 隱私]
created: 2026-12-09
updated: 2026-12-09
sources:
  - type: web
    title: "Route emails（Cloudflare Docs）"
    url: https://developers.cloudflare.com/email-service/get-started/route-emails/
    date: 2026-12-09
  - type: web
    title: "Email Routing addresses（Cloudflare Docs）"
    url: https://developers.cloudflare.com/email-service/configuration/email-routing-addresses/
    date: 2026-12-09
  - type: web
    title: "Limits（Cloudflare Docs）"
    url: https://developers.cloudflare.com/email-service/platform/limits/
    date: 2026-12-09
related:
  - ../deploy/Railway-部署-GitHub-自動部署-Dockerfile-與自訂網域.md
  - ../git/公開-repo-前清掉-commit-裡的個人信箱.md
  - IP-反查網域與-PTR-紀錄查詢.md
---

# Cloudflare Email Routing：用網域設轉寄信箱

> **一句話摘要：** 網域在 Cloudflare 時，可以用 Email Routing 建一個像 `dexter@whotiger.com` 的地址，寄來的信自動轉到自己的 Gmail，網站上就不必公開 Gmail；但它只負責收信轉寄，不能用這個地址寄信。

`#network` `#dns` `#email` `#cloudflare` `#mx`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 官方文件 | Route emails | 2026-12-09 | [Cloudflare Docs](https://developers.cloudflare.com/email-service/get-started/route-emails/) |
| 官方文件 | Email Routing addresses | 2026-12-09 | [Cloudflare Docs](https://developers.cloudflare.com/email-service/configuration/email-routing-addresses/) |
| 官方文件 | Limits | 2026-12-09 | [Cloudflare Docs](https://developers.cloudflare.com/email-service/platform/limits/) |

另有 1 段私人 AI 對話作為來源，未公開。

## 核心觀念

### 為什麼要轉寄信箱

個人網站要放聯絡信箱，但直接放 Gmail 容易被爬去寄垃圾信，也把私人信箱公開了。轉寄信箱是網域底下的一個地址，本身沒有信箱空間，收到的信直接轉到你指定的信箱。地址被濫用時，刪掉規則、換一個地址就好，Gmail 不受影響。

```mermaid
flowchart LR
    A[對方寄信到 dexter@whotiger.com] --> B[DNS 的 MX 紀錄指向 Cloudflare]
    B --> C[Cloudflare 依 Routing Rule 比對地址]
    C --> D[轉寄到已驗證的 Gmail]
```

圖說：寄件端查網域的 MX 紀錄找到 Cloudflare 的收信主機，Cloudflare 依規則把信轉到已驗證的目的地址。

### 會新增的 DNS 紀錄

啟用時 Cloudflare 自動加三類紀錄（官方文件只列種類，下面的值是 `whotiger.com` 實際查到的）：

| 紀錄 | 作用 | 實際值 |
|---|---|---|
| MX | 告訴別人「寄到這個網域的信送去哪台主機」 | `route1`／`route2`／`route3.mx.cloudflare.net` |
| TXT（SPF） | 宣告哪些主機可以代表這個網域送信 | `v=spf1 include:_spf.mx.cloudflare.net ~all` |
| TXT（DKIM） | 轉寄的信加數位簽章，收件端可驗證沒被竄改 | `cf2024-1._domainkey` |

網域原本若已有其他服務的 MX 紀錄，啟用會失敗（錯誤 2008），要照官方「從其他服務搬過來」的步驟處理。設定前可先查：

```powershell
nslookup -type=MX whotiger.com 1.1.1.1
```

## 操作流程

1. Cloudflare 後台：**Compute → Email Service → Email Routing**，點 **Onboard Domain**，選網域，確認 DNS 紀錄後點 **Done**。DNS 通常 5～15 分鐘生效，最久 24 小時。
2. **Destination Addresses** 填要收信的 Gmail，到 Gmail 點 Cloudflare 寄來的 **Verify email address**。沒驗證的目的地址不能用在規則裡。
3. 選網域 → **Routing Rules** → **Create routing rule**：Email pattern 填名稱（例如 `dexter`），Action 選 **Send to an email**，Destination 選已驗證的 Gmail，**Save**。
4. 不要開 **Catch-all**：開了之後寄到任何亂打的地址都會轉進來，垃圾信變多。
5. 用另一個信箱寄信到新地址，確認 Gmail 收得到。

選單名稱：Cloudflare 已把 Email Routing 移到「Email Service」底下，介面改版時找 Email Routing 就對了。

## 實測紀錄（2026-12-09）

`whotiger.com` 原本沒有任何 MX 紀錄，照上面步驟設好 `dexter@whotiger.com` 轉到 Gmail，測試信收得到。之後把這個地址放到個人網站 `https://dexter.whotiger.com/` 的聯絡區塊與首頁「寫信給我」按鈕。

## 心得與注意事項

- **只能收、不能寄**：Email Routing 只做收信轉寄。從 Gmail 直接回信，對方看到的是 Gmail。要用網域地址寄信，得另外用 Worker 回覆或 Cloudflare 的寄信服務（Email Sending），限制較多（官方 Limits 頁）。
- **費用**：讀過的三頁官方文件都沒寫 Email Routing 的價格；這次設定過程沒有要求付費（未查證官方價目）。
- **網頁上同時寫出地址**：`mailto:` 連結在沒設定寄信程式的電腦上點了沒反應，地址要另外以文字寫出來讓人複製。
- **限制**：每個帳號最多 200 個目的地址、每個網域最多 200 條規則（官方 Limits 頁）。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| Email Routing | 信件轉寄 | Cloudflare 的功能，把寄到網域地址的信轉到其他信箱。 |
| MX record | 郵件交換紀錄 | DNS 紀錄，指定收這個網域信件的主機。 |
| SPF | 寄件者政策架構 | TXT 紀錄，列出可以代表網域寄信的主機，降低被冒用。 |
| DKIM | 網域金鑰識別郵件 | 用數位簽章證明信件來自這個網域、內容沒被改過。 |
| catch-all | 全收規則 | 網域下任何地址的信都收進來，容易收到大量垃圾信。 |

## 相關筆記

- [Railway 部署：GitHub 自動部署、Dockerfile 與自訂網域](../deploy/Railway-部署-GitHub-自動部署-Dockerfile-與自訂網域.md)：同一個網域在 Cloudflare 的 DNS 設定
- [公開 repo 前清掉 commit 裡的個人信箱](../git/公開-repo-前清掉-commit-裡的個人信箱.md)：同一次處理中清掉 commit 裡的私人信箱，聯絡方式改用轉寄信箱
- [IP 反查網域與 PTR 紀錄查詢](IP-反查網域與-PTR-紀錄查詢.md)：DNS 紀錄查詢的其他用法

## 更新紀錄

- 2026-12-09：建立（來源：Claude（標題未公開）、Cloudflare Docs）
