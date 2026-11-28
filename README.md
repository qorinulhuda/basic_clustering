<div align="center">

# 🧩 Basic Cluster Analysis in R
**Practicum Documentation — Applied Multivariate Analysis (Analisis Peubah Ganda)**

[![R](https://img.shields.io/badge/Language-R_4.x-276DC3?style=for-the-badge&logo=r&logoColor=white)](https://www.r-project.org/)
[![RStudio](https://img.shields.io/badge/IDE-RStudio-75AADB?style=for-the-badge&logo=rstudio&logoColor=white)](https://posit.co/)
[![Institution](https://img.shields.io/badge/Institution-Politeknik_Statistika_STIS-003366?style=for-the-badge)](https://stis.ac.id/)
[![Live Demo](https://img.shields.io/badge/RPubs-Praktikum_11_APG-8A2BE2?style=for-the-badge)](https://rpubs.com/Huda12/praktikum11apg)

---

**Compiled by:** **Qorinul Huda**  
*Lecturer Practicum Assistant (Asisten Praktikum Dosen)*  
**Politeknik Statistika STIS 2022 - 2023, Jakarta**

</div>

---

## 📌 Overview

This repository contains the practicum documentation, R scripts, and reproducible analytical workflow for **Basic Cluster Analysis** under the **Applied Multivariate Analysis (*Analisis Peubah Ganda*)** course at **Politeknik Statistika STIS, Jakarta**.

The module covers unsupervised grouping of multivariate observations into homogeneous clusters based on proximity or dissimilarity measures, comparing **Hierarchical Clustering** (agglomerative linkage methods and dendrogram cutting) and **Partitioning Clustering** (such as **K-Means**), along with cluster validation and profiling.

> 🔗 **Live Practicum Demo & Rendered Report:**  
> Access the complete practicum module on RPubs: **[Praktikum 11 APG — Basic Cluster Analysis](https://rpubs.com/Huda12/praktikum11apg)**

---

## 🎯 Learning Objectives

By completing this practicum module, students and researchers will be able to:

1. **Prepare & Standardize Data:** Inspect missing values, detect extreme outliers, and apply standardization (`scale()`) so variables with different scales do not dominate distance calculations.
2. **Compute Distance & Dissimilarity Matrices:** Calculate Euclidean, Manhattan, or other distance metrics (`dist()`) to quantify similarity/dissimilarity between observations.
3. **Perform Hierarchical Clustering:** Build linkage trees using Ward’s method (`ward.D2`), complete linkage, average linkage, or single linkage (`hclust()`), and cut dendrograms into $k$ clusters.
4. **Perform K-Means Partitioning:** Partition observations into $k$ non-overlapping clusters by minimizing within-cluster sum of squares (`kmeans()`), accounting for random starts (`nstart`).
5. **Evaluate Optimal $k$ & Profile Clusters:** Determine cluster counts using Elbow / Within-Cluster Sum of Squares (WSS) and Average Silhouette width, and summarize cluster centroids/characteristics.

---

