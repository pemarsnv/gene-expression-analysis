# gene-expression-analysis

[View the full project report (French PDF)](https://github.com/pemarsnv/gene-expression-analysis/blob/main/report.pdf)

This project explores gene expression data from a model plant to study how different treatments affect gene activity over time.

The dataset contains 542 genes measured across 3 treatments (T1, T2 and T3), 6 time points (1h to 6h) and 2 replicates. It includes both quantitative expression measurements and qualitative expression categories (over-expressed, under-expressed or unchanged).

## analysis 🔬

The project focuses on exploring the relationships between treatments, time points and gene expression through several statistical approaches:

- Exploratory data analysis and statistical descriptions
- Comparison of gene expression across treatments and replicates
- Analysis of expression trends over time
- Correlation analysis between quantitative variables
- Principal Component Analysis (PCA) to study data structure and variable relationships
- K-means and hierarchical clustering to identify groups of similar expression profiles
- Comparison and interpretation of clusters using both quantitative and qualitative variables

The analysis is conducted at two levels: first by examining treatment and time-point measurements, then by studying individual gene expression profiles using averaged replicate measurements.

The report was made in R Markdown using RStudio.
