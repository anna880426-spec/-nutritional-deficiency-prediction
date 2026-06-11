# Nutritional Deficiency Disease Prediction

An end-to-end machine learning project predicting disease diagnosis based on patient nutritional intake, symptoms, and lifestyle data. The project covers exploratory data analysis, data preparation, multi-model experimentation, and deployment as an interactive web application.

🔗 **Live Demo:** [Hugging Face Spaces](https://huggingface.co/spaces/AlbeeTsai/nutritional-disease-predictor)

---

## Project Structure

```
├── 1_eda.ipynb                              # Exploratory Data Analysis
├── 2_preparation.ipynb                      # Data Preparation & Feature Engineering
├── 3_baseline.ipynb                         # Baseline Model
├── 4_experiment1_random_forest.ipynb        # Experiment 1 — Random Forest
├── 5_experiment2_gradient_boosting.ipynb    # Experiment 2 — Gradient Boosting
├── 6_experiment3_logistic_regression.ipynb  # Experiment 3 — Logistic Regression
├── 7_experiment4_svc.ipynb                  # Experiment 4 — SVC
├── requirements.txt
└── README.md
```

---

## Problem Statement

Health companies, hospitals, and pharmaceutical companies seek a reliable tool to predict patients' disease diagnosis based on nutritional intake and health data, enabling early detection and personalised nutrient recommendations.

---

## Dataset

- **Size:** 5,800 rows × 45 features (before cleaning)
- **Target variable:** `disease_diagnosis` — 5 classes: Healthy, Anemia, Rickets_Osteomalacia, Night_Blindness, Scurvy
- **Class imbalance:** Healthy (36%) and Anemia (31%) dominate; Night_Blindness (4%) and Scurvy (3%) are minority classes
- *Raw data is not included in this repository due to privacy constraints.*

---

## Part 1 — Exploratory Data Analysis

**Notebook:** `1_eda.ipynb`

### Key Steps
- Data overview and missing value analysis
- Distribution analysis across nutrient intake, blood indicators, symptoms, and lifestyle features
- Deep dive: Vitamin A and Night_Blindness relationship (64.7% of Night_Blindness patients have Vitamin A intake below 50)
- Deep dive: Vitamin C and Scurvy association
- Correlation analysis between nutrient intake and serum levels

### Key Findings
- Healthy group consistently shows the highest intake across all vitamin features
- Over 79% of the Healthy group shows zero symptoms — symptom count is a strong predictor
- Rickets_Osteomalacia shows the lowest serum_vitamin_d levels
- Nearly 1,000 Rickets_Osteomalacia patients report low sun exposure
- Higher income segments are disproportionately represented in the Healthy group

---

## Part 2 — Data Preparation

**Notebook:** `2_preparation.ipynb`

### Key Steps
- Removed PII features (name, address, email, phone number)
- Handled missing values: filled categorical NaNs with 'Unknown'; removed records with >2 missing values in the Healthy class
- Fixed negative values in intake and serum features
- Feature Engineering: created 5 new features (`avg_intake_group`, `num_below_100`, `bmi_group`, `bone_and_weak_problem`, `fatigue_and_gums_problem`)
- Stratified train / val / test split to preserve class distribution
- StandardScaler for numerical features (fit on train only)
- OneHotEncoder for nominal categorical features
- OrdinalEncoder for sequential features (`avg_intake_group`, `bmi_group`)

---

## Part 3 — Modelling

### Model Comparison

| Experiment | Model | Val Accuracy | Val Macro Recall |
|---|---|---|---|
| Baseline | DummyClassifier | 0.36 | 0.20 |
| Experiment 1 | Random Forest | — | — |
| Experiment 2 | **Gradient Boosting** | **0.89** | **0.79** |
| Experiment 3 | Logistic Regression | ~0.75 | ~0.70 |
| Experiment 4 | SVC | ~0.75 | ~0.70 |

**Selected model:** Gradient Boosting (Experiment 2)
- Train accuracy: 0.9151, Train macro recall: 0.8178
- Val accuracy: 0.8911, Val macro recall: 0.7880
- No significant overfitting; exceeds both accuracy (>0.54) and macro recall (>0.70) targets

### Per-class Performance (Best Model)
| Disease | Recall |
|---|---|
| Anemia | 0.91 |
| Rickets_Osteomalacia | 0.87 |
| Healthy | 0.85 |
| Scurvy | 0.67 |
| Night_Blindness | 0.54 |

### Limitations
Night_Blindness (0.54) and Scurvy (0.67) recall remain below the 0.70 target due to severe class imbalance. This model is intended for reference only and should not be used for clinical diagnosis without further improvement and medical professional involvement.

---

## Part 4 — Deployment

The trained model is deployed as an interactive Streamlit application on Hugging Face Spaces.

**Live Demo:** [https://huggingface.co/spaces/AlbeeTsai/nutritional-disease-predictor](https://huggingface.co/spaces/AlbeeTsai/nutritional-disease-predictor)

Users can input their health information (nutrient intake, symptoms, lifestyle) and receive an instant disease risk assessment. Blood serum values are estimated using population averages when not provided.

---

## Tech Stack

- **Modelling:** Python, pandas, numpy, scikit-learn, imbalanced-learn
- **Visualisation:** matplotlib, seaborn
- **Deployment:** Streamlit, Hugging Face Spaces, Docker
