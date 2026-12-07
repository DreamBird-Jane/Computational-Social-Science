# Project: Attention Seeking, FoMO, and Engagement Patterns on Instagram Stories: An Experience Sampling Study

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
## 📊 Variables for Current Project

The primary analytical dataset (`df2`) constructed in `S0` extracts the following four variable groups from raw survey and ESM files:

### 1. Demographics & Baseline Metadata (`var_demographics`)
* `id`: Unique participant identifier (e.g., `esm24001`)
* `no`: Serial number (1–294)
* `sex`: Gender (1 = Male, 2 = Female)
* `birthyear` & `birthmonth`: Birth year (Minguo calendar) and month
* `age`: Age in years
* `edu`: Educational attainment (4 = high school, 5 = junior college, 6 = college, 7 = master’s degree, and 8 = doctoral degree)

### 2. Trait Psychological Scales (`Long Survey`)
Longitudinal 5-point survey scales measured at pretest (**Wave 1 (T1)**: `_w100`) and posttest (**Wave 3 (T2)**: `_w300`):
* **Attention Seeking:**
  * `g12`: Desire for social media praise
  * `g13`: Feedback-checking frequency
* **Fear of Missing Out (FoMO):**
  * `g14`: Social checking anxiety
  * `g15`: Exclusion apprehension
  * `g16`: Unread message restlessness
* **Well-Being & Comparisons:**
  * `g11`: Life satisfaction
  * `g17`: Downward social comparison
  * `g18`: Upward social comparison

### 3. Momentary ESM Behavioral Counts (`Short Survey`)
Twice-daily 12-hour behavioral count metrics collected across all 42 prompts (**`_w201` to `_w242`**):

#### Platform Usage & Compliance 
* `k02m02_w201` – `k02m02_w242` *(42 prompts)*: Binary indicator of active Instagram use during each 12-hour ESM window (0 = No, 1 = Yes; summed as `Sum_IG` for platform checking frequency).

#### Post
* `g21`: New Instagram Stories posted count (0–150)

* `g25`: Friends' Instagram Stories viewed count (0–3,000)
* `g26`: Reactions/DMs sent to friends' Stories (0–3,000)

---

# Replication Code

## 💻 Environment & Requirements

* **Python:** 3.12
* **R:** 4.4 

---
## 📂 Repository Structure & Analysis Pipeline

The scripts should be run sequentially from `S0` to `S5`:

### [`S0_Data_Preprocessing_update_20251028.ipynb`](https://github.com/DreamBird-Jane/Computational-Social-Science/blob/main/AttentionSeeking_FoMO_and_Engagement_on_Instagram/S0_Data_Preprocessing_update_20251028.ipynb)
* **Environment**: Python 3.12
* **Data Ingestion & Feature Engineering:** Imports raw survey and ESM datasets, screens invalid subjects, selects analytical variables, and constructs longitudinal feature indicators for downstream modeling.

### [`S1_Data Inspection and Data Processing.ipynb`](https://github.com/DreamBird-Jane/Computational-Social-Science/blob/main/AttentionSeeking_FoMO_and_Engagement_on_Instagram/S1_Data%20Inspection%20and%20Data%20Processing.ipynb)
* **Environment**: R 4.4
* **Data Quality & Compliance Audit:** Inspects raw variable distributions and computes multi-level ESM protocol compliance metrics (aggregated across person-level, wave, day, and twice-daily prompt time).

### [`S2_Measurement and Validation.ipynb`](https://github.com/DreamBird-Jane/Computational-Social-Science/blob/main/AttentionSeeking_FoMO_and_Engagement_on_Instagram/S2_Measurement%20and%20Validation.ipynb)
* **Environment**: R 4.4
* **Psychometric Validation & Latent Scoring:** Evaluates item-level reliability/validity, performs Longitudinal Confirmatory Factor Analysis (CFA) and Measurement Invariance testing across study waves, and extracts error-adjusted latent factor scores (Attention Seeking, FoMO).

### [`S3_Modeling_NBRegression_v2.1_NewControlRef.ipynb`](https://github.com/DreamBird-Jane/Computational-Social-Science/blob/main/AttentionSeeking_FoMO_and_Engagement_on_Instagram/S3_Modeling_NBRegression_v2.1_NewControlRef.ipynb)
* **Environment**: R 4.4
* **Hypothesis Testing (Negative Binomial Regressions):** Estimates dynamic state and prospective Negative Binomial regression models (evaluating both NB1 and NB2 parameterizations) to test psychological predictor effects on posting and viewing counts.

### [`S4_Pattern_Exploration_2halves_20261019.ipynb`](https://github.com/DreamBird-Jane/Computational-Social-Science/blob/main/AttentionSeeking_FoMO_and_Engagement_on_Instagram/S4_Pattern_Exploration_2halves_20261019.ipynb)
* **Environment**: Python 3.12
* **Behavioral Typology Clustering & Stability:** Executes manifold dimensionality reduction (UMAP) and density-based spatial clustering (DBSCAN) across temporal splits (Halves 1 & 2), evaluated via Subject-Level Block Bootstrap resampling.

### [`S4.5_Pattern_Exploration_SensitivityTest.ipynb`](https://github.com/DreamBird-Jane/Computational-Social-Science/blob/main/AttentionSeeking_FoMO_and_Engagement_on_Instagram/S4.5_Pattern_Exploration_SensitivityTest.ipynb)
* **Environment**: Python 3.12
* **Hyperparameter Sensitivity Analysis:** Evaluates partition agreement (ARI), cluster separation (Silhouette Scores), and noise ratios across a grid of candidate UMAP (`n_neighbors`, `min_dist`) and DBSCAN (`epsilon`, `min_samples`) configurations.

### [`S5_Cluster_Comparisons_R_20261029_v1.ipynb`](https://github.com/DreamBird-Jane/Computational-Social-Science/blob/main/AttentionSeeking_FoMO_and_Engagement_on_Instagram/S5_Cluster_Comparisons_R_20261029_v1.ipynb)
* **Environment**: R 4.4
* **Cluster Characterization & Pairwise Tests:** Conducts comparative analyses across identified behavioral clusters on psychological motivators, usage behaviors, and demographic variables using post-hoc pairwise comparisons in R.
