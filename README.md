# 🏥 Hospital Stay Prediction

## 📌 Project Overview
A machine learning project to predict the length of hospital 
stay for patients across 11 duration categories. Helps hospitals 
plan resources, allocate beds efficiently, and improve patient 
care quality through data-driven admission planning.

## 🎯 Problem Statement
- Predict hospital stay duration across 11 categories (0-10 days to 100+ days)
- Multi-class classification problem — 11 target classes
- Handle class imbalance across rare stay categories
- Identify key factors driving longer hospital stays

## 📊 Dataset
- Source: Healthcare Analytics Dataset
- 318,438 patient records
- 18 features including hospital, ward, admission and patient info
- Target: Stay duration in 11 categories

## 🔧 Tech Stack
- **Language:** Python 3
- **Libraries:** Pandas, NumPy, Scikit-learn, XGBoost,
  LightGBM, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook

## 📁 Project Structure

Hospital-Stay-Prediction/
│
├── data/
│   └── HealthCareAnalytics.csv
├── notebooks/
│   └── hospital_stay_pred.ipynb
├── README.md
└── .gitignore

## 🔄 Project Workflow

### Phase 1 — Data Loading & Understanding
- Loaded 318,438 patient records with 18 features
- Identified 11-class target variable
- Found and fixed Excel auto-conversion bug
  ('11-20' corrupted to 'Nov-20' in Stay and Age columns)

### Phase 2 — Exploratory Data Analysis
- Stay distribution — 21-30 days most common (27.5%)
- Extreme severity patients stay significantly longer
- Trauma admissions have longest average stay
- Patients aged 81-90 stay 45% longer than younger patients
- Visitors_with_Patient showed strongest correlation (0.54)
  with stay duration among numerical features

### Phase 3 — Data Preprocessing
- Dropped ID columns (case_id, patientid)
- Median imputation for numerical missing values
- Mode imputation for categorical missing values
- Label encoded 8 categorical columns

### Phase 4 — Modelling & Hyperparameter Tuning
- Trained 5 models and compared performance
- XGBoost and Gradient Boosting tuned with RandomizedSearchCV
- No SMOTE used — class_weight='balanced' handles imbalance
  for multi-class problems more effectively

## 📈 Model Results

| Model | Accuracy | Weighted F1 |
|-------|----------|-------------|
| Logistic Regression | 0.2289 | 0.2487 |
| Random Forest | 0.3358 | 0.3359 |
| LightGBM | 0.4246 | 0.3890 |
| Gradient Boosting (tuned) | 0.4240 | 0.3896 |
| **XGBoost (tuned)** | **0.4256** | **0.3919** ✅ |

**Note:** 11-class problem — random baseline = 9.09% accuracy.
Our model achieves **4.7x better than random baseline**.

## 🔍 Top Stay Duration Predictors
1. **Visitors_with_Patient (29.2%)** — More visitors signals longer stay
2. **Ward_Type (21.8%)** — Ward assignment strongly predicts duration
3. **Type_of_Admission (8.2%)** — Trauma patients stay longest
4. **Bed_Grade (4.9%)** — Higher grade beds for complex cases
5. **Severity_of_Illness (3.9%)** — Extreme severity = longer stay

## 💡 Business Recommendations
1. Track visitor patterns as early signal of extended stays
2. Use model at admission for ward assignment planning
3. Maintain dedicated resources for trauma admissions
4. Initiate discharge planning from day 1 for extreme cases
5. Prepare dedicated geriatric resources for elderly patients

## 🚀 How to Run
1. Clone the repository

git clone <your-repo-url>

2. Install dependencies

pip install pandas numpy scikit-learn xgboost
lightgbm matplotlib seaborn

3. Place CSV in the `data/` folder

4. Open and run `notebooks/hospital_stay_pred.ipynb`

## 👤 Author
**Sanchit Kumar Mahto**