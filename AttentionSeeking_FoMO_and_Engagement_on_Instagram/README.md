# Project: Attention Seeking, FoMO, and Engagement Patterns on Instagram Stories: An Experience Sampling Study

This repository contains the complete data analysis pipeline and code for replicating the findings reported in the paper: **"Attention Seeking, FoMO, and Engagement Patterns on Instagram Stories: An Experience Sampling Study"**

The analysis workflow spans data preprocessing, protocol compliance auditing, longitudinal psychometric validation (CFA/Measurement Invariance), Negative Binomial regression modeling, UMAP–DBSCAN behavioral clustering, and hyperparameter sensitivity analyses.

---
## Publication Information

* **Paper Title**: *Attention Seeking, FoMO, and Engagement Patterns on Instagram Stories: An Experience Sampling Study*
* **Status**: In Revise and Resubmit (R&R) 
* **Supplementary Materials**: The complete supplementary documentation, including extended methodological details, measurement invariance diagnostics, clustering pipelines, and sensitivity power analyses, is uploaded to this repository ([`ESM_study_Appendix_Final.pdf`](./ESM_study_Appendix_Final.pdf)).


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

### 1. Demographics & Baseline Metadata
* `id`: Unique participant identifier (e.g., `esm24001`)
* `no`: Serial number (1–294)
* `sex`: Gender (1 = Male, 2 = Female)
* `birthyear` & `birthmonth`: Birth year (Minguo calendar) and month
* `age`: Age in years
* `edu`: Educational attainment (4 = high school, 5 = junior college, 6 = college, 7 = master’s degree, and 8 = doctoral degree)

### 2. Trait Psychological Scales (`Long Survey`)

Longitudinal 5-point survey scales measured at baseline (**Wave 1**: `_w100`) and posttest (**Wave 3**: `_w300`).
> *Note: Unless otherwise specified, items are rated on a 5-point Likert scale ranging from 1 (Strongly disagree) to 5 (Strongly agree).*

* **Attention Seeking:**
  * `g12` (`g12_w100`, `g12_w300`): *"I really hope that the content I post on social media receives others’ praise."*
  * `g13` (`g13_w100`, `g13_w300`): *"I check how many people have reacted (liked, shared, or commented) on my social media posts."* (1 = almost never, 5 = always)

* **Fear of Missing Out (FoMO):**
  * `g14` (`g14_w100`, `g14_w300`): *"I feel anxious if I cannot frequently check my friends’ social media updates."*
  * `g15` (`g15_w100`, `g15_w300`): *"I worry about missing out on things if I do not use social media."*
  * `g16` (`g16_w100`, `g16_w300`): *"When I receive messages from friends through social media but cannot check them immediately, I feel restless or uneasy."*

### 3. Momentary ESM Behavioral Counts (`Short Survey`)

Twice-daily 12-hour behavioral count metrics collected across all 42 scheduled prompts (**`_w201` to `_w242`**; 11:00 AM & 11:00 PM over 21 days).

> *Note: If `k02m02 = 0` (no active platform use in the preceding 12-hour window), momentary posting (`g21`) and viewing (`g25`) counts were automatically set to `0`.*

* **Platform Usage & Compliance:**
  * `k02m02` (`k02m02_w201`~`k02m02_w242`): Screens active platform use during the past 12 hours (*"從上次填答問卷後(過去12小時內)，您是否有使用 Instagram？"* / *"Since the last survey [past 12 hours], did you use Instagram?"*).
  * **Coding & Compliance:** Any submitted prompt (`0 = No` [no active platform use] or `1 = Yes` [active platform use]) is classified as a valid, compliant response. Unsubmitted or missing prompts are classified as non-compliant (missing data).

* **Post:**
  * `g21` (`g21_w201`~`g21_w242`): Recalls active content creation (*"從上次填答問卷後(過去12小時內)，您一共新發了幾則限時動態？"* / *"Since the last survey [past 12 hours], how many new Instagram Stories have you posted in total?"*).

* **View:**
  * `g25` (`25_w201`~`g25_w242`): Recalls passive content consumption (*"從上次填答問卷後(過去12小時內)，您大約看了多少朋友發的限時動態？[名人、網紅、品牌、商家帳號不算]"* / *"Since the last survey [past 12 hours], approximately how many Stories posted by your friends have you viewed? [Excluding celebrity, influencer, brand, or business accounts]"*).
  * **Coding:** Integer dropdown count ranging from `0` to `3,000` distinct Stories viewed without double-counting.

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

![Figure B1. Experience Sampling Method (ESM) Prompt Compliance by Person and Wave](Output/S1/S1_Completeness_Person_and_Wave-level.jpg)

### [`S2_Measurement and Validation.ipynb`](https://github.com/DreamBird-Jane/Computational-Social-Science/blob/main/AttentionSeeking_FoMO_and_Engagement_on_Instagram/S2_Measurement%20and%20Validation.ipynb)
* **Environment**: R 4.4
* **Psychometric Validation & Latent Scoring:** Evaluates item-level reliability/validity, performs Longitudinal Confirmatory Factor Analysis (CFA) and Measurement Invariance testing across study waves, and extracts error-adjusted latent factor scores (Attention Seeking, FoMO).

### [`S3_Modeling_NBRegression_v2.1_NewControlRef.ipynb`](https://github.com/DreamBird-Jane/Computational-Social-Science/blob/main/AttentionSeeking_FoMO_and_Engagement_on_Instagram/S3_Modeling_NBRegression_v2.1_NewControlRef.ipynb)
* **Environment**: R 4.4
* **Hypothesis Testing (Negative Binomial Regressions):** Estimates dynamic state and prospective Negative Binomial regression models (evaluating both NB1 and NB2 parameterizations) to test psychological predictor effects on posting and viewing counts.

![Figure C1. Interaction effect of attention-seeking and FoMO on Instagram Story posting volume per completed prompt](Output/H1A_M12_ml_nb_interaction_effect_plot.png)
![Figure C2. Instagram Story viewing rates across levels of attention seeking and FoMO. ](Output/H1b_M22_ml_nb_manin_effect_plot.png)
![Figure C3. Instagram Story posting volume per completed prompt by prior posting volume, FoMO and atten-tion-seeking](Output/RQ2w_M12_nb_manin_effect_plot.png)
![Figure C4. Interaction between T1 attention seeking and FoMO in predicting relative Period 2 Sto-ry viewing rates, controlling for Period 1 viewing rate. ](Output/RQ2w_M22_nb_interaction_effect_plot.png)

### [`S3.5_Modeling_NBRegression_SensitivityPowerTest.ipynb`](https://github.com/DreamBird-Jane/Computational-Social-Science/blob/main/AttentionSeeking_FoMO_and_Engagement_on_Instagram/S3.5_Modeling_NBRegression_SensitivityPowerTest.ipynb)
* **Environment**: R 4.4
* **Sensitivity Power Analysis for Negative Binomial Regressions:** 
  * Implements Monte Carlo simulation workflows for GLMMs (Models 1–3) where analytical power formulas are unavailable.
  * Fits a binomial GLM with a probit link to estimate Minimum Detectable Effect Sizes ($b_{MDE}$ and $IRR_{MDE}$) at 80% power ($\alpha = .05$, two-tailed).

### [`S4_Pattern_Exploration_2halves_20261019.ipynb`](https://github.com/DreamBird-Jane/Computational-Social-Science/blob/main/AttentionSeeking_FoMO_and_Engagement_on_Instagram/S4_Pattern_Exploration_2halves_20261019.ipynb)
* **Environment**: Python 3.12
* **Behavioral Typology Clustering & Stability:** Executes manifold dimensionality reduction (UMAP) and density-based spatial clustering (DBSCAN) across temporal splits (Period 1 & 2), evaluated via Subject-Level Block Bootstrap resampling.

<p align="center">
  <img src="Illustration/Figure 1 (left).png" alt="Three-Dimensional UMAP Embedding and DBSCAN Clusters. " width="48%" />
  <img src="Illustration/Figure 1 (right).png" alt="" width="48%" />
</p>

### [`S4.5_Pattern_Exploration_SensitivityTest.ipynb`](https://github.com/DreamBird-Jane/Computational-Social-Science/blob/main/AttentionSeeking_FoMO_and_Engagement_on_Instagram/S4.5_Pattern_Exploration_SensitivityTest.ipynb)
* **Environment**: Python 3.12
* **Hyperparameter Sensitivity Analysis:** Evaluates partition agreement (ARI), cluster separation (Silhouette Scores), and noise ratios across a grid of candidate UMAP (`n_neighbors`, `min_dist`) and DBSCAN (`epsilon`, `min_samples`) configurations.

### [`S5_Cluster_Comparisons_R_20261029_v1.ipynb`](https://github.com/DreamBird-Jane/Computational-Social-Science/blob/main/AttentionSeeking_FoMO_and_Engagement_on_Instagram/S5_Cluster_Comparisons_R_20261029_v1.ipynb)
* **Environment**: R 4.4
* **Cluster Characterization & Pairwise Tests:** Conducts comparative analyses across identified behavioral clusters on psychological motivators, usage behaviors, and demographic variables using post-hoc pairwise comparisons in R.

![Cluster_comparisons](Output/S5/S5_barplot_EMM_Cluster_comparison.png)

