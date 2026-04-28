# Blood Pressure Data Analysis

## Project Overview

This project analyzes a blood pressure dataset collected from participants in the USA. The dataset contains:

* **Age**
* **Blood Pressure Reading 1 (bp1)**
* **Blood Pressure Reading 2 (bp2)**
* **Blood Pressure Reading 3 (bp3)**

The goal is to explore patterns in blood pressure measurements and understand how age may influence blood pressure.

---

## Objectives

This project answers the following questions:

1. Does blood pressure increase with age?
2. Which reading (**bp1**, **bp2**, or **bp3**) is generally highest?
3. How much variation exists between multiple readings?
4. Are there outliers (very high / very low blood pressure values)?
5. Can age predict blood pressure?

---

## Dataset

File used:

`blood-pressure-usa.csv`

Columns:

| Column | Description                   |
| ------ | ----------------------------- |
| age    | Age of participant            |
| bp1    | First blood pressure reading  |
| bp2    | Second blood pressure reading |
| bp3    | Third blood pressure reading  |

---

## Tools Used

* Python
* pandas
* NumPy
* Matplotlib
* scikit-learn
* GitHub

---

## Analysis Performed

### 1. Data Cleaning

* Checked missing values
* Checked duplicates
* Verified column data types
* Created average blood pressure column

### 2. Exploratory Data Analysis

* Summary statistics
* Histograms
* Boxplots
* Scatter plots
* Correlation analysis

### 3. Outlier Detection

Used IQR method to detect abnormal blood pressure values.

### 4. Predictive Modeling

Applied Linear Regression to examine whether age predicts blood pressure.

---

## Key Features

* Average blood pressure calculation
* Correlation between age and BP
* Outlier detection
* Variation analysis between readings
* Simple prediction model

---

## Installation

Clone repository:

```bash
git clone <your-repository-url>
```

Install dependencies:

```bash
pip install pandas numpy matplotlib scikit-learn
```

Run:

```bash
python analysis.py
```

---

## Project Structure

```text
blood-pressure-analysis/
│
├── blood-pressure-usa.csv
├── blood.ipynb
├── README.md

```

---

## Future Improvements

* Add larger dataset
* Include gender variable
* Include BMI variable
* Add advanced machine learning models
* Build dashboard visualization

---

## Author
Dimalsha Kinkini
