---
title: Streamlit 改成靜態網站：分享預覽標籤、Caddy 與兩階段建置
category: deploy
tags: [靜態網站, streamlit, caddy, docker, open-graph, csp, railway]
created: 2026-12-09
updated: 2026-12-09
sources:
  - type: web
    title: "The Open Graph protocol"
    url: https://ogp.me/
    date: 2026-12-09
  - type: web
    title: "Caddyfile Concepts（環境變數、named matchers）"
    url: https://caddyserver.com/docs/caddyfile/concepts
    date: 2026-12-09
  - type: web
    title: "Caddy redir / route / handle_errors directives"
    url: https://caddyserver.com/docs/caddyfile/directives
    date: 2026-12-09
  - type: web
    title: "Docker Docs: Multi-stage builds"
    url: https://docs.docker.com/build/building/multi-stage/
    date: 2026-12-09
  - type: web
    title: "Railway Docs: Deployments / Healthchecks / Variables"
    url: https://docs.railway.com/reference/deployments
    date: 2026-12-09
related:
  - Railway-部署-GitHub-自動部署-Dockerfile-與自訂網域.md
  - ../security/CSP-弱點-缺少標頭與使用不安全關鍵字的差別.md
---

# Streamlit 改成靜態網站：分享預覽標籤、Caddy 與兩階段建置

> **一句話摘要：** 個人網站從 Streamlit 改成「Python 建置腳本產生 HTML、Caddy 送靜態檔」，解決分享預覽只顯示「Streamlit」和開啟先白畫面的問題，改版也更自由。

`#靜態網站` `#streamlit` `#caddy` `#docker` `#open-graph` `#csp` `#railway`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | The Open Graph protocol | 2026-12-09 | [ogp.me](https://ogp.me/) |
| 網頁 | Caddyfile 概念與指令 | 2026-12-09 | [Concepts](https://caddyserver.com/docs/caddyfile/concepts)・[Directives](https://caddyserver.com/docs/caddyfile/directives) |
| 網頁 | Docker 多階段建置 | 2026-12-09 | [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/) |
| 網頁 | Railway 部署、健康檢查、環境變數 | 2026-12-09 | [Deployments](https://docs.railway.com/reference/deployments)・[Healthchecks](https://docs.railway.com/guides/healthchecks)・[Variables](https://docs.railway.com/reference/variables)・[Config as Code](https://docs.railway.com/reference/config-as-code)・[Logs](https://docs.railway.com/guides/logs) |

另有 1 段私人 AI 對話作為來源，未公開。

實作在 `C:\Projects\<project>`（commit `ab5e323`）。

## 核心觀念

### 為什麼 Streamlit 不適合當個人網站門面

- **分享預覽抓不到內容**：104、LinkedIn、LINE 產生連結預覽時，只讀網頁**原始碼**的 `<title>` 和 `og:` 標籤，不會執行 JavaScript。Streamlit 的原始碼只有 `<title>Streamlit</title>`，內容是載入後才用 JavaScript 畫出來的，所以預覽永遠是「Streamlit」。用 `curl` 看原始碼就能確認。
- **開啟先白畫面**：每個訪客連進來，伺服器要先跑 Python、再把畫面送到瀏覽器組起來。
- **版面受限、怕升版**：版面是 Streamlit 元件排的，要改樣子只能用 CSS 硬蓋，Streamlit 一改內部結構就可能壞掉。

### 靜態網站產生器的做法：內容與版面分開

- **內容**：`content/site_content.py`（首頁文字）和 `content/notes/*.md`（筆記）。
- **版面**：`scripts/build_site.py`（HTML 樣板）和 `web/style.css`。
- **建置**：腳本把兩者組成一頁頁完整的 HTML，放進 `dist/`。伺服器只負責送檔案，不跑任何程式。
- 以後改版只換版面，內容不動；改字只改內容，版面不動。

### 分享預覽標籤（Open Graph）

每頁 `<head>` 放這幾個標籤，連結預覽就有標題、描述和圖：

```html
<meta name="description" content="嗨，我是 Dexter。這裡放著我做過的作品和一些筆記。">
<meta property="og:title" content="Dexter Chang｜AI 應用與自動化">
<meta property="og:description" content="…">
<meta property="og:image" content="https://dexter.whotiger.com/assets/og-image.png">
<meta property="og:url" content="https://dexter.whotiger.com/">
<meta name="twitter:card" content="summary_large_image">
```

- `og:image` 要寫**完整網址**（含 https），相對路徑抓不到。
- 預覽圖用 1200×630 是常見建議尺寸（未查證各平台官方規格）。這次用 Pillow 從照片產生，腳本是 `scripts/make_share_images.py`。
- 每篇筆記各自一頁、各自有標題和描述，分享單篇文章時預覽才會是那篇的內容。這也是筆記做成獨立頁、不做成同頁展開的原因。
- 平台會快取預覽，改了標籤後舊連結可能還顯示舊內容（補充，非來源內容）。

### 兩階段 Dockerfile（multi-stage build）

```dockerfile
FROM python:3.12-slim AS build
COPY requirements-build.txt ./
RUN pip install --no-cache-dir -r requirements-build.txt
COPY content ./content
COPY scripts/build_site.py ./scripts/build_site.py
COPY web ./web
COPY public ./public
RUN python scripts/build_site.py

FROM caddy:2.10-alpine
ENV PORT=8501
COPY Caddyfile /etc/caddy/Caddyfile
COPY --from=build /app/build/redirects.caddy /etc/caddy/redirects.caddy
COPY --from=build /app/dist /srv
```

- 第一階段用 Python 產生 HTML，第二階段只複製產物 `dist/`，最後的映像檔裡沒有 Python。
- `dist/` 不進 git，每次部署都重新產生，避免「改了內容忘了重新建置」。
- 建置用套件固定版本（`markdown==3.11.4`），記取 [pandas 3 的教訓](../python/pandas-3-字串欄位的缺值變-NaN-not-判斷失效.md)：只寫下限，主版本一升行為可能就變了。

### Caddy 是什麼、為什麼需要它

- **Caddy 是網頁伺服器**：一直開著、聽某個埠號，瀏覽器來要 `/` 就送 `index.html`，來要 `/assets/style.css` 就送 CSS 檔。同類的程式有 nginx、Apache。
- **為什麼需要**：靜態網站產生出來的只是一堆檔案，檔案自己不會回應瀏覽器。Streamlit 版的這個角色由 Streamlit 自己兼任，現在網頁事先產生好了，只需要一個專門送檔案的伺服器。
- **「產生網頁」和「送出網頁」分開**：Python 建置腳本只在部署時跑一次，負責產生網頁；Caddy 一直開著，負責送出網頁。訪客連進來時完全不用跑 Python。
- **選 Caddy 而不是 nginx 的原因**：設定短（整份約 30 行）、`{$PORT}` 直接讀環境變數（nginx 要靠樣板替換），有官方小型 Docker 映像檔。
- **招牌功能是自動申請 HTTPS 憑證**：這裡用不到，因為 Railway 在前面處理 HTTPS，所以關掉 `auto_https`。若搬到沒有前置代理的主機，可以打開讓 Caddy 自己申請憑證（補充，非來源內容）。
- **平常幾乎不用碰**：改文字、加筆記、改樣式都不動 Caddy。只有新增轉址、改資安規則（例如以後要用 JavaScript）、改暫存時間時才改 `Caddyfile`。

請求的路線：

```
瀏覽器 → Railway（HTTPS 憑證）→ 容器裡的 Caddy（聽 PORT）→ /srv 裡的網頁檔
```

### 每次 push 後發生什麼事：Caddy 也一起換新

常見的誤解是「網頁重新產生，Caddy 是另一個一直開著的容器」。實際上 **Caddy 和網頁在同一個容器裡，每次部署整組換新**：

1. push 到 GitHub，Railway 收到通知開始建新版本。
2. Dockerfile 第一階段：在暫時的 Python 環境跑 `build_site.py`，產生網頁與轉址規則。這一階段建完就丟掉，Python 不會留在成品裡。
3. 第二階段：把新網頁、`Caddyfile`、Caddy 程式本身打包成一個新的映像檔。
4. Railway 用新映像檔啟動新容器。新部署變成「Active」後，舊部署收到停止訊號（SIGTERM）並移除。什麼時候算 Active，要看有沒有設健康檢查（見下一節）。

#### 新舊版本怎麼切換（2026-12-09 查證 Railway 官方文件）

| 情況 | 新部署何時算 Active | 切換時會不會中斷 |
|---|---|---|
| **有設健康檢查（Healthcheck Path）** | Railway 反覆打這個網址，收到 2xx 回應才切換；等不到就算部署失敗（預設等 300 秒） | 官方說可保證零停機：新版通過檢查前，舊版繼續服務 |
| **沒設健康檢查** | 容器一啟動就標成 Active | 官方沒有保證零停機；容器啟動到程式真的能回應之間，可能有很短的空檔 |
| 服務有掛磁碟（volume） | — | 官方說即使有健康檢查也會短暫中斷（同一磁碟不能同時給兩個部署用） |

- 兩個可調的環境變數，**預設都是 0**：
  - `RAILWAY_DEPLOYMENT_OVERLAP_SECONDS`：新舊部署同時存在的秒數。
  - `RAILWAY_DEPLOYMENT_DRAINING_SECONDS`：舊部署收到 SIGTERM 後，還有幾秒可以把手上的請求處理完，時間到才被強制結束（SIGKILL）。
- 健康檢查只在部署當下用，**上線後 Railway 不會持續用它監控網站**。
- 健康檢查的請求來自 `healthcheck.railway.app`；有檢查 Host 的程式要允許這個主機名，否則會失敗。
- 這個網站的情況（補充，非來源內容）：Caddy 啟動不到 1 秒、沒有磁碟，就算沒設健康檢查，空檔也非常短。想更穩，可在 Railway 服務設定的 Healthcheck Path 填 `/`（首頁回 200 就算通過），目前是否已設定未確認。
- **設定位置**：Railway 服務的 Settings 裡的 Healthcheck Path 欄位（官方只寫「在服務設定裡輸入健康檢查網址」，沒寫確切區塊名稱）。部署開始時才會讀這個值，所以改完要等下一次部署才生效。
- 也可以寫在 repo 的 `railway.json`：`{"deploy": {"healthcheckPath": "/"}}`，寫在檔案裡的值會蓋過後台設定。但官方已標示這種「Config as Code」寫法為 deprecated，建議用後台設定。
- Caddy 的站台位址寫成 `:{$PORT}`，不限主機名，所以來自 `healthcheck.railway.app` 的檢查請求能正常拿到首頁。
- **實測（2026-12-09 設 `/` 後重新部署）**：Build Logs 顯示 `Path: /`、`Retry window: 5m0s`，接著第 1 次 `Attempt #1 failed with service unavailable`，約 4 秒後 `[1/1] Healthcheck succeeded!`，部署變成 Active。第一次失敗是因為新容器剛啟動、Caddy 還沒開始聽埠號，Railway 會在 5 分鐘內自動重試，這是正常現象，不代表設定有問題。健康檢查的詳細過程寫在 Build Logs；Deploy Logs 也有一行 `replica 1: healthcheck succeeded`。
- **Deploy Logs 出現一堆紅色 error，但其實沒出錯**：Caddy 預設把自己的紀錄寫到 stderr，Railway 會把 stderr 的每一行都標成 error。這次啟動共 13 行，本機 `docker logs` 對照：10 行 info、3 行 warn（`admin endpoint disabled`，以及因為沒開 TLS 而出現的 `HTTP/2 skipped`、`HTTP/3 skipped`），全是預期中的訊息。看紀錄時要讀內容裡的 `level`，不要只看 Railway 的顏色。Railway 官方文件（[Logs](https://docs.railway.com/guides/logs)）寫明：stderr 一律轉成 error 並標紅、stdout 轉成 info；JSON 紀錄裡有 `level` 欄位時，照該欄位上色。官方沒寫 stderr 上的 JSON `level` 能不能蓋過 error，這次實測是不能（13 行 JSON 全被標成 error）。
- **修法**：Dockerfile 的 `CMD` 改成 `["sh", "-c", "exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile 2>&1"]`，把 stderr 也導到 stdout，Railway 就改照 JSON 裡的 `level` 標示，真正的 error 仍是紅色（commit `3b7b568`）。
  - 只在 Caddyfile 全域設定加 `log { output stdout }` 不夠：Caddy 讀到設定前的 6 行啟動訊息還是寫到 stderr。
  - 要加 `exec`：讓 Caddy 取代 sh 成為容器的 1 號程序，換版時 Railway 送的 SIGTERM 才會直接送到 Caddy。

這樣設計的好處：網頁、轉址規則和伺服器設定永遠是同一版，不會出現「網頁是新的、轉址還是舊的」；要退回舊版時，在 Railway 退回一次部署就整組回去。Caddy 版本與設定沒改時，每次重建出來的行為都一樣。

```mermaid
flowchart TD
  A[本機修改後 git push] --> B[Railway 收到 GitHub 通知]
  B --> C[第一階段：Python 跑 build_site.py<br>產生 dist/ 與 redirects.caddy]
  C --> D[第二階段：Caddy 映像檔<br>放入 Caddyfile、轉址規則、dist/]
  D --> E[啟動新容器：Caddy + 新網頁]
  E --> F[新部署 Active 後舊部署收到 SIGTERM 並移除<br>有健康檢查時要先回 2xx]
```

*圖說：* 每次 push 都會重建整個容器；Python 只在第一階段出現，線上跑的只有 Caddy 和網頁檔。

### Caddy 設定重點

```caddyfile
{
	admin off
	auto_https off
}
:{$PORT:8501} {
	root * /srv
	encode zstd gzip
	import /etc/caddy/redirects.caddy
	file_server
	handle_errors 404 {
		rewrite * /404.html
		file_server
	}
}
```

- **`{$PORT:8501}`**：Caddyfile 讀環境變數的寫法，冒號後面是預設值。Railway 用 `PORT` 告訴容器要聽哪個埠，HTTPS 由 Railway 前端處理，所以 Caddy 關掉自動 HTTPS（`auto_https off`）。
- **舊網址轉址**：Streamlit 版的 `/notes?note=<slug>` 要對應到新的 `/notes/<slug>/`。轉址規則由建置腳本依「已發布的筆記」產生，寫成 `route { … }` 區塊：`route` 會照寫的順序比對，先比對帶 `note=` 參數的，最後才比對 `/notes` 本身。draft 筆記沒有規則，會落到最後的 `/notes` → `/#notes`。
- 轉址目標可以帶 `#` 錨點（`/projects` → `/#work`），瀏覽器會跳到首頁的作品區。
- 轉址規則檔放在 `/etc/caddy/`，不放在網站根目錄 `/srv`，訪客就讀不到。

### CSP 會擋行內 style

這次 CSP 設成 `script-src 'none'`、`style-src 'self' https://fonts.googleapis.com`，沒有 `'unsafe-inline'`。所以 HTML 裡的 `style="..."` 屬性也會被瀏覽器忽略，樣式一律寫在 CSS 檔。實作時 404 頁有一個 `style="justify-content:flex-start"`，就是因此改成 class。CSP 本身見[CSP 弱點](../security/CSP-弱點-缺少標頭與使用不安全關鍵字的差別.md)。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| Open Graph（og 標籤） | 分享預覽標籤 | 寫在 `<head>` 的 `og:title`、`og:image` 等標籤，社群平台靠它產生連結預覽。 |
| static site generator | 靜態網站產生器 | 把內容和樣板事先組成 HTML 檔，伺服器只送檔案、不執行程式。 |
| multi-stage build | 多階段建置 | Dockerfile 分好幾個 `FROM`，最後只留需要的產物，映像檔較小。 |
| Caddy | Caddy 網頁伺服器 | 設定簡單的網頁伺服器，這裡用來送靜態檔與處理轉址。 |
| 301 轉址 | 永久轉址 | 告訴瀏覽器與搜尋引擎「這個網址永久搬到新位置」。 |
| Astro | Astro 網站框架 | 熱門的內容型網站框架，支援 Markdown 內容與元件化版面（補充，非來源內容）。 |

## 圖解

```mermaid
flowchart LR
  A[site_content.py<br>notes/*.md] --> B[build_site.py]
  C[web/style.css<br>public/ 圖片] --> B
  B --> D[dist/ 靜態 HTML]
  B --> E[redirects.caddy]
  D --> F[Caddy 容器]
  E --> F
  F --> G[Railway<br>dexter.whotiger.com]
```

*圖說：* 內容和版面在 Docker 第一階段由建置腳本組成 `dist/` 與轉址規則，第二階段交給 Caddy，部署到 Railway。

## 心得與注意事項

- **判斷分享預覽有沒有問題，用 `curl` 看原始碼**，不要看瀏覽器畫面：畫面是 JavaScript 跑完的結果，預覽機器人看不到。
- **靜態網站不會讓以後改版變難，反而更容易**：版面完全自己控制，流行的設計（捲動動畫、卡片特效、作品篩選）都是 HTML/CSS 加少量 JavaScript。要用 JavaScript 時記得放寬 CSP。
- **建置腳本的極限**：目前用 Python 字串拼 HTML，頁面少時夠用。之後要加作品詳細頁、文章分類或分頁時，改用 Astro 這類工具，`.md` 筆記可以直接搬過去（補充，非來源內容）。
- 聯絡表單、留言、後台這類互動功能，靜態網站本身做不到，要另外接服務；這和用不用靜態網站無關，哪種架構都要另外處理。
- 本機用 `docker run -e PORT=9123 -p 9123:9123` 模擬 Railway 指定埠號，轉址與 404 都能在本機測到。
- Docker Desktop 沒開時，`docker` 指令會出現 `failed to connect to the docker API … dockerDesktopLinuxEngine`，先啟動 Docker Desktop 即可。

## 相關筆記

- [Railway 部署：GitHub 自動部署、Dockerfile 與自訂網域](Railway-部署-GitHub-自動部署-Dockerfile-與自訂網域.md)：同一個網站的部署設定
- [CSP 弱點：缺少標頭與使用不安全關鍵字的差別](../security/CSP-弱點-缺少標頭與使用不安全關鍵字的差別.md)：CSP 的基本觀念
- [pandas 3 字串欄位的缺值變 NaN：not 判斷失效](../python/pandas-3-字串欄位的缺值變-NaN-not-判斷失效.md)：套件只寫下限的教訓

## 更新紀錄

- 2026-12-09：建立（來源：Claude 對話（標題未公開））
- 2026-12-09：加入 Caddy 是什麼、為什麼需要、選它的原因，以及每次 push 後整個容器（含 Caddy）一起重建的流程（來源：同一個 Claude 對話）
- 2026-12-09：補上 Railway 新舊部署切換的官方說明（健康檢查、Active 時機、OVERLAP／DRAINING 變數）（來源：Railway 官方文件）
- 2026-12-09：補上 Healthcheck Path 的設定位置與 railway.json 寫法（來源：Railway 官方文件 Healthchecks、Config as Code）
- 2026-12-09：加入 Healthcheck 實測紀錄（第一次 service unavailable、重試後成功）
- 2026-12-09：更正健康檢查結果的位置（Deploy Logs 也有）；補上 Caddy 紀錄在 Railway 被標成 error 的原因
- 2026-12-09：查證 Railway 紀錄等級的官方規則，補上把 Caddy 紀錄導到 stdout 的修法
