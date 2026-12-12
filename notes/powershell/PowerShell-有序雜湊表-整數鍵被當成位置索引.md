---
title: PowerShell 有序雜湊表：整數鍵被當成位置索引
category: powershell
tags: [powershell, hashtable, OrderedDictionary, 踩坑]
created: 2026-11-28
updated: 2026-11-28
sources: []
related:
  - PowerShell-相對路徑陷阱-NET-方法不跟著-Set-Location.md
  - PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md
---

# PowerShell 有序雜湊表：整數鍵被當成位置索引

> **一句話摘要：** 用 `[ordered]@{ 3 = ...; 2049 = ... }` 建的有序雜湊表，`$h[3]` 取的是「第 4 個項目」，不是「鍵為 3 的項目」；超出項目數時也不報錯，只回傳空值。要用整數當鍵，就改用一般的 `@{}`、把鍵改成字串，或寫成 `$h[[object]3]`。

`#powershell` `#hashtable` `#OrderedDictionary` `#踩坑`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

內容來自實際寫腳本時踩到的坑，以及事後在 PowerShell 7.6.10 與 Windows PowerShell 5.1.26100 的實測，兩版結果相同。

## 核心觀念

### 發生了什麼

要產生一份「只替換 6 行」的定稿檔，腳本用行號當鍵，存每一行的原文和新文：

```powershell
$repl = [ordered]@{
    3    = @('原文 3', '新文 3')
    4    = @('原文 4', '新文 4')
    6    = @('原文 6', '新文 6')
    2049 = @('原文 2049', '新文 2049')
    # ...
}
foreach ($k in $repl.Keys) {
    if ($lines[$k - 1] -cne $repl[$k][0]) { throw "line $k original text mismatch" }
}
```

跑起來第一圈就丟出 `line 3 original text mismatch`。原因是 `$repl[3]` 拿到的不是鍵 3 的內容，而是排在第 4 個位置的 `2049` 那一筆。

### 為什麼：同一個中括號，兩種意思

`[ordered]@{}` 建出來的不是一般的 `Hashtable`，而是 .NET 的 `System.Collections.Specialized.OrderedDictionary`。這個類別有兩個索引子（indexer，就是 `$h[...]` 這種中括號取值）：

| 寫法 | 被選中的索引子 | 意思 |
|---|---|---|
| `$h[3]`（參數是 `int`） | `this[int index]` | 依**位置**取第 index 個（從 0 起算） |
| `$h['3']`、`$h[[object]3]` | `this[object key]` | 依**鍵**取值 |

PowerShell 看到參數是整數，就選了比較精確的 `int` 版本，於是變成依位置取值。一般的 `@{}`（`Hashtable`）只有依鍵取值的索引子，所以沒有這個問題。

### 實測結果

建立 `$o = [ordered]@{ 3 = 'three'; 4 = 'four'; 6 = 'six'; 2049 = 'x' }` 後：

| 寫法 | 結果 | 說明 |
|---|---|---|
| `$o[3]` | `x` | 第 4 個項目（鍵 2049） |
| `$o[0]` | `three` | 第 1 個項目 |
| `$o[[object]3]` | `three` | 強制轉成 object，依鍵取值 |
| `$o.Contains(3)` | `True` | 鍵確實存在，只是取值方式錯了 |
| `$o[2049]` | （空值） | 位置超出範圍，**不報錯** |
| `@{3='three'}[3]` | `three` | 一般雜湊表依鍵取值 |
| `[ordered]@{'3'='three'}['3']` | `three` | 字串鍵依鍵取值 |

最危險的是最後一種情況：位置超出範圍時只回傳空值。如果腳本沒有先比對原文，就會默默把空值當成「沒有要替換的內容」，或寫出錯誤的檔案。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| hashtable | 雜湊表 | 用鍵（key）找值（value）的資料結構；PowerShell 的 `@{}`，不保證項目順序。 |
| OrderedDictionary | 有序字典 | `[ordered]@{}` 實際建立的 .NET 類別，會記住加入順序，可以依鍵也可以依位置取值。 |
| indexer | 索引子 | 讓物件可以用 `$x[...]` 取值的成員；同一個類別可以有好幾個，依參數型別決定用哪個。 |
| overload resolution | 多載解析 | 同名方法有好幾個版本時，依參數型別挑出要呼叫的那一個；PowerShell 會優先挑型別最吻合的。 |

## 操作流程

1. **需要整數鍵、又不在乎順序**：直接用 `@{}`，要依序處理時對鍵排序。
   ```powershell
   $repl = @{ 3 = 'a'; 2049 = 'b' }
   foreach ($k in ($repl.Keys | Sort-Object)) { $repl[$k] }
   ```
2. **需要保留順序**：鍵改用字串，取值時也用字串。
   ```powershell
   $repl = [ordered]@{ '3' = 'a'; '2049' = 'b' }
   $repl['3']
   ```
3. **非用整數鍵加 `[ordered]` 不可**：取值時強制轉型。
   ```powershell
   $repl[[object]$k]
   ```

## 心得與注意事項

- **會改檔的腳本，先驗證、後寫入。** 這次能在第一圈就發現問題，是因為腳本在替換前先逐行比對原文、不符就 `throw`。如果直接替換，`$repl[3]` 拿到的是另一行的內容，寫出來的檔看起來也很正常。
- **不要覆寫既有檔。** 腳本寫檔前先 `if (Test-Path $dst) { throw }`，所以第一次失敗後重跑也不會蓋掉任何東西；第一次是在寫檔前就停了，也沒有留下半成品。
- **寫完再反向驗證一次。** 從寫出的檔讀回，把替換的行改回原文，全檔 Hash 要等於原檔。這一步能抓到「改到不該改的行」，和取值方式無關，一定要做。
- **看起來像陣列的取值，先確認物件型別。** `$x.GetType().FullName` 一查就知道是 `Hashtable` 還是 `OrderedDictionary`；同樣的中括號，在不同型別上的意思可能不同。

## 相關筆記

- [PowerShell 相對路徑陷阱：.NET 方法不跟著 Set-Location](PowerShell-相對路徑陷阱-NET-方法不跟著-Set-Location.md)：同樣是 PowerShell 與 .NET 規則不一致造成的坑，也是在 〈研究專案〉 寫改檔腳本時遇到
- [PowerShell 編碼陷阱：無 BOM UTF-8 腳本變亂碼](PowerShell-編碼陷阱-無-BOM-UTF-8-腳本變亂碼.md)：用 PowerShell 腳本改中文檔時的另一個坑

## 更新紀錄

- 2026-11-28：建立（來源：Claude 對話（標題未公開）實際踩坑與實測）
