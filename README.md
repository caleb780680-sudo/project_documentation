# 📊 Customer Churn Prediction Analysis

## 📌 Project Overview

Customer Churn Prediction Analysis is a Data Analytics project focused on understanding customer behavior, identifying churn patterns, and predicting potential customer cancellations.

The project analyzes customer demographic and usage data to identify the factors influencing customer churn and help businesses develop effective customer retention strategies.

## 🎯 Project Objective

- Analyze customer demographic and usage information.
- Monitor customer churn rates and patterns.
- Identify factors influencing customer cancellations.
- Perform data cleaning and transformation.
- Explore relationships between customer features.
- Identify at-risk customers and support retention strategies.

## 📂 Dataset Information

- **Dataset Name:** Churn Prediction Dataset
- **Dataset Source:** Hugging Face
- **Dataset Identifier:** `scikit-learn/churn-prediction`
- **Target Variable:** Churn
- **Project Type:** Data Analytics

## 🛠️ Tools & Technologies

- Python
- Pandas
- Data Cleaning
- Data Transformation
- Exploratory Data Analysis (EDA)
- Statistical Analysis
- Data Visualization
- Correlation Analysis

## 🧹 Data Cleaning & Preprocessing

The following data cleaning techniques were performed:

1. **Duplicate Removal**
   - Identified duplicate records using `df.duplicated().sum()`.
   - Removed duplicate rows using `df.drop_duplicates()`.

2. **Missing Value Handling**
   - Identified missing values using `df.isnull().sum()`.
   - Filled numerical missing values using the median.
   - Filled categorical missing values using the mode.

3. **Data Transformation**
   - Applied label encoding to categorical variables.
   - Converted data types into suitable machine-readable formats.

4. **Feature Engineering**

   Created additional calculated columns:

   - `Total_Estimated_Charges`: Calculated by multiplying customer tenure by MonthlyCharges.
   - `Tenure_Group`: Categorized customers into Short-Term, Medium-Term, and Long-Term groups.

## 📈 Exploratory Data Analysis (EDA)

Performed three major types of analysis:

### 1. Univariate Analysis

- Analyzed the distribution of the target variable (Churn).
- Compared customers who stayed with those who churned.
- Identified the class distribution of customer churn.

### 2. Bivariate Analysis

- Created a correlation heatmap.
- Analyzed relationships between numerical and encoded categorical variables.
- Identified positive and negative correlations between features.

### 3. Multivariate Analysis

- Created a pairplot using the initial core dataset features (`df.iloc[:, :4]`).
- Examined relationships between multiple variables.
- Identified patterns and potential differences between customer segments.

## 📊 Data Visualization

The following visualizations were created:

- Churn Distribution Chart
- Correlation Heatmap
- Multivariate Pairplot

These visualizations help understand customer behavior, feature relationships, and churn distribution.

## 💡 Key Insights

- The majority of customers did not churn, while a smaller segment discontinued their services.
- Customer usage behavior plays an important role in understanding churn patterns.
- Customer tenure is an important factor in churn analysis.
- Monthly charges contribute to identifying customers with higher churn probabilities.
- Correlation analysis helps identify relationships between customer features.

## 🏁 Conclusion

The Customer Churn Prediction Analysis project provides valuable insights into customer behavior and churn patterns.

Through data cleaning, preprocessing, feature engineering, statistical analysis, and visualization, the project identifies customer characteristics associated with higher churn probabilities.

These findings can help businesses identify at-risk customers and develop targeted customer retention strategies to improve customer satisfaction and reduce cancellations.

## 👨‍💻 Author

**Data Analytics Certification – Entri Elevate**

**Project:** Customer Churn Prediction Analysis

**Date:** November 2026

---

⭐ If you find this project useful, feel free to star this repository!
