# learn_python_data_analysis

## 專案簡介

本專案是一套系統化的 Python 資料分析學習課程，共 29 天，涵蓋從環境安裝到股票市場分析的完整學習路徑，所有教材均以 Jupyter Notebook 呈現。

## 安裝說明

1. **安裝 Anaconda**（內含 Python、Jupyter Notebook 及常用套件）
   - 下載網址：https://www.anaconda.com
   - 依作業系統選擇對應安裝檔，並依指示完成安裝

2. **（選用）安裝 TA-Lib**（股票技術分析套件，Day 22–29 需要）
   - Windows 使用者可使用本專案提供的 `.whl` 檔案安裝：
     ```bash
     pip install TA_Lib-0.4.17-cp36-cp36m-win_amd64.whl
     ```

3. **啟動 Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

## 課程結構

| 資料夾 | 天數 | 主題 |
|--------|------|------|
| `01.Install` | Day 3–6 | 環境設定、檔案讀寫（JSON、XML、YAML、CSV） |
| `02.numpy` | Day 7–9 | NumPy 陣列運算、通用函數 |
| `03.pandas` | Day 10–14 | Pandas 資料操作、合併、分組、字串處理 |
| `04.matplotlib` | Day 15–19 | 資料視覺化、圖表繪製 |
| `05.Statistica` | Day 20–21 | 統計分析 |
| `06.stock` | Day 22–29 | 股票市場分析、技術指標 |

## 使用方式

1. 複製專案到本機：
   ```bash
   git clone <repository-url>
   cd learn_python_data_analysis
   ```

2. 在專案根目錄啟動 Jupyter Notebook：
   ```bash
   jupyter notebook
   ```

3. 在瀏覽器中依資料夾順序開啟 Notebook（例如先 `01.Install/day03.ipynb`）

4. 按順序執行每個 Cell（Shift + Enter）

## 相依套件

- Python 3.x（建議透過 Anaconda 安裝）
- NumPy
- Pandas
- Matplotlib
- TA-Lib（選用，用於股票技術分析）
