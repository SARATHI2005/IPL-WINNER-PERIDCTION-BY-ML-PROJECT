# 🏏 IPL Winner Prediction Using Machine Learning

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Machine%20Learning-FF6F00?style=for-the-badge" alt="Machine Learning"/>
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn"/>
  <img src="https://img.shields.io/badge/XGBoost-EC6B23?style=for-the-badge" alt="XGBoost"/>
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter Notebook"/>
</p>

<p align="center">
  <b>Predicting Indian Premier League (IPL) match winners using historical cricket data and machine learning algorithms.</b>
</p>

---

## 📌 Project Overview

The **IPL Winner Prediction** project applies machine learning techniques to historical Indian Premier League cricket match data to predict the winning team.

The project covers the complete machine learning workflow, including data understanding, data cleaning, feature engineering, exploratory data analysis (EDA), model training, hyperparameter tuning, and model evaluation.

Multiple classification algorithms are compared to identify the model with the strongest predictive performance.

### 🎯 Project Objectives

- Analyze historical IPL match data and identify important patterns.
- Clean missing values and standardize inconsistent data.
- Engineer additional features related to venues, pitches, and teams.
- Explore match outcomes, toss decisions, seasons, and venue patterns.
- Train and compare multiple machine learning classification models.
- Evaluate models using accuracy, precision, recall, F1-score, and confusion matrices.
- Select the best-performing model based on test-set performance.

## 📊 Dataset Overview

The project documentation describes an IPL dataset covering the **2008–2019 seasons**.

| Dataset Property | Details |
|---|---|
| Domain | Cricket / Sports Analytics |
| Initial rows | 756 |
| Reported columns | 18 |
| Prediction target | `winner` |
| Problem type | Multiclass classification |
| Data source | Historical IPL match data |

### Important Features

| Feature | Description |
|---|---|
| `Season` | IPL season in which the match was played |
| `City` | City hosting the match |
| `Date` | Match date |
| `team1`, `team2` | Competing teams |
| `toss_winner` | Team that won the toss |
| `toss_decision` | Decision to bat or bowl |
| `result` | Match result information |
| `dl_applied` | Indicates application of the Duckworth–Lewis method |
| `winner` | Winning team; prediction target |
| `win_by_runs` | Victory margin in runs |
| `win_by_wickets` | Victory margin in wickets |
| `player_of_match` | Player of the match |
| `venue` | Stadium hosting the match |
| `umpires` | Match officials |

*Note: The documentation reports 18 columns, but the listed column names do not account for all 18. Verify the actual dataset schema before finalizing the feature list.*

## 🧹 Data Cleaning and Feature Engineering

The dataset preparation workflow included:

- Identifying missing values with `df.isnull().sum()`.
- Standardizing inconsistent city names, such as Bengaluru and Bangalore.
- Removing unnecessary columns, including identifiers, date, and umpire details where appropriate.
- Filling missing categorical values with `Unknown` and numerical values with `0`.
- Extracting numerical season values and converting them to integers.
- Encoding categorical variables using Label Encoding.
- Standardizing numerical features for algorithms that benefit from scaling.

### Engineered Features

Additional features documented in the project include:

| Feature | Purpose |
|---|---|
| `home_venue` | Indicates whether a team is playing at its home ground |
| `venue_soil_type` | Represents the soil type associated with a venue |
| `pitch_nature` | Represents pitch characteristics, such as batting-friendly or spin-friendly |
| `weather_condition` | Represents match-day weather conditions |
| `team_category` | Classifies teams as batting-heavy or bowling-heavy |

These features were intended to provide additional context for model training. Their actual availability and values should be validated in the dataset.

## 📈 Exploratory Data Analysis

The exploratory analysis focused on:

- Match distribution across seasons, cities, and venues.
- Team winning patterns and match outcomes.
- Relationships between toss decisions and match results.
- The potential influence of home venues and pitch characteristics.
- Missing values, outliers, and data inconsistencies.
- Relationships between variables to support feature selection.

### Types of EDA

- **Univariate analysis:** Examining individual variables and their distributions.
- **Bivariate analysis:** Investigating relationships between two variables.
- **Multivariate analysis:** Studying relationships among multiple variables.

## ⚙️ Machine Learning Workflow

```mermaid
flowchart TD
    A[Historical IPL Match Dataset] --> B[Data Understanding]
    B --> C[Data Cleaning]
    C --> D[Feature Engineering]
    D --> E[Exploratory Data Analysis]
    E --> F[Categorical Encoding]
    F --> G[Feature Selection]
    G --> H[Stratified Train-Test Split]
    H --> I[Model Training]
    I --> J[Hyperparameter Tuning]
    J --> K[Model Evaluation]
    K --> L[Model Comparison]
    L --> M[Best Model: XGBoost]
```

### Model Development

The project used an **80:20 stratified train-test split** to maintain class representation across the training and testing datasets.

Stratified K-Fold cross-validation was used during model tuning to evaluate model performance across different data splits.

The classification algorithms evaluated were:

1. Logistic Regression
2. Support Vector Machine (SVM)
3. K-Nearest Neighbors (KNN)
4. Decision Tree
5. Random Forest
6. XGBoost

### Model Evaluation Metrics

- Accuracy
- Confusion matrix
- Precision
- Recall
- F1-score

## 🏆 Model Comparison

The following results are taken from the project documentation.

| Machine Learning Model | Training Accuracy | Test Accuracy |
|---|---:|---:|
| Logistic Regression | 42.00% | 37.50% |
| SVM | 98.80% | 73.60% |
| KNN | 100.00% | 55.90% |
| Decision Tree | 100.00% | 92.10% |
| Random Forest | 100.00% | 90.10% |
| **XGBoost** | **100.00%** | **94.00%** |

### 🥇 Best-Performing Model: XGBoost

XGBoost achieved the highest reported test accuracy of **94.00%**, making it the best-performing model among the six algorithms evaluated in this project.

Key observations:

- Logistic Regression showed relatively low training and test accuracy.
- KNN showed a substantial gap between training and test accuracy.
- Decision Tree and Random Forest achieved high test accuracy but also reported 100% training accuracy.
- XGBoost delivered the highest reported test accuracy in the comparison.

**Important:** The reported training accuracy of 100% for several models warrants additional validation for overfitting. The 94% test accuracy is a reported experimental result, not a guarantee of performance on future IPL matches.

## 💡 Key Learnings

This project demonstrates practical experience in:

- Preparing historical sports datasets for machine learning.
- Handling missing values and inconsistent categorical data.
- Performing feature engineering and exploratory analysis.
- Encoding categorical variables for classification.
- Applying stratified sampling and cross-validation.
- Comparing multiple classification algorithms.
- Evaluating models using multiple performance metrics.
- Selecting a model based on measured test-set performance.

## 🛠️ Technology Stack

| Technology | Application |
|---|---|
| Python | Data processing and model development |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Exploratory data analysis |
| Scikit-learn | Preprocessing, classification, model selection, and evaluation |
| XGBoost | Gradient-boosted classification |
| Jupyter Notebook | Interactive analysis and experimentation |

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/ParthasarathiAnalytics/IPL-WINNER-PERIDCTION-BY-ML-PROJECT.git
```

### 2. Navigate to the Project Directory

```bash
cd IPL-WINNER-PERIDCTION-BY-ML-PROJECT
```

### 3. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the project's notebook and follow the cells in sequence.

*Repository note: Confirm the actual notebook and dataset filenames in the repository before running the project. The commands above assume a Python/Jupyter-based workflow.*

## ⚠️ Important Modeling Consideration

For a genuine **pre-match winner prediction** system, the model must only use information available before the match begins.

Features such as `winner`, `win_by_runs`, `win_by_wickets`, `player_of_match`, and other post-match information must not be included as input features. Doing so can introduce target leakage and produce misleading accuracy.

The engineered pitch and weather features should also be based on information available before the match, rather than values inferred from the final outcome.

## 🔮 Future Improvements

- Build an interactive prediction interface using Streamlit.
- Add probability estimates for each competing team.
- Validate performance on later seasons not used during training.
- Compare results using precision, recall, F1-score, and per-team metrics.
- Investigate class imbalance and less frequently represented teams.
- Improve feature selection and hyperparameter tuning.
- Add data visualizations and model interpretability using SHAP.
- Develop a reproducible pipeline for data preprocessing and prediction.

## 👨‍💻 Author

**Parthasarathi A**

Data Analytics | Machine Learning | Python | SQL | Power BI

- **GitHub:** [ParthasarathiAnalytics](https://github.com/ParthasarathiAnalytics)
- **Portfolio:** [View My Portfolio](https://parthasarathi-analytics.vercel.app/)

---

<p align="center">
  <b>Turning historical cricket data into actionable insights with machine learning.</b>
</p>
