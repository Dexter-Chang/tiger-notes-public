---
title: IP 反查網域與 PTR 紀錄查詢
category: network
tags: [network, dns, ptr, reverse-dns, powershell, 資安稽核]
created: 2026-11-17
updated: 2026-12-09
sources: []
related:
  - Cloudflare-Email-Routing-用網域設轉寄信箱.md
  - ../security/CSP-弱點-缺少標頭與使用不安全關鍵字的差別.md
  - ../security/TLS-版本檢測-Windows-上用-curl-與-Nmap.md
  - Android-私人-DNS-與-Tailscale-DNS-的查詢路徑.md
  - ../deploy/Railway-部署-GitHub-自動部署-Dockerfile-與自訂網域.md
---

# IP 反查網域與 PTR 紀錄查詢

> **一句話摘要：** 手上只有 IP 時，可依序用 PTR 反查、線上 Reverse IP 資料庫、HTTPS 憑證的 SAN 找可能的網域，最後再做正向 DNS 確認；一個 IP 可能對應很多網域，**沒有方法保證找齊**。PTR 是設在 IP 那一邊的，所以「某網域有沒有 PTR」要先查出它的 IP 再反查。

`#network` `#dns` `#ptr` `#reverse-dns` `#powershell` `#資安稽核`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

**AI 引用的資料：**

- ViewDNS Reverse IP：<https://viewdns.info/reverseip/>
- DNSlytics Reverse IP：<https://dnslytics.com/reverse-ip>
- SecurityTrails：<https://securitytrails.com/>
- Censys：<https://search.censys.io/>

## 核心觀念

### IP 反查網域的四種方法

| 方法 | 查什麼 | 限制 |
|---|---|---|
| PTR 反查（反向 DNS） | IP 的擁有者設定的主機名稱 | 常常沒設；設了也可能只是機房主機名，不是網站網域 |
| 線上 Reverse IP 資料庫 | 曾經解析到這個 IP 的網域（被動 DNS 紀錄） | 各家資料不同，進階功能多要付費 |
| HTTPS 憑證的 SAN | 憑證上列的網域 | 一個 IP 放多個網站（SNI）時，不帶網域只會拿到預設憑證 |
| 正向 DNS 驗證 | 找到的網域現在是否真的解析到這個 IP | CDN、反向代理下解析不到也不代表無關 |

建議順序：**PTR → Reverse IP → 憑證 SAN → 正向 DNS 驗證**。網址裡的 `:443` 是 Port，查 DNS 時不用帶。

### PTR 設在哪裡

PTR 紀錄放在 **IP 的反向 DNS 區域**（例如 `10.113.0.203.in-addr.arpa`），通常由擁有那段 IP 的業者（ISP、機房）管理，不在網域自己的 DNS 設定裡。所以：

- 問「`www.example.com` 有沒有設 PTR」→ 先查它的 A 紀錄拿到 IP，再用 IP 反查。
- PTR 指向的名稱**不需要**和原本的網域一樣；反查出 `hosting.example.net` 也算「有 PTR」。

### 有 PTR 與 FCrDNS 是兩件事

| 檢查 | 怎麼判斷 |
|---|---|
| 有沒有 PTR | IP 能不能反查出主機名稱 |
| 正反向一致（FCrDNS） | PTR 查到的名稱，再正向查詢能不能回到同一個 IP |

資安稽核或郵件伺服器檢查常要求的是後者。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| PTR record | 指標紀錄（反向 DNS 紀錄） | 由 IP 查回主機名稱的 DNS 紀錄。 |
| Reverse DNS | 反向 DNS | 用 IP 查名稱；一般 DNS 是用名稱查 IP。 |
| Reverse IP Lookup | 反向 IP 查詢 | 查詢「哪些網域曾指向這個 IP」，靠第三方收集的被動 DNS 資料。 |
| A record | A 紀錄 | 網域對應 IPv4 位址的 DNS 紀錄（IPv6 是 AAAA）。 |
| SAN（Subject Alternative Name） | 主體別名 | TLS 憑證裡列出「這張憑證適用哪些網域」的欄位。 |
| FCrDNS（Forward-confirmed reverse DNS） | 正反向確認 | PTR 查到的名稱再正向解析，能回到原 IP。 |
| ASN（Autonomous System Number） | 自治系統編號 | 代表某個網路業者管理的 IP 範圍，例如 AS64496。 |

## 操作流程

### 1. 用 IP 查 PTR

```powershell
Resolve-DnsName -Name 203.0.113.10 -Type PTR
# 或
nslookup 203.0.113.10
```

有設定會看到 `NameHost : server.example.com`；沒設定通常是查詢失敗。

### 2. 看 HTTPS 憑證上的網域（需要 OpenSSL）

```powershell
openssl s_client -connect 203.0.113.10:443 -noservername 2>$null | openssl x509 -noout -subject -ext subjectAltName
```

Windows 沒有內建 `openssl`；[TLS 版本檢測筆記](../security/TLS-版本檢測-Windows-上用-curl-與-Nmap.md)裡裝的 Nmap 會附 OpenSSL 函式庫，但不一定有 `openssl` 指令（補充，非來源內容，未實測）。

### 3. 查某網域的 IP 是否有 PTR（一次完成）

```powershell
$domain = "www.example.com"

$ips = Resolve-DnsName $domain -Type A -ErrorAction Stop |
    Where-Object { $_.Type -eq "A" } |
    Select-Object -ExpandProperty IPAddress -Unique

foreach ($ip in $ips) {
    try {
        $ptr = Resolve-DnsName $ip -Type PTR -ErrorAction Stop
        [PSCustomObject]@{ Domain = $domain; IP = $ip; PTR = ($ptr.NameHost -join ", "); Status = "PTR Found" }
    }
    catch {
        [PSCustomObject]@{ Domain = $domain; IP = $ip; PTR = ""; Status = "PTR Not Resolved" }
    }
}
```

`PTR Not Resolved` 也可能只是查詢失敗，不一定代表沒設。

### 4. 驗證 FCrDNS（補充，非來源內容）

```powershell
$ip = "203.0.113.10"
$name = (Resolve-DnsName $ip -Type PTR -ErrorAction Stop).NameHost
$back = Resolve-DnsName $name -Type A | Select-Object -ExpandProperty IPAddress
if ($back -contains $ip) { "FCrDNS 一致：$name" } else { "不一致：$name → $($back -join ', ')" }
```

## 圖解

```mermaid
flowchart LR
  IP[只有 IP] --> P[PTR 反查]
  P --> R[Reverse IP 資料庫]
  R --> S[HTTPS 憑證 SAN]
  S --> F[正向 DNS 驗證<br/>網域是否解析回此 IP]
  D[只有網域] --> A[查 A 紀錄得到 IP] --> P
```

*圖說：* 從 IP 出發時依序用四種方法收集候選網域，最後正向驗證；從網域出發想知道有沒有 PTR，要先查出 IP 再走 PTR 反查。

## 心得與注意事項

- **一個 IP 可能有很多網域**，任何方法都不保證找齊；CDN、反向代理更會讓關聯變間接。
- **PTR 由 IP 擁有者設定**，網站管理者常常改不到，也常常沒設。
- **更正 AI 的說法**：對話中說 `Resolve-DnsName www.example.com`（不指定類型）會列出 A、AAAA、MX、NS、TXT 等完整紀錄。實際上 `Resolve-DnsName` 不帶 `-Type` 時預設查的是 A 與 AAAA，要看 MX、TXT 等要分別加 `-Type MX`、`-Type TXT`（Claude 依 PowerShell 文件的預設值判斷，未在本機實測）。
- IPinfo 等線上資料是先前收集的，不代表即時 DNS 狀態。
- 只對有授權或公開資訊範圍的目標查詢；查詢本身是被動的，但後續掃描要有授權。

## 相關筆記

- [CSP 弱點：缺少標頭與使用不安全關鍵字的差別](../security/CSP-弱點-缺少標頭與使用不安全關鍵字的差別.md)：HTTP 安全標頭的判讀
- [TLS 版本檢測：Windows 上用 curl 與 Nmap 確認網站仍啟用舊版 TLS](../security/TLS-版本檢測-Windows-上用-curl-與-Nmap.md)：用 `--ip`、`tls.servername` 指定 IP 又保留網域的做法
- [Android 私人 DNS 與 Tailscale DNS 的查詢路徑](Android-私人-DNS-與-Tailscale-DNS-的查詢路徑.md)：另一份 DNS 主題筆記
- [Railway 部署：GitHub 自動部署、Dockerfile 與自訂網域](../deploy/Railway-部署-GitHub-自動部署-Dockerfile-與自訂網域.md)：自訂網域的 CNAME、TXT、NameServer 與 DNSSEC 實作
- [Cloudflare Email Routing：用網域設轉寄信箱](Cloudflare-Email-Routing-用網域設轉寄信箱.md)：MX、SPF、DKIM 等 DNS 紀錄的實際用途

## 更新紀錄

- 2026-11-17：建立（來源：ChatGPT 對話（標題未公開）後半段）
- 2026-12-09：相關筆記加入 Railway 部署筆記
- 2026-12-09：相關筆記加入「Cloudflare Email Routing：用網域設轉寄信箱」
