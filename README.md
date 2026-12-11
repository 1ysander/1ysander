# Lysander Elgar

I study computer science and mathematics at Washington University in St. Louis. I’m interested in computational biology, especially immunology, as well as AI and machine learning.

## Spatial transcriptomics · Borcherding Lab & Chamessian Lab

**Which cells sit next to each other in the dorsal root ganglion, and how consistent are those patterns across mice?**

I built an R and Seurat pipeline for **34,540 cells across 37 mouse dorsal root ganglia**. I compare cell labels from a reference atlas with clusters learned from the data. When the evidence is ambiguous, the pipeline can assign a broader cell type or leave the cell unlabeled.

For mice with tissue from both sides, I check whether the same cell pairs tend to be neighbors on the left and right.

## Computational immunology · Borcherding Lab

I'm working on two manuscript projects. The links below go to the lab's public software and examples.

| Project | Research question | Code |
| :--- | :--- | :--- |
| [immNephila](https://github.com/BorchLab/immNephila) | Can networks of similar T-cell receptors help predict kidney transplant rejection beyond what HLA mismatch tells us? | [Build a network](https://github.com/BorchLab/immNephila#quick-start) |
| [bHIVE](https://github.com/BorchLab/bHIVE) | How well does a classifier inspired by B-cell selection perform against other machine learning methods? | [Train a classifier](https://github.com/BorchLab/bHIVE#functional-api) |

The lab's [earlier transplant analysis](https://github.com/ncborcherding/immApex_manuscript/blob/main/R/main.R) turns receptor sequences into networks, measures their structure, and compares predictive models. [Read the preprint](https://pmc.ncbi.nlm.nih.gov/articles/PMC13174407/).

## Selected code

**[Pain genetics](https://github.com/1ysander/gwas-snp-analysis)** · Python  
I mapped 107 pain-associated variants against regulatory regions from 222 cell-type datasets. The [script](https://github.com/1ysander/gwas-snp-analysis/blob/main/main.py) ranks cell types by direct overlap, then repeats the search with a 500-base-pair buffer on the chromosome with the highest variant density.

**[Argus](https://github.com/cifyr/argus)** · macOS  
My hackathon team built a console that puts incoming emergency texts, the sender's location, and local dispatch contacts on one screen. A human operator decides whether to call.
