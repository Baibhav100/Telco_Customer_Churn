# Telco Customer Churn Analysis & Prediction

## 🎯 The Core Problem
The telecommunications industry is highly competitive, and acquiring a new customer is significantly more expensive than retaining an existing one. The telco provider in this case study was experiencing an unacceptable rate of monthly customer attrition (27% churn rate). Without a data-driven understanding of *why* customers were leaving, the retention team was forced to use blanket marketing strategies rather than targeting the actual pain points.

The core objective of this project is to analyze customer data, uncover the primary demographic and service-based drivers of customer churn, visualize these insights via a PowerBI dashboard, and build predictive machine learning models to identify at-risk customers before they cancel their subscriptions.

## 💡 The Solution
This project tackles the churn problem through a comprehensive, multi-step approach:
1. **Exploratory Data Analysis (EDA):** Identifying data correlations through cross-tabulations and Python-based visualizations.
2. **Business Intelligence Dashboard (PowerBI):** Visualizing key metrics, identifying churn drivers, and providing actionable business recommendations.
3. **Predictive Modeling (Machine Learning):** Training, evaluating, and extracting feature insights via classification algorithms to predict future churn.

---

## 📊 Dashboard Insights & Business Recommendations

![PowerBI Dashboard](Customer_Churn_Analysis.png)

A comprehensive PowerBI dashboard was developed to visualize customer data and extract actionable insights.

### Key Performance Indicators (KPIs)
- **Total Customers:** 7.043K
- **Churned Customers:** 2K
- **Overall Churn Rate:** 27%
- **Average Monthly Charges:** ₹ 65
- **Average Tenure:** 32.37 Months

### Critical Insights & Actionable Steps

#### 1. Contract Type Impacts Churn
- **Insight:** Month-to-month contracts have a **42.71%** churn rate, compared to 11.27% for 1-year contracts and just 2.83% for 2-year contracts.
- **Action Step:** Offer targeted incentives (such as percentage discounts or free subscription months) to convert month-to-month customers into annual or biennial contracts.

#### 2. Tenure Group Vulnerability
- **Insight:** Customers in their first 12 months churn at **47.44%** — nearly 5x higher than loyal customers (48+ months) who churn at only 9.51%.
- **Action Step:** Focus 80% of the retention budget on first-year customers. Implement proactive welcome calls at week 1, month 3, and month 6. Offer a loyalty discount at month 12 to encourage conversion to an annual contract.

#### 3. Payment Method Preferences
- **Insight:** Customers using Electronic Checks have the highest churn rate. Conversely, credit card auto-pay users churn at only **15%**.
- **Action Step:** Promote auto-pay setups by offering a ₹5 monthly discount to customers who switch from manual/electronic checks to automated credit card payments.

#### 4. Key Influencers
- Customers lacking specific internet services (e.g., StreamingTV is 'No internet service', OnlineSecurity is 'No internet service') are 1.36x more likely to churn.

---

## 🤖 Machine Learning Architecture

To solve this binary classification problem (Churn vs. No Churn), two models were sequentially deployed to provide both a mathematical baseline and advanced non-linear predictive capabilities.

### 1. Logistic Regression (The Interpretability Baseline)
**Why we used it:** 
Logistic Regression is the gold standard for statistical interpretability. It allows us to view the exact positive and negative "weights" (coefficients) assigned to each customer behavior.
- **Pros:** Fast to train, highly explainable to business stakeholders.
- **Insights Extracted:** The model proved mathematically that variables like `Contract_Two year` strongly prevent churn (high negative weight), while `InternetService_Fiber Optic` and `PaymentMethod_Electronic check` actively drive churn (high positive weights).
- **Technical Note:** Because Logistic Regression utilizes mathematical gradient descent, the continuous features (`tenure`, `monthlycharges`, `totalcharges`) had to be mathematically standardized using `StandardScaler` to prevent convergence iteration limits.

### 2. Random Forest Classifier (The Advanced Ensemble)
**Why we used it:**
Random Forest is a robust, tree-based ensemble learning method. It creates a "forest" of multiple decision trees and aggregates their predictions, making it incredibly powerful for complex, real-world customer datasets.
- **Pros:** It easily handles non-linear relationships (e.g., when the combination of having Fiber Optic *and* streaming TV creates a unique churn risk). It is completely immune to varying data scales, entirely removing the need for `StandardScaler`.
- **Insights Extracted:** Utilizing the `feature_importances_` attribute, the Random Forest model generated a definitive, ranked list of the absolute most critical features dictating customer lifespan.

---

## 🛠️ Tech Stack & Dependencies
- **PowerBI** (Business Intelligence & Dashboarding)
- **Python 3.x**
- **Pandas & NumPy** (Data Manipulation)
- **Scikit-Learn** (Machine Learning & Preprocessing)
- **Seaborn & Matplotlib** (Data Visualization)
- **Jupyter Notebook** (IDE & Report Generation)

## 🚀 How to Run
1. Ensure all library dependencies are installed via `pip install pandas numpy scikit-learn matplotlib seaborn`.
2. Open `Telco_Customer_Churn.ipynb` in Jupyter Notebook or VS Code to view the data pipeline and machine learning models.
3. Open `Customer_Churn_Analysis.pbix` in PowerBI Desktop to interact with the dashboard.
4. Ensure the underlying dataset (`Teleco_Churn_Analysis.xlsx`) is in the same working directory.
