# MicrobiomeAnalyst Marker Gene Analysis Results

本 repository 保存從 MicrobiomeAnalyst Marker Gene Analysis 工作階段匯出的資料表、分析圖表及 R 操作紀錄，供研究成果整理、版本管理與後續檢視使用。

## 專案內容

- `data/raw/`：原始輸入資料、metadata 與 OTU abundance 表
- `data/processed/`：過濾後與標準化資料
- `results/tables/`：Alpha 多樣性、pairwise 比較、組成比例及 library size 表格
- `results/figures/`：分析匯出的 PNG 圖表
- `scripts/Rhistory.R`：匯出的 R 操作紀錄（不保證可單獨重現整個分析）

## 匯出檔案清單與說明

| 檔案 | 說明 |
|---|---|
| `data_original.csv` | 原始資料矩陣 |
| `metadata.txt` | 樣本 metadata |
| `otu_abundance.txt` | OTU abundance 資料 |
| `data_filtered.csv` | 過濾後資料矩陣 |
| `data_normalized.csv` | 標準化資料矩陣 |
| `alphadiversity.csv` | Alpha diversity 指標及相關樣本欄位 |
| `pairwise_alpha.csv` | Alpha diversity 兩兩比較結果 |
| `piechart_abundances.csv` | 圓餅圖使用的分類群豐度與比例 |
| `norm_libsizes.csv` | 正規化前/後流程相關 library size 表 |
| `primary_piechart_0.png` | 主要分類群組成圓餅圖 |
| `norm_libsizes_0.png` | Library size 圖 |
| `alpha_diverbox_0.png` | Alpha diversity 箱型圖 |
| `alpha_diver_0.png` | Alpha diversity 圖 |
| `Rhistory.R` | R 分析操作紀錄 |

## 分析平台

- Platform: [MicrobiomeAnalyst](https://www.microbiomeanalyst.ca/)
- Module: Marker Gene Analysis
- Files exported from the Results Download page

## 注意事項

- 此 repository 保存的是平台匯出的結果，不等於完整、可一鍵執行的分析 pipeline。
- PDF Analysis Report 未包含在原始 ZIP 匯出內容中；Results Download 頁面提示 PDF 報告產生功能已停止維護。
- 若要公開 repository，請先確認原始資料、metadata 及樣本資訊可公開分享，並移除個人或敏感資訊。
- 請在正式研究或發表時補充研究目的、資料來源、實驗設計、平台參數及引用資訊。

## Citation

如需引用分析平台，請參考 MicrobiomeAnalyst 官方網站及其相關論文，並依研究要求補上資料集與研究文獻的引用。
