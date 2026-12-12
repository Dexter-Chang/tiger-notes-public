---
title: n8n 第一次上手：Docker 本機架設與 AI 寫的流程檔除錯
category: automation
tags: [n8n, 自動化, webhook, docker, 除錯]
created: 2026-12-07
updated: 2026-12-08
sources:
  - type: web
    title: "Webhook node documentation"
    url: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/
    date: 2026-12-07
  - type: web
    title: "Respond to Webhook"
    url: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.respondtowebhook/
    date: 2026-12-07
  - type: web
    title: "Edit Fields (Set)"
    url: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.set/
    date: 2026-12-07
  - type: web
    title: "Docker（n8n 安裝說明）"
    url: https://docs.n8n.io/hosting/installation/docker/
    date: 2026-12-07
related:
  - ../security/本機-server-只綁-127.0.0.1-還不夠-簡單請求與-DNS-rebinding.md
  - ../javascript/Google-Apps-Script-串-Gemini-表單送出自動分類與寄信.md
---

# n8n 第一次上手：Docker 本機架設與 AI 寫的流程檔除錯

> **一句話摘要：** 用 Docker 在本機起 n8n 3.4.4，實測 omniflow repo 裡 AI 寫的流程檔，發現匯入後網址被換掉、回 500、欄位空白三個問題，修正後跑通。

`#n8n` `#自動化` `#webhook` `#docker` `#除錯`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | n8n 官方文件：Webhook node | 2026-12-07 | [原始網址](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/) |
| 網頁 | n8n 官方文件：Respond to Webhook | 2026-12-07 | [原始網址](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.respondtowebhook/) |
| 網頁 | n8n 官方文件：Edit Fields (Set) | 2026-12-07 | [原始網址](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.set/) |
| 網頁 | n8n 官方文件：Docker 安裝 | 2026-12-07 | [原始網址](https://docs.n8n.io/hosting/installation/docker/) |

另有 1 段私人 AI 對話作為來源，未公開。

> 圖片出處：使用者自己在本機 n8n（3.4.4）的操作截圖。實測的 repo 是 omniflow，修正 commit `95e4c61`。

## 核心觀念

### n8n 是什麼

n8n 是**流程自動化（workflow automation）**工具，和 Zapier、Make 同類：在畫布上把一個個**節點（node）**連起來，資料從左往右流，每個節點做一件事（收請求、改欄位、發通知、呼叫 API）。和 Zapier、Make 最大的差別是 n8n 可以**自己架設**，這次就是用 Docker 在本機跑起來。

### 用 Docker 在本機起 n8n

- **映像檔（image）**像安裝光碟，**容器（container）**是用它跑起來的機器，**volume** 是外接硬碟。容器刪掉重建，接回同一個 volume，帳號和流程都還在。
- 這次用的指令（官方文件寫的是 `-p 5678:5678`、volume `n8n_data`，這裡改成只綁本機、換個 volume 名稱）：
  ```bash
  docker pull n8nio/n8n:latest
  docker run -d --name n8n-verify -p 127.0.0.1:5678:5678 \
    -e GENERIC_TIMEZONE=Asia/Taipei -e TZ=Asia/Taipei \
    -v n8n-verify-data:/home/node/.n8n n8nio/n8n:latest
  ```
- `127.0.0.1:5678:5678` 讓**只有這台電腦**連得到；repo 的 `docker-compose.yml` 寫 `"5678:5678"`，區網其他裝置也連得到。
- 2026-12-07 拉到的 `latest` 是 **3.4.4**，也是官方標示的 stable 版。映像檔在 Docker Desktop 顯示 2.17 GB。
- 官方 Docker 頁目前標註內容過時，建議改看 Docker Compose 安裝頁（查證時發現）。

### 介面重點

- 第一次開 `http://localhost:5678` 要建 **owner** 帳號（第一個註冊的人就是管理員）。帳號存在 volume 裡的資料庫，不是 n8n 雲端帳號；email 可以填假的，不會寄驗證信 (未查證)。
- 中間上方三個分頁：**Editor**（畫布）、**Executions**（執行紀錄）、**Evaluations**（AI 流程評測）。
- 新版 n8n 有很多 AI 入口：n8n Assistant、匯入時跳出的 **MCP connector**（讓 Claude、ChatGPT 直接改流程）。今天都按略過：接上 MCP 等於多開一個讓 AI 改流程的權限入口，要另外決定。
- 匯入流程檔：先開一個流程（左側「+」→ New workflow），再按**流程名稱右邊的「⋯」→ Import from File**。左側欄的「+」選單裡沒有匯入。

### 測試網址與正式網址

Webhook 節點有兩個網址：

| | 測試網址 Test URL | 正式網址 Production URL |
|---|---|---|
| 路徑 | `/webhook-test/<path>` | `/webhook/<path>` |
| 什麼時候有效 | 按 **Execute** 或節點裡的 **Listen for test event** 之後 | 流程按 **Publish** 之後 |
| 資料看得到嗎 | 畫布上直接看到每個節點的資料 | 畫布上不顯示，要到 Executions 看 |
| 用途 | 開發、除錯 | 給外部程式正式呼叫 |

實測：按一次 Execute 只收一筆請求，收到後就停止監聽（錯誤訊息的提示也這樣寫）；官方文件沒寫等待時間上限。新版文件都用「publish」，不再說「activate」。

### Executions：除錯的地方

每次執行都會存下每個節點的輸入（INPUT）與輸出（OUTPUT）。點開某一筆，雙擊節點就看得到資料。**Copy to editor** 可以把那次的資料帶回編輯器，用同一筆資料重跑。

### 資料在節點之間怎麼傳

- Webhook 節點把收到的請求包成 `{ headers, params, query, body }`，**送來的 JSON 在 `body` 底下**。後面的節點要寫 `$json.body.category`，不是 `$json.category`。
- **表達式（expression）**：參數值以 `=` 開頭、用 `{{ }}` 包起來的部分才會當 JavaScript 執行，例如 `={{ $json.body.priority }}`。沒有 `{{ }}` 的 `$json.xxx` 只是普通文字。
- **Edit Fields (Set)** 節點：新增或改寫欄位。Manual Mapping 模式在畫面上逐欄設定；「Include Other Input Fields」關掉時只輸出這裡設定的欄位，其他輸入資料都丟掉（3.4.4 介面上看到的名稱，官方文件寫成 Include in Output）。

## 實測紀錄：AI 寫的流程檔哪裡壞了

omniflow repo 的 `workflows/n8n_ticket_triage_workflow.json` 是之前請 AI 寫的：Webhook → Set「Annotate Ticket」→ Respond to Webhook。JSON 格式正確，但匯入 n8n 3.4.4 後不能用：

| # | 現象 | 原因 | 修法 |
|---|---|---|---|
| 1 | 送到 `/webhook-test/omniflow-ticket-triage` 一直 404 | 原檔 `webhookId` 和 `path` 都寫成 `omniflow-ticket-triage`（不是 UUID），匯入時 n8n 重新產生 webhookId，連路徑也換成一串 UUID | `webhookId` 改成 UUID、和 `path` 分開；修正後從介面匯入，路徑保留 |
| 2 | 送到正確網址回 **500**：`Unused Respond to Webhook node found in the workflow` | Webhook 的 `responseMode` 是 `lastNode`（When Last Node Finishes），流程裡卻有 Respond to Webhook 節點 | 改成 `responseNode`（Using 'Respond to Webhook' Node） |
| 3 | Set 節點的欄位是空的 | 節點標 `typeVersion: 3.4`，參數卻是舊版 `values.string` 寫法；n8n 照 3.4 版的格式（`assignments`）讀，看不懂的整段丟掉，**不會報錯** | 改用 `assignments` 格式，並從 `body` 取出欄位 |
| 4 | 回覆內容取不到值 | `responseBody` 沒有 `{{ }}`，而且寫 `$json.source_record_id`（資料其實在 `body` 底下） | 改成 `={{ { ... } }}` 表達式 |

修正後用 webhook 測試網址實測，回 HTTP 200，5 個欄位齊全（`source_record_id`、`category`、`priority`、`workflow_status`、`handler_team`）。

另一個發現：repo 的 `data/sample_ticket_request.json` 是送給 **Python API** 的原始工單；Python 處理完送給 n8n 的是 `NormalizedRecord`（已有 AI 分好的 `category`、`priority`），所以測 n8n 要用後者的格式。

### 正式網址與 Python 端到端

- **Publish 前**打正式網址 `/webhook/omniflow-ticket-triage` 回 404；**Publish 後**回 200，內容和測試網址相同。
- n8n 裡有兩個流程用同一個路徑，但只 Publish 其中一個，正式網址就沒有衝突。
- 端到端：啟動 omniflow 的 FastAPI 時**用環境變數臨時帶入** `N8N_WEBHOOK_URL`（不改 `.env`；pydantic-settings 讀設定時，環境變數優先於 `.env` 檔），`DATABASE_PATH` 指到暫存區，避免在 repo 裡產生資料庫檔：
  ```bash
  N8N_WEBHOOK_URL="http://127.0.0.1:5678/webhook/omniflow-ticket-triage" \
  DATABASE_PATH="<暫存資料夾>/omniflow.db" \
  venv/Scripts/python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
  ```
  再把原始工單 POST 到 `/api/v1/sync/ticket`：mock AI 分類出 `billing`／`high`，Python 送給 n8n，n8n 回 200，API 回應的 `downstream.workflow` 是 `status: success`、`status_code: 200`，`body_preview` 就是 n8n 的回覆。整條 **API → AI 分類 → n8n → 回覆**實際跑通。

## 操作流程

1. 開 Docker Desktop，拉映像檔、起容器（見上方指令）。確認有在跑：
   ```powershell
   docker ps --filter name=n8n-verify
   curl.exe http://localhost:5678/healthz
   ```
2. 瀏覽器開 `http://localhost:5678` 建 owner 帳號，AI 助手、MCP 提示都先略過。
3. New workflow →「⋯」→ Import from File，選流程檔。
4. 雙擊每個節點檢查參數：Webhook 的 **Path**、Set 的欄位有沒有值。
5. 按 **Execute**，從終端機送測試資料：
   ```powershell
   curl.exe -X POST -H "Content-Type: application/json" --data-binary "@test.json" http://localhost:5678/webhook-test/omniflow-ticket-triage
   ```
6. 節點全綠就成功；紅色就雙擊看錯誤，或到 Executions 看那一筆。
7. 要看 n8n 實際存了什麼參數（比對設定檔和匯入後的差異），可以在容器裡匯出（Git Bash 要先關路徑轉換）：
   ```bash
   MSYS_NO_PATHCONV=1 docker exec n8n-verify n8n export:workflow --id=<流程ID> --output=/tmp/wf.json
   MSYS_NO_PATHCONV=1 docker exec n8n-verify cat /tmp/wf.json
   ```

## 實測紀錄：加上 Switch 分流（自己動手設定）

原本 n8n 只負責收件和回覆，判斷都在 Python。改成：Python 的 AI 判斷「這是什麼工單」，**n8n 決定「交給誰、多久內處理」**。路由規則放在 n8n，非工程師也能在畫面上改。

最後的路線（規則**由上往下比，第一個符合就停**）：

| 順序 | 條件 | 路線 | handler_team | sla_hours |
|---|---|---|---|---|
| 1 | priority 是 high **或** urgent | urgent | support-tier2 | 4 |
| 2 | category 是 billing | billing | finance-ops | 24 |
| 3 | category 是 technical（自己在介面上加的） | technical | tech-ops | 12 |
| — | 都不符合（Fallback Output） | standard | support-ops | 48 |

### 在介面上怎麼設定

- **Switch 節點**：Mode 選 **Rules**，每條 **Routing Rule** 由「左值（切到 Expression，填 `{{ $json.category }}`）＋比較方式（String → is equal to）＋右值（`technical`）」組成；同一條可以放多個條件，用 AND／OR 串起來。打開 **Rename Output** 幫出口取名，畫布上的線就會顯示名稱。**Add Routing Rule** 新增規則，可以拖曳調整順序。
- **Fallback Output**：在 Options 設成 **Extra Output**，沒符合任何規則的資料就從多出來的出口走。預設值是 None，會**直接丟掉沒符合的資料**（n8n 原始碼的提示是這樣寫的）。
- **分支節點**：從 Switch 的出口圓點拉線到空白處，搜尋 **Edit Fields**，新增欄位：route、handler_team（String）、sla_hours（Number）。再從新節點拉線到 Respond to Webhook。多條分支可以接到同一個 Respond 節點，每筆資料只會走其中一條。
- 改完要按 **Publish**，正式網址才會套用新版本。

### 自己設定時踩到的坑

新增 Technical 分支時忘了打開 **Include Other Input Fields**。結果路由正確、HTTP 200，但回覆少了 `source_record_id`、`category`、`priority`、`workflow_status`：這個節點只輸出自己設的 3 個欄位，Respond 讀不到的欄位就被**默默省略，不會報錯**。打開這個開關、再 Publish 一次就修好了。驗收時要**檢查回覆欄位齊不齊**，不能只看有沒有成功。

![Technical 分支的 Include Other Input Fields 沒打開](../../assets/n8n-第一次上手-Docker-本機架設與-AI-寫的流程檔除錯/06-include-other-fields-off.png)

*圖說：* 自己新增的 Technical 分支節點：sla_hours 設成 Number 12，但下方的「Include Other Input Fields」是關的，所以前面的欄位都沒有帶下去。

### 其他發現

- 介面上新增的 Edit Fields 是 **3.5 版**，之前手寫的是 3.4 版，同一個流程可以混用不同版本。介面一定會用最新版建節點，AI 手寫的流程檔只能猜格式。**從介面建好再匯出，比手寫 JSON 可靠**。
- 用 `n8n export:workflow` 匯出的檔案會附帶 `shared` 欄位，裡面有擁有者的名字與 email。放進 repo 前只保留 `name`、`nodes`、`connections`、`settings`。
- 用指令切換發布：`n8n unpublish:workflow --id=…`、`n8n publish:workflow --id=…`。剛 unpublish 就馬上 publish 另一個同路徑的流程，會出現「There is a conflict with one of the webhooks」；重啟容器後再 publish 就成功了。
- 實測：五種工單（technical/low、technical/high、billing/medium、general/low、高優先度）都走到正確路線，欄位齊全。omniflow commit `22150a6`。

## 圖解

```mermaid
flowchart LR
  P[Python WorkflowService<br/>POST NormalizedRecord] --> W[Webhook 節點<br/>包成 headers/params/query/body]
  W --> S[Edit Fields Set<br/>從 body 取 3 欄 + 加 2 欄]
  S --> R[Respond to Webhook<br/>組成 JSON 回覆]
  R -->|HTTP 200| P
```

*圖說：* 修正後的資料流。Python 把整理好的工單送進 Webhook，Set 節點取出工單編號、分類、優先度並加上 `workflow_status`、`handler_team`，Respond 節點回覆給 Python。原版壞在三處：Webhook 的網址被換、回覆模式和 Respond 節點衝突、Set 節點欄位是空的。

![Set 節點欄位空白](../../assets/n8n-第一次上手-Docker-本機架設與-AI-寫的流程檔除錯/01-set-node-empty.png)

*圖說：* 原版匯入後打開「Annotate Ticket」：Mode 是 Manual Mapping，「Fields to Set」是空的，只顯示「Drag input fields here or Add Field」；「Include Other Input Fields」是關的。

![路徑被換成 UUID 並回 500](../../assets/n8n-第一次上手-Docker-本機架設與-AI-寫的流程檔除錯/02-path-rewritten-and-500.png)

*圖說：* 原版的 Webhook 節點：Path 和 Test URL 都變成 `3f858a42-…` 這串 UUID，不是檔案裡寫的 `omniflow-ticket-triage`；右側輸出區的紅字就是 `Unused Respond to Webhook node` 錯誤。

*（截圖未公開：修正版執行成功）*

*圖說：* 修正版在 Executions 分頁：Dec 7 09:06:17 那筆 Succeeded in 105ms，三個節點都打綠勾，節點之間標示「1 item」。

*（截圖未公開：修正版從介面匯入後路徑保留）*

*圖說：* 修正版從介面重新匯入後，Webhook 的 Path 維持 `omniflow-ticket-triage`，Test URL 是 `http://localhost:5678/webhook-test/omniflow-ticket-triage`。

```mermaid
flowchart LR
  W[Webhook] --> A[Annotate Ticket]
  A --> S{Switch<br/>Route by Priority and Category}
  S -->|1. priority high/urgent| U[Urgent: Tier 2<br/>SLA 4h]
  S -->|2. category billing| B[Billing: Finance Ops<br/>SLA 24h]
  S -->|3. category technical| T[Technical: Tech Ops<br/>SLA 12h]
  S -->|fallback| D[Standard: Support Ops<br/>SLA 48h]
  U --> R[Respond to OmniFlow]
  B --> R
  T --> R
  D --> R
```

*圖說：* 加了分流之後的流程。Switch 由上往下比對，第一個符合的規則決定路線；都不符合就走 fallback。四條分支都接到同一個 Respond 節點。

![分流版畫布](../../assets/n8n-第一次上手-Docker-本機架設與-AI-寫的流程檔除錯/05-routing-canvas.png)

*圖說：* 剛加上 Switch、還沒加 technical 路線時的畫布。Switch 有 urgent、billing、standard 三個出口，各接一個 Edit Fields，再匯到 Respond to OmniFlow；右上角顯示 Published。

## 心得與注意事項

- **AI 寫的流程檔要實際匯入跑過才算數**。JSON 格式正確、看起來合理，不代表 n8n 讀得懂：版本對不上的參數會被**悄悄丟掉**，不會報錯。
- **看節點畫面上的網址，不要相信設定檔**。畫布顯示「Waiting for you to call the Test URL」只代表在等它自己的網址；這次就是因為網址被換掉，送了好幾分鐘都是 404。
- 比對「檔案寫的」和「n8n 實際存的」最快的方法是在容器裡 `n8n export:workflow` 匯出來看。
- 從介面匯入和用 `n8n import:workflow` 指令匯入，處理方式可能不同；修正版要用介面匯入再驗證一次，因為一般人是用介面匯入。
- **規則順序就是商業規則**：帳務急件該給財務還是二線支援，要看哪條規則排在前面，這是業務端要先決定的事。n8n 讓業務人員可以自己在畫面上調整。
- 下一步可以考慮接 Slack 或 Google Sheets 節點，把通知從 Python 搬到 n8n（要真實帳號與憑證）。
- `latest` 標籤會跟著官方更新跑，下次拉到的可能是別的版本；紀錄時寫具體版本號。

## 原文對照

> "n8n registers a production webhook when you publish the workflow."
> 流程 publish 之後，n8n 才會註冊正式網址。

> "When using the production URL, n8n doesn't display the data in the workflow."
> 用正式網址時，畫布上不會顯示資料。

> "Use `$json` to access the request as `{ body, headers, params, query }`."
> 用 `$json` 取得請求內容，結構是 body、headers、params、query。

## 相關筆記

- [本機 server 只綁 127.0.0.1 還不夠：瀏覽器簡單請求與 DNS rebinding](../security/本機-server-只綁-127.0.0.1-還不夠-簡單請求與-DNS-rebinding.md)：這次 n8n 只綁 127.0.0.1；那份說明只綁本機還擋不住哪些情況
- [Google Apps Script 串 Gemini：表單送出自動分類與寄信](../javascript/Google-Apps-Script-串-Gemini-表單送出自動分類與寄信.md)：同類的「觸發 → AI 處理 → 寫回 → 通知」流程，改用 Apps Script 寫程式

## 更新紀錄

- 2026-12-07：建立（來源：Claude Code（標題未公開），並對照 n8n 官方文件）
- 2026-12-07：補上正式網址（Publish 前後）與 Python API 端到端實測
- 2026-12-07：補上 Switch 分流的設定方法、規則順序、Fallback Output，以及自己動手時漏開 Include Other Input Fields 的坑
- 2026-12-08：相關筆記加入「Google Apps Script 串 Gemini：表單送出自動分類與寄信」（來源：Claude 對話（標題未公開））
