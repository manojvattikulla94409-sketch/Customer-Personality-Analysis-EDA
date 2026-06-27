# Customer Personality Analysis using Exploratory Data Analysis (EDA)

## Project Overview

Customer Personality Analysis is an Exploratory Data Analysis (EDA) project that examines customer demographics, purchasing behavior, and marketing campaign responses. The objective is to uncover meaningful business insights by analyzing customer spending patterns, identifying trends, and preparing the dataset for future machine learning applications.

The project follows a structured EDA workflow, including data understanding, data cleaning, outlier analysis, visualization, feature engineering, and categorical encoding. It was developed using Python in Google Colab with popular data analysis and visualization libraries.

---

## Objectives

* Understand the structure and characteristics of the dataset.
* Identify and handle missing values and duplicate records.
* Detect and treat outliers using statistical techniques.
* Analyze customer spending behavior across different product categories.
* Visualize relationships between demographic and purchasing variables.
* Generate meaningful business insights from the data.
* Create new features to improve future predictive modeling.
* Prepare the dataset for machine learning applications.

---

## Dataset Information

The project uses the **Customer Personality Analysis** dataset, which contains information about customer demographics, purchase history, website interactions, and responses to marketing campaigns.

### Dataset Features

The dataset includes information such as:

* Customer demographics
* Annual household income
* Education level
* Marital status
* Number of children and teenagers in the household
* Spending across multiple product categories
* Number of purchases through different sales channels
* Website visits
* Previous marketing campaign responses
* Customer complaints
* Latest campaign response

The dataset contains both numerical and categorical variables, making it suitable for comprehensive exploratory data analysis.

---

## Technologies Used

* Python
* Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## Project Workflow

### Phase 1: Dataset Understanding

* Imported the required libraries.
* Loaded the Customer Personality Analysis dataset.
* Explored the dataset structure using `head()`, `shape()`, and `info()`.
* Identified numerical and categorical features.
* Examined missing values and data types.

---

### Phase 2: Data Cleaning

* Checked for missing values.
* Replaced missing values in the **Income** column using median imputation.
* Verified duplicate records.
* Removed duplicate entries from the dataset.
* Validated the cleaned dataset before analysis.

---

### Phase 3: Outlier Analysis

* Selected important numerical variables.
* Identified outliers using boxplots.
* Detected extreme values using the Interquartile Range (IQR) method.
* Applied capping (Winsorization) to reduce the impact of outliers.
* Verified the results using updated boxplots.

---

### Phase 4: Data Visualization

Several visualizations were created to understand customer behavior and relationships between variables.

The visualizations include:

* Correlation Heatmap
* Income vs Wine Spending
* Income vs Meat Product Spending
* Product Category Comparison
* Purchase Channel Comparison
* Campaign Acceptance Analysis
* Customer Response Distribution

These visualizations helped identify customer purchasing trends, preferred buying channels, and the effectiveness of marketing campaigns.

---

### Phase 5: Feature Engineering and Encoding

To enrich the dataset, several new features were created:

* **Total Spending** – Sum of customer spending across all product categories.
* **Age** – Calculated using the customer's birth year.
* **Family Size** – Derived from the number of children and teenagers in the household.

Categorical variables were then transformed into numerical format using:

* Label Encoding
* One-Hot Encoding

These transformations make the dataset suitable for future machine learning models.

---

## Key Insights

* Customers with higher annual income generally spend more on products.
* Wine and meat products account for a significant portion of total customer spending.
* Spending behavior differs across product categories, indicating varying customer preferences.
* Customers use multiple purchase channels, including web, store, and catalog purchases.
* Marketing campaign acceptance varies, suggesting opportunities to improve campaign targeting.
* Missing values and outliers were successfully handled, improving overall data quality.
* Feature engineering introduced meaningful variables such as **Total Spending**, **Age**, and **Family Size**, providing additional analytical value.
* The cleaned and transformed dataset is well-prepared for customer segmentation and predictive machine learning tasks.
