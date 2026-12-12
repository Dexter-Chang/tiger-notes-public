---
title: Windows 保留檔名：nul 檔案怎麼刪除
category: powershell
tags: [windows, powershell, 保留檔名, 檔案系統]
created: 2026-12-01
updated: 2026-12-01
sources:
  - type: web
    title: "Naming Files, Paths, and Namespaces"
    url: https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file
    date: 2026-12-01
related:
  - PowerShell-相對路徑陷阱-NET-方法不跟著-Set-Location.md
  - 搬移專案資料夾-venv-git-worktree-與雜湊驗證.md
---

# Windows 保留檔名：nul 檔案怎麼刪除

> **一句話摘要：** `nul` 是 Windows 保留給裝置的名稱，一般方式不好處理叫這個名字的檔案；在完整路徑前加 `\\?\`，用 PowerShell 就能檢查並刪除。

`#windows` `#powershell` `#保留檔名` `#檔案系統`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁 | Naming Files, Paths, and Namespaces（Microsoft Learn） | 2026-12-01 | [原始網址](https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file) |

另有 1 段私人 AI 對話作為來源，未公開。

> 官方網頁只讀到搜尋結果摘要，沒有逐頁讀完全文。

## 核心觀念

- **保留裝置名稱**：`CON`、`PRN`、`AUX`、`NUL`、`COM1`～、`LPT1`～ 等名稱代表裝置，不建議拿來當檔名；官方說明後面直接加副檔名（例如 `NUL.txt`）也視同 `NUL`。
- **`\\?\` 前置詞**：放在完整路徑前面，告訴 Windows API 不要解析路徑字串、直接交給檔案系統，所以 `nul` 會被當成普通檔名。只能用在絕對路徑，而且不是所有 API 都支援。
- **怎麼出現的（推測，未查證）**：常見情況是在 Git Bash 這類 POSIX shell 裡寫了 Windows 習慣的 `> nul`，結果真的建立一個叫 `nul` 的檔案；POSIX shell 要寫 `/dev/null`。這次的檔案是 0 位元組，實際成因沒有追查。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| reserved device name | 保留裝置名稱 | Windows 保留給裝置用的名稱，例如 `NUL`、`CON`。 |
| `\\?\` | 長路徑前置詞 | 讓 Windows API 跳過路徑解析，直接交給檔案系統。 |

## 操作流程

2026-12-01 在 Windows 11、PowerShell 7 實測成功。

1. 先看清楚要刪的是什麼（大小、時間）：
   ```powershell
   Get-Item -LiteralPath '\\?\C:\temp\nul' -Force | Select-Object Length, LastWriteTime
   ```
2. 確認可以刪之後刪除：
   ```powershell
   Remove-Item -LiteralPath '\\?\C:\temp\nul' -Force
   ```
3. 驗證已經不存在（應回傳 `False`）：
   ```powershell
   Test-Path -LiteralPath '\\?\C:\temp\nul'
   ```

## 心得與注意事項

- 用 `-LiteralPath`，避免路徑裡的字元被當成萬用字元。
- 刪除前先看大小與內容，確認不是有資料的檔案。
- Windows PowerShell 5.1 沒有實測。

## 相關筆記

- [PowerShell 相對路徑陷阱：.NET 方法不跟著 Set-Location](PowerShell-相對路徑陷阱-NET-方法不跟著-Set-Location.md)：同樣是 PowerShell 路徑解讀方式造成的坑
- [搬移專案資料夾：venv、git worktree 與雜湊驗證](搬移專案資料夾-venv-git-worktree-與雜湊驗證.md)：用 `\\?\` 讀 `nul` 檔做雜湊比對

## 更新紀錄

- 2026-12-01：建立（來源：Claude 對話中實際刪除一個 `nul` 檔，並對照 Microsoft Learn 搜尋摘要）
