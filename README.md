# PCA Analysis on Breast Cancer Dataset

This project performs Principal Component Analysis (PCA) on breast cancer gene expression data using Python.

The analysis recreates visualizations from GSE5325 expression data and demonstrates how PCA can separate biological classes based on gene expression patterns.


# Features

- Gene expression data analysis
- PCA computation from scratch using NumPy
- Scatter plot visualization
- Principal component direction visualization
- Projection of samples onto PC1
- ER-positive vs ER-negative classification

---

## Technologies Used

- Python 3
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook / Google Colab


# Dataset

The project uses:

- `filtered.tsv` → Gene expression dataset
- `class.tsv` → ER status labels

Dataset includes:
- Gene expression values
- Breast cancer sample classifications
- ER-positive and ER-negative groups


# Genes Analyzed

| Gene | Description |
|------|------|
| GATA3 | Breast cancer related transcription factor |
| XBP1 | Gene associated with ER-positive breast cancer |


# Visualizations

# Figure A — Scatter Plot

Shows the relationship between:
- GATA3 expression
- XBP1 expression

Samples are separated into:
- ER Positive
- ER Negative


# Figure B — PCA Direction Visualization

Displays:
- Principal Component 1 (PC1)
- Principal Component 2 (PC2)

Shows variance direction in the dataset.


# Figure C — Projection onto PC1

Projects all samples onto the first principal component to visualize class separation.



# PCA Workflow

1. Load gene expression dataset
2. Extract required genes
3. Mean-center data
4. Compute covariance matrix
5. Calculate eigenvalues and eigenvectors
6. Sort principal components
7. Project samples onto PC1
8. Generate plots


# Installation

Clone the repository:

git clone https://github.com/your-username/pca-analysis.git

Move into the folder:

cd pca-analysis

Install required libraries:

pip install numpy pandas matplotlib


# Running the Project

Run the Python file:

python pca_analysis.py

Or open in Jupyter Notebook / Google Colab.


# Output Files

The script generates:

- modified_fig1.png
- modified_fig2.png
- modified_fig3.png


# Concepts Covered

- Principal Component Analysis (PCA)
- Eigenvalues and Eigenvectors
- Covariance Matrix
- Dimensionality Reduction
- Bioinformatics
- Gene Expression Analysis
- Data Visualization


# Future Improvements

- Add 3D PCA visualization
- Use sklearn PCA implementation
- Interactive plots
- More gene comparisons
- Larger datasets support


# Author

Saket Choudhary

GitHub: https://github.com/saketchoudhary2147-hue
