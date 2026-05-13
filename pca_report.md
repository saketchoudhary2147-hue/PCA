# PCA Analysis Report

## Variance-Covariance Matrix

The variance-covariance matrix for the mean-centered GATA3 and XBP1 expression data was computed as follows:

| | GATA3 | XBP1 |
|---|---|---|
| **GATA3** | `2.05869713` | `1.09717712` |
| **XBP1** | `1.09717712` | `1.88370501` |

---

## Explained Variance

Based on the eigenvalues of the covariance matrix, the variance explained by each principal component is:
- **PC1 Variance:** `77.92%`
- **PC2 Variance:** `22.08%`

---

## Individual Graphs

Here are the individual visualizations generated during the PCA:

### 1. Scatter Plot (GATA3 vs XBP1)
![Scatter Plot (GATA3 vs XBP1)](C:/Users/saket/.gemini/antigravity/brain/6863d5cd-df9a-4050-bb7e-33a4ac40a4bd/artifacts/modified_fig1.png)
> [!NOTE]
> This figure displays the relationship between the expression levels of GATA3 and XBP1, differentiating between ER-positive (red) and ER-negative (black) samples.

### 2. PCA Directions
![PCA Directions](C:/Users/saket/.gemini/antigravity/brain/6863d5cd-df9a-4050-bb7e-33a4ac40a4bd/artifacts/modified_fig2.png)
> [!NOTE]
> This figure shows the computed principal component directions (PC1 and PC2) overlaid on the mean-centered data. The variance is maximized along the PC1 axis.

### 3. Projection on PC1
![Projection on PC1](C:/Users/saket/.gemini/antigravity/brain/6863d5cd-df9a-4050-bb7e-33a4ac40a4bd/artifacts/modified_fig3.png)
> [!NOTE]
> This figure shows the projection of the data points onto the first principal component (PC1). Samples are grouped by their ER status (ER+, ER-, and All).
