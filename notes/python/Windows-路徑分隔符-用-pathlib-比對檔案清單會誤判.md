---
title: Windows 路徑分隔符：用 pathlib 比對檔案清單會誤判
category: python
tags: [python, pathlib, windows, manifest, 完整性檢查]
created: 2026-10-29
updated: 2026-11-28
sources: []
related:
  - Python-zoneinfo-在-Windows-要靠-tzdata.md
  - ../python/asyncio-取消-重複-cancel-會打斷清理流程.md
  - ../claude/跨平台通用的-Skill-寫法.md
  - ../powershell/PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md
  - 用-RapidOCR-解析手機截圖-文字框與常見辨識錯誤.md
---

# Windows 路徑分隔符：用 pathlib 比對檔案清單會誤判

> **一句話摘要：** 在 Windows 上，`str(path.relative_to(root))` 會用反斜線 `\`，但清單（manifest）裡寫的是 `/`；直接比字串，真的存在的檔案會被誤判成「清單沒列的多餘檔」，要改用 `.as_posix()`。

`#python` `#pathlib` `#windows` `#manifest` `#完整性檢查`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

> 這個缺陷來自一次獨立驗收。下面的行為我在這台 Windows 電腦上用 `PureWindowsPath` 實際測過。

## 核心觀念

### 發生了什麼事

一個交接包附了 `verify_package.py`，用來檢查「包裡有沒有清單沒列到的檔案」。它的邏輯是：

1. 讀 `FILE_MANIFEST.json`，裡面的路徑用 `/`，例如 `originals/upload/a.md`，放進集合 `known`。
2. 用 `root.rglob("*")` 走過實際檔案，把每個檔案轉成 `str(p.relative_to(root))`。
3. 不在 `known` 裡的就列為「多餘檔（extras）」。

**問題在第 2 步**：Windows 的 `pathlib` 產生的 `WindowsPath`，轉成字串時用的是 `\`，變成 `originals\upload\a.md`。字串和 `/` 版本不相等，所以所有放在子目錄裡的檔案（這個包有 71 個）都被誤列成多餘檔；只有根目錄的檔案（路徑裡沒有分隔符）剛好能比對上。

實測結果（`PureWindowsPath`）：

| 寫法 | 結果 | 在集合 `{'originals/upload/a.md'}` 裡？ |
|---|---|---|
| `str(relative)` | `originals\upload\a.md` | 不在 |
| `relative.as_posix()` | `originals/upload/a.md` | 在 |
| 根目錄檔案 `str(relative)` | `a.md` | 在（所以只有子目錄的檔案出事） |

### 第二個問題：結束碼沒反映多餘檔

原腳本最後是 `raise SystemExit(1 if errors else 0)`，只看 `errors`（缺檔、大小或雜湊不符），不看 `extras`。所以：

- 在 Windows，完好的包會因為路徑誤判印出 `REVIEW`，但結束碼仍是 0。
- 在任何平台，真的多出來的檔案也不會讓結束碼變成非 0。

如果自動化流程只看結束碼，會把「有多餘檔」當成成功。

### 修法

統一用 POSIX 格式（`/`）比較，並讓兩種問題都影響結束碼：

```python
known = {i["path"] for i in manifest} | {"FILE_MANIFEST.json"}
actual_paths = {p.relative_to(root).as_posix() for p in root.rglob("*") if p.is_file()}
extras = sorted(actual_paths - known)
raise SystemExit(1 if errors or extras else 0)
```

這段是驗收報告建議的最小替代片段（未寫回原腳本）。修好後，驗證時建議用合成的清單與路徑資料測兩件事：Windows 與 POSIX 的路徑表示、以及「只有 extras 時結束碼非 0」。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| manifest | 檔案清單 | 記錄一個包裡每個檔案的路徑、大小、雜湊的清單，用來日後比對有沒有缺漏或被改過。 |
| pathlib | Python 路徑模組 | Python 內建的路徑工具；在 Windows 上產生的路徑物件用 `\` 當分隔符。 |
| as_posix() | 轉成 POSIX 路徑字串 | 把路徑轉成用 `/` 分隔的字串，不論在哪個作業系統結果都一樣。 |
| extras | 多餘檔 | 實際存在、但清單沒列到的檔案。 |
| SystemExit / 結束碼 | 程式結束狀態碼 | 程式結束時回報給外部的數字，0 代表成功；自動化流程常只看這個數字。 |

## 心得與注意事項

- **不要只信「檢查程式的輸出或結束碼」**：這次接手時，沒有執行原腳本，而是先讀程式碼找出這個缺陷，再用 PowerShell 自己算每個檔案的大小和 SHA-256 去對清單，結果 80/80 相符、沒有多餘檔。工具報 `REVIEW` 不代表資料有問題，工具報 0 也不代表資料沒問題。
- **只在子目錄才出錯**是這類 bug 的特徵：根目錄的檔案路徑沒有分隔符，測試時只放根目錄檔案很容易漏掉。
- 比對「清單裡的路徑」和「實際掃描的路徑」時，兩邊一定要先轉成同一種格式；寫跨平台工具時，清單裡一律存 POSIX 格式，比較前都轉 `as_posix()`。
- 另一個容易漏的點是「檢查有問題但結束碼是 0」。檢查工具的結束碼要涵蓋所有會讓使用者想停下來的情況。
- 這類工具如果會被人當成自動驗收，值得做一個「Windows 與 POSIX 都跑一次」的小測試。

## 相關筆記

- [Python zoneinfo 在 Windows 要靠 tzdata](Python-zoneinfo-在-Windows-要靠-tzdata.md)：另一個同一份程式在 Windows 表現不同的例子
- [跨平台通用的 Skill 寫法](../claude/跨平台通用的-Skill-寫法.md)：同樣是「不要寫死某個作業系統的行為」的觀念
- [PowerShell 編碼陷阱：無 BOM UTF-8 腳本變亂碼](../powershell/PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md)：另一個 Windows 專屬的檔案處理陷阱
- [asyncio 取消：重複 cancel 會打斷清理流程](asyncio-取消-重複-cancel-會打斷清理流程.md)：同屬 python 分類
- [用 RapidOCR 解析手機截圖：文字框與常見辨識錯誤](用-RapidOCR-解析手機截圖-文字框與常見辨識錯誤.md)

## 更新紀錄

- 2026-10-29：建立（來源：Claude 對話（標題未公開））
- 2026-11-28：加相關筆記連結（來源：Claude 對話（標題未公開））
