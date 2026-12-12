---
title: Android 私人 DNS 與 Tailscale DNS 的查詢路徑
category: network
tags: [network, dns, tailscale, android, magicdns]
created: 2026-10-28
updated: 2026-10-28
sources: []
related:
  - Tailscale-設定總覽-電腦與手機.md
  - 手機自動上傳失敗排查-Tailscale-在背景被停掉.md
  - ../mcp/MCP-基礎-Server-用戶端與-Connector.md
  - ../claude/Claude-Code-Remote-Control-從外面用家裡電腦.md
  - IP-反查網域與-PTR-紀錄查詢.md
---

# Android 私人 DNS 與 Tailscale DNS 的查詢路徑

> **一句話摘要：** 手機開了 Tailscale DNS 後，所有查詢都交給手機上的 Tailscale App（`100.100.100.100`）；「私人 DNS」如果指定主機名稱（例如 `dns.google`），會繞過它而且失敗不退回，整支手機就斷網。改成「自動」，再到 Tailscale 後台設定加密的上游 DNS，兩邊都能顧到。

`#network` `#dns` `#tailscale` `#android` `#magicdns`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

> 圖片出處：使用者自己的 Android 手機 截圖。

## 核心觀念

### 發生了什麼事

- 電腦用 `tailscale serve` 提供 `https://mypc.tailnet-example.ts.net:<serve-port>/`，手機打開出現 `DNS_PROBE_FINISHED_NXDOMAIN`（查不到這個名稱）。
- 手機的 Tailscale App 一直沒開「Use Tailscale DNS」，因為以前一開，LINE 等一般網路就壞掉。
- 真正原因：手機的**私人 DNS 指定為 `dns.google`**，狀態顯示「無法連線」。它跟 Tailscale DNS 互斥。

### 開了 Tailscale DNS 之後，手機的查詢路徑

Tailscale 開著時，Android 把 Tailscale 的 VPN 當成預設網路，Tailscale 會告訴系統：「這個網路的 DNS 伺服器是 `100.100.100.100`。」

1. App（LINE、Chrome）呼叫系統查詢。
2. Android 系統的 DNS 模組依照「私人 DNS」的模式，決定要送給誰（見下一節）。
3. 送往 `100.100.100.100` 的封包，因為在 Tailscale 的路由範圍內，會進入 VPN 虛擬網卡。
4. **手機上的 Tailscale App 在本機就把它攔下**，封包不會離開手機。`100.100.100.100` 不是外面的伺服器，是 Tailscale App 自己在回答。
5. Tailscale App 分兩種情況處理：
   - `*.tailnet-example.ts.net`（tailnet 裡的裝置名稱）：用自己的裝置清單直接回答，例如 `mypc` 回答 `100.64.0.10`。
   - 其他網址：轉給**上游 DNS**，經過手機底層的 5G 或 Wi-Fi 直接送出，不經過 tailnet（沒有使用 exit node 時）。
     - 後台沒設 Global nameservers：改用手機底層網路的 DNS（電信商或路由器），用明文 UDP 送出。Tailscale 在 Android 上取得底層 DNS 不太穩。
     - 後台設了 Google 或 Cloudflare：Tailscale 會自動改用 **DNS-over-HTTPS**，查詢是加密的。

### 私人 DNS 的三種模式

| 模式 | Android 把查詢送給誰 | 跟 Tailscale DNS 一起用 |
|---|---|---|
| 停用 | `100.100.100.100` 的 53 埠（明文） | 正常 |
| 自動（建議） | 先試 `100.100.100.100` 的 853 埠（加密 DNS，DoT）。Tailscale 不提供這個服務，試失敗後改用 53 埠 | 正常，結果跟停用一樣 |
| 指定主機名稱（例如 `dns.google`） | **完全繞過** `100.100.100.100`，所有查詢都用加密方式直接送到指定的伺服器，失敗也不准退回 | **不行** |

重點：「自動」模式試加密時，對象是 **VPN 提供的 DNS（`100.100.100.100`）**，不是 Google。

### 為什麼指定 `dns.google` 會讓 LINE 不能用

- 這個模式要先查出 `dns.google` 的 IP，並驗證連得上。開了 Tailscale DNS 後，這一步要透過 `100.100.100.100`；當時 tailnet 沒設上游，在 Android 上取得底層 DNS 又不穩，所以驗證失敗，畫面就顯示「無法連線」。
  （這是依 Android 運作方式推斷的原因，沒有逐步驗證。）
- 嚴格模式失敗時**不准退回**，設定畫面上也明白寫著「手機將完全無法連接至網際網路」。所以每個 App 都查不到網址。
- 就算驗證成功也不行：所有查詢都送給 Google，而 Google 不知道 tailnet 裡的名稱，`mypc.tailnet-example.ts.net` 一樣查不到。所以兩者**本質上互斥**。

### 解法與取捨

1. 手機私人 DNS 改成「**自動**」，再打開 Tailscale App 的「**Use Tailscale DNS**」。
2. 原本設 `dns.google` 是為了加密 DNS；改成自動後，這個責任交給 Tailscale：到後台 DNS 頁的 Global nameservers 加入 Google（或 Cloudflare），並開啟 **Override DNS servers**。
3. Global nameservers 是**整個 tailnet 共用**的設定，電腦、iPad 也會一起改用加密查詢。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| Private DNS | 私人 DNS | Android 的設定，用加密的 DoT 送出 DNS 查詢。有停用、自動、指定主機名稱三種模式。 |
| DoT（DNS-over-TLS） | 加密 DNS（TLS） | 用 TLS 加密 DNS 查詢，走 853 埠。Android 私人 DNS 用的就是它。 |
| DoH（DNS-over-HTTPS） | 加密 DNS（HTTPS） | 把 DNS 查詢包在 HTTPS 裡送出，走 443 埠。Tailscale 送給 Google、Cloudflare 時會自動使用。 |
| MagicDNS | Tailscale 名稱解析 | Tailscale 自動讓 tailnet 裡的裝置用名稱互連，例如 `mypc.tailnet-example.ts.net`。 |
| 100.100.100.100（Quad100） | Tailscale 本機 DNS | 每台裝置上 Tailscale 自己提供的 DNS 位址，在本機回答，不是外部伺服器。 |
| Use Tailscale DNS | 使用 Tailscale DNS | Tailscale App 的開關，打開後裝置的 DNS 查詢交給 `100.100.100.100`。不開就查不到 MagicDNS 名稱。 |
| Global nameservers | 全域上游 DNS | Tailscale 後台設定：`100.100.100.100` 查不到的名稱要轉給誰。整個 tailnet 共用。 |
| Override DNS servers | 覆寫裝置 DNS | Tailscale 後台開關，開啟後所有裝置一律使用 Global nameservers，不用各自原本的 DNS。 |
| NXDOMAIN | 查無此名稱 | DNS 回覆「這個名稱不存在」。Chrome 顯示為 `DNS_PROBE_FINISHED_NXDOMAIN`。 |
| exit node | 出口節點 | 讓手機所有上網流量都繞到 tailnet 裡某台裝置再出去。沒開時，一般流量直接走 5G 或 Wi-Fi。 |

## 操作流程

1. **檢查手機**（Samsung One UI）：
   - 設定 → 連接 → 更多連線設定 → **私人 DNS**：看是哪個模式。如果是指定主機名稱，改成「**自動**」並按儲存。
   - 同一頁的 **VPN**：確認只有 Tailscale，沒有其他 VPN 或廣告阻擋 App（Android 同時只能使用一個 VPN）。
   - Tailscale App：Exit Node 是 None。
2. **打開 Tailscale DNS**：Tailscale App → 右上角頭像 → DNS settings → 打開 **Use Tailscale DNS**。
3. **測試**：5G 和 Wi-Fi 各測一次。LINE 傳訊息、Chrome 開一般網站、開 tailnet 網址。
4. **補回加密**：手機瀏覽器開 `https://login.tailscale.com/admin/dns` → **Nameservers** → **Global nameservers** → 按「Add nameserver ▾」選 **Google Public DNS**（可以再加 Cloudflare 當備援）→ 打開清單右上方的 **Override DNS servers**。
5. **在電腦上確認**上游 DNS 已經換掉：
   ```powershell
   tailscale dns status
   ```
   `Resolvers (in preference order)` 底下應該出現 `8.8.8.8`、`1.1.1.1` 等位址；沒設定時會顯示 `no resolvers configured`。

## 圖解

*（截圖未公開：更多連線設定：私人 DNS 顯示「無法連線」）*

*圖說：* Samsung「更多連線設定」頁。VPN 是 Tailscale，私人 DNS 底下寫著「無法連線」：設定的私人 DNS 伺服器驗證失敗。這就是找到原因的線索。

![私人 DNS 的三種模式，原本選「私人 DNS 提供者主機名稱」並填入 dns.google](../../assets/Android-私人-DNS-與-Tailscale-DNS-的查詢路徑/02-私人DNS-三種模式.jpg)

*圖說：* 私人 DNS 的設定視窗，有停用、自動（建議）、指定主機名稱三個選項。原本選的是第三項 `dns.google`。畫面上的說明也寫著：指定的提供者無法使用時，手機會完全無法連上網路。

```mermaid
flowchart TD
  A[App：LINE、Chrome] --> B[Android 系統 DNS 模組]
  B -->|私人 DNS：停用／自動| C[100.100.100.100<br/>手機上的 Tailscale App]
  B -->|私人 DNS：指定 dns.google| X[直接送 dns.google<br/>繞過 Tailscale，失敗不退回]
  C -->|*.tailnet-example.ts.net| D[用裝置清單直接回答<br/>mypc → 100.64.0.10]
  C -->|其他網址| E{後台有設<br/>Global nameservers？}
  E -->|有：Google／Cloudflare| F[DoH 加密送出<br/>走底層 5G／Wi-Fi]
  E -->|沒有| G[用手機底層網路的 DNS<br/>明文，Android 上不穩]
```

*圖說：* 手機開啟 Tailscale DNS 後，一次查詢會走的路。左邊分支是私人 DNS 停用或自動時的正常路徑；右邊分支是指定主機名稱時，查詢完全繞過 Tailscale。這張圖是依對話內容畫的。

## 心得與注意事項

- **使用 Tailscale DNS 時，手機的私人 DNS 不能指定主機名稱。** 要用「自動」或「停用」，加密交給 Tailscale 後台的 Global nameservers。
- 以前「開 Tailscale DNS 就斷網」，直覺會懷疑是 Tailscale 沒做到分流（split tunnel，只讓部分流量走 VPN）。實際上 Tailscale 沒有使用 exit node 時，本來就只有 tailnet 的流量走 VPN；問題出在 DNS 這一層兩個設定打架。
- 「自動」模式不是去試 Google，而是試 VPN 提供的 DNS（`100.100.100.100`）。這一點很容易誤解，對話中 AI 第一次的說法也不夠精確，後來才更正。
- 私人 DNS 狀態顯示「無法連線」，就是一個明顯的警訊：代表加密 DNS 驗證失敗。
- Samsung 用 Chrome「安裝應用程式」裝成的網頁 App，預設只放在應用程式頁，要自己長按拖到主畫面。也可以在主畫面設定打開「新增新應用程式至主畫面」。
- 「驗證失敗的確切原因」是 AI 依 Android 運作方式推斷的；「指定主機名稱會繞過 VPN DNS、失敗不退回」，則有手機設定畫面上的文字可以佐證。想查證可以看 Tailscale 文件的 DNS 說明：<https://tailscale.com/kb/1054/dns>（補充，非對話中引用的連結）。

## 相關筆記

- [Tailscale 設定總覽：電腦與手機](Tailscale-設定總覽-電腦與手機.md)：Tailscale 筆記的入口，電腦與手機的完整設定
- [手機自動上傳失敗排查：Tailscale 在背景被停掉](手機自動上傳失敗排查-Tailscale-在背景被停掉.md)：另一個手機端 Tailscale 問題（省電停掉 VPN）
- [MCP 基礎：Server、用戶端與 Connector](../mcp/MCP-基礎-Server-用戶端與-Connector.md)：Tailscale、tailnet、Tailscale Serve 的基本說明
- [Claude Code Remote Control：從外面用家裡電腦](../claude/Claude-Code-Remote-Control-從外面用家裡電腦.md)：另一種用 Tailscale 連回家裡電腦的情境
- [IP 反查網域與 PTR 紀錄查詢](IP-反查網域與-PTR-紀錄查詢.md)：另一份 DNS 主題筆記（反向 DNS、PTR）

## 更新紀錄

- 2026-10-28：建立（來源：Claude Code 對話，排除手機打不開每日紀錄網頁的 DNS 問題）
