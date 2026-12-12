---
title: PowerShell 5.1 與 7 的差異陷阱：-Include 不過濾與 JSON 日期轉換
category: powershell
tags: [powershell, Get-ChildItem, ConvertFrom-Json, 版本差異, 踩坑]
created: 2026-12-01
updated: 2026-12-01
sources: []
related:
  - PowerShell-有序雜湊表-整數鍵被當成位置索引.md
  - PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md
---

# PowerShell 5.1 與 7 的差異陷阱：-Include 不過濾與 JSON 日期轉換

> **一句話摘要：** 同一支腳本在 Windows PowerShell 5.1 和 PowerShell 7 會有不同結果：5.1 的 `Get-ChildItem -LiteralPath … -Recurse -Include …` 對較深子資料夾的檔案不過濾；7 的 `ConvertFrom-Json` 會把 ISO 日期字串自動轉成 `DateTime`，再轉回字串變成 `MM/dd/yyyy`。兩種腳本都要跑的話，改用 `Where-Object` 依檔名過濾、排序前把日期轉回 ISO 文字。

`#powershell` `#Get-ChildItem` `#ConvertFrom-Json` `#版本差異` `#踩坑`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

兩個坑都是 一支自訂的驗收腳本 第一次真實執行時發現，在 Windows PowerShell 5.1.26100 與 PowerShell 7.6.10 實測。

## 陷阱一：5.1 的 `-Include` 搭配 `-LiteralPath -Recurse` 不過濾

腳本想把執行資料夾裡指定名稱的輸出檔複製出來：

```powershell
Get-ChildItem -LiteralPath $runDir -Recurse -File -Include 'argv.txt', 'stdout.txt', '*.log'
```

- **pwsh 7：** 只回傳名稱符合的檔。
- **5.1：** 較深子資料夾（例如 `a1\home\tmp\arg0-windows\x\`）裡的檔案**全部**回傳，`.lock`、`apply_patch.bat` 這種完全不符的名稱也在內。實測只放 `-Include 'argv.txt'`，同一個資料夾回傳 6 個檔（3 個 txt 加 3 個不相干的檔）。
- **解法：** 不用 `-Include`，列出全部檔案後自己過濾，兩版行為一致：

```powershell
$names = @('argv.txt', 'stdout.txt')
Get-ChildItem -LiteralPath $runDir -Recurse -File |
    Where-Object { $names -contains $_.Name -or $_.Name -like '*.log' }
```

- **為什麼會被忽略：** 測試資料夾通常很淺，或偽造的程式不會產生多餘檔案，所以測試全過；直到真的程式在深層暫存資料夾留下檔案才現形。測試的假程式要盡量模仿真的程式留下的「副產品」。

## 陷阱二：7 的 `ConvertFrom-Json` 會自動轉日期

JSON 裡存 `"acceptedAt": "2026-12-01T16:55:47.729"`，讀回後拿來排序：

```powershell
$records | Sort-Object { [string]$_.rec.acceptedAt } -Descending
```

- **5.1：** `acceptedAt` 仍是字串，ISO 格式依字串排序就等於依時間排序，正確。
- **pwsh 7：** `acceptedAt` 被轉成 `DateTime`；`[string]` 轉回來是 `12/01/2026 16:55:47`（不受地區設定影響的格式，月在前）。依字串排序時 `12/31/2026` 會排在 `01/02/2027` 前面，**跨年就排錯**。
- **解法：** 排序前統一轉回 ISO 文字：

```powershell
Sort-Object {
    $d = $_.rec.acceptedAt
    if ($d -is [datetime]) { $d.ToString('yyyy-MM-ddTHH:mm:ss.fff', [Globalization.CultureInfo]::InvariantCulture) }
    else { [string]$d }
} -Descending
```

- 另一種做法是直接用 `[datetime]` 比較；但 5.1 拿到的是字串，要先 `[datetime]::Parse`，寫法不比上面簡單。pwsh 7 的 `ConvertFrom-Json` 有 `-DateKind String` 可以關掉轉換（7.6.10 實測有效；從哪一版開始有未查證），但 5.1 沒有這個參數（實測），兩版都要跑的腳本不能用。

## 給自己的檢查清單

- 腳本要在 5.1 和 7 都跑：兩版都跑一次完整測試，不要只跑其中一版。
- 用 `-Include`／`-Exclude` 時，改成 `Where-Object` 過濾比較保險。
- 從 JSON 讀回的時間欄位，排序或比對前先確認型別（`$x.GetType().Name`）。

## 相關筆記

- [PowerShell 有序雜湊表：整數鍵被當成位置索引](PowerShell-有序雜湊表-整數鍵被當成位置索引.md)
- [PowerShell 編碼陷阱：無 BOM UTF-8 腳本變亂碼](PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md)
