# 2026 Quantum Minicourse at TCFSH

臺中一中 × 臺灣大學／IBM 量子計算特色課程的實驗教材與簡報。

本課程透過 Python、Qiskit 與量子模擬器，帶學生從量子位元與疊加開始，逐步認識量子糾纏，以及 Grover 搜尋演算法的基本原理。

## 在 Google Colab 中開啟

| Notebook | 開啟連結 |
|---|---|
| 疊加、相位與干涉 | [![在 Colab 中開啟](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/7pupuwen/2026Quantum_minicourse_TCFSH/blob/main/notebook1_superposition.ipynb) |
| 貝爾態與量子糾纏 | [![在 Colab 中開啟](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/7pupuwen/2026Quantum_minicourse_TCFSH/blob/main/notebook2_bell.ipynb) |
| Grover 搜尋演算法 | [![在 Colab 中開啟](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/7pupuwen/2026Quantum_minicourse_TCFSH/blob/main/notebook3_grover.ipynb) |

## 說明內容

### Notebook

1. [notebook1_superposition.ipynb](./notebook1_superposition.ipynb)
   - 認識 X、H、Z 與 P 閘
   - 製作量子疊加態
   - 調整相位並觀察量子干涉
   - 找出指定的測量機率

2. [notebook2_bell.ipynb](./notebook2_bell.ipynb)
   - 建立 H 閘與 CNOT 閘形成的貝爾態
   - 觀察糾纏結果只出現 00 與 11
   - 比較四種貝爾態
   - 嘗試改變 X 閘的位置

3. [notebook3_grover.ipynb](./notebook3_grover.ipynb)
   - 觀察 Oracle 的相位標記
   - 使用 Diffusion 放大目標振幅
   - 搜尋 00、01、10 或 11
   - 比較不同 Grover 迭代次數

### 簡報與補充教材

- [量子位元與疊加：量子計算的核心密碼.pdf](./量子位元與疊加：量子計算的核心密碼.pdf)
- [打破古典限制1113.pdf](./打破古典限制1113.pdf)
- [不只是理論：量子科技如何改變世界？.pdf](./不只是理論：量子科技如何改變世界？.pdf)

## 執行環境

建議使用以下環境：

- Python 3.10 或以上
- Jupyter Notebook 或 VS Code Jupyter 擴充功能
- 網路連線；第一次執行 notebook 時需要安裝套件

## 安裝與啟動

在 VS Code 或終端機進入本資料夾：

```bash
cd "/Users/wendy/Documents/NTUQ/115學年度台中一中/2026Quantum_minicourse_TCFSH"
```

建立並啟用虛擬環境：

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter qiskit qiskit-aer matplotlib pylatexenc
```

啟動 Jupyter：

```bash
jupyter notebook
```

如果使用 VS Code，開啟任一 `.ipynb` 檔案後選擇 Python kernel，再依序執行程式碼格。

## 建議課程順序

1. `notebook1_superposition.ipynb`：認識量子位元、H 閘、相位與干涉。
2. `notebook2_bell.ipynb`：認識兩量子位元糾纏與貝爾態。
3. `notebook3_grover.ipynb`：認識 Oracle、Diffusion 與量子搜尋。

每份 notebook 中標有「修改這裡」的格子可讓學生調整參數，觀察結果變化。

## 常用套件

- `qiskit`：建立與操作量子電路
- `qiskit-aer`：使用模擬器執行量子電路
- `matplotlib`：繪製測量結果圖表
- `pylatexenc`：支援部分電路與數學格式顯示

## 注意事項

- Notebook 使用的是模擬器，不會連接實體量子電腦。
- 測量結果具有隨機性；執行次數越多，統計分布越接近理論機率。
- 圖表若無法顯示中文，可在作業系統安裝繁體中文字型，例如 Noto Sans CJK TC 或 Microsoft JhengHei。
