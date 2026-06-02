# ❤️ Machine Learning Approach for Predicting Cardiovascular Disease in Bangladesh

<p align="center">
  <img src="https://img.shields.io/badge/Best_Accuracy-98.04%25-brightgreen?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Best_AUC-0.989-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Best_Model-Random_Forest-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Published-BMC_Cardiovascular_Disorders-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-CC_BY_4.0-lightgrey?style=for-the-badge" />
</p>

<p align="center">
  <a href="https://doi.org/10.1186/s12872-024-03883-2">
    📄 Read the Paper (BMC Cardiovascular Disorders)
  </a>
  &nbsp;|&nbsp;
  <a href="https://doi.org/10.1186/s12872-024-03883-2">
    🔗 DOI: 10.1186/s12872-024-03883-2
  </a>
</p>

> **Official implementation** of the paper:  
> **"Machine learning approach for predicting cardiovascular disease in Bangladesh: evidence from a cross-sectional study in 2023"**  
> *Published in **BMC Cardiovascular Disorders**, Vol. 24, Article 214 — Springer/BioMed Central (2024)*

---

## 👥 Authors

**Sorif Hossain¹\*, Mohammad Kamrul Hasan², Mohammad Omar Faruk¹, Nelufa Aktar¹, Riyadh Hossain¹, Kabir Hossain¹**

¹ Department of Statistics, Noakhali Science and Technology University (NSTU), Noakhali 3814, Bangladesh  
² Department of Information and Communication Engineering, NSTU, Noakhali 3814, Bangladesh

\* Corresponding author: `shossain9@isrt.ac.bd`

---

## 📌 Overview

Cardiovascular diseases (CVDs) are the **leading cause of death worldwide**, affecting approximately 26 million individuals annually. In Bangladesh, the primary cause of death has shifted from infectious diseases to CVDs — heart disease had the highest reported prevalence (21%) in 2018, and CVD-related deaths disproportionately affect urban populations. Early detection is critically important, yet most conventional risk models assume linear relationships between risk factors and outcomes, failing to capture complex nonlinear interactions.

This study presents a comprehensive **machine learning-based CVD prediction framework** built on primary clinical, behavioral, sociodemographic, and socioeconomic data collected from real patients across Bangladesh. Seven classifiers were developed and compared, with **Random Forest** emerging as the best-performing model.

**Research Objectives:**
- Accurately predict CVD using different ML and ensemble learning approaches
- Identify significant predictors of heart failure
- Determine the best classification technique for CVD prediction

---

## 🏆 Key Results

All models were evaluated on a **5-fold cross-validated**, 80/20 train-test split (520 training / 131 test samples):

| Classifier          | Precision | Recall  | F1-Score | Accuracy | AUC   |
|---------------------|-----------|---------|----------|----------|-------|
| Logistic Regression | 93.67%    | 98.67%  | 96.10%   | 95.42%   | 0.959 |
| Naïve Bayes         | 94.87%    | 98.67%  | 96.73%   | 96.18%   | 0.957 |
| Decision Tree       | 96.10%    | 98.67%  | 97.37%   | 96.95%   | 0.967 |
| AdaBoost            | 94.94%    | 100%    | 97.40%   | 96.95%   | 0.984 |
| **Random Forest**   | **96.15%**| **100%**| **98.04%**| **97.70%** | **0.989** |
| Bagging Tree        | 94.87%    | 98.67%  | 96.73%   | 96.18%   | 0.985 |

> 🏅 **Random Forest** achieves the highest performance across all metrics and is the **recommended model** for CVD prediction.

---

## 📊 Top Features (SHAP Analysis)

SHAP (SHapley Additive exPlanations) values were used to interpret the Random Forest model. Among the 28 features, **20 were deemed significant**. The top predictors ranked by average impact on model output:

1. 🩸 **Cholesterol** (highest impact — higher values strongly increase CVD risk)
2. 💊 **Hypertension**
3. 💓 **Irregular Heart Rhythms**
4. 😴 **Sleep Apnea**
5. 😟 **Feel Bad About Yourself** (psychological distress)
6. 💊 **Taking Cholesterol Medication** (associated with *lower* CVD risk)
7. 😣 **Angina**
8. 🩸 **Anemia**
9. 🩸 **Blood Pressure**
10. 👨‍👩‍👧 **Family History of Heart Disease**

> Notable: Salt intake, smoking, age, depression/hopelessness, diabetes, BMI, and coronary artery disease also featured as significant predictors.

---

## 📂 Dataset

Primary data were collected from **three major cardiac institutions** in Bangladesh:
- Dhaka Medical College
- National Institute of Cardiovascular Disease (NICVD)
- BIRDEM (Bangladesh Institute of Research and Rehabilitation for Diabetes, Endocrine and Metabolic Disorders)

| Property                  | Details                                                  |
|---------------------------|----------------------------------------------------------|
| Collection Period         | August 2022 – April 2023                                 |
| Total Samples             | 651                                                      |
| CVD Patients              | 391 (60.1%)                                              |
| Non-CVD Individuals       | 260 (39.9%)                                              |
| Sampling Method           | Simple random sampling (Cochran's law)                   |
| Eligible Age              | > 15 years                                               |
| Geographic Coverage       | All regions of Bangladesh (8 divisions)                  |
| Train / Test Split        | 80% / 20% (stratified)                                   |
| Cross-Validation          | 5-fold                                                   |

### Sample Characteristics
- Mean age: **57.21 years** (range: 22–89)
- **63% male**, 37% female
- CVD diagnosis rate in males: **66.5%**, in females: **33.5%**
- High prevalence of comorbidities: high cholesterol (66.8%), diabetes (60.8%), hypertension (54.7%)
- Mean platelet level: 263,430 mcL | Mean creatinine: 1.777 mg/dL | Mean sodium: 146.335 mmol/L

### Feature Categories (28 Independent Variables)

| Category                | Variables                                                          |
|-------------------------|--------------------------------------------------------------------|
| Sociodemographic        | Gender, Age, Education, Division, Residence                        |
| Socioeconomic           | Monthly income bracket (< 20K / 20K–40K / > 40K BDT)              |
| Lifestyle/Behavioral    | Physical exercise, Fruit/veg intake, Junk food, Salt, Smoking, Alcohol |
| Mental Health           | Feel bad, Feel hopeless, No interest/pleasure, Sleep quality       |
| Clinical/Medical        | Blood pressure, Cholesterol, Diabetes, Hypertension, Anemia, Sleep apnea, Irregular heart rhythms, Coronary artery disease, Angina, Kidney/lung disease, Statin use |
| Anthropometric          | BMI (underweight / normal / overweight)                            |
| Laboratory              | Platelets, Creatinine, Sodium levels                               |

---

## 🤖 Machine Learning Models & Hyperparameters

### Model Configurations (from paper)

| Parameter              | Decision Tree | Random Forest | AdaBoost     | Bagging Tree  |
|------------------------|---------------|---------------|--------------|---------------|
| Criterion              | gini          | gini          | —            | —             |
| Splitter               | best          | —             | —            | —             |
| Max Depth              | None          | None          | 1            | None          |
| Min Samples Split      | 2             | 2             | —            | —             |
| Min Samples Leaf       | 1             | 1             | —            | —             |
| Max Features           | None          | None          | —            | 1.0           |
| N Estimators           | —             | 100           | 50           | 10            |
| Base Estimators        | —             | —             | DecisionTree | RandomForest  |
| Max Samples            | —             | —             | —            | 1.0           |
| Bootstrap              | —             | true          | —            | true          |
| Algorithm              | —             | —             | SAMME        | —             |
| Learning Rate          | —             | —             | 1            | —             |

**Logistic Regression:** `penalty=L2`, `C=1.0`, `solver=lbfgs`  
**Naïve Bayes:** `priors=None`, `var_smoothing=1e-9`

---

## 📁 Repository Structure

```
CVD-Prediction-Bangladesh/
│
├── data/
│   ├── raw/
│   │   └── cvd_bangladesh_651.csv        # Primary collected dataset (651 samples)
│   └── processed/
│       ├── train.csv                      # 80% training set (520 samples)
│       └── test.csv                       # 20% test set (131 samples)
│
├── preprocessing/
│   ├── data_cleaning.py                   # Outlier removal, missing value treatment
│   ├── normalization.py                   # Data normalization/transformation
│   └── chi_square_selection.py           # Feature selection via chi-square test
│
├── models/
│   ├── logistic_regression.py             # LR with L2 penalty, lbfgs solver
│   ├── naive_bayes.py                     # GaussianNB with var_smoothing=1e-9
│   ├── decision_tree.py                   # CART with gini criterion
│   ├── adaboost.py                        # AdaBoost (SAMME, 50 estimators)
│   ├── random_forest.py                   # RF (100 trees, gini criterion)
│   └── bagging_tree.py                    # Bagging (10 estimators, RF base)
│
├── ensemble/
│   └── ensemble_classifier.py             # Ensemble learning (boosting/bagging/stacking)
│
├── evaluation/
│   ├── metrics.py                         # Accuracy, Precision, Recall, F1, AUC
│   ├── confusion_matrix.py                # Per-model confusion matrix plots
│   ├── roc_curve.py                       # ROC curves + AUC comparison
│   └── comparison_chart.py                # Multi-classifier performance bar chart
│
├── explainability/
│   ├── shap_bar.py                        # Average SHAP feature importance plot
│   └── shap_beeswarm.py                   # SHAP beeswarm plot for RF model
│
├── notebooks/
│   ├── EDA.ipynb                          # Exploratory data analysis
│   ├── training.ipynb                     # Model training and evaluation
│   └── shap_analysis.ipynb               # SHAP interpretability analysis
│
├── results/
│   ├── confusion_matrices/
│   ├── roc_curves/
│   ├── classification_reports/
│   ├── comparison_chart.png
│   └── shap_plots/
│
├── requirements.txt
└── README.md
```

---

## 🛠️ Requirements

```bash
Python >= 3.8
pandas
numpy
scikit-learn          # All ML classifiers, cross-validation, metrics
matplotlib
seaborn
shap                  # SHAP explainability (beeswarm + bar plots)
scipy                 # Chi-square test for feature selection
jupyter
```

Install all dependencies:

```bash
pip install -r requirements.txt
```

---

## ⚙️ Usage

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/CVD-Prediction-Bangladesh.git
cd CVD-Prediction-Bangladesh
```

### 2. Prepare the Dataset

Place the dataset at `data/raw/cvd_bangladesh_651.csv`. The dataset contains 651 samples with 28 independent variables and 1 binary target (CVD: Yes/No).

> Note: The dataset is available upon request to the corresponding author (see paper).

### 3. Preprocess the Data

```bash
python preprocessing/data_cleaning.py
python preprocessing/normalization.py
python preprocessing/chi_square_selection.py
```

### 4. Train All Models

```bash
python models/logistic_regression.py
python models/naive_bayes.py
python models/decision_tree.py
python models/adaboost.py
python models/random_forest.py
python models/bagging_tree.py
```

### 5. Evaluate and Compare

```bash
python evaluation/comparison_chart.py
python evaluation/roc_curve.py
```

### 6. Generate SHAP Explanations (Random Forest)

```bash
python explainability/shap_bar.py
python explainability/shap_beeswarm.py
```

---

## 📈 Comparison with Prior Studies (Random Forest Accuracy)

| Study                         | Random Forest Accuracy |
|-------------------------------|------------------------|
| **This Study**                | **98.04%**             |
| Hossain et al. (2023), Iran J. Comput. Sci. | 97.70% |
| Ali et al. (2021), Comput. Biol. Med. | 100% |
| Kumar et al. (2020), ICACCS   | 85.71%                 |
| Fahim et al. (2022), ICHE     | 73.03%                 |
| Hossen et al. (2021), Math. Problems Eng. | 80.00% |
| Nashif et al. (2018), WJET    | 95.76%                 |

---

## 🔬 Statistical Analysis

- **Chi-square test** was used to identify significant associations between independent variables and CVD (p < 0.05 threshold)
- Variables **not significantly** associated with CVD: Division (p=0.111), Residence (p=0.688), Fruit/vegetable consumption (p=0.502), Feeling no interest/pleasure (p=0.243)
- All other 24 variables showed significant association (p < 0.05)
- Python was used for all statistical analyses at **5% significance level**

---

## 📖 Citation

If you find this work useful, please cite:

```bibtex
@article{hossain2024cvd,
  title     = {Machine learning approach for predicting cardiovascular disease in Bangladesh:
               evidence from a cross-sectional study in 2023},
  author    = {Hossain, Sorif and Hasan, Mohammad Kamrul and Faruk, Mohammad Omar
               and Aktar, Nelufa and Hossain, Riyadh and Hossain, Kabir},
  journal   = {BMC Cardiovascular Disorders},
  volume    = {24},
  pages     = {214},
  year      = {2024},
  publisher = {BioMed Central},
  doi       = {10.1186/s12872-024-03883-2},
  url       = {https://doi.org/10.1186/s12872-024-03883-2}
}
```

---

## ⚠️ Limitations

As acknowledged in the paper:
- **Cross-sectional design** — provides a snapshot in time; a longitudinal study tracking patients over time would improve predictive accuracy
- **Limited sample size** (n=651) — larger samples would improve model robustness
- Dataset was collected from three major cardiac hospitals, which may not fully represent the broader Bangladeshi population

---

## 🔮 Future Work

- Longitudinal study design to track CVD progression over time
- Expanding sample size and geographic coverage
- Incorporating deep learning models (e.g., MLP, LSTM) for comparison
- Developing a clinical decision support tool for real-world deployment
- Extending to multi-class CVD classification (heart failure, stroke, coronary artery disease)

---

## 📜 License

This work is published as **Open Access** under the **Creative Commons Attribution 4.0 International License (CC BY 4.0)**.  
© 2024 The Author(s). Published by BioMed Central.  
See: [http://creativecommons.org/licenses/by/4.0/](http://creativecommons.org/licenses/by/4.0/)

---

## 🙏 Acknowledgements

The authors thank all patients who participated in the study.  
This research was funded by the **National Science and Technology (NST) of the Bangladesh Government** under a Research and Development (R&D) fellowship.

**Ethics:** Approved by the Ethics Committee of Noakhali Science and Technology University (ref. no. NSTU/SCI/EC/2023/202). Informed consent was obtained from all participants.

**Data availability:** Available upon request to the corresponding author.

---

<p align="center">Made with ❤️ to improve cardiovascular healthcare in Bangladesh</p>
