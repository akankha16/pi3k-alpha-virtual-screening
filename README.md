# pi3k-alpha-virtual-screening
Hybrid ML (ECFP4 + ErG fingerprints, XGBoost, SHAP) and virtual screening pipeline for PI3K-alpha (PIK3CA) inhibitors.
# Hybrid Machine Learning & Structure-Based Virtual Screening for PI3K-alpha (PIK3CA) Inhibitors

An end-to-end cheminformatics, machine learning, and virtual screening pipeline developed at the **Dr. B.R. Ambedkar Center for Biomedical Research (ACBR), University of Delhi**, to identify and prioritize novel small-molecule inhibitors targeting **PI3K-alpha (PIK3CA)** in breast, ovarian, and endometrial cancers.

---

## Pipeline Overview

1. **Data Curation & Standardization (`mod1`)**
   - Retrieved **8,231** bioactivity records (**7,130** unique ChEMBL IDs) for PIK3CA from ChEMBL.
   - Filtered for exact `IC50` measurements in `nM`, canonicalized SMILES via RDKit, deduplicated using median `IC50` values, and converted potency to $\text{pIC}_{50}$, yielding **6,991** unique compounds.

2. **Bioactivity Classification & Statistical Validation (`mod2`, `mod3`)**
   - Stratified compounds into **Active** ($\text{pIC}_{50} > 6.5$; $n = 3,433$), **Inactive** ($\text{pIC}_{50} \le 6.3$; $n = 3,133$), and Intermediate ($n = 425$, excluded to sharpen decision boundaries), leaving **6,566** balanced compounds (imbalance ratio: `1.1`).
   - Computed 8 physicochemical descriptors (MW, LogP, TPSA, HBD, HBA, Heavy Atoms, Rotatable Bonds, Aromatic Rings) and Lipinski Rule-of-5 violations, validating class separation via Mann-Whitney $U$ tests ($p < 0.05$ across MW, TPSA, HBD, HBA, Rotatable Bonds, and Aromatic Rings).

3. **Molecular Fingerprinting (`mod4`)**
   - Generated three feature representations across 6,566 compounds using **RDKit**:
     - **ECFP4:** 2,048-bit Morgan circular fingerprints (`radius=2`).
     - **ErG:** 315-dimensional Extended Reduced Graphs capturing pharmacophoric properties.
     - **Hybrid (ECFP4 + ErG):** 2,363 combined structural and pharmacophoric features (with `StandardScaler` applied to continuous ErG features).

4. **Model Benchmarking, Explainability & Applicability Domain (`mod5`, `mod6`)**
   - Built leak-free `imblearn` pipelines combining constant imputation, `VarianceThreshold(0.01)`, `SelectKBest(mutual_info_classif, k=200)`, and `SMOTE` inside 5-fold stratified cross-validation (`RandomizedSearchCV`).
   - Benchmarked Random Forest, XGBoost, LightGBM, and SVC across all three fingerprint sets, followed by **SHAP** global/local feature attribution and $k$-NN ($k=5$, 95th-percentile threshold) **Applicability Domain** assessment.

5. **Natural Product Virtual Screening & Lead Prioritization (`mod7`)**
   - Screened **68,975** natural product compounds (`ibs2026mar_nc_1.smi`) using the tuned `Hybrid_XGBoost` pipeline alongside known positive controls.
   - Identified **5,076** predicted actives ($P > 0.5$), **1,614** high-confidence hits ($P > 0.7$), and **143** top hits ($P > 0.9$), ranking candidates by a composite score ($\text{Prediction Probability} \times \text{QED}$) to shortlist the **Top 20** drug-like leads and generate local SHAP waterfall explanations.

---

## Model Benchmark Results (5-Fold CV & Held-Out Test Set)

| Model | Fingerprint | Test Accuracy | 5-Fold CV ROC-AUC | Test ROC-AUC | Test F1 | Sensitivity | Specificity | MCC |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Hybrid_XGBoost** | **ECFP4 + ErG** | **0.8623** | **0.9299** | **0.9411** | **0.8689** | **0.8734** | 0.8501 | **0.7238** |
| **ECFP4_RF** | ECFP4 | 0.8562 | 0.9217 | 0.9345 | 0.8597 | 0.8428 | **0.8708** | 0.7129 |
| **ECFP4_LightGBM** | ECFP4 | 0.8463 | 0.9171 | 0.9352 | 0.8523 | 0.8486 | 0.8437 | 0.6921 |

*(Initial 11-model sweep across ECFP4, ErG, and Hybrid representations also achieved up to `0.9498` Test ROC-AUC with `ECFP4 + LightGBM` and `0.9494` with `Hybrid + LightGBM` prior to 200-feature mutual-information compression.)*

---

## Tech Stack

- **Cheminformatics & Docking:** Python (`RDKit`), BIOVIA Discovery Studio (FAST/CAESAR conformer generation, pharmacophore modeling, CDOCKER, LibDock)
- **Machine Learning & Stats:** `Scikit-learn`, `XGBoost`, `LightGBM`, `imbalanced-learn` (SMOTE), `SHAP`, `SciPy`, `Pandas`, `NumPy`
- **Visualization:** `Matplotlib`, `Seaborn`

---

## Repository Structure

```text
├── notebooks/
│   ├── 01_data_curation_pic50.ipynb
│   ├── 02_bioactivity_classification.ipynb
│   ├── 03_eda_and_statistics.ipynb
│   ├── 04_fingerprint_generation.ipynb
│   ├── 05_fingerprint_algorithm_comparison.ipynb
│   ├── 06_final_models_shap_and_ad.ipynb
│   └── 07_virtual_screening_and_hit_prioritization.ipynb
├── results/
│   └── (Model comparison tables, top 20 prioritized hits, and SHAP/ROC plots)
└── README.md
