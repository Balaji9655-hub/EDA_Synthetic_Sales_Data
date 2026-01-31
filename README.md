# Exploratory Data Analysis of Synthetic Sales Data

## 📌 Project Overview
This project performs Exploratory Data Analysis (EDA) on a synthetic sales dataset created using Python.  
The dataset represents monthly sales data for a small retail chain across four regions over two years.

The objective is to practice:
- Data generation
- Data inspection and cleaning
- Descriptive statistical analysis
- Data visualization using Python libraries

---

## 📊 Dataset Description
The synthetic dataset contains **24 months × 4 regions (96 rows)** with the following columns:

| Column Name | Description |
|------------|------------|
| Month | Month of sales (YYYY-MM format) |
| Region | Sales region (North, South, East, West) |
| Units Sold | Number of units sold |
| Advertising Spend | Monthly advertising spend (₹) |

---

## 🛠️ Tools & Libraries Used
- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## 🔍 Analysis Performed
1. Generated synthetic sales data using NumPy
2. Loaded data into Pandas DataFrame
3. Performed data inspection:
   - Head of dataset
   - Data types
   - Missing value check
4. Calculated descriptive statistics (mean, median, std) for Units Sold by Region
5. Created visualizations:
   - Bar chart of total units sold per region
   - Scatter plot of advertising spend vs units sold

---

## 📈 Key Insights
- West and North regions recorded higher total sales
- Advertising spend shows a positive correlation with units sold
- Sales performance varies significantly across regions

---

## ▶️ How to Run
1. Open the notebook in **Google Colab** or **Jupyter Notebook**
2. Run all cells sequentially
3. Visualizations and outputs will be displayed inline

---

## 📂 File Details
- `EDA_Synthetic_Sales_Data.ipynb` → Main analysis notebook
- `requirements.txt` → Required Python libraries
- `README.md` → Project documentation

---

## 👤 Author
**Balaji D**
