
# Retail Store Sales Data Analysis

## Project Overview
This project focuses on exploring and analysing a Retail Store Sales dataset using Python. It examines the dataset structure, identifies missing values, performs statistical analysis, and compares different missing value imputation techniques.

## Dataset Description
The dataset contains retail transaction records with the following information:

- Transaction ID
- Customer ID
- Category
- Item
- Price Per Unit
- Quantity
- Total Spent
- Payment Method
- Location
- Transaction Date
- Discount Applied

**Dataset Size:** 12,575 records and 11 columns.

## Objectives
- Understand the structure and characteristics of the dataset.
- Identify and analyse missing values.
- Calculate descriptive statistics such as mean and median.
- Introduce missing values into the Total Spent column for experimentation.
- Apply Mean Imputation and Median Imputation.
- Compare the results of both imputation techniques.
- Visualise data distributions and statistical comparisons.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

## Analysis Performed

### 1. Data Exploration
- Displayed initial records.
- Examined dataset dimensions and data types.
- Identified missing values in different columns.

### 2. Statistical Analysis
- Calculated mean and median values.
- Examined numerical variables.
- Analysed the distribution of total spending.

### 3. Missing Value Generation
- Created a modified copy of the original dataset.
- Introduced 25% additional missing values in the Total Spent column.
- Compared the original and modified datasets.

### 4. Missing Value Imputation
Applied two statistical techniques:

- **Mean Imputation:** Replaced missing Total Spent values with the mean.
- **Median Imputation:** Replaced missing Total Spent values with the median.

### 5. Data Visualisation
- Histogram of Total Spent.
- Category distribution bar chart.
- Comparison of mean Total Spent before and after modification.

## Project Outcome
The project demonstrates how missing values affect dataset completeness and how statistical imputation techniques can be used to handle missing numerical data.

It also compares mean and median imputation as approaches to filling missing values in retail transaction data.

## How to Run
1. Download or clone this repository.
2. Open the Jupyter Notebook in Google Colab or Jupyter Notebook.
3. Upload the `retail_store_sales.csv` dataset.
4. Execute the notebook cells sequentially.

---
**Project Type:** Big Data Analytics / Data Analysis

**Language:** Python
