---
title: Railway 部署：GitHub 自動部署、Dockerfile 與自訂網域
category: deploy
tags: [railway, 部署, cloudflare, dns, https, ci-cd]
created: 2026-12-09
updated: 2026-12-09
sources:
  - type: web
    title: "Railway Pricing"
    url: https://railway.com/pricing
    date: 2026-12-09
  - type: web
    title: "Railway Docs: GitHub Autodeploys"
    url: https://docs.railway.com/deployments/github-autodeploys
    date: 2026-12-09
  - type: web
    title: "Railway Docs: Working with Domains"
    url: https://docs.railway.com/networking/domains/working-with-domains
    date: 2026-12-09
  - type: web
    title: "Railway Docs: Dockerfiles"
    url: https://docs.railway.com/guides/dockerfiles
    date: 2026-12-09
  - type: web
    title: "Railway Docs: SSL Troubleshooting"
    url: https://docs.railway.com/networking/troubleshooting/ssl
    date: 2026-12-09
  - type: web
    title: "Railway Docs: Public Networking Specs and Limits"
    url: https://docs.railway.com/networking/public-networking/specs-and-limits
    date: 2026-12-09
  - type: web
    title: "Cloudflare Docs: Full setup / DNSSEC / Proxy status"
    url: https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/
    date: 2026-12-09
related:
  - ../network/Cloudflare-Email-Routing-用網域設轉寄信箱.md
  - ../network/IP-反查網域與-PTR-紀錄查詢.md
  - ../security/TLS-版本檢測-Windows-上用-curl-與-Nmap.md
  - ../python/pandas-3-字串欄位的缺值變-NaN-not-判斷失效.md
  - Streamlit-改成靜態網站-分享預覽標籤-Caddy-與兩階段建置.md
  - ../python/FastAPI-接綠界付款通知-中文變亂碼導致驗證碼不符.md
---

# Railway 部署：GitHub 自動部署、Dockerfile 與自訂網域

> **一句話摘要：** Railway 連上 GitHub repo 後，push 就自動用根目錄的 Dockerfile 建置部署；自訂網域要在 DNS 加 CNAME＋TXT，等 Railway 簽發 Let's Encrypt 憑證（通常一小時內，最長 72 小時）才算完成。

`#railway` `#部署` `#cloudflare` `#dns` `#https` `#ci-cd`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁（官方） | Railway 價目表 | 2026-12-09 | [原始網址](https://railway.com/pricing) |
| 網頁（官方） | Railway：GitHub 自動部署 | 2026-12-09 | [原始網址](https://docs.railway.com/deployments/github-autodeploys) |
| 網頁（官方） | Railway：網域設定 | 2026-12-09 | [原始網址](https://docs.railway.com/networking/domains/working-with-domains) |
| 網頁（官方） | Railway：Dockerfile | 2026-12-09 | [原始網址](https://docs.railway.com/guides/dockerfiles) |
| 網頁（官方） | Railway：SSL 故障排除 | 2026-12-09 | [原始網址](https://docs.railway.com/networking/troubleshooting/ssl) |
| 網頁（官方） | Railway：Public Networking 規格與限制 | 2026-12-09 | [原始網址](https://docs.railway.com/networking/public-networking/specs-and-limits) |
| 網頁（官方） | Cloudflare：Full setup、[DNSSEC](https://developers.cloudflare.com/dns/dnssec/)、[DNSSEC 狀態](https://developers.cloudflare.com/dns/dnssec/dnssec-states/)、[Proxy 狀態](https://developers.cloudflare.com/dns/proxy-status/) | 2026-12-09 | [原始網址](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/) |
| 網頁（官方） | 網易資訊服務條款（第 6 節 13、14 項） | 2026-12-09 | （網址略） |

另有 2 段私人 AI 對話作為來源，未公開。

> 圖片出處：使用者自己的螢幕截圖（SSL Labs 檢測頁、Railway 後台）。

## 核心觀念

### 方案與費用（2026-12-09 官方價目表）

| 方案 | 費用 | 用量額度 | 會不會休眠 | 每個服務的自訂網域 |
|---|---|---|---|---|
| Trial（試用） | 一次性 5 美元額度 | 30 天內用完為止 | — | 1 |
| Free | 0 | 每月 5 美元用量 | 沒有對外流量 5～10 分鐘後休眠 | **0** |
| Hobby | 每月 5 美元 | 含每月 5 美元用量 | 常駐（always-on） | 2 |
| Pro | — | — | 常駐 | 20 |

- 只有升級到 Hobby 或 Pro 才需要綁卡。
- **Free 方案不能用自訂網域**：試用期結束若要繼續用 `whotiger.com` 子網域，就要升 Hobby。
- 休眠的判斷是「沒有對外（outbound）流量」，不是單純沒人看。

### 專案（Project）與服務（Service）

- **Project** 是管理用的容器；**Service** 才是實際建置、執行程式、綁網域的單位。
- 例：`personal-homepage` 是一個 Service，部署在某個 Project 的 production 環境裡。同一個 Project 可以放多個 Service（各個 demo），彼此獨立部署。

### GitHub 自動部署（CD）與 Wait for CI

- 連上 GitHub repo 後，**push 到指定分支就會自動部署**，這是 CD（持續部署），不需要任何金鑰或 token。
- **CI 和 CD 的差別**：CI（持續整合）是每次 push 自動跑測試；CD 是自動把程式部署上線。Railway 預設只做 CD，不會先跑你的測試。
- 想要「測試通過才部署」：在 repo 加 GitHub Actions workflow，並在 Railway 開 **Wait for CI**。
  - workflow 必須是 `on: push:`（含要部署的分支），Railway 才等得到。
  - workflow 失敗就不部署；超過兩小時還沒跑完，這次部署也會被略過。
- 授權方式（實際操作）：第一次部署時安裝 Railway GitHub App，選 **Only select repositories**，只勾要部署的 repo。之後要加 repo，到 GitHub **Settings → Applications → Installed GitHub Apps → Railway → Configure** 勾選（GitHub 介面路徑，未查證官方文件）。

### Dockerfile 與連接埠

- repo 根目錄有名為 `Dockerfile`（大寫 D、名稱要完全相同）的檔案，Railway 就自動用它建置。
- 放在其他位置時，設環境變數 `RAILWAY_DOCKERFILE_PATH` 指定路徑。
- **Generate Domain** 會產生 `*.up.railway.app` 網址。程式只聽一個連接埠時，Railway 自動偵測並設成目標連接埠；聽多個連接埠時要自己選，之後也能改。
- 本次 `personal-homepage` 的 Dockerfile 用 `${PORT}` 啟動，Railway 顯示目標連接埠 8080。

### 自訂網域：CNAME＋TXT

1. Railway 服務 → Settings → Networking → **Custom Domain**，輸入 `dexter.whotiger.com`。
2. Railway 顯示要加的兩筆 DNS 紀錄，**名稱與值都照後台顯示的填**：
   - CNAME：名稱 `dexter`，值是 Railway 給的 `xxxx.up.railway.app`。
   - TXT：本次後台顯示名稱 `_railway-verify.dexter`，值以 `railway-verify=` 開頭（驗證網域所有權；官方文件只寫「照後台顯示」，沒有寫出固定名稱）。
3. 等 Railway 驗證通過、簽發憑證。
- Railway 預設網址和自訂網域可以同時存在，指向同一個服務、同一個連接埠（本次實際如此）；預設網址留著，自訂網域出問題時可用來確認服務本身是否正常。

### 網域註冊商沒有 DNS 管理：交給 Cloudflare

- `whotiger.com` 在網易資訊註冊。網易資訊服務條款寫明：**只買網域的客戶沒有免費 DNS 代管，要自行代管到 Cloudflare 等 DNS 平台**。
- 分工：

| 事項 | 在哪裡做 |
|---|---|
| 網域註冊、續約、NameServer | 網易資訊（註冊商） |
| CNAME、TXT、A、MX 等 DNS 紀錄 | Cloudflare（免費 DNS 代管） |
| 部署、自訂網域、HTTPS 憑證 | Railway |

- Cloudflare 加入既有網域（Free 方案只能用 Full setup）：
  1. 新增網域 → 選「連接現有網域」（不是購買或轉移），輸入根網域 `whotiger.com`（不加 `https://`、不加子網域）。
  2. 方案選 Free。快速掃描既有紀錄（本次掃到 0 筆，因為原本就沒有 DNS 代管）。
  3. 新增 Railway 要求的 CNAME 與 TXT。
  4. 取得 Cloudflare 分配的兩組 NameServer（例如 `xxx.ns.cloudflare.com`）。
  5. 到註冊商**整組換掉**原本的 NameServer（本次是把 4 組 `ns*.dns.why3s.com` 換成 Cloudflare 的 2 組，其餘留空），再回 Cloudflare 按「我已更新我的名稱伺服器」。
  6. 官方寫註冊商更新最多等 24 小時，網域顯示 Active 後才生效。
- 之後新增其他子網域，只要在 Railway 加 Custom Domain、在 Cloudflare 加對應的 CNAME（和 TXT），不必再動註冊商。
- **Proxy 狀態**：灰色雲朵（DNS only）＝Cloudflare 只回答 DNS，流量直接到 Railway；橘色雲朵（Proxied）＝流量經過 Cloudflare。Railway 也支援 Proxied，但 Cloudflare 的 SSL/TLS 要設 **Full**（Full (Strict) 不行）。本次用 DNS only，排查較單純。

### 改用 Cloudflare Proxy（橘色雲朵）的設定

1. **先改加密模式**：Cloudflare → `whotiger.com` → **SSL/TLS → Overview**。新網域預設是「Automatic SSL/TLS」，改成自訂（Custom SSL/TLS）後選 **Full**。這是整個網域共用的設定，所有子網域一起套用；只想改單一子網域要用 Configuration Rules。
2. **再開 Proxy**：**DNS → Records** → 該子網域的 CNAME → Edit → Proxy status 改成 Proxied（橘色）→ Save。TXT 驗證紀錄一律是 DNS only，不用動。
3. **確認**：Railway 的自訂網域顯示「Cloudflare proxy detected」；`curl.exe -Iv` 看到的憑證改由 Cloudflare 簽發。
4. **還原**：把雲朵切回灰色即可。

注意事項（官方文件）：

- 為什麼是 Full 不是 Full (Strict)：開 Proxy 後 Railway 不一定能簽自己的憑證，Cloudflare 到 Railway 這段用的是 `*.up.railway.app` 憑證，名稱對不上，嚴格驗證會失敗。代價是 Full 不驗證來源端憑證。
- 不要用 Flexible：Cloudflare 到 Railway 會變成不加密的 HTTP。
- Universal SSL 只涵蓋第一層子網域（`dexter.whotiger.com` 可以，`api.demo.whotiger.com` 不行），更深的要買 Advanced Certificate Manager，否則必須維持 DNS only。
- WebSocket（Streamlit 靠它）所有方案都支援，但連線閒置太久會被 Cloudflare 關掉，要實際測試。
- 對作品集網站好處有限：Railway 的 IP 本來就是共用的，Streamlit 頁面也幾乎不能快取；主要好處是 Cloudflare 的防護與流量統計。

### HTTPS 憑證：為什麼會出現 SEC_E_WRONG_PRINCIPAL

- Railway 用 Let's Encrypt 免費憑證：DNS 正確後通常一小時內簽發，**最長可能 72 小時**；有效 90 天，剩 30 天時自動續期。重新部署、改程式都不用重新申請。
- 憑證還沒簽好時，Railway 會先送出自己的 `*.up.railway.app` 憑證，網址和憑證名稱對不上：
  - PowerShell 的 `curl.exe -Iv https://dexter.whotiger.com` 出現 `SEC_E_WRONG_PRINCIPAL (0x80090322)`（目標主體名稱不正確）、`curl: (60)`。
  - SSL Labs 顯示 **Certificate name mismatch**，憑證只涵蓋 `*.up.railway.app`。
  - 官方說明：自訂網域拿到 `*.up.railway.app` 憑證，就表示該網域的憑證還沒簽發。
- **處理方式是等，不要反覆刪除再加回網域**：Let's Encrypt 限制同一網域每週最多 5 張重複憑證，超過會被擋 7 天。
- 本次時間線：約 01:56 換完 NameServer，Railway 後台顯示「Validating domain ownership」約 3 小時，04:52 前後變成綠色勾勾、憑證有效（在官方的 72 小時內）。
- **自己的瀏覽器沒警告，不代表別人也沒有**：用外部工具（SSL Labs，記得按 Clear cache）或不加 `-k` 的 `curl` 驗證。

## 圖解

*（截圖未公開：SSL Labs 顯示 Certificate name mismatch）*

*圖說：* 憑證簽發前用 SSL Labs 檢測 `dexter.whotiger.com`，結果是 Certificate name mismatch：伺服器送出的憑證只涵蓋 `*.up.railway.app` 與 `up.railway.app`，不含自訂網域。這和 `curl` 的 `SEC_E_WRONG_PRINCIPAL` 是同一件事。

![Railway 後台自訂網域出現綠色勾勾](../../assets/Railway-部署-GitHub-自動部署-Dockerfile-與自訂網域/02-railway-自訂網域驗證完成.webp)

*圖說：* 憑證簽發完成後，Railway 服務的 Public networking 區塊：上面是 Railway 預設網址，下面 `dexter.whotiger.com` 左邊出現綠色勾勾，兩個都指向 Port 8080。下方三個按鈕是 Generate Domain、Custom Domain、TCP Proxy。

```mermaid
flowchart LR
  U[訪客瀏覽器] -->|查 dexter.whotiger.com| CF[Cloudflare DNS<br/>CNAME → xxxx.up.railway.app]
  REG[網易資訊<br/>NameServer 指向 Cloudflare] -.委派.-> CF
  U -->|HTTPS| RW[Railway<br/>Let's Encrypt 憑證]
  RW --> S[personal-homepage 服務<br/>Port 8080]
  GH[GitHub repo] -->|push 自動部署| RW
```

*圖說：* 整體架構。註冊商只負責把 DNS 委派給 Cloudflare；Cloudflare 回答 CNAME，讓瀏覽器連到 Railway；Railway 用自己簽發的憑證提供 HTTPS，並在 GitHub push 時自動重新部署（DNS only 模式，流量不經過 Cloudflare）。

```mermaid
sequenceDiagram
  participant Me as 我
  participant RW as Railway
  participant CF as Cloudflare
  participant REG as 網易資訊
  Me->>RW: 加 Custom Domain
  RW-->>Me: 要加的 CNAME 與 TXT
  Me->>CF: 加網域、加 CNAME＋TXT
  CF-->>Me: 兩組 NameServer
  Me->>REG: 換成 Cloudflare NameServer
  CF->>CF: 偵測到 NS 生效 → Active
  RW->>CF: 查 CNAME／TXT 驗證所有權
  RW->>RW: 簽發 Let's Encrypt 憑證（1～72 小時）
```

*圖說：* 第一次設定自訂網域的順序。之後再加子網域，只需要 Railway 與 Cloudflare 兩步，不用再碰註冊商。

## 排查工具（補充，非來源內容的部分已標註）

- 查 NameServer：`nslookup -type=NS whotiger.com 8.8.8.8`（直接指定外部 DNS）。本機開了 Tailscale MagicDNS 時，不指定伺服器的查詢可能回 SERVFAIL，不代表網域有問題。
- 用 Google Public DNS 的 JSON API 一次查多種紀錄（`Status` 0 是成功、2 是 SERVFAIL；`AD` 表示是否通過 DNSSEC 驗證；加 `cd=1` 可略過 DNSSEC 驗證）：

  ```powershell
  function Check-DNS($name, $type) {
      $r = Invoke-RestMethod "https://dns.google/resolve?name=$name&type=$type"
      $r | Select-Object Status, AD
      $r.Answer | Format-Table name, type, TTL, data -AutoSize
  }
  Check-DNS "whotiger.com" "NS"
  Check-DNS "whotiger.com" "DS"
  Check-DNS "whotiger.com" "CAA"
  Check-DNS "dexter.whotiger.com" "CNAME"
  ```

  （`https://dns.google/resolve` 這個網址官方 JSON API 頁未直接寫出，未查證；`Status` 3 = NXDOMAIN 也未在該頁查到，屬 DNS 標準代碼。）
- `Resolve-DnsName whotiger.com -Type NS -Server 8.8.8.8 -DnssecCd`：`-DnssecCd` 是「關閉 DNSSEC 檢查」位元，可用來判斷失敗是不是 DNSSEC 造成的。
- CAA 紀錄可以限制哪些憑證機構能簽發；本次查詢沒有 CAA，所以不會擋 Let's Encrypt。
- HTTPS 驗收：`curl.exe -Iv https://dexter.whotiger.com`（不要加 `-k`，否則會略過憑證驗證），或 [SSL Labs](https://www.ssllabs.com/ssltest/)。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| CD（Continuous Deployment） | 持續部署 | 程式 push 後自動部署上線；Railway 連 GitHub 就是這種。 |
| CI（Continuous Integration） | 持續整合 | 每次 push 自動跑測試，例如 GitHub Actions。 |
| Wait for CI | 等待 CI | Railway 選項：GitHub Actions 通過後才部署。 |
| Service（Railway） | 服務 | Railway 實際建置、執行、綁網域的單位，放在 Project 底下。 |
| Custom Domain | 自訂網域 | 把自己的網域（如 `dexter.whotiger.com`）綁到服務上。 |
| NameServer（NS） | 名稱伺服器 | 決定一個網域的 DNS 由誰回答；在註冊商設定。 |
| 註冊商（registrar） | 網域註冊商 | 買網域、續約的地方，例如網易資訊。 |
| DNS only／Proxied | 僅 DNS／代理 | Cloudflare 的灰色／橘色雲朵；前者流量直連來源，後者經過 Cloudflare。 |
| DNSSEC | DNS 安全擴充 | 用數位簽章驗證 DNS 回應沒被竄改；換 NameServer 前要先關掉舊的。 |
| DS record（Delegation Signer） | 委派簽署紀錄 | 放在註冊商的 DNSSEC 紀錄；沒加時 Cloudflare 的 DNSSEC 會停在 Pending。 |
| CAA record | 憑證機構授權紀錄 | 指定哪些憑證機構可以為這個網域簽發憑證。 |
| Let's Encrypt | 免費憑證機構 | 免費、自動化的 HTTPS 憑證機構，憑證有效 90 天。 |
| SEC_E_WRONG_PRINCIPAL | 目標主體名稱不正確 | Windows（Schannel）在憑證名稱和網址不符時的錯誤代碼。 |
| apex domain（根網域） | 根網域 | 不含子網域的網域本身，例如 `whotiger.com`；DNS 介面常用 `@` 表示。 |

## 心得與注意事項

- **`.gitignore` 排除的資料夾，雲端部署就不存在**：檔案自動化 demo 的 `input/` 在 `.gitignore` 裡，本機正常，Railway 從 GitHub 建置後一開就 `FileNotFoundError: '/app/input'`。範例資料要放在有被 git 追蹤的資料夾（後來改讀 `samples/`）。部署前可用 `git archive` 只拿已 commit 的檔案在本機 Docker 測一次，提早發現這類問題。
- **程式的「公開網址」預設值是本機，上線前要用環境變數改掉**：API 串接 demo 用 `PUBLIC_BASE_URL` 組出要交給綠界的三個網址（`ReturnURL` 伺服器通知、`OrderResultURL` 與 `ClientBackURL` 瀏覽器導回），沒設時預設 `http://127.0.0.1:8000`。部署到 Railway 後頁面看起來都正常，但付完款綠界連不到 `127.0.0.1`（那是綠界自己的機器），訂單永遠不會變成已付款，使用者也會被導到打不開的頁面。在 Railway 的 Variables 加 `PUBLIC_BASE_URL=https://api-integration-workflow-demo.whotiger.com` 就好，不用改程式。檢查方法：打開送給金流的轉址頁原始碼，看 `ReturnURL` 等欄位是不是正式網址。
  - 程式自己收到請求時其實知道網域（Host 標頭），但通知網址是交給**第三方**之後才用的，而且背後有代理時 Host 不一定可信，所以這類網址通常明確設定，不從請求推算（補充，非來源內容）。
  - 部署後只測「頁面打得開」不夠，要走完一次和外部服務來回的流程。
- **Railway 只做 CD**：沒有 CI 時，測試失敗也照樣上線。這次 demo 有 2 個測試一直失敗，後來證實是真的錯誤（見 [pandas 3 缺值筆記](../python/pandas-3-字串欄位的缺值變-NaN-not-判斷失效.md)）。
- **每個子網域都要各自驗證、簽發一次憑證**，但只有第一次要等；之後重新部署不影響。萬用字元網域（`*.whotiger.com`）和同層的子網域如果重疊，必須屬於同一個 Service，所以不能用一個萬用字元網域分給多個獨立 demo（要另外架 Gateway 分流，作品集規模不值得）。
- **DNSSEC 不是不要，而是換 NameServer 時要先關舊的**：註冊商還留著舊 DS 紀錄時，換 NS 後會解析失敗（SERVFAIL）。遷移完成後，可在 Cloudflare 開 DNSSEC、把 DS 紀錄交給註冊商設定。網易資訊後台沒看到 DS 設定入口，是否支援要問客服（未確認）。只在 Cloudflare 開、註冊商沒加 DS 時，狀態停在 Pending，不影響連線。
- **Cloudflare 的三個警告（缺 MX、www、根網域紀錄）不是錯誤**：只是提醒還沒設定網域信箱、`www` 子網域與根網域網站，沒有需要就不用加。
- **AI 說法更正**：
  - ChatGPT 說自訂網域「初期建議用 DNS only」是為了好排查；Railway 官方其實支援 Cloudflare Proxied，條件是 SSL/TLS 設 Full。
  - ChatGPT 說 Cloudflare Email Routing「不是寄信服務」：Email Routing 本身確實只轉寄，但 Cloudflare 現在另有 Email Sending（Beta），Free 方案只能寄給已驗證的地址。
  - ChatGPT 說 Cloudflare 免費方案支援 DNSSEC：官方 DNSSEC 頁沒寫方案限制（未查證）。
- ChatGPT 對話中自稱「直接查詢 Railway 管理端」的狀態代碼（如 `CERTIFICATE_STATUS_TYPE_VALIDATING_OWNERSHIP`）來自它的連接器，未另外查證。

## 原文對照

> "within an hour, though it can take up to 72 hours"
> 憑證通常一小時內簽發，但可能長達 72 小時。（Railway SSL 故障排除）

> "Avoid repeatedly deleting and re-adding your domain."
> 不要反覆刪除再加回網域。（Railway SSL 故障排除）

> "Changing nameservers while DNSSEC is active can cause your domain to become unreachable."
> DNSSEC 啟用中就更換 NameServer，可能讓網域無法連線。（Cloudflare Full setup）

## 相關筆記

- [pandas 3 字串欄位的缺值變 NaN：not 判斷失效](../python/pandas-3-字串欄位的缺值變-NaN-not-判斷失效.md)：部署後發現的 demo 測試錯誤
- [TLS 版本檢測：Windows 上用 curl 與 Nmap 確認網站仍啟用舊版 TLS](../security/TLS-版本檢測-Windows-上用-curl-與-Nmap.md)：同樣用 Windows `curl.exe`（Schannel）檢查 HTTPS
- [IP 反查網域與 PTR 紀錄查詢](../network/IP-反查網域與-PTR-紀錄查詢.md)：DNS 紀錄類型與查詢方式
- [Streamlit 改成靜態網站：分享預覽標籤、Caddy 與兩階段建置](Streamlit-改成靜態網站-分享預覽標籤-Caddy-與兩階段建置.md)：同一個網站改成靜態網站與 Caddy
- [FastAPI 接綠界付款通知：中文變亂碼導致驗證碼不符](../python/FastAPI-接綠界付款通知-中文變亂碼導致驗證碼不符.md)：同一個 demo 付款通知驗證失敗的除錯
- [Cloudflare Email Routing：用網域設轉寄信箱](../network/Cloudflare-Email-Routing-用網域設轉寄信箱.md)：同一個網域在 Cloudflare 設轉寄信箱

## 更新紀錄

- 2026-12-09：建立（來源：Railway、Cloudflare 官方文件，ChatGPT 對話（標題未公開），Claude 對話（標題未公開））
- 2026-12-09：補充改用 Cloudflare Proxy 的設定步驟與注意事項（來源：Railway、Cloudflare 官方文件）
- 2026-12-09：加入相關筆記「Streamlit 改成靜態網站：分享預覽標籤、Caddy 與兩階段建置」
- 2026-12-09：加入 API demo 沒設 PUBLIC_BASE_URL、金流回傳網址指向 127.0.0.1 的踩坑（來源：Claude 對話（標題未公開））
- 2026-12-09：加入相關筆記「FastAPI 接綠界付款通知：中文變亂碼導致驗證碼不符」
- 2026-12-09：加入相關筆記「Cloudflare Email Routing：用網域設轉寄信箱」
