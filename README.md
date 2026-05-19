# DPerFL-RSR: Supplementary Materials & Reproducibility Guide

This repository provides the supplementary materials and reproducibility resources for the paper: **"DPerFL-RSR: Decentralized Personalized Federated Regression Algorithm with Robustness and Support Recovery"** (Anonymous Submission).

## 📂 Repository Contents

The following files are included to facilitate the review process and ensure the reproducibility of our results:

### 1. `ref.bib`
* **Description:** The BibTeX source file containing all the references cited in the main paper.

### 2. `final_version.zip`
* **Description:** A comprehensive package containing the full implementation of our experiments.
* **Environment:** Built and tested on **R version 4.1.2**.
* **Contents:**
    * Source code for the proposed **DPerFL-RSR** algorithm.
    * Implementation of all **baseline/comparison algorithms** used in the study.
    * Scripts for **Synthetic Data** experiments and **Real-world Data** (UCI Communities and Crime) experiments.
    * Scripts for data visualization (plotting) and the original high-resolution figures.

### 3. `sup.pdf` (Supplementary Document)
* **Description:** This document provides extended technical details that could not be included in the main manuscript due to space constraints.
* **Contents:**
    * Detailed **mathematical derivations** of the algorithmic iteration formulas.
    * Rigorous **theoretical proofs** for all Theorems and Lemmas presented in the paper.
    * Additional experimental results, including **parameter selection**.

## 🛠 Usage and Reproducibility

To reproduce the experimental results:

1. **Environment Setup:** Ensure you have **R 4.1.2** (or a compatible version) installed.
2. **Files:** Unzip `final_version.zip` to access the source code and datasets.
3. **Execution:** Refer to the internal `README` or comments within the R scripts for specific execution commands and dependency requirements (e.g., `doParallel`, `foreach`).
4. **Baseline Reference:** Note that the implementation and environment requirements for the baseline algorithm **PerFL-RSR** are based on the original study. For further details, please refer to its official publication: [https://www.tandfonline.com/doi/full/10.1080/01621459.2024.2321652](https://www.tandfonline.com/doi/full/10.1080/01621459.2024.2321652).

---
*Note: This repository is maintained anonymously for the duration of the peer-review process.*
