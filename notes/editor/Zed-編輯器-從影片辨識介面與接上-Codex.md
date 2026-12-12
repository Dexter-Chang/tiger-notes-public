---
title: Zed 編輯器：從影片辨識介面與接上 Codex
category: editor
tags: [editor, zed, codex, acp, 主題, gruvbox]
created: 2026-11-04
updated: 2026-11-04
sources:
  - type: web
    platform: YouTube
    title: "Agents.md一定要手写！AI稳定性大幅提升（Upward Evolution with Albert）"
    url: https://www.youtube.com/watch?v=vW-2xR6nZdU
    date: 2026-11-04               # 觀看日期；只看畫面辨識編輯器，沒有整理影片內容
  - type: web
    title: "Zed Docs：External Agents"
    url: https://zed.dev/docs/ai/external-agents
    date: 2026-11-04
  - type: web
    title: "Zed 原始碼：assets/themes/gruvbox/gruvbox.json"
    url: https://github.com/zed-industries/zed/blob/main/assets/themes/gruvbox/gruvbox.json
    date: 2026-11-04
related:
  - ../ai/Agent-Harness-模型外面那層軟體會不會消失.md
  - ../ai/Claude-指揮-Codex-用-codex-exec-做唯讀派工.md
  - 程式編輯器總覽-定位功能與價格比較.md
---

# Zed 編輯器：從影片辨識介面與接上 Codex

> **一句話摘要：** 影片裡那個米黃色底的編輯器是 Zed，右邊的 AI 面板是透過 ACP 接進來的 Codex；顏色很可能是 Zed 內建的 Gruvbox Light Hard 主題。

`#editor` `#zed` `#codex` `#acp` `#主題` `#gruvbox`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| YouTube 影片 | Agents.md一定要手写！AI稳定性大幅提升 | 2026-11-04 | [影片](https://www.youtube.com/watch?v=vW-2xR6nZdU) |
| 官方文件 | Zed Docs：External Agents | 2026-11-04 | [文件](https://zed.dev/docs/ai/external-agents) |
| 原始碼 | Zed 的 Gruvbox 內建主題檔 | 2026-11-04 | [gruvbox.json](https://github.com/zed-industries/zed/blob/main/assets/themes/gruvbox/gruvbox.json) |

> 這份筆記只用影片的**畫面**判斷編輯器，沒有整理影片講的內容。影片的 hashtag 寫 `#Cursor`，但畫面上的介面不是 Cursor。

## 核心觀念

### 怎麼從畫面認出是 Zed

用內建瀏覽器開影片，看了約 2:00、4:10、5:00、7:00、10:00、11:40 幾個畫面（1080p）。

| 畫面線索 | 判斷 |
|---|---|
| 右側輸入框寫「Message Codex — @ to include context, / for commands」 | Zed 的 Agent 面板接 Codex 時的樣子 |
| 最右邊的對話列表照專案分組（兩個專案名稱），每則有時間 | Zed 的 Threads Sidebar：多個 AI 對話照專案分組、可同時跑 |
| 分頁有「Uncommitted Changes」，路徑列是檔名加 Markdown 標題層級 | 符合 Zed 的 Git 變更分頁與路徑列；**這點沒查到官方文件，是憑畫面判斷** |
| 下方是終端機分頁，最下面一排「Auto review · Default · Low · Fast mode」 | 終端機在編輯器下方的面板；那一排是 Codex 的核准模式、推理強度、快速模式 |

**編輯器和 AI 代理是兩層**：Zed 負責畫面、檔案、終端機；Codex 只是被接進來的代理。所以畫面上看到 Codex 的元素，不代表編輯器是 Codex。

```mermaid
flowchart TD
  A[Zed 編輯器：畫面、檔案、終端機] --> B[Agent 面板 / Threads Sidebar]
  B -->|ACP 通訊協定| C[codex-acp 轉接程式]
  C --> D[Codex：自己的帳號與計費]
  B -->|同樣方式| E[其他外部代理，例如 Claude Code]
```

*圖說：* 編輯器在最外層，AI 代理經 ACP 接進來；同一個代理可以換成別的編輯器使用。（這張圖是依官方文件的說明整理，非影片內容。）

### 顏色：很可能是 Gruvbox Light Hard

我用瀏覽器從影片畫格取色，再對照 Zed 原始碼裡的主題檔：

| 位置 | 影片取色 | 官方 Gruvbox Light Hard |
|---|---|---|
| 編輯區底色 | `#f9f3d5` | `#f9f5d7` |
| 終端機底色 | `#f6f4d6` | `#f9f5d7` |
| 側邊欄底色 | `#e0d3ba` | 面板底色是 `#ecddb5` |

編輯區和終端機幾乎一樣（差一點是影片壓縮造成）；側邊欄的色差比較大，可能是取樣位置不同，也可能不是同一個主題。**所以只能說「很可能」，沒有百分之百確定。** Gruvbox 是米黃底、深棕字、暖橘與橄欖色強調的配色，原始碼確認 Zed 內建有六個變體：Dark、Dark Hard、Dark Soft、Light、Light Hard、Light Soft。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| Zed | Zed 編輯器 | 原生寫成（不是 Electron）的程式編輯器，有 Windows 版，內建 AI 面板。 |
| ACP（Agent Client Protocol） | 代理用戶端協定 | 讓編輯器接外部 AI 代理的通訊協定，Zed 靠它接 Codex、Claude Code 等。 |
| codex-acp | Codex 的 ACP 轉接程式 | 第一次建立 Codex 對話時 Zed 會自動安裝，把 Codex 接上編輯器。 |
| Threads Sidebar | 對話側邊欄 | Zed 裡列出多個 AI 對話、依專案分組的面板，可同時跑多個代理。 |
| Gruvbox | Gruvbox 配色 | 暖色調的程式編輯器配色，有深色與淺色、對比由低到高三種變體；Zed 內建。 |

## 操作流程

1. 到 [zed.dev/download](https://zed.dev/download) 下載 Zed。Windows 版是官方的穩定版（2025 年 10 月發布，依搜尋結果的第三方報導，我沒有逐項核對官方公告）。
2. 換主題：按 `Ctrl+K` 再按 `Ctrl+T` 打開主題選單（官方文件說 Windows 與 Linux 都是這組），邊用方向鍵邊預覽，輸入 `gruvbox light` 找三個淺色變體。
3. 接 Codex：照 [官方 External Agents 文件](https://zed.dev/docs/ai/external-agents)，從 ACP Registry 安裝 Codex，再從 Agent 面板或 Threads Sidebar 開新對話。
4. Codex 要用它自己的帳號登入；給 Zed 自己的 AI 設的 API 金鑰不會自動套用到 Codex。

## 心得與注意事項

- **我先前口頭說過「Gruvbox 內建」，當時還沒查證**；後來對照原始碼才確認，這裡以原始碼為準。
- 官方文件說 Codex 在 Zed 裡有些 Agent 面板功能還不能用：編輯過去訊息、從歷史恢復對話、檢查點（checkpoint）。這是搜尋當下的文件內容，之後可能改變。
- 這和 [Agent Harness](../ai/Agent-Harness-模型外面那層軟體會不會消失.md) 筆記講的「換外殼」是同一件事：同一個 Codex 可以放進不同的編輯器。
- 想在自己的電腦用 Codex，也可以參考 [Claude 指揮 Codex](../ai/Claude-指揮-Codex-用-codex-exec-做唯讀派工.md) 的另一種做法（腳本呼叫 `codex exec`，不用編輯器）。

## 相關筆記

- [Agent Harness：模型外面那層軟體會不會消失](../ai/Agent-Harness-模型外面那層軟體會不會消失.md)：編輯器和代理是兩層、可以換外殼
- [Claude 指揮 Codex：用 codex exec 做唯讀派工](../ai/Claude-指揮-Codex-用-codex-exec-做唯讀派工.md)：另一種驅動 Codex 的方式
- [程式編輯器總覽：定位、功能與價格比較](程式編輯器總覽-定位功能與價格比較.md)：Zed 與其他編輯器的定位、價格比較

## 更新紀錄

- 2026-11-04：建立（來源：影片畫面辨識、Zed 官方文件與原始碼）
