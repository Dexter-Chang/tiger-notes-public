---
title: Tailscale 設定總覽：電腦與手機
category: network
tags: [network, tailscale, android, windows, magicdns, vpn]
created: 2026-11-05
updated: 2026-11-05
sources:
  - type: web
    title: "Customize Tailscale using system policies"
    url: https://tailscale.com/docs/features/tailscale-system-policies
    date: 2026-11-05
  - type: web
    title: "The Tailscale node you mail to your parents（Android 永久開啟 VPN 的設定位置）"
    url: https://tailscale.com/blog/exit-node-parents-streaming-support
    date: 2026-11-05
related:
  - FolderSync-經-Tailscale-用-SMB-自動上傳到電腦.md
  - 手機自動上傳失敗排查-Tailscale-在背景被停掉.md
  - Android-私人-DNS-與-Tailscale-DNS-的查詢路徑.md
  - ../mcp/MCP-基礎-Server-用戶端與-Connector.md
  - ../claude/Claude-Code-Remote-Control-從外面用家裡電腦.md
  - ../security/本機-server-只綁-127.0.0.1-還不夠-簡單請求與-DNS-rebinding.md
---

# Tailscale 設定總覽：電腦與手機

> **一句話摘要：** Tailscale 把我的電腦、手機、iPad 連成一個私人網路（tailnet），彼此用 `100.x.x.x` 位址或 `mypc.tailnet-example.ts.net` 這種名稱互連。電腦端要讓服務常駐、允許連入；手機端最容易出事的是 **Android 省電把 Tailscale 停掉**，所以電池要設「不受限制」並開「永久開啟 VPN」。

`#network` `#tailscale` `#android` `#windows` `#magicdns` `#vpn`

這是 Tailscale 相關筆記的**入口**。各主題的細節在：

| 想知道 | 看哪份 |
|---|---|
| 手機用 FolderSync 經 Tailscale 自動上傳檔案到電腦 | [FolderSync 經 Tailscale 用 SMB 自動上傳到電腦](FolderSync-經-Tailscale-用-SMB-自動上傳到電腦.md) |
| 手機連不到電腦、自動上傳失敗怎麼查（2026-11-05 實例，附截圖） | [手機自動上傳失敗排查：Tailscale 在背景被停掉](手機自動上傳失敗排查-Tailscale-在背景被停掉.md) |
| 手機開 Tailscale DNS 就斷網、查不到 `*.ts.net` 名稱 | [Android 私人 DNS 與 Tailscale DNS 的查詢路徑](Android-私人-DNS-與-Tailscale-DNS-的查詢路徑.md) |
| 網頁版 Claude 為什麼連不到 tailnet 裡的 server、Serve 與 Funnel 差在哪 | [MCP 基礎：Server、用戶端與 Connector](../mcp/MCP-基礎-Server-用戶端與-Connector.md) |
| 在外面用筆電連回家裡電腦的另一種做法 | [Claude Code Remote Control：從外面用家裡電腦](../claude/Claude-Code-Remote-Control-從外面用家裡電腦.md) |

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | Customize Tailscale using system policies（Tailscale 官方文件） | 2026-11-05 | [原始網址](https://tailscale.com/docs/features/tailscale-system-policies) |
| 網頁 | The Tailscale node you mail to your parents（Tailscale 官方部落格） | 2026-11-05 | [原始網址](https://tailscale.com/blog/exit-node-parents-streaming-support) |

另有 2 段私人 AI 對話作為來源，未公開。

> 圖片出處：使用者自己的 Android 手機 截圖。裝置清單那張的帳號 Email 已遮蔽。

## 核心觀念

### Tailscale 在做什麼

- 每台裝過 Tailscale、登入同一個帳號的裝置，會拿到一個固定的 **`100.x.x.x` 位址**，彼此之間的連線經過加密（WireGuard）。這群裝置叫 **tailnet**。
- 有開 **MagicDNS** 的話，也可以用名稱連：`mypc.tailnet-example.ts.net` 就是家裡電腦。名稱要靠裝置上的 Tailscale DNS（`100.100.100.100`）回答，所以手機要開「Use Tailscale DNS」才查得到；**用 IP 連則不需要 DNS**。
- 沒有使用 exit node（出口節點）時，**只有往 tailnet 的流量走 Tailscale**，LINE、YouTube 等一般上網照常走 5G 或 Wi-Fi。

### 我的 tailnet

| 裝置 | Tailscale 名稱 | 位址 | 系統 |
|---|---|---|---|
| 家裡電腦 | `mypc`（`mypc.tailnet-example.ts.net`） | `100.64.0.10` | Windows 11 |
| 手機 | `phone` | `100.64.0.11` | Android（Android 手機） |
| iPad | `tablet` | `100.64.0.12` | iOS（2026-11-05 時已 19 天沒上線） |

### 透過 Tailscale 使用的服務

| 服務 | 手機怎麼連 | 電腦端 | 細節 |
|---|---|---|---|
| 檔案分享（SMB） | `\\<pc>\<share>`（FolderSync 自動上傳、Total Commander 手動瀏覽） | Windows 共用資料夾，對應 `C:\<data-dir>\<sub>` | [FolderSync 筆記](FolderSync-經-Tailscale-用-SMB-自動上傳到電腦.md) |
| 每日紀錄網頁 | `https://mypc.tailnet-example.ts.net:<serve-port>/` | `tailscale serve` 轉給 `127.0.0.1:<app-port>` | 專案 `C:\Projects\<project>` |

### 最重要的一件事：手機的 Tailscale 必須「一直在跑」

Android 只要把 Tailscale 停掉（省電、記憶體不足），手機就**完全連不到** `100.x.x.x`，而且其他 App 不會告訴你原因，只會顯示逾時。判斷方式：錯誤訊息裡的**來源位址**如果不是 `100.64.0.11`（手機的 Tailscale 位址），而是 `10.x.x.x` 之類的行動網路位址，就代表連線根本沒進 Tailscale。完整案例見[排查筆記](手機自動上傳失敗排查-Tailscale-在背景被停掉.md)。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| tailnet | Tailscale 網路 | 同一個帳號底下、用 Tailscale 連起來的那群裝置，位址是 `100.x.x.x`。 |
| MagicDNS | Tailscale 名稱解析 | 讓 tailnet 裡的裝置用名稱互連，例如 `mypc.tailnet-example.ts.net`。 |
| Use Tailscale DNS | 使用 Tailscale DNS | 手機 App 的開關。打開才查得到 MagicDNS 名稱；用 IP 連不受影響。 |
| HTTPS Certificates | HTTPS 憑證 | 後台 DNS 頁的設定。開啟後 `*.ts.net` 名稱能拿到正式憑證，`tailscale serve --https` 才能用。 |
| Tailscale Serve | 私人分享 | 把電腦上只綁 `127.0.0.1` 的服務，分享給 tailnet 內的裝置。 |
| Always-on VPN | 永久開啟 VPN | Android 系統設定：開機自動連上指定的 VPN，被停掉時由系統重新啟動。 |
| 電池「不受限制」 | Unrestricted | Android／Samsung 的 App 電池選項。「最佳化」會在背景限制 App，可能把 Tailscale 停掉。 |
| 深度休眠應用程式 | Deep sleeping apps | Samsung 的名單，裡面的 App 不能在背景執行。Tailscale、FolderSync 不能放在這裡。 |
| unattended mode | 無人值守模式 | Windows 版 Tailscale 的選項（偏好設定 `ForceDaemon`），登出 Windows 後連線仍保持。 |
| ShieldsUp | 拒絕連入 | Tailscale 偏好設定。開啟時其他裝置無法連進這台，電腦要提供 SMB 等服務就必須關著。 |
| exit node | 出口節點 | 讓手機所有上網流量繞到 tailnet 裡某台裝置再出去。平常設 None。 |

## 操作流程

### 一、電腦（Windows）

1. **確認服務常駐**：Tailscale 服務啟動類型是「自動」，開機就會啟動，不必登入。
   ```powershell
   Get-Service Tailscale | Select-Object Status, StartType   # 應為 Running / Automatic
   tailscale status                                         # 列出 tailnet 裡的裝置與連線方式
   ```
   `tailscale status` 裡手機那一行顯示 `active; direct …` 表示正在直接連線；`offline` 表示那台裝置的 Tailscale 沒在跑。
2. **確認偏好設定**（2026-11-05 實際值）：
   ```powershell
   tailscale debug prefs | Select-String 'CorpDNS|RouteAll|ShieldsUp|ForceDaemon|ExitNodeID|WantRunning'
   ```
   | 項目 | 目前值 | 意思 |
   |---|---|---|
   | `WantRunning` | true | Tailscale 開著 |
   | `ForceDaemon` | true | 無人值守模式：登出 Windows 也保持連線 |
   | `ShieldsUp` | false | 允許其他裝置連進來（SMB 需要） |
   | `CorpDNS` | true | 電腦也使用 Tailscale DNS |
   | `RouteAll` | true | 接受 tailnet 裡別人分享的網段（目前沒有人分享，影響不大） |
   | `ExitNodeID` | 空白 | 沒用出口節點 |

   （各偏好名稱對應的意思是 AI 依 Tailscale 設定名稱說明，未逐項對照官方文件。）
3. **網路設定檔與防火牆**：Windows 把 Tailscale 網卡當成「私人」網路，「檔案及印表機共用 (SMB-In)」規則在私人網路有開，手機才連得進 SMB。
   ```powershell
   Get-NetConnectionProfile | Select-Object InterfaceAlias, NetworkCategory   # Tailscale 應為 Private
   ```
4. **電腦有沒有睡眠或重開機**（懷疑是電腦的問題時先查這個）：
   ```powershell
   (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
   Get-WinEvent -FilterHashtable @{LogName='System'; StartTime=(Get-Date).AddDays(-3); Id=42,107,1074,6008} |
     Select-Object TimeCreated, Id, ProviderName
   ```
   42／107 是睡眠／喚醒，1074 是有人下令重開機，6008 是非預期關機。
5. **分享網頁服務**（每日紀錄網頁的例子）：
   ```powershell
   tailscale serve --bg --https=<serve-port> http://127.0.0.1:<app-port>   # 設定一次就會保留
   tailscale serve status                                    # 查看目前的轉送
   tailscale serve --https=<serve-port> off                          # 關閉這條轉送
   ```
   server 本身只綁 `127.0.0.1`，對外只透過 Tailscale；不要用 `tailscale funnel`（會公開到網際網路）。

### 二、Tailscale 後台（手機瀏覽器也能操作）

1. 開 `https://login.tailscale.com/admin/dns`（會轉到 `console.tailscale.com`）。瀏覽器上方如果跳出「安裝 Tailscale」，那只是建議，手機已裝 App 就不用理它。
2. **MagicDNS**：保持開啟（按鈕顯示「Disable MagicDNS…」就代表已開）。
3. **HTTPS Certificates**：一直往下滑到頁面底部，按 **Enable HTTPS**，出現「HTTPS enabled」就完成。開啟後電腦名稱會出現在公開的憑證紀錄（Certificate Transparency），但網頁內容不會公開。
4. **Global nameservers**：設定 Google 或 Cloudflare 並開啟 Override DNS servers，讓手機在使用 Tailscale DNS 時查詢也是加密的。細節見 [DNS 筆記](Android-私人-DNS-與-Tailscale-DNS-的查詢路徑.md)。

### 三、手機（Android，Android 手機）

逐項設定，**前兩項最重要**：

1. **電池設為不受限制**：設定 → 應用程式 → Tailscale → 電池 →「**不受限制**」。預設是「最佳化」，這就是 2026-11-05 連不到電腦的原因。
2. **永久開啟 VPN**：設定 → 連接 → 更多連線設定 → VPN → Tailscale 旁的齒輪 → 開啟「**永久開啟 VPN**」。開機會自動連上，被停掉時系統會重新啟動它。
3. **不在休眠名單**：設定 → 電池 → 背景用量上限 → 檢查「休眠應用程式」和「深度休眠應用程式」裡沒有 Tailscale（和 FolderSync）。
4. **Use Tailscale DNS**：Tailscale App → 右上角頭像 → DNS settings → 打開。同時手機的「私人 DNS」要設「自動」，不能指定 `dns.google`，原因見 [DNS 筆記](Android-私人-DNS-與-Tailscale-DNS-的查詢路徑.md)。
5. **Exit Node 保持 None**：否則所有上網流量都會繞回家裡電腦。
6. **測試連線**：Tailscale App → 點 `mypc` → 右上角的訊號圖示開始 ping。顯示「Direct connection」表示手機和電腦直接相連，沒有經過中繼。

### 四、出問題時的快速檢查

| 症狀 | 先查 | 細節 |
|---|---|---|
| 網址顯示 `DNS_PROBE_FINISHED_NXDOMAIN` | 手機「Use Tailscale DNS」有沒有開 | [DNS 筆記](Android-私人-DNS-與-Tailscale-DNS-的查詢路徑.md) |
| 開了 Tailscale DNS 後 LINE 等 App 斷網 | 手機私人 DNS 是不是指定了主機名稱 | [DNS 筆記](Android-私人-DNS-與-Tailscale-DNS-的查詢路徑.md) |
| FolderSync 逾時、來源位址不是 `100.64.0.11` | 手機 Tailscale 被停掉：電池、永久 VPN、休眠名單 | [排查筆記](手機自動上傳失敗排查-Tailscale-在背景被停掉.md) |
| 打開 Tailscale App 後才連得到 | 同上，代表它在背景被暫停過 | [排查筆記](手機自動上傳失敗排查-Tailscale-在背景被停掉.md) |
| 所有裝置都連不到電腦 | 電腦 `tailscale status`、有沒有睡眠或重開機 | 本篇「電腦」第 1、4 步 |

## 圖解

```mermaid
flowchart LR
  subgraph phone[手機 phone 100.64.0.11]
    FS[FolderSync]
    CH[Chrome]
    TS1[Tailscale App<br/>VPN、DNS 100.100.100.100]
    FS --> TS1
    CH --> TS1
  end
  subgraph pc[家裡電腦 mypc 100.64.0.10]
    TS2[Tailscale 服務]
    SMB[SMB 分享 〈share〉<br/>C:\〈data-dir〉\〈sub〉]
    SV[tailscale serve :〈serve-port〉<br/>→ 127.0.0.1:〈app-port〉 每日紀錄]
    TS2 --> SMB
    TS2 --> SV
  end
  TS1 -- 加密連線<br/>Direct connection --> TS2
```

*圖說：* 手機上的 App 要連電腦，都要先經過手機上的 Tailscale App。它被停掉時，這條線就斷了，FolderSync 和 Chrome 都連不到電腦。這張圖是依對話內容畫的。

*（截圖未公開：Tailscale App 首頁：裝置清單）*

*圖說：* 手機 Tailscale App 首頁。最上方開關是 Connected（帳號已遮蔽），Exit Node 是 None，底下列出 tailnet 的三台裝置：phone、mypc 是綠點（在線），tablet 是灰點（離線）。

![DNS settings：Using Tailscale DNS](../../assets/Tailscale-設定總覽-電腦與手機/05-手機-DNS-使用中.jpg)

*圖說：* 手機 Tailscale App 的 DNS settings 已打開「Use Tailscale DNS」，上方顯示綠色勾勾「Using Tailscale DNS」。

*（截圖未公開：DNS settings：Not using Tailscale DNS）*

*圖說：* 對照組：開關關著時顯示紅色叉叉「Not using Tailscale DNS」，手機改用系統 DNS，查不到 `*.ts.net` 名稱。（2026-10-28 的截圖）

*（截圖未公開：Chrome 顯示 DNS_PROBE_FINISHED_NXDOMAIN）*

*圖說：* 沒開 Tailscale DNS 時用名稱開網頁的結果：「無法連上這個網站」，錯誤碼 `DNS_PROBE_FINISHED_NXDOMAIN`（查無此名稱）。改用 IP 能連，但 HTTPS 憑證是綁在名稱上的，會顯示憑證錯誤。

*（截圖未公開：對 mypc 做 ping：Direct connection）*

*圖說：* 在 App 裡點 `mypc` 後的畫面：上方列出 MagicDNS 名稱、IPv4、IPv6 三種位址；下方 ping 顯示「Direct connection」。前 4 次約 120～146 ms，第 5 次後降到約 40 ms：剛喚醒時要花一點時間建立最佳連線路徑。

![Tailscale 後台 DNS 頁](../../assets/Tailscale-設定總覽-電腦與手機/01-後台-DNS-頁.jpg)

*圖說：* 用手機瀏覽器開的後台 DNS 頁。上方「安裝 Tailscale」是瀏覽器的 App 安裝建議，不用理它。Tailnet DNS name 是 `tailnet-example.ts.net`，往下滑會依序看到 Nameservers、MagicDNS、HTTPS Certificates。

![HTTPS Certificates 已開啟](../../assets/Tailscale-設定總覽-電腦與手機/02-後台-HTTPS-已開啟.jpg)

*圖說：* 同一頁最下方：MagicDNS 與 HTTPS Certificates 的按鈕都顯示「Disable…」，代表兩者都已開啟；底部的「HTTPS enabled」是剛按下 Enable HTTPS 後的提示。

## 心得與注意事項

- **Tailscale 本身會自動重連**，網路切換（Wi-Fi ↔ 5G）後會自己恢復；真正讓它「斷很久」的，通常是手機系統把它停掉。Android 的電池「最佳化」是預設值，裝好 Tailscale 後要記得自己改。
- **用 IP 連，不受 DNS 影響**：SMB 分享用 `100.64.0.10`，所以 2026-10-28 到 11-05 之間手機沒開 Tailscale DNS，FolderSync 照樣能傳；網頁用 HTTPS 名稱，就一定要開 DNS。
- **看到錯誤先看來源位址**：`from /10.0.0.23` 這種不是 `100.x` 的位址，就是「沒經過 Tailscale」的鐵證，比猜原因快。
- 筆電的 SMB 防火牆規則若在「公用」網路也開著，帶出門時要關掉。家裡電腦一直接在私人網路，影響不大；如果是會帶出門的筆電，建議關掉公用網路的 SMB-In（補充，非對話內容）。
- 電腦上 Tailscale 服務的詳細日誌在 `C:\ProgramData\Tailscale`，要系統管理員權限才能讀；一般權限只看得到 `%LOCALAPPDATA%\Tailscale` 的介面程式日誌。
- Tailscale 官方文件沒有專門寫 Android 省電的說明（2026-11-05 查詢）；官方部落格提到 Android 可在 VPN 設定裡開永久連線，系統政策文件另有企業裝置用的 `ForceEnabled`、`ReconnectAfter` 等設定。

## 原文對照

> "This ensures that Tailscale starts when the device boots up"
> （Android 開啟永久 VPN）能確保裝置開機時 Tailscale 就會啟動。——Tailscale 官方部落格

## 相關筆記

- [本機 server 只綁 127.0.0.1 還不夠：瀏覽器簡單請求與 DNS rebinding](../security/本機-server-只綁-127.0.0.1-還不夠-簡單請求與-DNS-rebinding.md)：經 `tailscale serve` 對外的本機 server，在瀏覽器這一面還要補的檢查
- [FolderSync 經 Tailscale 用 SMB 自動上傳到電腦](FolderSync-經-Tailscale-用-SMB-自動上傳到電腦.md)：用 Tailscale 搭配 FolderSync 的完整設定
- [手機自動上傳失敗排查：Tailscale 在背景被停掉](手機自動上傳失敗排查-Tailscale-在背景被停掉.md)：2026-11-05 實際排查經過與截圖
- [Android 私人 DNS 與 Tailscale DNS 的查詢路徑](Android-私人-DNS-與-Tailscale-DNS-的查詢路徑.md)：手機 DNS 設定與斷網問題
- [MCP 基礎：Server、用戶端與 Connector](../mcp/MCP-基礎-Server-用戶端與-Connector.md)：Serve 與 Funnel、為什麼網頁版連不到 tailnet
- [Claude Code Remote Control：從外面用家裡電腦](../claude/Claude-Code-Remote-Control-從外面用家裡電腦.md)：另一種從外面連回家裡電腦的方式

## 更新紀錄

- 2026-11-05：建立（來源：Claude Code 對話 10/28 開 HTTPS 與 serve 的段落、11/05 手機上傳失敗排查；電腦上 `tailscale debug prefs`、SMB 與防火牆設定實際查詢；Tailscale 官方文件與部落格）
