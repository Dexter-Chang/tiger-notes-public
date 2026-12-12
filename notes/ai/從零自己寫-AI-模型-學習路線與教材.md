---
title: 從零自己寫 AI 模型：學習路線與教材
category: ai
tags: [ai, 機器學習, llm, transformer, 學習路線]
created: 2026-10-27
updated: 2026-10-27
sources: []
related: []
---

# 從零自己寫 AI 模型：學習路線與教材

> **一句話摘要：** 就像當年的「自製作業系統」書，個人可以從零寫出一個會生成文字、甚至能簡單聊天的小型 GPT。程式碼只有幾百行，真正的門檻是資料和算力；一般無獨顯的筆電能完成到「自己寫出 GPT」為止的所有階段。

`#ai` `#機器學習` `#llm` `#transformer` `#學習路線`

## 來源

另有 1 段私人 AI 對話作為來源，未公開。

**教材連結**（補充，非來源內容：對話中只提到名稱，連結是整理筆記時補上的）

| 教材 | 連結 |
|---|---|
| Karpathy〈Neural Networks: Zero to Hero〉影片課程 | [karpathy.ai/zero-to-hero.html](https://karpathy.ai/zero-to-hero.html) |
| micrograd（約 100 行的自動微分引擎） | [github.com/karpathy/micrograd](https://github.com/karpathy/micrograd) |
| makemore（字元級語言模型） | [github.com/karpathy/makemore](https://github.com/karpathy/makemore) |
| nanoGPT（小型 GPT，可載入 GPT-2 權重） | [github.com/karpathy/nanoGPT](https://github.com/karpathy/nanoGPT) |
| llm.c（用 C／CUDA 重現 GPT-2） | [github.com/karpathy/llm.c](https://github.com/karpathy/llm.c) |
| nanochat（從零訓練聊天模型的完整流程） | [github.com/karpathy/nanochat](https://github.com/karpathy/nanochat) |
| Raschka《Build a Large Language Model (From Scratch)》的官方程式碼 | [github.com/rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) |
| TinyStories 論文 | [arxiv.org/abs/2305.07759](https://arxiv.org/abs/2305.07759) |
| 3Blue1Brown 神經網路系列 | [3blue1brown.com/topics/neural-networks](https://www.3blue1brown.com/topics/neural-networks) |
| Google Colab | [colab.research.google.com](https://colab.research.google.com/) |

## 核心觀念

### 跟「自製作業系統」書是同一回事

以前的 OS 教學書（《30天打造OS》、MINIX、xv6）不是教你寫出 Windows，而是寫一個**能開機、能跑程式的小系統**，讓你看懂原理。自己寫 AI 模型也一樣：寫不出 ChatGPT，但寫得出一個**能訓練、會生成文字的小型 GPT**，核心架構和 ChatGPT 是同一套 Transformer，只是規模小上百萬倍。

最大的不同：**程式碼其實很少**，完整的 GPT 模型加訓練程式大約幾百行 Python。真正的門檻在**資料**和**算力**。

### 學習路線

| 階段 | 內容 | 學到什麼 |
|---|---|---|
| 1 | 用 NumPy 手刻神經網路，辨識手寫數字（MNIST） | 前向傳播、損失函數、梯度下降 |
| 2 | 自己寫自動微分引擎（約 100 行，即 micrograd） | 反向傳播的原理，也就是 PyTorch 底層在做什麼 |
| 3 | 字元級語言模型：給前幾個字，預測下一個字（makemore） | 語言模型的基本概念 |
| 4 | 實作 Transformer／GPT，用莎士比亞全集或唐詩訓練（nanoGPT） | 注意力機制，現代 LLM 的核心 |
| 5a | 自己寫 BPE tokenizer，換掉字元級切法，重新訓練**自己的模型** | 真正 LLM 怎麼切文字 |
| 5b | 微調**自己的模型**（例如全部唐詩 → 只用李白） | 微調的原理 |
| 5c | 把 GPT-2 權重載入**自己寫的程式碼**，再微調成會聽指令的模型 | ChatGPT 為什麼「會聊天」 |

做完第 4 階段，就有一個**自己從零寫出來的模型**，能生成「像莎士比亞」或「像唐詩」的文字。

**需要的基礎：** Python（函式、迴圈、類別）；數學（矩陣乘法、微分的連鎖律、基本機率，約高中到大一程度，可以邊做邊補）。

### Tokenizer 不是模型

Tokenizer 是模型**前面的預處理工具**，把文字切成一段段數字（token）再交給模型，本身不會思考、不會生成文字。第 4 階段的 GPT 是逐字切（字元級）；5a 是自己寫 BPE tokenizer 換掉這個切法。**自己從零刻出來的模型，是第 4 階段那一個。**

### 微調的兩種做法

| 做法 | 例子 | 優點 | 限制 |
|---|---|---|---|
| 微調**自己的模型** | 唐詩 → 李白風格 | 從頭到尾都是自己的；本機跑得很順 | 小模型懂的語言很有限 |
| 載入 **GPT-2 權重**到自己寫的程式再微調 | 教它聽指令、回答問題 | GPT-2 讀過大量網路文章，有一般語言能力 | 1.24 億參數，CPU 上很慢；「腦袋」是別人訓練的 |

能把 GPT-2 權重塞進自己的程式，是因為 **GPT-2 的架構和第 4 階段寫的 GPT 基本上一樣**：權重只是一大堆數字，架構對得上就能載入。Raschka 那本書後半段、nanoGPT 都是這樣做。

### 從零訓練自己的聊天模型

「會聊天」要經過兩步，兩步都能自己做：

1. **預訓練（pre-training）**：讀大量文章，練習「預測下一個字」，學會語言和常識。
2. **對話微調（SFT）**：用大量「問題 → 回答」格式的資料訓練，學會一問一答。

**瓶頸在第 1 步**：模型能懂多少，取決於模型多大、讀過多少資料，兩者都直接吃算力。

| 規模 | 在哪裡跑 | 成果大概像什麼 |
|---|---|---|
| 本機小模型（約 1000 萬～3000 萬參數） | 自己的電腦，大概一晚到幾天（粗估） | 能用對話格式回應，在**限定主題**內通順，但懂得很少，常亂講或重複 |
| 雲端完整版（nanochat） | 租 GPU，約 4 小時、約 100 美元 | 能回答簡單問題、寫短文，像很早期的聊天機器人 |
| ChatGPT 等級 | 數千張 GPU、數月 | 個人做不到 |

- **TinyStories**：幾百萬到幾千萬參數的小模型，只訓練在簡單的兒童故事上，就能寫出通順的英文小故事。**把主題範圍縮小，小模型就能表現得不錯。**
- **nanochat**：Karpathy 2025 年發布，從 tokenizer、預訓練、對話微調一路做到聊天網頁介面，全部從零開始。

**建議路線：** 第 1～4 階段 → 本機畢業專題（自己準備簡單的中文文章和問答資料，訓練一個主題限定的小型聊天模型）→ 選修：雲端跑 nanochat。

### 推薦教材

- **Andrej Karpathy〈Neural Networks: Zero to Hero〉**（YouTube，免費）：最推薦，順序和上面的路線一致，從零手寫 micrograd、makemore、nanoGPT，邊寫邊講。他也用自己的 llm.c 重現過 GPT-2，租 GPU 只花幾十美元。
- **Sebastian Raschka《Build a Large Language Model (From Scratch)》**：最接近「一本書教你寫一個 LLM」，從 tokenizer 講到微調（含 5c 的做法）。
- **齋藤康毅《Deep Learning：用 Python 進行深度學習的基礎理論實作》**（原書《ゼロから作るDeep Learning》，有繁中版）：只用 NumPy、不用框架，適合第 1、2 階段。
- **3Blue1Brown 神經網路系列影片**：先建立直覺，數學會好懂很多。

### 我的電腦能做到哪裡

以一台常見的文書筆電估算：

| 項目 | 規格 | 意義 |
|---|---|---|
| CPU | 8 核心 | 很強的筆電 CPU，訓練小模型夠用 |
| 記憶體 | 約 32 GB | 很充裕 |
| 顯示晶片 | 內顯 | **沒有 NVIDIA 獨顯**，唯一的限制 |
| 硬碟 | 有數十 GB 可用 | 足夠 |

| 階段 | 本機可行？ | 預估 |
|---|---|---|
| 1～3 | ✅ 輕鬆 | 幾秒到幾分鐘 |
| 4 | ✅ 可以 | 縮小版模型十幾到幾十分鐘；教學標準設定（約 1000 萬參數）可能要數小時 |
| 5a、5b | ✅ 可以 | 自己的小模型，跑得很順 |
| 5c | ⚠️ 可以但慢 | 建議用 Google Colab |
| 本機小型聊天模型 | ✅ 可以 | 一晚到幾天（粗估） |
| 從頭重現 GPT-2、nanochat | ❌ | 需要資料中心等級 GPU，要租雲端 |

**關於 AMD 內顯：** 深度學習工具大多為 NVIDIA 的 CUDA 設計。780M 在 Windows 上讓 PyTorch 用 GPU 加速，支援不穩、設定麻煩，學習階段**直接用 CPU 就好**。需要更大算力時用免費的 Google Colab（提供 NVIDIA GPU，程式碼幾乎不用改）。

## 名詞解析

| 名詞 | 中文 | 說明 |
|---|---|---|
| attention | 注意力機制 | Transformer 的核心，讓模型在預測時決定前文哪些字比較重要。 |
| autograd（automatic differentiation） | 自動微分 | 自動算出每個參數該怎麼調整（梯度）的程式，PyTorch 的底層功能之一。 |
| backpropagation | 反向傳播 | 從輸出的誤差往回推，算出每個參數對誤差的影響。 |
| BPE（Byte Pair Encoding） | 位元組對編碼 | 把常一起出現的字元合併成一個 token 的切字方法，GPT 系列都用這類切法。 |
| character-level language model | 字元級語言模型 | 一次預測一個字元（字）的語言模型，最簡單的語言模型形式。 |
| CUDA | NVIDIA GPU 運算平台 | NVIDIA 顯卡做通用運算的平台，多數深度學習工具以它為主。 |
| fine-tuning | 微調 | 拿已經訓練好的模型，再用特定資料多訓練一些，讓它往特定方向調整。 |
| forward propagation（forward pass） | 前向傳播 | 資料從輸入一層層算到輸出的過程。 |
| Google Colab | Google 線上筆記本 | 在瀏覽器裡寫 Python、可免費使用 NVIDIA GPU 的雲端服務。 |
| GPT（Generative Pre-trained Transformer） | 生成式預訓練 Transformer | 用 Transformer 架構、靠「預測下一個字」訓練的語言模型。 |
| gradient descent | 梯度下降 | 沿著讓誤差變小的方向，一點一點調整參數的訓練方法。 |
| iGPU（integrated GPU） | 內顯 | 內建在 CPU 裡的顯示晶片，和 CPU 共用記憶體。 |
| language model | 語言模型 | 根據前文預測下一個字（token）的模型。 |
| loss function | 損失函數 | 計算模型預測和正確答案差多少的公式，訓練就是讓它變小。 |
| MNIST | 手寫數字資料集 | 7 萬張 0～9 手寫數字小圖，機器學習入門的標準練習資料。 |
| neural network | 神經網路 | 由很多層「加權相加再轉換」的運算組成的模型。 |
| NumPy | Python 數值運算套件 | 處理矩陣、陣列運算的 Python 套件，手刻神經網路只需要它。 |
| parameter | 參數 | 模型裡可以被訓練調整的數字，數量常用來表示模型大小。 |
| pre-training | 預訓練 | 用大量一般文章訓練模型預測下一個字，讓它學會語言和常識。 |
| PyTorch | PyTorch 深度學習框架 | 最常用的深度學習 Python 框架，內建自動微分和 GPU 加速。 |
| SFT（supervised fine-tuning） | 監督式微調（對話微調） | 用「問題 → 回答」格式的資料微調，讓模型學會一問一答。 |
| token | 詞元 | 模型處理文字的最小單位，可能是一個字、半個詞或一個詞。 |
| tokenizer | 斷詞器 | 模型前面的預處理工具，把文字切成 token 並轉成數字；本身不是模型。 |
| Transformer | Transformer 架構 | 以注意力機制為核心的模型架構，GPT、ChatGPT 都是用它。 |
| weights | 權重 | 訓練完成後模型裡所有參數的數值，也就是模型「學到的東西」。 |

## 圖解

```mermaid
flowchart TD
  S1[1. NumPy 手刻神經網路<br/>MNIST] --> S2[2. 自動微分引擎<br/>micrograd]
  S2 --> S3[3. 字元級語言模型<br/>makemore]
  S3 --> S4[4. 自己寫 GPT<br/>nanoGPT・莎士比亞／唐詩]
  S4 --> S5a[5a. BPE tokenizer]
  S4 --> S5b[5b. 微調自己的模型]
  S4 --> S5c[5c. 載入 GPT-2 權重再微調<br/>建議用 Colab]
  S5a --> CHAT[本機畢業專題：<br/>主題限定的小型聊天模型]
  S5b --> CHAT
  CHAT -.選修.-> NC[雲端跑 nanochat<br/>約 100 美元]
```

*圖說：* 學習路線。1～4 階段依序往上疊，第 4 階段完成就有自己寫的 GPT；第 5 階段三個方向可以各自進行；畢業專題用 5a、5b 學到的東西訓練自己的聊天模型。只有 5c 和 nanochat 需要雲端 GPU。

```mermaid
flowchart LR
  A[大量一般文章] --> P[預訓練<br/>學語言和常識]
  P --> B[基礎模型<br/>只會接著寫]
  Q[問題 → 回答 資料] --> F[對話微調 SFT]
  B --> F
  F --> C[聊天模型<br/>會一問一答]
```

*圖說：* 聊天模型的兩步。預訓練決定模型「懂多少」，最吃算力；對話微調只是教它用一問一答的形式回應。「基礎模型只會接著寫」是整理筆記時補充的說明。

## 心得與注意事項

- **程式碼不是門檻，算力和資料才是**：同一份幾百行的程式，規模放大就是 GPT-2、ChatGPT 的架構，差別在參數和訓練資料多上百萬倍。
- **容易搞混**：tokenizer 不是模型；5c 用的是「自己寫的程式碼＋別人的權重」，不是直接用別人的模型。
- **小模型的關鍵是縮小主題**：本機做聊天模型時，主題限定（例如只聊天氣、只答某領域的簡單問題）效果才會好，TinyStories 就是這個思路。
- **中文要多注意**：做中文模型時，中文資料怎麼準備、tokenizer 怎麼切中文字，對小模型影響很大（對話中說好之後再細談）。
- **AMD 內顯先不折騰**：學習階段用 CPU 就夠，需要 GPU 時用 Colab。AMD 在 Windows 上的 GPU 支援可能會改善，到時候可以再查。
- **數字要查證**：訓練時間（數小時、一晚到幾天）是 AI 的粗估，實際會依模型大小和設定差很多。nanochat 的費用與時間（約 100 美元、約 4 小時）、llm.c 重現 GPT-2 的費用（幾十美元）是 AI 依記憶說的，開始前可以點上面的教材連結查證。
- **開始前的準備**（補充，非來源內容）：建議另外開一個學習用資料夾，建立 Python 虛擬環境（venv）再安裝套件，第 1 階段只需要 `pip install numpy`。

## 更新紀錄

- 2026-10-27：建立（來源：Claude 對話（標題未公開））
