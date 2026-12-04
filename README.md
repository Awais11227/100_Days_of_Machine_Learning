<div align="center">

# 100 Days of Machine Learning

**A hands-on journey from data handling to ensemble learning and clustering, with notes and code for every day.**

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)
![Progress](https://img.shields.io/badge/Progress-100%2F100-brightgreen)

</div>

---

## About This Repository

This repository documents my **100 Days of Machine Learning** challenge. Each `DayXX_*` folder contains a Jupyter notebook (and supporting files) where I learn one concept, understand the theory, and implement it in Python, often both with scikit-learn and from scratch.

The journey covers the full classical ML workflow:

- Data gathering and exploratory data analysis (EDA)
- Feature engineering and preprocessing
- Dimensionality reduction
- Regression and regularization
- Classification and evaluation metrics
- Ensemble learning (bagging, boosting, stacking)
- Imbalanced data handling
- Unsupervised learning (K-Means, hierarchical, DBSCAN)

## Table of Contents

- [Learning Roadmap](#learning-roadmap)
- [Day-by-Day Index](#day-by-day-index)
- [Projects](#projects)
- [Featured Project: Black Friday Sales](#featured-project-black-friday-sales-analysis--preprocessing)
- [Tech Stack](#tech-stack)
- [Key Takeaways](#key-takeaways)
- [How to Run](#how-to-run)
- [Connect](#connect)

## Learning Roadmap

| Phase | Days | Topics |
|---|---|---|
| 1. Data Gathering & EDA | 1-9 | CSV, JSON, SQL, APIs, scraping, univariate/bivariate analysis, profiling |
| 2. Feature Engineering | 10-33 | Scaling, encoding, pipelines, transformers, missing values, outliers, feature construction |
| 3. Dimensionality Reduction | 34-36 | Curse of dimensionality, PCA |
| 4. Regression | 37-52 | Linear/multiple/polynomial regression, gradient descent, Ridge, Lasso, ElasticNet |
| 5. Classification | 53-65 | Logistic regression, metrics, Naive Bayes, KNN, SVM, decision trees |
| 6. Ensemble Learning | 66-83 | Voting, bagging, random forest, AdaBoost, gradient boosting |
| 7. Imbalanced Data | 84-85 | Resampling techniques |
| 8. Unsupervised & Advanced | 86-100 | K-Means, hierarchical clustering, XGBoost, stacking, DBSCAN |

## Day-by-Day Index

### Phase 1: Data Gathering & EDA

Getting data from different sources and understanding it before modeling.

| Day | Topic | Folder |
|:---:|---|---|
| 1 | Intro: Logistic Regression | [`Day01_working with Logistic Regression`](Day01_working%20with%20Logistic%20Regression) |
| 2 | Working with CSV files | [`Day02_Working_with_csvfiles`](Day02_Working_with_csvfiles) |
| 3 | Working with JSON & SQL | [`Day03_Working with JSON & SQL`](Day03_Working%20with%20JSON%20%26%20SQL) |
| 4 | Fetching API data into DataFrames | [`Day04_API_todataframe`](Day04_API_todataframe) |
| 5 | Web scraping | [`Day05_Web_scraping`](Day05_Web_scraping) |
| 6 | Univariate analysis | [`Day06_Univariate_Analysis`](Day06_Univariate_Analysis) |
| 7 | Bivariate & multivariate analysis | [`Day07_Bivariate and Multivariate Analysis`](Day07_Bivariate%20and%20Multivariate%20Analysis) |
| 8 | Descriptive statistics | [`Day08_understanding_your_data_descriptive_stats`](Day08_understanding_your_data_descriptive_stats) |
| 9 | Pandas profiling | [`Day09_pandas_data_profiling`](Day09_pandas_data_profiling) |

### Phase 2: Feature Engineering & Preprocessing

Scaling, encoding, pipelines, missing values, outliers and feature construction.

| Day | Topic | Folder |
|:---:|---|---|
| 10 | Standardization / feature scaling | [`Day10_Standardization_Feature_scaling`](Day10_Standardization_Feature_scaling) |
| 11 | Normalization | [`Day11_Normalization`](Day11_Normalization) |
| 12 | Ordinal & label encoding | [`Day12_Ordinal & Label Encoding`](Day12_Ordinal%20%26%20Label%20Encoding) |
| 13 | One-hot encoding | [`Day13_One_Hot_Encoder`](Day13_One_Hot_Encoder) |
| 14 | Column Transformer | [`Day14_Column_Transformer`](Day14_Column_Transformer) |
| 15 | Scikit-learn pipelines | [`Day15_pipeline`](Day15_pipeline) |
| 16 | Project: Black Friday sales | [`Day16_Black_Friday_Sales_Prediction`](Day16_Black_Friday_Sales_Prediction) |
| 17 | Function Transformer | [`Day17_Function_Transformer`](Day17_Function_Transformer) |
| 18 | Power Transformer | [`Day18_Power_Transformer`](Day18_Power_Transformer) |
| 19 | Binning / discretization | [`Day19_Bining`](Day19_Bining) |
| 20 | Handling missing values | [`Day20_Handlemissing_variables`](Day20_Handlemissing_variables) |
| 21 | Complete Case Analysis | [`Day21_CCA`](Day21_CCA) |
| 22 | Mean / median imputation | [`Day22_mean_median_imputation`](Day22_mean_median_imputation) |
| 23 | Random imputation | [`Day23_Random_imputor`](Day23_Random_imputor) |
| 24 | Missing indicator | [`Day24_Missing_Indicator`](Day24_Missing_Indicator) |
| 25 | Project: Churn prediction | [`Day25_Churn_Prediction_ML_project`](Day25_Churn_Prediction_ML_project) |
| 26 | Automatically selecting an imputer | [`Day26_Automatically_select_Imputor`](Day26_Automatically_select_Imputor) |
| 27 | KNN imputer | [`Day27_KNN_Imputor`](Day27_KNN_Imputor) |
| 28 | Iterative imputer | [`Day28_Iterative_Imputor`](Day28_Iterative_Imputor) |
| 29 | Outlier detection | [`Day29_Outlier_Detection`](Day29_Outlier_Detection) |
| 30 | Outliers with Z-score | [`Day30_Outlier_removal_using_Zscore`](Day30_Outlier_removal_using_Zscore) |
| 31 | Outliers with IQR | [`Day31_Outlier_using_iqrmethod`](Day31_Outlier_using_iqrmethod) |
| 32 | Outliers with percentiles | [`Day32_outlier_detection_using_percentiles`](Day32_outlier_detection_using_percentiles) |
| 33 | Feature construction & splitting | [`Day33_feature_construction_and_feature_splitting`](Day33_feature_construction_and_feature_splitting) |

### Phase 3: Dimensionality Reduction

| Day | Topic | Folder |
|:---:|---|---|
| 34 | Curse of dimensionality | [`Day34_Curse_of_Dimensionality`](Day34_Curse_of_Dimensionality) |
| 35 | PCA (Part 1) | [`Day35_PCA_Part(I)`](Day35_PCA_Part%28I%29) |
| 36 | PCA (Part 2) | [`Day36_PCA_part(II)`](Day36_PCA_part%28II%29) |

### Phase 4: Regression

From simple linear regression to regularization.

| Day | Topic | Folder |
|:---:|---|---|
| 37 | Simple linear regression | [`Day37_Simple_Linear_regression_part(I)`](Day37_Simple_Linear_regression_part%28I%29) |
| 38 | MAE, MSE, RMSE, R², Adjusted R² | [`Day38_MAE_MSE_RME_Rsquare_AdjR^2`](Day38_MAE_MSE_RME_Rsquare_AdjR%5E2) |
| 39 | Multiple linear regression | [`Day39_multiple_Lregression`](Day39_multiple_Lregression) |
| 40 | Assumptions of linear regression | [`Day40_Assumptions_of_linear_Regression`](Day40_Assumptions_of_linear_Regression) |
| 41 | Gradient descent | [`Day41_Gradient Descent`](Day41_Gradient%20Descent) |
| 42 | Gradient descent animation | [`Day42_GD_Animation`](Day42_GD_Animation) |
| 43 | Batch gradient descent | [`Day43_Batch_gradient_descent`](Day43_Batch_gradient_descent) |
| 44 | Stochastic gradient descent | [`Day44_Stochastic_gradient_descent`](Day44_Stochastic_gradient_descent) |
| 45 | Mini-batch gradient descent | [`Day45_Minibatch_GD`](Day45_Minibatch_GD) |
| 46 | Polynomial regression | [`Day46_Polynomial_Regression`](Day46_Polynomial_Regression) |
| 47 | Overfitting & underfitting | [`Day47_ Overfitting_and_Underfitting`](Day47_%20Overfitting_and_Underfitting) |
| 48 | Ridge regression | [`Day48_Ridge_Regression`](Day48_Ridge_Regression) |
| 49 | Ridge: key understandings | [`Day49_Ridge_regression_key_understandings`](Day49_Ridge_regression_key_understandings) |
| 50 | Lasso regression (1) | [`Day50_Lasso_Regression_(1)`](Day50_Lasso_Regression_%281%29) |
| 51 | Lasso regression (2) | [`Day51_Lasso_Regression_(2)`](Day51_Lasso_Regression_%282%29) |
| 52 | ElasticNet regression | [`Day52_Elasticnet_Regression(3)`](Day52_Elasticnet_Regression%283%29) |

### Phase 5: Classification & Evaluation

Logistic regression, metrics and core classifiers.

| Day | Topic | Folder |
|:---:|---|---|
| 53 | Logistic regression: perceptron trick | [`Day53_Logisticregression_Perceptron_Trick`](Day53_Logisticregression_Perceptron_Trick) |
| 54 | Perceptron with sigmoid | [`Day54_LR_perceptron_using_sigmoid`](Day54_LR_perceptron_using_sigmoid) |
| 55 | Accuracy & confusion matrix | [`Day55_Accuracy_and_Confusion_Matrix`](Day55_Accuracy_and_Confusion_Matrix) |
| 56 | Precision, recall, F1 | [`Day56_Precision_Recall_F1score`](Day56_Precision_Recall_F1score) |
| 57 | ROC & AUC | [`Day57_ROC_AUC_Curve`](Day57_ROC_AUC_Curve) |
| 58 | Multinomial logistic regression | [`Day58_Multinomial_Logistic_Regression`](Day58_Multinomial_Logistic_Regression) |
| 59 | Polynomial logistic regression | [`Day59_polynomial-logistic-regression`](Day59_polynomial-logistic-regression) |
| 60 | Streamlit visualization | [`Day60_Streamviz`](Day60_Streamviz) |
| 61 | Naive Bayes | [`Day61_Naive_Bayes`](Day61_Naive_Bayes) |
| 62 | K-Nearest Neighbors | [`Day62_KNN`](Day62_KNN) |
| 63 | Support Vector Machines | [`Day63_SVM`](Day63_SVM) |
| 64 | Decision trees | [`Day64_Decision_Tree`](Day64_Decision_Tree) |
| 65 | Decision tree visualization (dtreeviz) | [`Day65_dtreeviz_DT`](Day65_dtreeviz_DT) |

### Phase 6: Ensemble Learning

Voting, bagging, random forests, boosting, stacking.

| Day | Topic | Folder |
|:---:|---|---|
| 66 | Ensemble learning intro | [`Day66_Ensemble_Learning`](Day66_Ensemble_Learning) |
| 67 | Voting ensemble: classification | [`Day67_Voting_Ensemble_Clasification`](Day67_Voting_Ensemble_Clasification) |
| 68 | Voting ensemble: regression | [`Day68_Voting_Ensemble_Regression`](Day68_Voting_Ensemble_Regression) |
| 69 | Bagging | [`Day69_Bagging`](Day69_Bagging) |
| 70 | Bagging classifier | [`Day70_Bagging_Classifier`](Day70_Bagging_Classifier) |
| 71 | Project: Movie recommendation app | [`Day71_Movie_Recommendation_App`](Day71_Movie_Recommendation_App) |
| 72 | Bagging regression | [`Day72_Bagging_Regression`](Day72_Bagging_Regression) |
| 73 | Random forest | [`Day73_Random_forest`](Day73_Random_forest) |
| 74 | Bias-variance in random forest | [`Day74_Bias_Variance_inrandom_Forest`](Day74_Bias_Variance_inrandom_Forest) |
| 75 | Hyperparameter tuning (random forest) | [`Day75_Hyperparameter_Tuning_Random_Forest`](Day75_Hyperparameter_Tuning_Random_Forest) |
| 76 | OOB score | [`Day76_OOB_Score`](Day76_OOB_Score) |
| 77 | AdaBoost classifier | [`Day77_Adaboost_Classifier`](Day77_Adaboost_Classifier) |
| 78 | AdaBoost from scratch | [`Day78_AdaBoost_Algorithm_Code`](Day78_AdaBoost_Algorithm_Code) |
| 79 | AdaBoost hyperparameters | [`Day79_AdaBoost_Hyperparameters`](Day79_AdaBoost_Hyperparameters) |
| 80 | Bagging vs boosting | [`Day80_Bagging_vs_Boosting`](Day80_Bagging_vs_Boosting) |
| 81 | Gradient boosting | [`Day81_Gradient_Boosting`](Day81_Gradient_Boosting/Day81_Gradient_Boosting) |
| 82 | Gradient boosting: regression | [`Day82_Gradient_Boosting_Regression`](Day82_Gradient_Boosting_Regression) |
| 83 | Gradient boosting: classification | [`Day83_Gradient_Boosting_for_Classification`](Day83_Gradient_Boosting_for_Classification) |

### Phase 7: Imbalanced Data

| Day | Topic | Folder |
|:---:|---|---|
| 84 | Imbalanced data: concepts | [`Day84_Imbalanced_Data`](Day84_Imbalanced_Data) |
| 85 | Imbalanced data: code (SMOTE etc.) | [`Day85_Imbalanced_Data_Code`](Day85_Imbalanced_Data_Code) |

### Phase 8: Unsupervised Learning & Advanced Boosting

Clustering and XGBoost.

| Day | Topic | Folder |
|:---:|---|---|
| 86 | K-Means clustering | [`Day86_Kmeans_Clustering`](Day86_Kmeans_Clustering) |
| 87-89 | Unsupervised learning / K-Means clustering (theory) | _coming soon_ |
| 90 | K-Means code | [`Day90_K-Means_Clustering_Code`](Day90_K-Means_Clustering_Code) |
| 91 | K-Means from scratch | [`Day91_K-means_sctrach_code`](Day91_K-means_sctrach_code) |
| 92 | Hierarchical clustering | [`Day92_Hierarchical_Clustering`](Day92_Hierarchical_Clustering) |
| 93 | XGBoost complete notes | [`Day93_XGBoost_Complete_Notes`](Day93_XGBoost_Complete_Notes) |
| 94 | XGBoost regression | [`Day94_XGBoost_Regression`](Day94_XGBoost_Regression) |
| 95 | Stacking & blending | [`Day95_Stacking_and_Blending_Ensembles`](Day95_Stacking_and_Blending_Ensembles) |
| 96 | Why K-Means fails | [`Day96_Why_K-Means_Fails`](Day96_Why_K-Means_Fails) |
| 97 | DBSCAN | [`Day97_DBSCAN`](Day97_DBSCAN) |
| 98 | DBSCAN: advantages & limitations | [`Day98_DBSCAN_Advantages_Limitations`](Day98_DBSCAN_Advantages_Limitations) |
| 99 | DBSCAN implementation | [`Day99_DBSCAN_Implementation_Code`](Day99_DBSCAN_Implementation_Code) |
| 100 | Final day: wrap-up / capstone (add your topic here) | _coming soon_ |

## Projects

| Project | Day | Description |
|---|:---:|---|
| Black Friday Sales Prediction | 16 | EDA, preprocessing and feature engineering on 500k+ retail records |
| Churn Prediction | 25 | End-to-end ML project predicting customer churn |
| Movie Recommendation App | 71 | Recommendation app built on top of ML concepts |
| Streamlit Visualization | 60 | Interactive visualization of classification models |

## Featured Project: Black Friday Sales Analysis & Preprocessing

**Goal:** Clean, transform and prepare Black Friday transaction data for predicting `Purchase` amounts.

- **Dataset:** 500,000+ records, 12 columns (`User_ID`, `Product_ID`, `Gender`, `Age`, `Occupation`, `City_Category`, `Stay_In_Current_City_Years`, `Marital_Status`, `Product_Category_1/2/3`, `Purchase`)
- **EDA:** shape and dtypes, missing values (heatmaps), duplicates, target distribution (skewness, kurtosis, boxplots)
- **Insights:** male customers contribute a larger share of purchases; ages 26-35 are the most active; spending varies by occupation and city category
- **Preprocessing:** filled missing values in `Product_Category_2/3`, dropped `User_ID` and `Product_ID`, treated outliers with IQR capping
- **Feature engineering:** label encoding (`Gender`), ordinal mapping (`Age`), one-hot encoding (`City_Category`), numeric conversion of `Stay_In_Current_City_Years`
- **Scaling:** `StandardScaler` on numerical features
- **Next step:** apply regression models to predict purchase amount

## Tech Stack

- **Language:** Python
- **Data:** NumPy, Pandas
- **Visualization:** Matplotlib, Seaborn, dtreeviz, Streamlit
- **Machine Learning:** Scikit-learn, XGBoost
- **Environment:** Jupyter Notebook

## Key Takeaways

- Good preprocessing (missing values, outliers, encoding, scaling) matters as much as the model.
- Understanding the math (gradient descent, regularization, bias-variance) makes tuning far easier.
- Ensembles (bagging, boosting, stacking) usually beat single models, but need careful hyperparameter tuning.
- Accuracy alone is misleading on imbalanced data; use precision, recall, F1 and ROC-AUC.
- K-Means has clear limits (cluster shape, outliers); DBSCAN handles those cases better.

## How to Run

```bash
# 1. Clone the repository
git clone https://github.com/Awais11227/100_Days_of_Machine_Learning.git
cd 100_Days_of_Machine_Learning

# 2. (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install numpy pandas matplotlib seaborn scikit-learn xgboost jupyter streamlit

# 4. Launch Jupyter and open any Day folder
jupyter notebook
```

## What's Next

- Deep learning fundamentals (neural networks, CNNs, RNNs)
- NLP and computer vision projects
- Model deployment (Streamlit, FastAPI, Docker)
- Kaggle competitions and an end-to-end portfolio project

## Connect

- GitHub: [@Awais11227](https://github.com/Awais11227)
- LinkedIn: [https://www.linkedin.com/in/awaismanzoor11227?utm_source=share_via&utm_content=profile&utm_medium=member_android]
- Email: [awaismanzor125@gmail.com]

If this repository helped you, please give it a star.

<div align="center">

**100 days done. Keep learning, keep building.**

</div>
