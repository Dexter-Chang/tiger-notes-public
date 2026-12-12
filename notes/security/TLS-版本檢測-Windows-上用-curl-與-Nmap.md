---
title: TLS 版本檢測：Windows 上用 curl 與 Nmap 確認網站仍啟用舊版 TLS
category: security
tags: [security, tls, curl, nmap, testssl, schannel, 弱點複測, powershell]
created: 2026-11-17
updated: 2026-12-09
sources: []
related:
  - CSP-弱點-缺少標頭與使用不安全關鍵字的差別.md
  - ../network/IP-反查網域與-PTR-紀錄查詢.md
  - ../deploy/Railway-部署-GitHub-自動部署-Dockerfile-與自訂網域.md
---

# TLS 版本檢測：Windows 上用 curl 與 Nmap 確認網站仍啟用舊版 TLS

> **一句話摘要：** 只有 PowerShell、不想開 WSL 時，用內建 `curl.exe` 把 TLS 版本「上下限鎖成同一版」逐版測試，連得上就證明網站接受該版本；但 curl 走 Windows 的 Schannel，**連不上不能當作網站已修復**。要列出加密套件、或做修復後複測，改用自帶 OpenSSL 的 Nmap `ssl-enum-ciphers`。

`#security` `#tls` `#curl` `#nmap` `#testssl` `#schannel` `#弱點複測` `#powershell`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

**AI 引用的資料**（對話裡多數引用沒有網址，下列為官方頁面，部分由 Claude 補上並查證）：

- testssl.sh 官方 GitHub：<https://github.com/testssl/testssl.sh>
- curl 官方手冊（`--tlsv1.0`、`--tls-max`、`--noproxy`）：<https://curl.se/docs/manpage.html>
- Nmap Windows 安裝說明：<https://nmap.org/book/inst-windows.html>
- Nmap 下載頁：<https://nmap.org/download.html>
- Nmap `ssl-enum-ciphers` 腳本說明：<https://nmap.org/nsedoc/scripts/ssl-enum-ciphers.html>

## 核心觀念

### 三種工具的定位

| 工具 | Windows 原生可跑 | TLS 實作 | 能做什麼 | 適合 |
|---|---|---|---|---|
| `curl.exe`（Windows 內建） | 是 | **Schannel**（Windows 自己的） | 指定版本連線，看連不連得上 | 快速確認「舊版還連得上」 |
| Nmap `ssl-enum-ciphers` | 是（要安裝） | 自帶 OpenSSL | 逐版列出接受的**加密套件**並評分 | 獨立驗證、修復後複測 |
| testssl.sh | **否**，是 Bash 腳本，要 WSL2／MSYS2／Cygwin | 自帶 OpenSSL | 最完整的 TLS 安全檢測 | 正式報告 |

testssl.sh 常用的兩個選項：`-p`（`--protocols`）列出伺服器**支援哪些版本**；`-P` 看**實際協商出**的協定與加密套件。指定 IP 又要保留網域時用 `--ip <IP> <網域>:443`，因為同一個 IP 可能放多個網站，直接掃 IP 和用網域掃結果可能不同。

### curl 怎麼「只用某一版」連線

`--tlsv1.0` 的意思是「**最低** TLS 1.0」，curl 仍可能協商到 1.2。要真的只用 1.0，必須同時加 `--tls-max 1.0`，把上下限鎖成同一版。這樣連線成功（拿到 HTTP 回應），就證明伺服器接受這個版本。

### 為什麼「失敗」不能當證據：Schannel

這台電腦的 `curl.exe --version` 顯示 TLS 後端是 Schannel，也就是用 Windows 內建的 TLS 元件。Windows 本身可能已停用 TLS 1.0／1.1，所以：

| 情況 | curl 結果 | 能下的結論 |
|---|---|---|
| 網站接受 TLS 1.0 | 成功 | **網站接受 TLS 1.0**（有力證據） |
| 網站已停用 TLS 1.0 | 失敗 | 還要再確認 |
| 網站接受，但 Windows 停用了 TLS 1.0 | 失敗 | **不能判定網站已修復** |

結論：**成功是證據，失敗不是**。這就是對話裡說「修復後的複測證據，要用獨立於 Schannel 的工具」的意思：管理員說修好了，你用 curl 連不上，可能只是自己電腦不支援，不是網站真的關了。

### Nmap 比 curl 多看到什麼

curl 只能回答「這個版本連不連得上」，Nmap 還會列出每個版本接受的加密套件。下面是通用的檢查清單（依公開標準與常見強化建議整理，不是某次掃描的結果）：

| 類型 | 例子 | 為什麼要停用 |
|---|---|---|
| 不加密或出口級套件 | NULL、EXPORT | 沒有加密，或刻意限制成極弱的金鑰長度 |
| 匿名金鑰交換 | `DH_anon`、`ECDH_anon` | 不驗證伺服器身分，容易被中間人攻擊 |
| RC4 串流加密 | 名稱含 `RC4` | RFC 7465 已禁止在 TLS 使用 |
| 64 位元區塊加密 | DES、3DES | 有生日攻擊風險（SWEET32） |
| 老舊雜湊 | 名稱結尾為 `MD5` | 強度不足 |
| 過短的金鑰 | 小於 2048 位元的 RSA 或 DH | 可能被算力破解 |
| 沒有前向保密 | 靜態 RSA 金鑰交換（`TLS_RSA_WITH_*`） | 私鑰一旦外洩，過去錄下的流量可被解開 |

重點：弱套件不只出現在舊版協定，TLS 1.2 也可能開著。所以只關 TLS 1.0／1.1 不夠，TLS 1.2 的加密套件也要一起檢查。

### Nmap 的 A～F 評分怎麼看

評分是**每個加密套件**各自的分數，看金鑰交換與加密的強度；官方文件明寫**不考慮 TLS 版本，也不考慮雜湊演算法**（已對照官方說明查證）。所以：

- TLS 1.0 底下出現 A，**不代表 TLS 1.0 安全**。
- `least strength: C` 是「掃到最弱的套件是 C」，不是網站總評。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| TLS（Transport Layer Security） | 傳輸層安全協定 | HTTPS 加密用的協定；1.0、1.1 已淘汰，建議只開 1.2、1.3。 |
| Schannel | Windows 安全通道 | Windows 內建的 TLS 實作；Windows 版 curl 用它，所以受 Windows 的 TLS 設定限制。 |
| cipher suite | 加密套件 | 一組「金鑰交換＋加密＋完整性檢查」演算法的組合，如 `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`。 |
| testssl.sh | TLS 檢測腳本 | 開源的 Bash 腳本，全面檢查伺服器的 TLS 設定。 |
| `ssl-enum-ciphers` | Nmap TLS 列舉腳本 | Nmap 的 NSE 腳本，逐版列出伺服器接受的加密套件並評分；官方歸類為 intrusive（會發很多連線）。 |
| NSE（Nmap Scripting Engine） | Nmap 腳本引擎 | Nmap 執行擴充腳本的機制。 |
| SNI（Server Name Indication） | 伺服器名稱指示 | TLS 握手時告訴伺服器要連哪個網域，讓一個 IP 能放多個 HTTPS 網站。 |
| Npcap | Windows 封包擷取驅動 | Nmap 做原始封包掃描（如 `-sS`）需要；只用 `-sT` 不需要。 |
| TCP Connect Scan（`-sT`） | 完整連線掃描 | 用一般 TCP 連線做掃描，不需要封包驅動。 |
| SWEET32 | 64 位元區塊加密攻擊 | 針對 3DES 等 64 位元區塊加密的生日攻擊。 |
| ALPN | 應用層協定協商 | TLS 握手時協商要用 HTTP/1.1 或 HTTP/2；沒協商成功不代表 TLS 失敗。 |

## 操作流程

> 只對**有授權**的目標測試。下面用 `www.example.com`、`203.0.113.10` 當示範。

### 1. 只有 PowerShell：用 curl 逐版測

先看 curl 用哪個 TLS 後端：

```powershell
curl.exe --version
```

四個版本一次測：

```powershell
$target = "www.example.com"

foreach ($v in @("1.0", "1.1", "1.2", "1.3")) {
    Write-Host "`n========== TLS $v ==========" -ForegroundColor Cyan

    & curl.exe -sS -o NUL `
        --connect-timeout 5 `
        --max-time 15 `
        "--tlsv$v" `
        --tls-max $v `
        "https://$target/"

    if ($LASTEXITCODE -eq 0) {
        Write-Host "TLS $v : 連線成功" -ForegroundColor Green
    }
    else {
        Write-Host "TLS $v : 連線失敗，需分析原因" -ForegroundColor Yellow
    }
}
```

要留作報告證據時，單版再跑一次詳細輸出，並排除干擾：

```powershell
curl.exe -q -v --noproxy "*" --tlsv1.0 --tls-max 1.0 -o NUL https://www.example.com/
```

- `-q`：不讀 curl 的預設設定檔。
- `--noproxy "*"`：不走 curl 設定的 Proxy。
- `-v`：顯示連到哪個 IP、連線過程與 HTTP 回應。

看到 `Established connection` 加上 `HTTP/1.1 200 OK` 就是成功。**注意 `HTTP/1.1` 是 HTTP 版本，不是 TLS 1.1。**

### 2. 安裝 Nmap（PowerShell，不需要 WSL）

```powershell
$version = "7.993"
$url = "https://nmap.org/dist/nmap-$version-setup.exe"
$file = Join-Path $env:TEMP "nmap-$version-setup.exe"

Invoke-WebRequest -Uri $url -OutFile $file

Get-AuthenticodeSignature $file | Format-List Status, SignerCertificate
```

簽章 `Valid` 再比對官方公布的 SHA-256 後安裝：

```powershell
$expected = "<官方下載頁公布的 SHA-256>"
$actual = (Get-FileHash -Path $file -Algorithm SHA256).Hash
if ($actual -ne $expected) { throw "SHA256 不符，停止安裝！" }
Start-Process -FilePath $file -Verb RunAs -Wait
```

（版本號 7.993 已對照官方下載頁確認為 2026-11-17 當時最新穩定版；對話裡給的 SHA-256 值沒有另外查證，請以 Nmap 官方下載頁的雜湊值為準。）

安裝元件建議（只做 TLS 檢查時的精簡安裝）：

| 元件 | 建議 | 原因 |
|---|---|---|
| Nmap Core Files | 勾 | 主程式與 NSE 腳本 |
| Register Nmap Path | 勾 | 在任何目錄都能打 `nmap` |
| Npcap | 暫不勾 | `-sT` 不需要；要做 `-sS`、區網探索再裝 |
| Check online for newer versions | 不勾 | 已指定版本 |
| Network Performance Improvements | **不勾** | 會改 Windows 的 TCP/IP 登錄設定（MaxUserPort、TcpTimedWaitDelay 等），只為大量掃描 |
| Ncat、Nping、Zenmap | 不勾 | TLS 檢查用不到 |
| Ndiff | 暫不勾 | 日後比較修復前後掃描結果才需要 |

裝完重開 PowerShell：`nmap --version`。沒裝 Npcap 會出現 `WARNING: Could not import all necessary Npcap functions`，這是預期的，不影響 `-sT` 掃描。

### 3. 用 Nmap 列出 TLS 版本與加密套件

```powershell
nmap -Pn -sT -p 443 --script ssl-enum-ciphers --script-args "tls.servername=www.example.com" -oN tls-before.txt 203.0.113.10
```

| 參數 | 作用 |
|---|---|
| `-Pn` | 不先探測主機是否存活 |
| `-sT` | TCP Connect 掃描（不需 Npcap） |
| `-p 443` | 只掃 HTTPS |
| `--script ssl-enum-ciphers` | 列出各 TLS 版本接受的加密套件 |
| `--script-args "tls.servername=…"` | 指定 SNI 網域 |
| `-oN tls-before.txt` | 把結果存檔，日後修復前後比對 |

## 圖解

```mermaid
flowchart TD
  A[要確認網站是否仍開 TLS 1.0/1.1] --> B{有 WSL 或 Bash 環境?}
  B -- 有 --> T[testssl.sh -p]
  B -- 沒有 --> C[curl.exe 鎖定單一版本測試]
  C --> D{連線成功?}
  D -- 成功 --> E[證明網站接受該版本]
  D -- 失敗 --> F[不能下結論<br/>可能是 Windows Schannel 擋掉]
  F --> G[用 Nmap ssl-enum-ciphers<br/>自帶 OpenSSL 獨立驗證]
  E --> H[要看加密套件或做修復後複測]
  H --> G
```

*圖說：* 只有 PowerShell 時先用 curl 快速測；成功即可當證據，失敗或需要套件層級資訊時，改用不依賴 Windows TLS 的 Nmap（或有 Bash 環境時用 testssl.sh）。此圖為 Claude 依對話內容整理。

## 心得與注意事項

- **成功是證據、失敗不是**：Schannel 版 curl 連不上舊版 TLS，可能是自己電腦停用了，不能拿來證明網站已修好。
- **`--tlsv1.x` 只是下限**，一定要搭 `--tls-max`。
- **HTTP/1.1 ≠ TLS 1.1**：curl 輸出的 `HTTP/1.1 200 OK` 講的是 HTTP 版本。
- **只關舊版協定不夠**：弱加密套件可能也開在 TLS 1.2，修復清單要一併檢查加密套件與金鑰長度。
- **Nmap 評分不看 TLS 版本**：TLS 1.0 底下的 A 不代表安全。
- **只證明測到的那個 IP**：網站有 CDN、負載平衡或多個對外 IP 時，每個端點都要測。
- 正式複測報告要留：修復前後紀錄、測試時間、工具版本、網域、IP、Port、完整指令與原始輸出。工具夠不夠格當「正式驗收」，仍以客戶或稽核規範為準。
- **不要為了消警告亂裝東西**：Npcap 警告在只用 `-sT` 時可忽略；「Network Performance Improvements」會改系統登錄設定，一般工作電腦不要勾。
- `ssl-enum-ciphers` 官方分類為 intrusive（會發很多連線），只對有授權的目標掃。
- 以上是 ChatGPT 的說明，Nmap 版本、評分規則、腳本分類已由 Claude 對照官方頁面查證；curl 參數的行為與 Claude 了解的一致，但官方手冊原文這次沒讀到該段，重要時可點上方連結確認。

## 相關筆記

- [CSP 弱點：缺少標頭與使用不安全關鍵字的差別](CSP-弱點-缺少標頭與使用不安全關鍵字的差別.md)：HTTP 安全標頭的判讀
- [IP 反查網域與 PTR 紀錄查詢](../network/IP-反查網域與-PTR-紀錄查詢.md)：拿到 IP 時怎麼找出對應網域
- [Railway 部署：GitHub 自動部署、Dockerfile 與自訂網域](../deploy/Railway-部署-GitHub-自動部署-Dockerfile-與自訂網域.md)：同樣用 `curl.exe` 檢查 HTTPS，憑證名稱不符時的 `SEC_E_WRONG_PRINCIPAL`

## 更新紀錄

- 2026-11-17：建立（來源：ChatGPT 對話（標題未公開））
- 2026-12-09：相關筆記加入 Railway 部署筆記
