---
title: FolderSync 經 Tailscale 用 SMB 自動上傳到電腦
category: network
tags: [network, foldersync, smb, tailscale, android, windows]
created: 2026-11-05
updated: 2026-12-09
sources:
  - type: web
    title: "FolderSync：Folderpair settings"
    url: https://foldersync.io/docs/help/folderpairsettings/
    date: 2026-11-05
related:
  - ../ai/AI-agent-記憶層做法-檔案搜尋整理與-Obsidian-的位置.md
  - Tailscale-設定總覽-電腦與手機.md
  - 手機自動上傳失敗排查-Tailscale-在背景被停掉.md
---

# FolderSync 經 Tailscale 用 SMB 自動上傳到電腦

> **一句話摘要：** 手機錄完音，FolderSync 透過 Tailscale 用 SMB（Windows 共用資料夾）把檔案單向傳到家裡電腦的 `C:\<data-dir>\<sub>\inbox\<sub>`，電腦的 `<語音處理排程>` 自動轉成逐字稿和摘要。三段要同時正常：**手機的 Tailscale 在跑**、**電腦的 SMB 分享開著**、**FolderSync 有被觸發**。

`#network` `#foldersync` `#smb` `#tailscale` `#android` `#windows`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 專案說明 | 語音筆記全自動流程 README | 2026-10-23 | `C:\<data-dir>\voice-pipeline\README.md`（電腦上的檔案） |
| 網頁 | FolderSync 官方說明：Folderpair settings | 2026-11-05 | [原始網址](https://foldersync.io/docs/help/folderpairsettings/) |

另有 1 段私人 AI 對話作為來源，未公開。

> 最初設定 FolderSync 的那段對話不在電腦的 Claude 對話紀錄裡（搜尋不到），這份筆記的設定值來自語音流程的 README、電腦實際設定的查詢、FolderSync 畫面截圖和官方說明。查不到的項目標「未確認」。
> 圖片出處：使用者自己的手機與電腦截圖，存在[排查筆記](手機自動上傳失敗排查-Tailscale-在背景被停掉.md)的資料夾，這裡直接引用。

## 核心觀念

### 整條流程

```mermaid
flowchart TD
  A[手機錄音 App<br/>檔名如 語音 〈日期_時間〉.m4a] --> B[手機的錄音資料夾]
  B -->|FolderSync folderpair「SD CARD > SMB2」<br/>即時同步或排程| C[手機 Tailscale VPN]
  C -->|SMB 445 埠| D["\\〈pc〉\〈share〉<br/>= C:\〈data-dir〉\〈sub〉"]
  D --> E[inbox\〈sub〉\]
  E -->|〈語音處理排程〉 每 15 秒檢查| F[Whisper 轉逐字稿<br/>Claude 產生摘要]
  F --> G[outbox\〈sub〉\MMDD\HHMM\<br/>音檔、逐字稿、摘要]
```

*圖說：* 錄音從手機到電腦再到逐字稿的完整路線。任何一段斷掉，檔案就會停在上一段：Tailscale 沒在跑，檔案留在手機；〈語音處理排程〉 沒在跑，檔案留在 `inbox`。這張圖是依 README 與對話內容畫的。

### 為什麼用 IP 不用名稱

FolderSync 連的是 `100.64.0.10`，不是 `mypc.tailnet-example.ts.net`。用 IP 不需要 Tailscale DNS，所以手機的 DNS 設定出問題時，上傳仍然能用。缺點是電腦的 Tailscale 位址如果變了（例如電腦從 tailnet 移除後重新加入），就要回來改 FolderSync 的帳號設定。

### FolderSync 什麼時候會傳

| 觸發方式 | 在歷史紀錄上顯示 | 說明 |
|---|---|---|
| 即時同步（Instant sync） | 觸發來源「即時同步」 | 偵測到手機資料夾有新檔案就同步。官方說明：要同時設定排程才會生效 |
| 排程 | 觸發來源「排程」 | 依設定時間執行；歷史紀錄看到每天中午 12:00 有一次（排程內容未確認） |
| 手動 | 按卡片上的「即時同步」按鈕 | 立刻同步一次，補傳用 |

### 三段的責任分工

| 哪一段 | 誰負責 | 出問題時的樣子 |
|---|---|---|
| 手機 → tailnet | 手機上的 Tailscale App | FolderSync 逾時，錯誤訊息的來源位址不是 `100.64.0.11` |
| tailnet → 電腦檔案 | Windows SMB 分享、防火牆、電腦有沒有開著 | 連線被拒絕、帳號密碼錯誤，或所有裝置都連不到 |
| 檔案 → 逐字稿 | 電腦排程 `<語音處理排程>` | 檔案一直留在 `inbox\<sub>`，`processed.json` 沒有新紀錄 |

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| SMB | Windows 檔案分享協定 | 「網路芳鄰」用的協定，走 445 埠。FolderSync 選 SMB2 帳號連 Windows 分享。 |
| SMB 分享 | 共用資料夾 | 電腦把某個資料夾開放給網路上的其他裝置存取，路徑寫成 `\\電腦\分享名稱`。 |
| FolderSync | 資料夾同步 App | Android App，把手機資料夾和雲端或伺服器資料夾同步，可以排程、即時觸發。 |
| folderpair | 資料夾配對 | FolderSync 的一組同步設定：手機端資料夾、遠端資料夾、同步方向與排程。這裡叫「SD CARD > SMB2」。 |
| To remote folder | 上傳到遠端 | folderpair 的同步方向之一：只把手機的檔案傳到遠端，不會下載回手機。 |
| Instant sync | 即時同步 | 偵測到手機資料夾有變動就同步。官方說明要搭配排程才會運作，外接 SD 卡上的資料夾可能偵測不到。 |
| Sync deletions | 同步刪除 | 一邊刪掉檔案時，另一邊也刪。預設關閉；電腦搬走檔案後手機的錄音不會因此被刪。 |
| Retry sync if failed | 失敗時重試 | 排程同步失敗後，30 分鐘後再試一次。預設關閉。 |
| Total Commander LAN 外掛 | 手動瀏覽分享 | Total Commander 的「LAN（Windows 共用）」外掛，可以在手機上手動打開 `\\<pc>\<share>`。 |
| `processed.json` | 已處理清單 | 〈語音處理排程〉 記錄處理過的音檔（檔名＋大小），避免 FolderSync 重傳時重複處理。 |

## 操作流程

### 一、電腦：SMB 分享（目前的實際設定）

| 項目 | 值 |
|---|---|
| 分享名稱 | `<share>`（另有一個分享名稱指向同一個資料夾） |
| 對應資料夾 | `C:\<data-dir>\<sub>`（底下是 `inbox`、`outbox`） |
| 可存取的帳號 | `MyPC\<smb-user>`（權限 Change，可讀寫），專門給分享用的本機帳號，密碼不寫在筆記裡 |
| 協定 | SMB1 關閉、SMB2 開啟 |
| 防火牆 | 「檔案及印表機共用 (SMB-In)」在私人網路已開；Tailscale 網卡屬於私人網路 |

查詢指令：
```powershell
Get-SmbShare | Where-Object { $_.Name -notmatch '\$$' } | Select-Object Name, Path
Get-SmbShareAccess -Name <share>
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol, EnableSMB2Protocol
Get-NetConnectionProfile | Select-Object InterfaceAlias, NetworkCategory
```

要重建分享時的做法（補充，非對話內容；需要系統管理員權限）：
```powershell
New-SmbShare -Name <share> -Path C:\<data-dir>\<sub> -ChangeAccess "MyPC\<smb-user>"
```
資料夾本身的 NTFS 權限也要讓 `<smb-user>` 能寫入。

### 二、手機：FolderSync 帳號（連到電腦）

| 項目 | 值 |
|---|---|
| 帳號類型 | SMB2（folderpair 名稱顯示「SMB2」） |
| 伺服器 | `100.64.0.10`（錯誤訊息裡的連線對象，445 埠） |
| 分享 | `<share>` |
| 使用者 | `<smb-user>`（密碼存在 FolderSync 裡，不寫在筆記） |

### 三、手機：FolderSync folderpair「SD CARD > SMB2」

| 項目 | 值 | 狀態 |
|---|---|---|
| 手機端資料夾 | 錄音 App 存檔的資料夾 | 實際路徑未確認 |
| 遠端資料夾 | `/inbox/phone/想法`（README 寫的設定） | 和電腦收到檔案的位置一致 |
| 同步方向 | 單向上傳到遠端（To remote folder） | README 寫「單向同步」，畫面未確認 |
| 同步刪除 | 關閉（預設） | 未確認 |
| 即時同步 | 開啟 | 歷史紀錄出現「即時同步」觸發，可推得是開的 |
| 排程 | 有排程（每天中午 12:00 有執行紀錄） | 間隔未確認 |
| 失敗時重試 | 建議開啟（補充） | 未確認目前設定 |

> 下次打開 folderpair 設定頁截圖，就能把「未確認」補齊。

### 四、手機：讓 FolderSync 和 Tailscale 都不被停掉

1. FolderSync 電池「不受限制」（已設定）。
2. **Tailscale 電池也要「不受限制」**，並開「永久開啟 VPN」。FolderSync 醒著但 Tailscale 被停掉，一樣傳不出去，2026-11-05 就是這樣。設定位置見 [Tailscale 設定總覽](Tailscale-設定總覽-電腦與手機.md)。
3. 兩者都不在「休眠」「深度休眠」名單裡。

![FolderSync 電池設為不受限制](../../assets/手機自動上傳失敗排查-Tailscale-在背景被停掉/07-FolderSync-電池-不受限制.jpg)

*圖說：* FolderSync（版本 4.14.0）的電池設定選了「不受限制」，允許它在背景執行。Tailscale 也要設成一樣。

### 五、電腦：確認有沒有收到、有沒有處理

```powershell
Get-ChildItem "C:\<data-dir>\<sub>\inbox\<sub>" -File          # 還沒處理的音檔
Get-Content -Encoding utf8 C:\<data-dir>\voice-pipeline\processed.json  # 處理過的清單
Get-ChildItem "C:\<data-dir>\<sub>\outbox\<sub>" -Recurse -File | Sort-Object LastWriteTime -Descending | Select-Object -First 5
Get-ScheduledTask <語音處理排程> | Select-Object State                 # 應為 Running
```

〈語音處理排程〉 的規則（摘自 README）：每 15 秒檢查一次，檔案 20 秒沒變動才處理；**錄音時間超過 7 天的檔案直接忽略**（所以補傳要在 7 天內）；失敗 3 次移到 `想法\_處理失敗\`；檔名含「不摘要」就不送 Claude。

### 六、看 FolderSync 的歷史紀錄

FolderSync 首頁的卡片就是每次同步的紀錄：

- **綠色打勾**：成功，「已傳送」是傳了幾個檔案。
- **紅色驚嘆號**：失敗。點進去 →「錯誤」→ 看完整錯誤訊息，可以「複製到剪貼簿」。
- **紅色問號**：也是失敗，但和驚嘆號不同類型（例如中午 12:00 排程那幾次，10 秒就結束）。原因待查。

錯誤訊息最有用的是 `failed to connect to /100.64.0.10 (port 445) from /…` 這一句的**來源位址**，判斷方式見[排查筆記](手機自動上傳失敗排查-Tailscale-在背景被停掉.md)。

### 七、反方向：把知識庫單向下載到手機，用 Obsidian 看（2026-12-09 建立，未實測）

同一套 Tailscale＋SMB＋`<smb-user>` 帳號，方向反過來：電腦的知識庫 → 手機。

```mermaid
flowchart LR
  A["電腦 C:\Projects\〈project〉"] -->|唯讀分享 kb-share| B[Tailscale]
  B -->|FolderSync「To local folder」單向下載| C[手機 Documents/kb-share]
  C --> D[手機 Obsidian 打開這個資料夾]
```

*圖說：* 只有電腦傳到手機一個方向；分享設成唯讀，手機就算設錯也改不到電腦的知識庫。

**電腦端（一次性，要系統管理員權限）**：用「以系統管理員身分執行」的 PowerShell 跑：

```powershell
New-SmbShare -Name kb-share -Path "C:\Projects\<project>" -ReadAccess "MyPC\<smb-user>" -Description "知識庫唯讀分享（手機 FolderSync 用）"
Get-SmbShareAccess -Name kb-share
```

第二行應該只列出 `MyPC\<smb-user>`、`Read`。資料夾的 NTFS 權限 `Users` 已經有讀取，不用另外改。

**手機端**（FolderSync 4.x 的畫面用詞可能和下面略有不同）：

1. **帳號**：舊的 SMB2 帳號綁定分享 `<share>`（根目錄只看得到 `inbox`、`outbox`，2026-12-09 確認），要在「帳戶」另外新增一個 SMB2 帳戶：伺服器 `100.64.0.10`、分享 `kb-share`、使用者 `<smb-user>`、密碼同舊帳號。FolderSync 4.x 找不到「複製帳戶」，要手動新增。忘了 `<smb-user>` 密碼時，在系統管理員 PowerShell 跑 `net user <smb-user> *` 重設（電腦上沒有別的東西用這個帳號），重設後**舊帳戶也要改成新密碼**，不然錄音上傳會失敗。
   - 新版 folderpair 用「左側／右側」：左側選「知識庫」帳戶的 `/`，右側選手機資料夾。
2. **手機資料夾**：用「我的檔案」在內部儲存空間的 `Documents` 底下新建 `kb-share`。
3. **新增 folderpair**：
   - 名稱：`知識庫 → 手機`
   - 同步類型：**To local folder（下載到本機）**
   - 遠端資料夾：`kb-share` 的根目錄；本機資料夾：`Documents/kb-share`
   - 同步子資料夾：開
   - **同步刪除（Sync deletions）：關**。打開的話，手機上 Obsidian 自己的設定資料夾可能被當成「電腦沒有的檔」刪掉。代價是電腦上改名或刪掉的筆記，手機上會留著舊檔。
   - 覆寫舊檔：預設（新的蓋舊的）
   - 排程：每 1 小時（或每天幾次）；**失敗時重試：開**
4. **篩選（Filters），全部選「排除」**：資料夾名稱等於 `.git`、`.obsidian`、`.claude`、`_skill`、`_tools`；副檔名 `bundle`。排除後第一次大約下載 300 個檔、18 MB。
5. 按一次手動同步，看歷史紀錄是綠色打勾。
6. **手機 Obsidian**：從 Play 商店安裝 Obsidian → 開啟資料夾為儲存庫 → 選 `Documents/kb-share` → 第一次會要求「所有檔案存取權」，要允許。
7. 手機上**只看不改**：改了也不會傳回電腦，下次同步還可能被電腦的版本蓋掉。

**前提**：電腦開機、不能睡眠，手機的 Tailscale 在跑（見上面第四段）。行動網路也能用，之後每次只下載有變動的檔。

## 心得與注意事項

- **篩選要在第一次同步前設好**：2026-12-09 第一次同步沒設篩選，`.git` 也被下載，共 5,566 個檔、46.5 MB、27 分鐘（約 29 KB/s），其中 5,253 個是 `.git`。同步途中電腦剛好 commit，`.git/logs/refs/heads/main` 正在被改寫，那一個檔傳輸失敗，整次同步顯示「失敗」。分享是唯讀，電腦上的 repo 不受影響；補上篩選後，手機上已經下載的 `.git` 要自己刪（同步刪除關著，FolderSync 不會幫你刪）。

- **自動上傳失敗時不會主動通知**，只會在 FolderSync 歷史裡留紅色卡片。這次歷史紀錄裡，10/26 起中午 12:00 的排程多次失敗（問號），11/5 清晨又逾時失敗（驚嘆號），直到發現錄音沒有逐字稿才察覺。可以每隔幾天看一次歷史紀錄，或開「失敗時重試」降低漏傳。
- 手動按「即時同步」常常會成功，因為使用者正在用手機，Tailscale 也是醒著的；這會讓人誤以為設定沒問題。**要看無人操作時（清晨、口袋裡）的排程結果才準。**
- 補傳的錄音會依**檔名裡的錄音時間**歸到正確日期資料夾（例如 11/5 21:00 才補傳的 05:06 錄音，放在 `1105\0506`）。
- FolderSync 官方說明提到：即時同步偵測的是手機本機的變動，在外接 SD 卡或 `Android/data` 底下的資料夾可能偵測不到。folderpair 名稱雖然叫「SD CARD」，Android 手機 沒有外接 SD 卡插槽，指的應該是內部儲存空間（AI 推測，未確認）。

## 原文對照

> "Select this for instant sync on change. Only detects changes on local device"
> 勾選這項，檔案一有變動就立刻同步；只偵測手機本機的變動。——FolderSync 官方說明「Monitor device folder」
>
> 同一段後面還寫到：folderpair 也必須設定排程，即時同步才會運作。

## 相關筆記

- [Tailscale 設定總覽：電腦與手機](Tailscale-設定總覽-電腦與手機.md)：電腦和手機的 Tailscale 設定
- [手機自動上傳失敗排查：Tailscale 在背景被停掉](手機自動上傳失敗排查-Tailscale-在背景被停掉.md)：2026-11-05 上傳失敗的完整排查與截圖
- [AI agent 記憶層做法：檔案、搜尋、整理與 Obsidian 的位置](../ai/AI-agent-記憶層做法-檔案搜尋整理與-Obsidian-的位置.md)：為什麼用 Obsidian 看知識庫、手機看的三種方式比較

## 更新紀錄

- 2026-11-05：建立（來源：語音流程 README、電腦 SMB 與防火牆設定查詢、FolderSync 截圖、FolderSync 官方說明、Claude Code 對話 11/05 段落）
- 2026-12-09：加「七、反方向：把知識庫單向下載到手機，用 Obsidian 看」（AI 對話（標題未公開）；FolderSync 官方說明 Folderpair settings 與 Filters 舊版頁面）
- 2026-12-09：第七段補實際設定經驗（舊帳戶綁 〈share〉、手動新增帳戶、重設 〈smb-user〉 密碼、第一次沒設篩選連 .git 一起下載）
