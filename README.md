# Lysander Elgar

I study CS and math at WashU. Lately I’ve been working on cell maps, immune systems, and a bit of machine learning.

[Personal site](https://lysander-elgar.lysander-rain.workers.dev/) · [bHIVE](https://github.com/BorchLab/bHIVE) · [Pain genetics](https://github.com/1ysander/gwas-snp-analysis)

<details>
<summary>More about my research</summary>

### [bHIVE](https://github.com/BorchLab/bHIVE) · Single-cell classification

I’m benchmarking a classifier inspired by B-cell selection against random forests, support vector machines and XGBoost. The model learns a small set of representative cells and uses them to label new observations. [Train a classifier](https://github.com/BorchLab/bHIVE#functional-api)

### TCR Graph · Kidney transplant rejection

I’m studying whether patterns in networks of similar T-cell receptors help predict kidney transplant rejection beyond HLA mismatch alone. The lab’s [immNephila package](https://github.com/BorchLab/immNephila#quick-start) builds these networks from receptor sequences. [Earlier transplant analysis](https://github.com/ncborcherding/immApex_manuscript/blob/main/R/main.R) · [Preprint](https://pmc.ncbi.nlm.nih.gov/articles/PMC13174407/)

### CosMx · Spatial transcriptomics

I built an R and Seurat pipeline to map **34,540 cells across 37 mouse dorsal root ganglia** with the Borcherding and Chamessian labs. It compares labels from a reference atlas with clusters learned from gene expression data. When the evidence is ambiguous, it assigns a broader cell type or leaves the cell unlabeled.

For mice with samples from both sides, I check whether the same cell types tend to be neighbors on the left and right.

## Tools

- **Programming and infrastructure** · R, Java, Python, Git, Google Cloud, Cloudflare hosting
- **Modeling and analysis** · Seurat, igraph, randomForest, kernlab, XGBoost

## Selected code

**[Pain genetics](https://github.com/1ysander/gwas-snp-analysis)** · Python  
I mapped 107 pain-associated variants against regulatory regions from 222 cell-type datasets. The [script](https://github.com/1ysander/gwas-snp-analysis/blob/main/main.py) ranks cell types by direct overlap, then repeats the search with a 500-base-pair buffer on the chromosome with the highest variant density.

</details>
