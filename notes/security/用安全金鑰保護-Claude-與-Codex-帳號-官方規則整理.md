---
title: 用安全金鑰保護 Claude 與 Codex 帳號：官方規則整理
category: security
tags: [security, yubikey, fido2, passkey, claude, codex, openai, 受信任裝置]
created: 2026-11-20
updated: 2026-11-20
sources:
  - type: web
    title: "Remote Control（Claude Code Docs）"
    url: https://code.claude.com/docs/en/remote-control
    date: 2026-11-20
  - type: web
    title: "Advanced Account Security（OpenAI Help Center）"
    url: https://help.openai.com/en/articles/20001221-advanced-account-security
    date: 2026-11-20
  - type: web
    title: "Passkeys to secure your OpenAI account（OpenAI Help Center）"
    url: https://help.openai.com/en/articles/20001039-passkeys-to-secure-your-openai-account
    date: 2026-11-20
  - type: web
    title: "推出進階帳戶安全性（OpenAI）"
    url: https://openai.com/zh-Hant/index/advanced-account-security/
    date: 2026-11-20
related:
  - ../claude/Claude-Code-Remote-Control-從外面用家裡電腦.md
  - ../network/Tailscale-設定總覽-電腦與手機.md
---

# 用安全金鑰保護 Claude 與 Codex 帳號：官方規則整理

> **一句話摘要：** 安全金鑰（如 YubiKey）保護的是「登入」這一關：Claude 的受信任裝置允許用硬體安全金鑰當本人確認，OpenAI 的進階帳號安全則要求 passkey 或安全金鑰並且**可以隨時關閉**；兩邊官方文件都沒有限定 YubiKey 品牌，OpenAI 明寫任何 FIDO 相容金鑰都能用。

`#security` `#yubikey` `#fido2` `#passkey` `#claude` `#codex` `#受信任裝置`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 官方文件 | Remote Control（Claude Code Docs） | 2026-11-20 | [原始網址](https://code.claude.com/docs/en/remote-control) |
| 官方說明 | Advanced Account Security（OpenAI Help Center） | 2026-11-20 | [原始網址](https://help.openai.com/en/articles/20001221-advanced-account-security) |
| 官方說明 | Passkeys to secure your OpenAI account | 2026-11-20 | [原始網址](https://help.openai.com/en/articles/20001039-passkeys-to-secure-your-openai-account) |
| 官方公告 | 推出進階帳戶安全性（2026-04-30） | 2026-11-20 | [原始網址](https://openai.com/zh-Hant/index/advanced-account-security/) |

另有 1 段私人 AI 對話作為來源，未公開。

> 查證方式：Claude 文件由子代理逐字讀取（`remote-control` 頁前約 4 萬字元，含受信任裝置整段）；OpenAI 說明頁因伺服器擋抓取工具（HTTP 403），改用使用者的 Microsoft Edge 瀏覽器實際打開讀取，2026-11-20。

## 核心觀念

### 這把金鑰能做什麼、不能做什麼

安全金鑰是「確認是你本人」的硬體：插上去按一下（或用 NFC 感應手機），不必輸入密碼，也不怕鍵盤側錄或假登入頁騙走密碼。它保護的是**登入那一刻**；登入之後留在瀏覽器裡的登入狀態，仍要靠登出與清除資料處理。（補充，非來源內容）

### Claude：受信任裝置（Trusted Devices）與硬體安全金鑰

**官方文件明確寫出的：**

- 適用 Pro、Max、Ultra、Team、Enterprise，**預設關閉**。個人帳號自己到設定的 Cowork 或 Account 頁開「Require trusted devices」；Team／Enterprise 由 Owner 在 Organization settings > Capabilities > Remote sessions 開。
- 範圍是整個帳號，不能依專案設定。只保護**開啟之後新建**的 Remote Control session，既有的不追溯。
- 只管 Claude Code 的 Remote Control（與 Cowork 的 Computer access）；一般聊天、終端機的 Claude Code、API 不受影響。
- **每個瀏覽器、手機、桌面 App 各登記一個憑證**；登記只在完整登入後不久提供。終端機的 Claude Code 沒有獨立登記步驟，登入時自動取得憑證。
- 登入超過 **18 小時**，下次操作要用 Face ID、Touch ID、Windows Hello 或 passkey 確認一次。**沒有這些平台認證器的人，可以用硬體安全金鑰，或重新登入。**
- 生物辨識在裝置端完成，Anthropic 不接收也不儲存指紋；伺服器只存裝置公鑰與名稱、平台、登記時間等基本資料。
- 沒登記的裝置：**不能查看或操控** Remote Control session；一般 Claude 聊天不受影響。
- 移除：`claude.ai/settings/account` 的 Trusted devices 區，**移除立即撤銷憑證**，之後重新登入可再登記。憑證不續期也會自己過期。

**官方文件沒有寫的（這是「文件沒寫」，不是「不知道」）：**

- 沒有點名 YubiKey 或 FIDO2，只寫「hardware security key」；金鑰規格與登記方式沒寫。
- 沒寫一個帳號最多能登記幾個裝置或幾把金鑰。（網路上有第三方使用者回報「一次只能登記一把」，不是官方說法。）
- 沒寫憑證幾天過期、沒寫各平台登記畫面的步驟、沒寫未登記裝置看到的確切畫面。

### OpenAI：進階帳號安全（Advanced Account Security）

2026-04-30 推出的自選設定，適用個人 ChatGPT 帳號，**同時保護 ChatGPT 與 Codex 帳號**（官方公告：適用於透過該登入方式存取的 ChatGPT 與 Codex 帳戶）。

**開啟條件：**

- 至少兩種安全登入方式，其中一種要能跨裝置（同步的 passkey 或安全金鑰）。可以是「passkey＋硬體金鑰」「兩個 passkey（至少一個跨裝置）」「兩把硬體金鑰」。
- **任何 FIDO 相容的安全金鑰都能用**，YubiKey 組合包只是選配、不是必要。
- 開啟時會發**復原金鑰（recovery key）**，必須存好。
- 不適用 Enterprise 管理帳號、已驗證網域的帳號；工作區帳號視設定而定。畫面沒出現就是這個帳號不可用。

**開啟後的變化：**

- 改用 passkey 或安全金鑰登入；**密碼登入、Email 與簡訊驗證碼、Email 帳號復原全部停用**。
- 登入工作階段變短（要更常重新登入）、登入通知 Email 開啟、對話自動不用於訓練。
- 設定完成後會**登出所有裝置**，要用金鑰重新登入。

**可以關掉嗎？可以。** 路徑：ChatGPT 的 Settings > Security > Advanced Account Security > **Disable**，可能要先完成安全登入。關閉後：密碼、Email／簡訊碼與 Email 復原恢復，登入警示 Email 關閉，**復原金鑰作廢**；已加的 passkey 與安全金鑰留在帳號上，只是不再必須。

**代價（官方寫得很清楚）：**

- OpenAI 客服**不能**重設密碼、不能移除進階帳號安全、不能增減登入方式來幫你恢復存取。
- 弄丟所有登入方式與復原金鑰，**可能永久失去帳號**。
- 用復原金鑰復原時，帳號要等 **48 小時**才解鎖；復原金鑰一次性，遺失或外洩要到 Settings > Security > Advanced Account Security > Recovery keys > Manage 更換（舊的作廢）。

**官方沒有寫的：** 用 Google 或 Apple 登入的帳號能不能開（頁面只說 passkey 是否可用取決於帳號建立方式、有沒有 Email、登入方式）；縮短後的工作階段實際多久；對 Codex CLI 既有登入的具體影響。這些要看自己帳號的 Settings > Security 畫面。

### 兩邊比較

| | Claude 受信任裝置 | OpenAI 進階帳號安全 |
|---|---|---|
| 保護什麼 | Remote Control 的查看與操控（遠端連回家） | 整個帳號登入，含 Codex |
| 金鑰的角色 | 沒有平台認證器時可用硬體安全金鑰 | 登入必須用 passkey 或安全金鑰 |
| 能關嗎 | 能（設定頁關閉要求、可移除裝置） | 能（Disable，密碼恢復） |
| 鎖死風險 | 低（可重新登入） | 高（客服不能救） |
| 金鑰數量要求 | 文件沒寫上限 | 至少兩種登入方式 |

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| FIDO2 | FIDO2 標準 | 用公開金鑰密碼學、不傳密碼的登入標準；passkey 與硬體安全金鑰都屬於這一類。（補充，非來源內容） |
| 安全金鑰（security key） | 硬體安全金鑰 | 插上或用 NFC 感應的小硬體，用來證明本人，例如 YubiKey。 |
| Advanced Account Security | 進階帳號安全 | OpenAI 的自選設定：停用密碼與 Email／簡訊復原，只准 passkey／安全金鑰登入，並保護 Codex。 |
| recovery key | 復原金鑰 | 進階帳號安全開啟時發的一次性金鑰；弄丟登入方式時用它啟動復原，要等 48 小時。 |
| Trusted Devices | 受信任裝置 | Claude 的 Remote Control 防護，見 [Remote Control 筆記](../claude/Claude-Code-Remote-Control-從外面用家裡電腦.md)。 |

## 操作流程

**想用安全金鑰時（建議順序；是這次討論的建議，不是官方流程）**

1. 先確認有**第二把備用金鑰**，或有可靠的跨裝置 passkey。沒有就先不要開 OpenAI 的進階帳號安全。
2. 到 ChatGPT 網頁版 Settings > Security，看有沒有 Passkeys／Advanced Account Security 選項（沒有就是這個帳號不可用）。
3. 先只「Add passkey」把金鑰加進帳號，確認能用金鑰登入，再決定要不要 Enroll。
4. Enroll 時把復原金鑰存到**電腦以外**的安全地方，並實測一次登入。
5. Claude 這邊：到 Cowork 或 Account 頁開「Require trusted devices」前，先在家用要用的裝置實測登記與 18 小時確認（金鑰是否被接受，文件沒寫，要實測）。

## 心得與注意事項

- 這次一開始我用搜尋摘要回答，說「Claude 受信任裝置官方主要寫 Team／Enterprise、個人帳號不明確」，是**錯的**；逐字讀官方文件後確認個人帳號可以自己開，與 11/4 的查證一致。搜尋摘要和第三方資料只能當線索，要結論得讀原文。
- 工具抓不到頁面（403）時不要拿摘要頂替；改用使用者規定的 Edge 實際打開，連到之前先確認瀏覽器是 Edge（UA 含 `Edg/`）。
- 兩邊文件都沒指名某個型號一定能用：OpenAI 明寫任何 FIDO 相容金鑰可用，且其公告把 YubiKey C NFC 列為可搭配筆電與手機的備援金鑰；Claude 只寫 hardware security key。YubiKey 5 系列支援 FIDO2 是廠商產品常識（補充，非來源內容）。最終以實測為準。
- 金鑰 USB-C 孔：公用電腦沒有 USB-C 要用轉接頭；手機用 NFC 感應。（補充，非來源內容）

## 相關筆記

- [Claude Code Remote Control：從外面用家裡電腦](../claude/Claude-Code-Remote-Control-從外面用家裡電腦.md)：受信任裝置的完整背景與外出準備，來自同一個對話
- [Tailscale 設定總覽：電腦與手機](../network/Tailscale-設定總覽-電腦與手機.md)：手機當 SSH 客戶端那條路要用到

## 更新紀錄

- 2026-11-20：建立（來源：Claude 與 OpenAI 官方文件逐頁讀取；Claude 對話（標題未公開））
