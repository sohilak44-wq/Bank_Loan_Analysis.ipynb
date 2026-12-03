# 🏦 Bank Loan Default & Credit Risk Analysis

## 📌 Project Overview
This project performs an end-to-end Exploratory Data Analysis (EDA) on a real-world bank loan dataset to uncover the key financial and demographic drivers behind loan defaults (`Charged Off`) and provide data-driven recommendations to reduce credit risk.

## 🛠️ Tools & Technologies
* **Language:** Python
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
* **Environment:** Google Colab

## 🧹 Data Cleaning & Preparation
Before analyzing, the raw dataset underwent thorough cleaning and preprocessing:
* **Duplicates & Empty Rows:** Removed 514 completely empty rows and 10,000+ duplicate records, resulting in **89,785 clean loan records**.
* **Anomaly Correction:** Fixed data entry errors in `Credit Score` (values > 850, such as `7510`, were divided by 10) and replaced placeholder values (`99,999,999`) in `Current Loan Amount` with `NaN`.
* **Missing Values:** Dropped `Months since last delinquent` (>53% missing). Imputed remaining numerical nulls using the **Median** and categorical nulls using the **Mode**.
* **Text Standardization:** Unified inconsistent category labels (`HaveMortgage` → `Home Mortgage`, `other` → `Other`).
* **Feature Engineering:** Created a **Debt-to-Income Ratio (`DTI %`)** metric (`Monthly Debt / Monthly Income * 100`) to measure borrowers' monthly repayment burden.

## 🔍 Key Business Insights
* **Loan Term Risk:** Although `Short Term` loans represent the majority of total volume, `Long Term` loans carry a significantly higher default rate (**~35%**) compared to `Short Term` loans (**~21%**).
* **Home Ownership:** Renters (`Rent`) exhibit the highest default rate at **27.99%**, followed by `Own Home` (**25.64%**), while `Home Mortgage` holders are the lowest-risk group (**22.73%**).
* **Debt-to-Income (DTI):** Defaulters carry a higher monthly debt burden, with an average DTI of **18.84%** (median `18.2%`) compared to **17.08%** (median `16.3%`) for fully paid loans.
* **Credit Score Alone Isn't Enough:** Defaulters have a lower average credit score (**713.89**) than non-defaulters (**721.99**), but many high-score borrowers still defaulted—showing that credit score must be evaluated alongside DTI, loan term, and housing status.

## 💡 Actionable Recommendations
1. **Tighten Long-Term Loan Underwriting:** Require stricter approval criteria, collateral, or higher minimum credit scores for `Long Term` loan applicants.
2. **Adopt Multi-Factor Risk Scoring:** Evaluate **DTI**, **Home Ownership**, and **Loan Term** alongside `Credit Score` instead of relying on credit score alone.
3. **Targeted Risk Controls for Renters:** Introduce tiered interest rates or lower maximum loan caps for high-DTI applicants who rent their homes.

## 📂 Repository Files
* `Bank_Loan_Analysis.ipynb`: Complete Python notebook containing data cleaning, feature engineering, statistical analysis, and visualizations.
