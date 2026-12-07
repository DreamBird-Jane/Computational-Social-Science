# Replication Code: Attention Seeking, FoMO, and Engagement Patterns on Instagram Stories: An Experience Sampling Study

This repository contains the complete data analysis pipeline and code for replicating the findings reported in the paper: **"Attention Seeking, FoMO, and Engagement Patterns on Instagram Stories: An Experience Sampling Study"**

The analysis workflow spans data preprocessing, protocol compliance auditing, longitudinal psychometric validation (CFA/Measurement Invariance), Negative Binomial regression modeling, UMAP–DBSCAN behavioral clustering, and hyperparameter sensitivity analyses.

---
## 🔒 Data Availability & Access Notice

The raw empirical data analyzed in this study originate from Academia Sinica, Taiwan. To respect institutional data protection protocols, IRB requirements, and participant confidentiality, **raw data files are not hosted directly within this repository**.

### Data Access Summary
* **Dataset Name:** 2024 Taiwan Communication Survey Experience Sampling Study (TCS2024 ESM)
* **Host Institution:** Academia Sinica (Research Center for Humanities and Social Sciences, RCHSS), Taiwan
* **Sample & Scope:** $N = 282$ valid participants across a 21-day experience sampling protocol (42 scheduled prompts; Aug–Sep 2024)
* **IRB Approval:** AS-IRB-HS-21061 V.20
* **Availability Policy:** Raw data are maintained by Academia Sinica and are not hosted directly on GitHub to ensure compliance with participant privacy and institutional data protocols.
* **How to Request Data:**
  * **Email Contact:** `crctaiwan@gmail.com`
  * **Data Archive:** [Survey Research Data Archive (SRDA), Academia Sinica](https://srda.sinica.edu.tw/)
  * **Project Website:** [Taiwan Communication Survey (TCS)](https://tesd.survey.sinica.edu.tw/en/database/tcs)
---

## 📂 Repository Structure & Analysis Pipeline

The scripts should be run sequentially from `S0` to `S5`:

### [`S0_Data_Preprocessing_update_20251028.ipynb`](https://github.com/DreamBird-Jane/Computational-Social-Science/blob/main/AttentionSeeking_FoMO_and_Engagement_on_Instagram/S0_Data_Preprocessing_update_20251028.ipynb)
* **Data Ingestion & Feature Engineering:** Imports raw survey and ESM datasets, screens invalid subjects, selects analytical variables, and constructs longitudinal feature indicators for downstream modeling.

### `S1_Data Inspection and Data Processing.ipynb`
* **Data Quality & Compliance Audit:** Inspects raw variable distributions and computes multi-level ESM protocol compliance metrics (aggregated across person-level, wave, day, and twice-daily prompt time).

### `S2_Measurement and Validation.ipynb`
* **Psychometric Validation & Latent Scoring:** Evaluates item-level reliability/validity, performs Longitudinal Confirmatory Factor Analysis (CFA) and Measurement Invariance testing across study waves, and extracts error-adjusted latent factor scores (Attention Seeking, FoMO).

### `S3_Modeling_NBRegression_v2.1_NewControlRef.ipynb`
* **Hypothesis Testing (Negative Binomial Regressions):** Estimates dynamic state and prospective Negative Binomial regression models (evaluating both NB1 and NB2 parameterizations) to test psychological predictor effects on posting and viewing counts.

### `S4_Pattern_Exploration_2halves_20261019.ipynb`
* **Behavioral Typology Clustering & Stability:** Executes manifold dimensionality reduction (UMAP) and density-based spatial clustering (DBSCAN) across temporal splits (Halves 1 & 2), evaluated via Subject-Level Block Bootstrap resampling.

### `S4.5_Pattern_Exploration_SensitivityTest.ipynb`
* **Hyperparameter Sensitivity Analysis:** Evaluates partition agreement (ARI), cluster separation (Silhouette Scores), and noise ratios across a grid of candidate UMAP (`n_neighbors`, `min_dist`) and DBSCAN (`epsilon`, `min_samples`) configurations.

### `S5_Cluster_Comparisons_R_20261029_v1.ipynb`
* **Cluster Characterization & Pairwise Tests:** Conducts comparative analyses across identified behavioral clusters on psychological motivators, usage behaviors, and demographic variables using post-hoc pairwise comparisons in R.

---



---

## 💻 Environment & Requirements

* **Python:** 3.10+ (`pandas`, `numpy`, `scipy`, `statsmodels`, `umap-learn`, `dbscan`, `scikit-learn`, `matplotlib`, `seaborn`)
* **R:** 4.2+ (for `S5_Cluster_Comparisons` post-hoc tests)
