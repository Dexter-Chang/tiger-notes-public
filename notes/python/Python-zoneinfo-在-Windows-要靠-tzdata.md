---
title: Python zoneinfo 在 Windows 要靠 tzdata
category: python
tags: [python, zoneinfo, tzdata, 時區, windows, git-bash]
created: 2026-11-28
updated: 2026-11-29
sources:
  - type: web
    title: "zoneinfo — IANA time zone support（Python 官方文件）"
    url: https://docs.python.org/3/library/zoneinfo.html
    date: 2026-11-28
  - type: web
    title: "tzdata（PyPI）"
    url: https://pypi.org/project/tzdata/
    date: 2026-11-28
related:
  - Windows-路徑分隔符-用-pathlib-比對檔案清單會誤判.md
---

# Python zoneinfo 在 Windows 要靠 tzdata

> **一句話摘要：** Python 內建的 `zoneinfo` 自己不帶時區資料，Linux 讀系統的資料，Windows 沒有，要靠另外安裝的 `tzdata` 套件；都沒有時 `ZoneInfo("Asia/Taipei")` 會丟 `ZoneInfoNotFoundError`。只需要台灣時間的話，寫固定的 UTC+8 就不必依賴它。

`#python` `#zoneinfo` `#tzdata` `#時區` `#windows`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁（官方） | zoneinfo — IANA time zone support | 2026-11-28 讀 | [原始網址](https://docs.python.org/3/library/zoneinfo.html) |
| 網頁（官方） | tzdata（PyPI） | 2026-11-28 讀 | [原始網址](https://pypi.org/project/tzdata/) |

另有 1 段私人 AI 對話作為來源，未公開。

## 核心觀念

### 時區資料從哪裡來

- `zoneinfo`（Python 3.9 起的標準函式庫）只負責「讀」時區資料，資料本身是 **IANA 時區資料庫**。
- 預設先找**系統**的時區資料；找不到才改用 **`tzdata` 套件**。
- Windows 沒有 IANA 時區資料庫，所以 Windows 上 `zoneinfo` 能不能用，取決於有沒有裝 `tzdata`。官方建議要跨平台的專案，把 `tzdata` 列為相依套件。
- `tzdata` 不是標準函式庫，是 PyPI 上的套件，由 CPython 核心開發者維護（官方文件稱它是 first-party package）。
- 兩邊都找不到時，`ZoneInfo(...)` 丟 `ZoneInfoNotFoundError`（`KeyError` 的子類別）；名稱格式本身不對則丟 `ValueError`。

### 實際情況：同一份程式，換環境就可能壞

這台電腦的全域 Python 3.12 剛好裝了 `tzdata`，所以 `ZoneInfo("Asia/Taipei")` 可以用。但換到新建的虛擬環境（venv，只裝自己列的套件）或別台 Windows，就可能出錯。

### Git Bash 的 `date` 更糟：不報錯，直接給 UTC（2026-11-29 實測）

同一個「Windows 沒有 IANA 時區資料庫」的問題，在 Git Bash 裡不會報錯，而是**默默改用 UTC**：

| 指令（Git Bash） | 實測輸出（台灣實際 01:13） |
|---|---|
| `TZ=Asia/Taipei date +%H:%M` | `17:13`（錯，其實是 UTC） |
| `date -u +%H:%M` | `17:13` |
| `TZ=UTC-8 date +%H:%M` | `01:13`（對） |

- 原因：Git Bash 沒有 `/usr/share/zoneinfo`（實測不存在），認不得 `Asia/Taipei` 這個名稱，就當成 UTC。
- `UTC-8` 是 POSIX 寫法，不用查資料庫，所以能用；但**正負號是反的**，`UTC-8` 代表「比 UTC 快 8 小時」，也就是台灣時間。
- 踩到的坑：〈個人 AI 專案〉 的日誌標題用 `TZ=Asia/Taipei date` 取時間，寫成了 16:52、17:09，比實際晚了 16 小時（凌晨 00:52 被寫成下午）。日期剛好沒錯，所以一時沒發現，直到 today-brief 的腳本顯示 01:13 才對出來。
- 要可靠：在 PowerShell 用 `[TimeZoneInfo]::ConvertTimeBySystemTimeZoneId([DateTime]::UtcNow,'Taipei Standard Time')`（用 Windows 自己的時區資料），或在 Git Bash 用 `TZ=UTC-8`。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| IANA time zone database | IANA 時區資料庫 | 全球通用的時區規則資料（含日光節約時間），`Asia/Taipei` 這類名稱就是它的鍵。 |
| tzdata | 時區資料套件 | PyPI 上提供 IANA 時區資料的套件，給沒有系統時區資料的環境（如 Windows）用。 |
| zoneinfo | 時區模組 | Python 3.9 起內建的時區模組，依 IANA 名稱建立時區物件。 |
| ZoneInfoNotFoundError | 找不到時區例外 | 系統與 `tzdata` 都找不到指定時區時丟出的例外，是 `KeyError` 的子類別。 |

## 操作流程

1. 檢查目前環境有沒有 `tzdata`：
   ```powershell
   python -c "import importlib.util; print(importlib.util.find_spec('tzdata'))"
   ```
   印出 `None` 就是沒有。
2. 依需求選做法：
   - **只要台灣時間**（台灣沒有日光節約時間）：不用 `zoneinfo`，寫固定時差，不需要任何套件。
     ```python
     from datetime import datetime, timedelta, timezone

     TAIWAN = timezone(timedelta(hours=8))
     now = datetime.now(TAIWAN)
     ```
   - **要處理多個時區或有日光節約的地區**：在專案的虛擬環境裡裝 `tzdata`，並寫進相依清單（例如 `requirements.txt`）。
     ```powershell
     python -m pip install tzdata
     ```

## 心得與注意事項

- 在 〈個人 AI 專案〉 寫 today-brief 的收資料腳本時，用的是固定 UTC+8，腳本只用標準函式庫，放到哪台電腦、哪個 venv 都能跑。
- 踩到的坑是判斷先寫錯了：一開始說「Windows 的 zoneinfo 沒有時區資料」，實際查了才知道這台的全域 Python 有裝 `tzdata`；結論沒變（不依賴比較穩），但說法要照實寫。
- 固定時差只適用沒有日光節約時間的地區；台灣、日本可以，美國、歐洲不行。

## 原文對照

> "Some systems, including notably Windows systems, do not have an IANA database available"
> 有些系統（特別是 Windows）沒有可用的 IANA 資料庫。

## 相關筆記

- [Windows 路徑分隔符：用 pathlib 比對檔案清單會誤判](Windows-路徑分隔符-用-pathlib-比對檔案清單會誤判.md)：另一個「同一份 Python 程式在 Windows 表現不同」的例子

## 更新紀錄

- 2026-11-28：建立（來源：Python 官方 zoneinfo 文件、PyPI tzdata 頁，以及 Claude 對話（標題未公開）的實測）
- 2026-11-29：新增「Git Bash 的 date 不報錯、直接給 UTC」實測與可靠寫法（`TZ=UTC-8`、PowerShell `TimeZoneInfo`）
