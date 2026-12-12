---
title: pandas 3 字串欄位的缺值變 NaN：not 判斷失效
category: python
tags: [python, pandas, dtype, 缺值, 版本升級]
created: 2026-12-09
updated: 2026-12-10
sources:
  - type: web
    title: "Migration guide for the new string data type (pandas 3.0)"
    url: https://pandas.pydata.org/docs/user_guide/migration.html#the-new-string-data-type
    date: 2026-12-09
  - type: web
    title: "What's new in 3.0.0: Dedicated string data type by default"
    url: https://pandas.pydata.org/docs/whatsnew/v3.0.0.html#dedicated-string-data-type-by-default
    date: 2026-12-09
related:
  - ../powershell/搬移專案資料夾-venv-git-worktree-與雜湊驗證.md
  - ../deploy/Railway-部署-GitHub-自動部署-Dockerfile-與自訂網域.md
  - ../deploy/Streamlit-改成靜態網站-分享預覽標籤-Caddy-與兩階段建置.md
  - FastAPI-接綠界付款通知-中文變亂碼導致驗證碼不符.md
---

# pandas 3 字串欄位的缺值變 NaN：not 判斷失效

> **一句話摘要：** pandas 3.0 起文字欄位預設是新的 `str` 型別，`None` 會被存成 `NaN`；`NaN` 在 Python 裡是「真」，所以 `if not value` 判斷不出缺值，要改用 `pd.isna()`。

`#python` `#pandas` `#dtype` `#缺值` `#版本升級`

## 來源

| 類型 | 名稱 | 日期 | 連結 |
|---|---|---|---|
| 網頁（官方） | pandas 遷移指南：新的字串資料型別 | 2026-12-09 | [原始網址](https://pandas.pydata.org/docs/user_guide/migration.html#the-new-string-data-type) |
| 網頁（官方） | pandas 3.0.0 版本說明：預設啟用字串型別 | 2026-12-09 | [原始網址](https://pandas.pydata.org/docs/whatsnew/v3.0.0.html#dedicated-string-data-type-by-default) |

另有 1 段私人 AI 對話作為來源，未公開。

## 核心觀念

### pandas 3.0 改了什麼

- pandas **3.0.0（2026-01-21 發布）** 起，文字資料預設用新的字串型別（dtype），印出來顯示 `dtype: str`，不再是以前的 `object`。
- 這個型別的缺值**一律用 `NaN`** 表示：把 `None` 放進去，會被轉成 `NaN`。
- 有安裝 PyArrow 就用 PyArrow 存，沒有就退回 NumPy 的 object 陣列（使用者感覺不到差別）。
- 想保留舊行為（`None` 維持 `None`），官方建議明確指定 `dtype=object`。

### 為什麼 `not value` 會出錯

`NaN` 是浮點數，Python 把所有非 0 的數字都當成「真」：

```python
import pandas as pd
s = pd.Series(["a", None])        # pandas 3：dtype 是 str
r = s.apply(lambda v: v)          # 回傳 None 也會被存成 NaN
bool(r[1])                        # True，所以 `not r[1]` 是 False
```

舊寫法 `if not row.get("email")` 在 pandas 2（object 型別、存 `None`）能抓到缺值，升到 pandas 3 就靜靜失效，**不會報錯，只是結果變錯**。

### 正確判斷缺值

- 官方建議：用 `pd.isna()` 檢查缺值，這是最可靠的方法；用在 `if` 判斷時只傳單一值（scalar）。
- 實務上常把「空字串」也當缺值，所以包一個小函式：`None` → 缺；字串去掉空白後是空的 → 缺；其他交給 `pd.isna()`。
- 判斷型別也不能再寫 `ser.dtype == "object"`；要同時支援 2.x 和 3.x，用 `pd.api.types.is_string_dtype(ser.dtype)`。

## 實測紀錄：python-file-web-automation-demo

- **症狀**：`tests/test_cleaner.py` 有 2 個測試失敗。
  - 必填欄位檢查：預期有效列 1 筆，實際 2 筆（缺 email 的列被當成有效）。
  - 金額清洗：預期 `None`，實際得到 `nan`。
- **原因**：`requirements.txt` 只寫 `pandas>=2.2.0`，本機與 Railway 都裝到 pandas 3.x。
- **對照**：同一份程式在 pandas 2.2.3 容器裡 5 個測試全過，確認是升版造成的。
- **修法（commit `8b36334`）**：
  - 清洗結果改用 `pd.Series([...], dtype=object)` 存回欄位，保留 `None`。
  - 必填判斷改用自訂的 `_is_missing()`（`None`、空字串、`pd.isna()`）。
  - 修完在 pandas 3.1.2 與 2.2.3 兩種環境都是 12 個測試全過。
- **線上影響**：舊版線上 demo 跑範例資料是「清洗後 5 筆、無效 0 筆」（缺值資料全被當有效），修正部署後變成「3 筆、無效 2 筆」。**這種錯不會讓程式當掉，只有測試抓得到**。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| dtype（data type） | 資料型別 | pandas 記錄欄位存的是什麼資料的方式，例如 `int64`、`str`、`object`。 |
| NaN（Not a Number） | 非數值 | 浮點數的特殊值，pandas 用它表示缺值；在 Python 判斷中算「真」。 |
| object dtype | 物件型別 | 欄位可以放任何 Python 物件，`None` 會原樣保留；pandas 2 以前文字欄位的預設型別。 |
| `pd.isna()` | 缺值檢查 | 判斷值是不是缺值（`None`、`NaN`、`NaT` 等），官方建議的缺值檢查方式。 |

## 心得與注意事項

- **版本範圍只寫下限很危險**：`pandas>=2.2.0` 讓部署時自動升到大版本 3，行為改了也不會通知你。重要專案可考慮加上限（`<3`），或像這次一樣改成兩版都正確，並用測試把關。
- **測試失敗不要當成「本來就壞」而略過**：這次 2 個測試一開始被當成「修改前就失敗」，其實正反映線上資料品質的錯誤。
- **在兩個版本各跑一次測試**最能確認是版本造成的：用 `python:3.12-slim` 容器指定 `pandas==2.2.3` 跑，不會動到本機環境。
- 同一次還發現本機 venv 因專案資料夾改名而失效（`pip.exe` 寫死舊路徑），做法見[搬移專案資料夾](../powershell/搬移專案資料夾-venv-git-worktree-與雜湊驗證.md)：重建 venv 再重裝套件。

## 原文對照

> "Missing values with the new string dtype are always represented as NaN (np.nan)."
> 新的字串型別一律用 NaN 表示缺值。

> "with the new string dtype, any missing value like None is coerced to NaN."
> 在新的字串型別中，像 None 這樣的缺值都會被轉成 NaN。

> "If you want to keep the previous behaviour, you can explicitly specify dtype=object."
> 想保留以前的行為，可以明確指定 dtype=object。

## 相關筆記

- [搬移專案資料夾：venv、git worktree 與雜湊驗證](../powershell/搬移專案資料夾-venv-git-worktree-與雜湊驗證.md)：同一次除錯遇到的 venv 路徑失效
- [Railway 部署：GitHub 自動部署、Dockerfile 與自訂網域](../deploy/Railway-部署-GitHub-自動部署-Dockerfile-與自訂網域.md)：這個 demo 部署在 Railway，Railway 只做 CD、不會先跑測試
- [Streamlit 改成靜態網站：分享預覽標籤、Caddy 與兩階段建置](../deploy/Streamlit-改成靜態網站-分享預覽標籤-Caddy-與兩階段建置.md)：建置用套件固定版本
- [FastAPI 接綠界付款通知：中文變亂碼導致驗證碼不符](FastAPI-接綠界付款通知-中文變亂碼導致驗證碼不符.md)：同樣是沒當掉但結果錯的例子
- [SQLite 冪等載入與 SQL 驗證查詢：同一批資料重跑不重複](../engineering/SQLite-冪等載入與-SQL-驗證查詢-同一批資料重跑不重複.md)：同一個 demo 的下一步，缺值寫入資料庫前要統一成 None

## 更新紀錄

- 2026-12-09：建立（來源：pandas 官方遷移指南、3.0.0 版本說明，與修 demo 失敗測試的 Claude 對話）
- 2026-12-09：加入相關筆記「Streamlit 改成靜態網站：分享預覽標籤、Caddy 與兩階段建置」
- 2026-12-09：加入相關筆記「FastAPI 接綠界付款通知：中文變亂碼導致驗證碼不符」
- 2026-12-10：加入相關筆記「SQLite 冪等載入與 SQL 驗證查詢」
