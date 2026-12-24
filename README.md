# Differential Gene Expression Analysis (PBMC 3k Dataset)

A reproducible Python workflow in Google Colab demonstrating differential gene expression testing (Wilcoxon rank-sum test) and volcano plot visualization comparing **CD4 T cells** vs. **B cells**.

## Key Deliverables
- **Notebook:** Complete Python script using `scanpy`, `pandas`, `numpy`, and `seaborn`.
- **Volcano Plot:** Visualizes statistically significant upregulated and downregulated marker genes (`adjusted p-value < 0.05`, `|log2FC| > 1.0`).
- **Results Table:** Exported CSV (`differential_expression_results.csv`) containing fold changes and adjusted p-values for downstream analysis.

## Tools Used
Python | Google Colab | Scanpy | Pandas | Matplotlib / Seaborn
