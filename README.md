# Digital Addiction Analyzer

## Overview
The **Digital Addiction Analyzer** is a machine learning project aimed at analyzing screen-time and app usage patterns to identify high-risk digital behavior. By combining behavioral segmentation and predictive modeling, the project provides actionable recommendations to mitigate excessive digital usage and improve digital wellness.

---

## Objectives
- Analyze patterns in user screen-time and app usage.  
- Engineer features to quantify digital addiction risk.  
- Cluster users into behavioral types based on usage behavior.  
- Predict high-risk users using machine learning.  
- Provide actionable, personalized recommendations.

---

## Dataset

**Structure:** 700 rows × 11 columns

**Columns:**

- `User_ID` – Unique identifier for each user
- `Device_Model` – Smartphone or tablet model
- `Operating_System` – Device OS
- `App_Usage_Time` – Total app usage time (minutes)
- `Screen_On_Time` – Total screen-on time (hours)
- `Battery_Drain` – Battery consumed during active usage
- `Number_of_Apps_Installed` – Number of installed apps
- `Data_Usage` – Data consumed by apps (MB)
- `Age` – User age
- `Gender` – User gender
- `User_Behavior_Class` – Labeled user behavior class

**Note:** The `TotalScreenTime` column is **not used in predictive modeling** to prevent data leakage, as it directly defines high-risk users.

---

## Methodology

### 1. Data Understanding and Cleaning
The initial step involved exploring the dataset, understanding variable types, handling missing values, and ensuring data consistency. This step provided a clear foundation for subsequent analysis.

### 2. Exploratory Data Analysis (EDA)
Statistical summaries and visualizations were used to examine user behavior, including distributions of app usage and screen-on time. Relationships between variables, such as app usage versus screen-on time and usage patterns by behavior class, were investigated to identify trends and anomalies.

### 3. Feature Engineering
New features were created to capture digital addiction intensity and efficiency, including:  
- Average app usage per app  
- Data usage per app  
- Battery drain per hour  
- App usage intensity relative to screen-on time  
- Data usage intensity per minute of screen-on time  
- Battery efficiency  

Additionally, a **high-risk target variable** was defined using the top 25% of total screen time.

### 4. Clustering Users (Behavioral Segmentation)
Users were segmented into clusters based on engineered features to identify distinct behavioral types. Clustering highlighted high-risk groups with excessive screen-time and app usage patterns, facilitating targeted insights and interventions.

### 5. Predictive Modeling
Machine learning models, including Logistic Regression and Random Forest, were trained to predict high-risk users based on behavioral features. The Random Forest model achieved the best performance with **ROC-AUC of 0.90** and **accuracy of 85%**, identifying key predictors such as average app usage, data usage per app, and data usage intensity.

### 6. Recommendations and Insights
Based on model predictions, personalized recommendations were generated for users, advising high-risk individuals to reduce screen time and moderate app usage. Key insights included identification of the most critical behavioral features and the segmentation of users into three distinct clusters, with one cluster representing high-risk behavior.

---

## Key Insights
- Users in the top 25% of screen-time are flagged as high-risk.  
- Behavioral clustering identified 3 user groups, with one high-risk cluster.  
- Random Forest was the most effective predictive model.  
- Most important features: AvgAppUsage, DataPerApp, DataUsageIntensity.  
- Personalized recommendations support users in managing digital overuse.

---

## Conclusion
The **Digital Addiction Analyzer** successfully identifies high-risk users and provides actionable, personalized recommendations. The project demonstrates the potential of combining behavioral analytics with machine learning to improve digital wellness and guide interventions for excessive digital usage.
