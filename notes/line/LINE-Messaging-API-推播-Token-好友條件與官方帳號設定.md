---
title: LINE Messaging API 推播：Token、好友條件與官方帳號設定
category: line
tags: [line, messaging-api, push, channel-access-token, 官方帳號, python]
created: 2026-11-02
updated: 2026-12-01
sources:
  - type: web
    title: "Messaging API reference：Send push message"
    url: https://developers.line.biz/en/reference/messaging-api/#send-push-message
    date: 2026-11-02
  - type: web
    title: "Channel access token（LINE Developers）"
    url: https://developers.line.biz/en/docs/basics/channel-access-token/
    date: 2026-11-02
  - type: web
    title: "Messaging API pricing（LINE Developers）"
    url: https://developers.line.biz/en/docs/messaging-api/pricing/
    date: 2026-11-02
  - type: web
    title: "Change icon and display name（LINE Developers）"
    url: https://developers.line.biz/en/docs/messaging-api/icon-nickname-switch/
    date: 2026-11-02
  - type: web
    title: "Send messages（LINE Developers）"
    url: https://developers.line.biz/en/docs/messaging-api/sending-messages/
    date: 2026-11-02
related:
  - LINE-Developers-帳號架構-商用ID-Provider-與-Channel.md
  - ../powershell/排程跳出黑視窗-WindowStyle-Hidden-仍會閃與-conhost-headless.md
---

# LINE Messaging API 推播：Token、好友條件與官方帳號設定

> **一句話摘要：** 用 Push API 主動推播給自己，需要 Channel Access Token、自己的 User ID，而且自己要加官方帳號為好友；HTTP 200 只代表 LINE 收下請求，不代表對方收到。Token 放系統認證管理員，不寫進程式。

`#line` `#messaging-api` `#push` `#channel-access-token` `#官方帳號` `#python`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 官方文件 | Send push message（API reference） | 2026-11-02 | [原始網址](https://developers.line.biz/en/reference/messaging-api/#send-push-message) |
| 官方文件 | Channel access token | 2026-11-02 | [原始網址](https://developers.line.biz/en/docs/basics/channel-access-token/) |
| 官方文件 | Messaging API pricing | 2026-11-02 | [原始網址](https://developers.line.biz/en/docs/messaging-api/pricing/) |
| 官方文件 | Change icon and display name | 2026-11-02 | [原始網址](https://developers.line.biz/en/docs/messaging-api/icon-nickname-switch/) |
| 官方文件 | Send messages | 2026-11-02 | [原始網址](https://developers.line.biz/en/docs/messaging-api/sending-messages/) |

另有 1 段私人 AI 對話作為來源，未公開。

**ChatGPT 引用的其他資料：** [Messaging API 入門](https://developers.line.biz/en/docs/messaging-api/getting-started/)、[OA Manager 操作說明（台灣）](https://tw.linebiz.com/manual/line-official-account/oa-manager/)、[歡迎訊息設定教學（台灣）](https://tw.linebiz.com/manual/line-official-account/20200514welcomemessage/)、[2026 收費方案（台灣）](https://tw.linebiz.com/column/LINEOA-2026-Price-Plan/)、[最多可建立幾筆帳號（台灣說明中心）](https://help2.line.me/official_account_tw/ios/pc?contentId=20011775&lang=zh-Hant)

> **查證狀態：** 內容主要來自 ChatGPT 對話與實際操作結果。影響做法的事實，2026-11-02 由 Claude Code 對照上面的官方文件查證（WebFetch 由小模型摘要，推播條件那段是用瀏覽器讀官方頁面原文）。標示方式：**官方確認**、**實測**（使用者在 我的官方帳號 實際操作看到）、**ChatGPT 說法，未查證**。

## 核心觀念

### 推播一則訊息需要什麼

```mermaid
flowchart LR
  A["Python 程式<br/>line_notify.py"] -- "POST /v2/bot/message/push<br/>Authorization: Bearer Token" --> B["LINE Messaging API"]
  B --> C["官方帳號 我的官方帳號<br/>（Channel）"]
  C -- "to: 你的 User ID<br/>（你必須是好友）" --> D["你的手機 LINE"]
  K["Windows 認證管理員<br/>存 Token 與 User ID"] -.-> A
```

*圖說：* 程式帶著 Channel Access Token 呼叫 Push API，指定收件人的 User ID；LINE 以官方帳號的身分把訊息送給你。Token 不寫在程式裡，執行時從 Windows 認證管理員讀出。依對話內容與官方文件整理，不是官方圖。

| 需要的東西 | 在哪裡取得 | 說明 |
|---|---|---|
| Channel Access Token | Developers Console → Channel → **Messaging API** 分頁最下面 `Channel access token (long-lived)` → Issue | 呼叫 API 的通行證，機密 |
| Your user ID | Developers Console → Channel → **Basic settings** → `Your user ID` | `U` 開頭加 32 個十六進位字元，和官方帳號的 `@xxxx` ID 不同；這是**你在這個 Provider 底下**的 ID（實測） |
| 加好友 | Messaging API 分頁的 QR Code，用手機掃 | 見下方「推播條件」 |
| Webhook | **不需要** | 只做單向推播用不到；Webhook 是「使用者傳訊給官方帳號時，LINE 通知你的伺服器」用的（實測推播成功時未設定） |

**「聊天：關閉」不影響推播**：OA Manager 上方的「聊天：關閉」是人工一對一聊天的開關，和 Messaging API 無關（實測：關閉狀態下推播成功）。

### 推播條件：為什麼自己也要加好友（官方確認）

官方帳號和你的個人 LINE 是兩個獨立身分；「誰能管理官方帳號」由商用 ID 決定，「官方帳號能主動傳給誰」由好友關係決定，兩套權限分開。官方列出可以推播的對象：

- 已加官方帳號為好友的使用者
- 官方帳號已加入的群組或多人聊天
- 沒加好友、但 **7 天內**在一對一聊天傳過訊息給官方帳號的使用者

下列對象 API **仍回 200，但對方收不到**：已刪除 LINE 帳號的人、封鎖官方帳號的人、沒加好友的人（上面 7 天例外除外）。

所以 **HTTP 200 只代表 LINE 接受請求**，要確認收到得看手機；封鎖或不存在的使用者不計入發送則數（官方確認）。

以後如果有好幾個官方帳號（例如 我的官方帳號、我的官方帳號），每個都要各加一次好友；封鎖其中一個不影響其他（ChatGPT 說法，依好友條件推論合理）。

### Channel Access Token 種類（官方確認）

| 種類 | 有效期 | 每個 Channel 可發幾個 | 備註 |
|---|---|---|---|
| Long-lived（長期） | 不會過期 | 1 | Console 上直接 Issue；**Reissue 會讓舊的立刻失效**，可選擇讓舊的最多再延長 24 小時 |
| Short-lived（短期） | 30 天 | 30 | |
| v2.1（自訂有效期，用 JWT） | 最長 30 天 | 30 | 用 JSON Web Token 簽發，安全性較高 |
| Stateless（無狀態） | 15 分鐘 | 不限 | 發出後不能撤銷 |

個人測試用長期 Token 最簡單；官方建議正式系統用短效 Token 並自動輪替（ChatGPT 轉述，未逐字查證）。長期 Token 不必每次重新產生，找不到時先**重新整理頁面**（實測：停在舊頁面看不到剛產生的 Token）。

### Channel Secret 和 Access Token 不一樣

- **Channel Secret**：Basic settings 裡的密鑰，用來驗證 Webhook 請求真的來自 LINE，以及簽發短效 Token（補充，非來源內容）。
- **Channel Access Token**：呼叫 API 用的通行證。
- 兩個都是機密。截圖分享前要遮住；不小心外流就到 Basic settings 對 Channel Secret 按 Issue 重新核發。重新核發 Secret 不會讓已在使用的長期 Access Token 失效（ChatGPT 說法，未查證；實測：重新核發 Secret 後 `line_notify.py` 仍推播成功）。

### 訊息額度怎麼算

- **官方確認（開發者文件）：** push、multicast、broadcast、narrowcast 會計入則數；**reply（回覆使用者傳來的訊息）不計入**。計算單位是收件人數，一次請求最多 5 個訊息物件，仍只算 1 則（對 1 個人）。
- **台灣方案：** 輕用量每月 200 則、0 元，見 [LINE Developers 帳號架構](LINE-Developers-帳號架構-商用ID-Provider-與-Channel.md) 的「訊息額度與台灣方案」。
- **卡片訊息也一樣**：一次請求裡放文字加卡片，或一個輪播放 10 張卡片，發給 1 個人都只算 1 則；同樣內容拆成 10 次請求就是 10 則。所以每日早報這類多則內容要一次送出。
- **驗證端點不扣額度**：`POST /v2/bot/message/validate/push` 只檢查訊息格式、不發送；格式錯會回 HTTP 400 並指出哪個欄位錯。開發卡片時先用它試。本機入口是 `send.ps1 ... -DryRun`（2026-12-01 實作）。
- **輪播最多 12 張**（2026-12-01 用驗證端點實測：12 張通過，13 張回 `must not be more than 12 items`）。`altText` 長度和卡片 JSON 大小上限沒有實測，第三方說法是 1,500 字、30 KB／50 KB。
- 額度掛在每個官方帳號上、彼此不能互轉（ChatGPT 說法；官方只寫「選官方帳號再選方案」，推論一致，未逐字確認）。

### 替單則訊息換顯示名稱與頭像（官方確認）

訊息物件可加 `sender`，讓同一個官方帳號發出的訊息顯示不同名字與頭像：

```json
{
  "type": "text",
  "text": "你的排程已執行完成。",
  "sender": { "name": "系統監控", "iconUrl": "https://example.com/icon.png" }
}
```

- 訊息泡泡上方顯示自訂名稱，後面會自動加「from 帳號名稱」，避免使用者誤認。
- 聊天室頂端名稱、聊天列表、好友清單仍顯示原本的官方帳號名稱與頭像，基本檔案不能自訂。
- 官方建議先推播給自己看效果。名稱長度、禁用字、`iconUrl` 格式要看 API reference（這次沒查到細節）。
- 用途：在 我的官方帳號 裡分出「個人助理」「系統監控」「提醒助手」等來源，不必多開官方帳號（ChatGPT 提議）。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| Push API（push message） | 主動推播 | 官方帳號主動傳訊給使用者的 API，計入每月則數。 |
| Reply API（reply message） | 回覆訊息 | 使用者傳訊後，用 reply token 回覆，不計入則數；需要 Webhook。 |
| Channel Access Token | 頻道存取權杖 | 呼叫 Messaging API 的通行證，分長期、短期、v2.1、無狀態四種。 |
| Channel Secret | 頻道密鑰 | 驗證 Webhook 簽章、簽發短效 Token 用的密鑰，和 Access Token 不同。 |
| User ID | 使用者 ID | `U` 開頭加 32 個十六進位字元；同一個人在不同 Provider 底下 ID 不同。 |
| Webhook | 網路掛鉤 | 使用者傳訊給官方帳號時，LINE 呼叫你伺服器的網址；單向推播用不到。 |
| keyring | 金鑰圈（Python 套件） | 把密碼交給作業系統的安全儲存（Windows 認證管理員）保管的套件。 |
| 狀態消息 | 狀態消息 | 官方帳號名稱下方的一行簡介，最多 60 字。 |
| sender（name／iconUrl） | 自訂發送者 | 訊息物件的屬性，替單則訊息換顯示名稱與頭像。 |
| 登記簿模式 | 登記簿模式 | 排程只定時叫醒一個執行器，要檢查哪些事寫在資料夾裡的 JSON 清單；新增事項只加 JSON，不用再建排程。 |
| 去重 | 去重 | 檢查腳本記下「這件事已通知過」，避免每次被叫醒都重複發同一則；不做去重會很快用完推播額度。 |

## 操作流程

### 一、建立官方帳號並啟用 Messaging API（實測，2026-11-02）

1. [LINE Official Account Manager](https://manager.line.biz/) 建立官方帳號：帳號名稱、email、國家選台灣；**公司名稱是選填，個人可以留白**；選業種大分類與小分類。
2. 進入帳號 →「設定」→ 左側「Messaging API」→「啟用 Messaging API」→ 選定或建立 Provider（之後不能更換）；隱私權政策、服務條款網址可留白。
   - 找不到「設定」：瀏覽器視窗太窄時會被擠掉，`Ctrl` + `-` 縮小頁面比例就出現。
3. 到 [Developers Console](https://developers.line.biz/console/) → Provider → Channel：Messaging API 分頁 Issue 長期 Token，Basic settings 找 `Your user ID`。
4. 用手機掃 Messaging API 分頁的 QR Code 加好友。

### 二、最小測試程式（不裝套件、不存 Token）

```python
import json, getpass, urllib.request, urllib.error

user_id = input("請輸入 Your user ID：").strip()
token = getpass.getpass("請貼上 Channel Access Token：").strip()   # 輸入不顯示
payload = {"to": user_id, "messages": [{"type": "text", "text": "我的官方帳號 通知測試成功！"}]}
req = urllib.request.Request(
    "https://api.line.me/v2/bot/message/push",
    data=json.dumps(payload, ensure_ascii=False).encode("utf-8"),
    headers={"Authorization": f"Bearer {token}", "Content-Type": "application/json"},
    method="POST",
)
try:
    with urllib.request.urlopen(req, timeout=15) as r:
        print("LINE API 接受訊息，HTTP", r.status)
except urllib.error.HTTPError as e:
    print("發送失敗，HTTP", e.code, e.read().decode("utf-8"))
```

`py line_test.py` 執行。檔案在 `C:\Projects\<project>\line_test.py`。

### 三、可重複使用的通知工具：`line_notify.py`

ChatGPT 做好、放在 `C:\Projects\<project>\` 的工具，用 **keyring**（Python 套件，把密碼交給作業系統保管；Windows 上是「認證管理員」）存 Token 與 User ID：

```powershell
py -m pip install keyring
py line_notify.py setup                       # 第一次：輸入 User ID 與 Token
py line_notify.py send "我的官方帳號 通知測試"   # 發送
```

換 Windows 使用者帳號（例如工作排程用別的帳號執行）要在那個帳號底下重跑 `setup`。

上面的 `send` 指令和 `from line_notify import send_line_message` 是工具剛做好時的用法。2026-11-02 起本機訊息一律經 `send.ps1`（見下一節），其他程式（含 Python，用 `subprocess` 呼叫它）都一樣：直接 import 或執行 `send` 會跳過第一行 `【名稱】` 的格式檢查。`send` 現在只供 `send.ps1` 內部使用（2026-11-29 修正專案說明文件）。

### 三之一、給其他專案與排程呼叫：`send.ps1`（2026-11-02 實測）

其他專案與排程（例如 `<reminder-project>` 的 PowerShell 排程）呼叫固定入口 `C:\Projects\<project>\send.ps1`，憑證仍只存在認證管理員一份：

```powershell
powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -File C:\Projects\<project>\send.ps1 -Path C:\path\message.txt
# 或不加 -Path，從標準輸入傳：... -File send.ps1 < message.txt
```

- 訊息檔用 UTF-8（可多行、中文、emoji）；結束碼 0 成功，非 0 失敗並在 stderr 印一行原因（不含 Token），不會有互動提示。
- 做法：ps1 只負責收訊息，寫成 UTF-8 暫存檔交給 `line_notify.py send --file`。不在 PowerShell 重寫一份讀認證管理員的程式，因為 keyring 存項目的命名規則不好照抄。
- **坑 1：PowerShell 5.1 管線傳給外部程式不是 UTF-8**（預設依 `$OutputEncoding`），emoji 會壞，所以改用檔案交接。
- **坑 2：5.1 的 `2>&1` 會把外部程式的 stderr 包成錯誤**，在 `$ErrorActionPreference = 'Stop'` 下變成例外，結束碼被吃掉；呼叫期間要暫時改成 `Continue`（pwsh 7 沒有這個問題）。
- **坑 3：用 `-Command` 呼叫時，結束碼不一定照傳**；給排程用 `-File`。

### 三之二、多種定時通知共用一個排程：登記簿模式（2026-11-02 實作）

問題：每種定時通知（生活提醒、工作通知…）各建一個 Windows 排程會越來越多，難管理。做法是把「排程」和「要檢查什麼」拆開：

```mermaid
flowchart LR
    A["Windows 排程 〈通知排程〉<br/>每 15 分鐘叫醒一次"] --> B["run-checks.ps1<br/>執行器（值班員）"]
    B --> C["checks 資料夾裡的 JSON<br/>登記簿（待辦清單）"]
    C --> D1["〈reminder-project〉 的檢查腳本"]
    C --> D2["日後其他檢查腳本"]
    D1 -->|"真的有事才發"| E["send.ps1 → LINE"]
    D2 -->|"真的有事才發"| E
```

圖說：排程只負責定時叫醒執行器；執行器讀登記簿，逐一執行登記的檢查腳本；只有檢查腳本判斷「現在有事」時才呼叫 `send.ps1` 發 LINE。圖是依實作畫的（補充，非對話來源內容）。

- **新增一種通知**：寫一支檢查腳本，在 `checks\` 放一個 JSON（名稱、腳本路徑、逾時、是否啟用）。**不用碰 Windows 排程**，下一輪叫醒時執行器就會多檢查這一項。
- **分工**：訊息內容、什麼時候算「有事」、**去重**（同一件事不重複發）都由各檢查腳本自己負責；執行器只管逾時、互斥鎖、紀錄。檢查腳本沒事可做回 0，出錯回非 0。
- **執行器的保護**：每個檢查用獨立程序跑並設逾時（超時就終止，不拖累其他項）；互斥鎖讓上一輪沒跑完時下一輪直接略過，避免重複發送；壞掉的 JSON 只記 ERROR，不影響其他項；`-List` 只列出不執行、`-Only 名稱` 只跑一項。
- **額度與 AI 用量**：叫醒與「檢查後沒事」不呼叫 LINE API，不吃每月 200 則（只有實際 push 才算）；整條鏈是 Windows 排程器＋PowerShell，不用 AI，不吃 Claude 訂閱額度。真正會吃額度的風險是檢查腳本**沒做去重**（每 15 分鐘重發一次，兩天就爆）。若某個檢查腳本自己去呼叫 AI，那一項才會用 AI 額度。
- **坑：Windows PowerShell 5.1 的參數預設值裡讀不到 `$PSScriptRoot`**（會是空字串，`Join-Path` 報錯）；改在腳本內用 `Split-Path -Parent $MyInvocation.MyCommand.Path` 取得。
- **限制**：排程設成「使用者登入時才執行」，電腦沒登入就不跑；〈reminder-project〉 的設計是補發最後一則到期提醒，所以登入後會補上。

### 三之三、本機統一入口與雲端例外（2026-11-02 決定）

| | 本機專案 | 雲端專案（例如求職排程） |
|---|---|---|
| 怎麼發 | 呼叫 `send.ps1`（定時的用 `checks\*.json` 登記） | 直接呼叫 Push API |
| Token 放哪 | 只在電腦的認證管理員，專案不碰 | 雲端環境的**網路密鑰**（Proxy 注入，Claude 看不到） |
| User ID | 認證管理員 | 環境變數 `LINE_USER_ID`（不是密鑰，可放環境變數） |
| 電腦關機會怎樣 | 停 | 照發 |

- **為什麼雲端不能用 `send.ps1`**：雲端在 Anthropic 的機器上跑，碰不到你電腦上的認證管理員與檔案，也不能把檔案「寫到你電腦」（要多一個中繼，例如私人 repo）。
- **代價**：Token 因此有兩份（電腦認證管理員＋雲端網路密鑰），重新核發時兩邊都要更新。Token 一定要放網路密鑰，**不能放環境變數**（環境變數頁註明任何人都看得到）。
- **額度共用**：官方帳號每月 200 則，push 每則計入，本機與雲端通知共用，所以每個通知要自己去重、能合併就合併（雲端每天彙整一則）。
- **不要用 Remote Control 讓雲端指揮電腦發 LINE**：官方沒有說明雲端可以啟動它；就算可行，雲端要讀不可信網頁，被注入指令時影響範圍會變成整台電腦，而直接打 Push API 最壞只是亂發訊息（見 [Remote Control 筆記](../claude/Claude-Code-Remote-Control-從外面用家裡電腦.md) 的安全性一節）。
- **用 hook 把關**：`custom-hook.py` 會攔 `〈通知發送專案〉` 以外的專案直接碰 LINE API 或憑證的動作（見[權限規則筆記](../claude/Claude-Code-權限規則-deny-ask-與自動模式.md)），規則寫在 個人規則檔「LINE 通知與遠端控制」。
- **訊息格式**（2026-11-02 規定、同日修訂）：第一行固定 `【名稱】`，內容從第二行開始，收到時一眼看出是誰發的。為什麼格式在統一入口 `send.ps1` 檢查：所有本機專案都經它，把關一次就夠；雲端專案沒有這道檢查，靠自己遵守。**但名稱不能由專案自己決定**：直接用資料夾名稱（`<reminder-project>`）反而難讀，用使用者看得懂的「生活提醒」；所以專案收到發送要求時要主動問使用者名稱、內容與格式，確認後才做。機制只能檢查格式，檢查不到「有沒有討論過」，這部分靠規則。
- 常見混淆：舊版 〈reminder-project〉 的說明寫「請輸入 LINE 金鑰」，指的就是 Access Token 與 User ID 這兩樣；**Channel Secret 完全用不到**（它是驗證 Webhook 來源用的，我們只做單向推播）。

### 四、官方帳號外觀設定（OA Manager，實測路徑）

| 項目 | 路徑 | 限制 |
|---|---|---|
| 狀態消息（帳號名稱下的一行簡介） | 設定 → 帳號設定 → 編輯基本檔案 → 基本檔案資訊設定 → 帳號資訊 → 狀態消息 | 最多 60 字；改完 1 小時內不能再改（畫面顯示） |
| 頭像（基本檔案圖片） | 上方分頁「商業簡介」（在「聊天」和「LINE VOOM」之間）→ 基本檔案資訊設定 → 基本檔案圖片的綠色鉛筆 | 640×640 px、3 MB 以下（畫面顯示）；「取用範圍」是決定哪一塊被裁成圓形；改完有冷卻時間，畫面會顯示下次可更新時間 |
| 背景圖片 | 同上，「上傳照片」區 | 選填，只出現在帳號介紹頁，不影響推播；ChatGPT 說 2026/10/22 起比例改為 2:1（未查證） |
| 加入好友的歡迎訊息 | 主頁 → 左側「加入好友的歡迎訊息」 | 勾「僅於首次加入好友時傳送」：之後封鎖再解除不會重收；只影響歡迎訊息，不影響 API 推播；改完不會重發給既有好友 |

- **Channel description（Developers Console）和狀態消息（OA Manager）是兩個不同欄位**，要各自設定。
- 官方帳號名稱：未認證帳號可以改，改完 7 天內不能再改（ChatGPT 與第三方網站說法，官方說明中心沒查到）。

## 心得與注意事項

- **卡片訊息（Flex Message）在匯出和通知裡只剩替代文字（altText）**（2026-11-04 實測）：用 LINE「傳送聊天記錄」匯出某銀行官方帳號的聊天室，刷卡通知全部只剩「🔔LINE Pay聯名卡消費通知🔔」這類字樣，金額、商店都不見；同樣是官方帳號的「LINE錢包」付款通知是純文字訊息，匯出後金額、商店名稱都在。自己發通知時，要被搜尋或匯出的重點要寫進文字訊息，或寫進 altText。另外，LINE 沒有讀取個人聊天室的介面，webhook 只收得到傳給自己官方帳號的訊息。
- **截圖前先遮金鑰**：這次給 ChatGPT 的截圖完整露出 Channel Secret，事後重新核發。截圖會留在對話與分享連結裡；ChatGPT 分享連結任何人拿到都能看，分享前想一下裡面有沒有拍到 Token 或 Secret。
- **HTTP 200 ≠ 收到**：封鎖、刪帳號、沒加好友的對象也回 200，要看手機確認。
- **AI 指錯介面位置很常見**：ChatGPT 對狀態消息位置連續指錯兩次，最後是使用者自己找到。後台介面常改版，照實際畫面為準。
- **排程的限制**（ChatGPT 說法）：Windows 工作排程要電腦開機才會執行；要收「程式失敗」通知得在程式裡另外寫錯誤處理，不是建了排程就會自動通知。「手動執行成功」和「排程無人操作時成功」是兩種不同的驗收。
- **重開視窗再測一次**：確認 `line_notify.py` 能從認證管理員讀出 Token，不用每次重輸。
- 重要的數字和規則可以點上面的官方連結再確認；後台畫面以實際看到的為準。

## 相關筆記

- [LINE Developers 帳號架構：商用 ID、Provider 與 Channel](LINE-Developers-帳號架構-商用ID-Provider-與-Channel.md)：商用 ID、Provider、Channel 的關係、數量上限與台灣方案（來自同一系列的設定過程）
- [Claude Code 雲端環境設定：只在工作階段開始時載入](../claude/Claude-Code-雲端環境設定-只在工作階段開始時載入.md)：雲端排程要用 LINE 推播時，Token 與 User ID 的放法
- [排程跳出黑視窗：-WindowStyle Hidden 仍會閃與 conhost --headless](../powershell/排程跳出黑視窗-WindowStyle-Hidden-仍會閃與-conhost-headless.md)

## 更新紀錄

- 2026-12-01：「訊息額度怎麼算」補卡片訊息的算法、驗證端點不扣額度、輪播最多 12 張（實測）（來源：Claude Code 對話，〈通知發送專案〉）
- 2026-11-29：修正「三、line_notify.py」的呼叫方式：其他程式一律經 `send.ps1`，不直接 import 或執行 `send`（來源：Claude Code 對話，〈通知發送專案〉）
- 2026-11-04：心得新增「卡片訊息在匯出和通知裡只剩替代文字」（來源：Claude Code 對話，每日紀錄加記帳的資料來源測試）
- 2026-11-02：新增「三之二、登記簿模式」：多種定時通知共用一個排程、檢查腳本自己去重、排程與額度的關係（排程不吃 LINE 額度也不吃 AI 額度）、5.1 的 `$PSScriptRoot` 坑（來源：Claude Code 對話，實作並測試）
- 2026-11-02：新增「三之一、send.ps1」：給其他專案與排程呼叫的入口，以及 PowerShell 5.1 編碼、stderr、結束碼三個坑（來源：Claude Code 對話，實測）
- 2026-11-02：建立（來源：ChatGPT 對話（標題未公開），並對照 LINE Developers 官方文件查證）
- 2026-11-02：新增「三之三、本機統一入口與雲端例外」（本機與雲端發送方式對照、Token 兩份、額度共用、為何不用 Remote Control、Channel Secret 用不到；來源：Claude Code 對話（標題未公開））
