---
title: Claude Code 雲端環境設定：只在工作階段開始時載入
category: claude
tags: [claude, 雲端環境, 網路允許清單, 密鑰, 環境變數]
created: 2026-11-02
updated: 2026-11-07
sources:
  - type: web
    title: "Claude Code 文件：Configure cloud environments"
    url: https://code.claude.com/docs/en/cloud-environments
    date: 2026-11-07
  - type: web
    title: "Claude Code 文件：Projects"
    url: https://code.claude.com/docs/en/claude-projects
    date: 2026-11-07
related:
  - ../line/LINE-Messaging-API-推播-Token-好友條件與官方帳號設定.md
---

# Claude Code 雲端環境設定：只在工作階段開始時載入

> **一句話摘要：** 改雲端環境後，生效時間依項目而不同：網路存取層級約一分鐘內跟上，環境變數要等 VM 重建或開新 session，專案設定只影響新討論串。最保險的驗證方式仍是開新對話串。（標題是 11/2 的說法，已依官方文件更正。）

`#claude` `#雲端環境` `#網路允許清單` `#密鑰`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | Claude Code：Configure cloud environments | 2026-11-07 | [原始網址](https://code.claude.com/docs/en/cloud-environments) |
| 網頁 | Claude Code：Projects | 2026-11-07 | [原始網址](https://code.claude.com/docs/en/claude-projects) |

另有 1 段私人 AI 對話作為來源，未公開。

> 2026-11-07 已對照官方文件更正「設定載入時機」並補上「哪些連線不走允許清單」。其餘條目來自 11/2 對話與畫面說明，未逐條查證。

## 核心觀念

- **設定載入時機（2026-11-07 依官方更正）**：不是全部都只在開始時載入。

  | 改了什麼 | 既有 session 何時生效 |
  |---|---|
  | 網路存取層級 | 約一分鐘內跟上，不用開新 session |
  | 環境變數 | 沿用舊值，等 VM 還原或重建，或開新 session |
  | 專案設定（repo、環境、指示、外掛） | 只影響新討論串，已在跑的不受影響 |
  | 網路密鑰 | 官方沒寫，測試時開新 session（官方的驗證步驟也是這樣寫） |

- **哪些連線不走允許清單**：不管層級是哪一級，GitHub（走獨立 proxy）、已啟用的 MCP 連接器（走 Anthropic 伺服器）、網路密鑰列的主機，都能連到。所以讀 GitHub repo 或用 Gmail 連接器，都不用改允許清單。
- **GitHub proxy 的範圍**：真實憑證不進 VM；只服務附加到這個 session 的 repo，其他 repo 回 403；不准刪分支、不准推 tag，但不限制推到哪個分支。
- **專案要裝 Claude GitHub App**：專案討論串 clone repo 需要 App，`/web-setup` 的 token 不夠。
- **存取層級的官方名稱**：None、Trusted（預設允許清單）、Full、Custom（自己的清單，可選擇含預設清單）。畫面上的「受限」對應哪一個，官方文件沒有中文對照，未確認。
- **改環境名稱不影響使用**：專案記的是環境的內部編號，不是名稱（照常運作）。
- **網路存取選「受限」**：只能連允許清單上的網站。選它而不選「完整」，是為了安全：金鑰不會被送到其他網站。
- **允許清單照原樣逐行寫**：介面說明 `*.example.com` 可含子網域，但決定一個一個列出最穩。
- **密鑰不能放環境變數**：環境變數頁註明「使用此環境的任何人都能看到這些值，請勿加入密鑰」。Token 要放「網路密鑰」。
- **網路密鑰怎麼運作**：指定主機、類型「權杖」、標頭（例如 `Authorization`）、前綴（例如 `Bearer`）與權杖；請求經 Proxy 加上密鑰，Claude 看不到密鑰本身。
- **User ID 這類非密鑰識別碼**可放環境變數（例如 `LINE_USER_ID`）。
- **從環境的編輯畫面加設定**，不要誤加到「新增雲端環境」的視窗。

```mermaid
flowchart LR
  A[改環境設定] --> B{改了什麼?}
  B -->|網路存取層級| C[約一分鐘內跟上]
  B -->|環境變數| D[VM 重建或開新 session]
  B -->|專案設定| E[只影響新討論串]
  B -->|網路密鑰| F[官方沒寫 開新 session 測]
```

*圖說：* 不同設定的生效時間（依官方文件整理的示意圖，非官方圖）。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| 網路存取「受限」 | 允許清單模式 | 雲端環境只能連清單上的網站。 |
| 網路密鑰 | Proxy 注入的密鑰 | 設定主機與標頭，請求經 Proxy 附上權杖，Claude 看不到值。 |

## 心得與注意事項

- 這次的實例：某個每日抓資料並推播的任務要連數個網站。連線測試（2026-11-02）多數回 200；其中一個網站首頁被 Cloudflare 擋（403），但 RSS 可讀，建議改用 RSS。
- 金鑰還沒設定進環境時，推播測試必然失敗，不代表程式有問題。

## 相關筆記

- [LINE Messaging API 推播：Token、好友條件與官方帳號設定](../line/LINE-Messaging-API-推播-Token-好友條件與官方帳號設定.md)：LINE Token 的種類與保管

## 更新紀錄

- 2026-11-02：建立（來源：Claude 網頁版（標題未公開）專案聊天）
- 2026-11-07：對照官方文件，更正設定載入時機，補上不走允許清單的連線、GitHub proxy 範圍與專案的 GitHub App 條件
