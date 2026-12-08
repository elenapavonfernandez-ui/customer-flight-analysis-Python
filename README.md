# ✈️ Airline Loyalty Program Analysis

This project analyzes the behavior and profile of the customers in an airline's loyalty program. By studying flight activity and demographic data, the goal is to understand customers better so the airline can improve the program and focus its strategic efforts more precisely.

## 📌 Contents

- Project overview
- Data
- Analysis goals
- Tech stack
- Repository structure
- How to run it
- Project tasks
- Walkthrough
- Author

## 📝 Project overview

Module 3 project of the Adalab Data Analytics Bootcamp: exploratory analysis, cleaning and visualization of data from an airline loyalty program.

It covers loading, merging, cleaning and analyzing two datasets:

- Flight activity and points earned/redeemed.
- Customer demographics and loyalty membership.

## 📂 Data

Two CSV files:

1️⃣ **Customer Flight Activity.csv**: monthly flight activity per customer.

2️⃣ **Customer Loyalty History.csv**: demographic and membership data.

## 🎯 Analysis goals

- Understand the airline's customers to steer the loyalty program strategically.
- Identify patterns in flight activity and points usage.
- Explore differences between demographic profiles, education levels, salaries and card types.
- Spot opportunities to improve the loyalty program.

## 🛠️ Tech stack

**Libraries**
- pandas
- numpy
- seaborn
- matplotlib

**Environment**
- VS Code
- Jupyter Notebook
- Git / GitHub

## 📁 Repository structure

```
├── data/
│   ├── Customer Flight Activity.csv
│   ├── Customer Loyalty History.csv
│   └── df_clientes_vuelos_visualizacion.csv   # Clean, merged dataset
├── notebooks/
│   ├── 01_exploracion.ipynb      # EDA and cleaning
│   └── 02_visualizacion.ipynb    # Visualizations
├── imagenes/
└── README.md
```

## ▶️ How to run it

Open the notebooks in order:

```
jupyter notebook
```

## 📊 Project tasks

**Phase 1: Exploration and cleaning**
- Initial analysis: nulls, data types, statistics, duplicates.
- Efficient merge of both datasets on `Loyalty Number`.
- Cleaning: type conversion, imputing or dropping nulls, consistency checks.

**Phase 2: Visualization**
Answer these questions with charts:
- Distribution of flights booked per month.
- Relationship between distance flown and points earned.
- Customer distribution by province/state.
- Average salary by education level.
- Share of each loyalty card type.
- Customer distribution by marital status and gender.

## 🔍 Walkthrough

The project starts with `01_exploracion.ipynb`, which imports the libraries needed for the EDA.

**Phase 1:** explore the CSVs to understand them and find which columns need cleaning.

![Preview of one of the CSVs](imagenes/image-1.png)
*Figure 1: preview of one of the CSVs*

- Exploration methods used: `.head()`, `.size`, `.shape`, `.unique()`...
- I found a category in the `Education` column with no data and decided to impute it using the average of the medians of the categories immediately above and below.
- Salaries are highly dispersed.

Salary boxplot before the correction:

![Salary boxplot](imagenes/image.png)

**Phase 2:** the visualizations turned out to be very revealing.

![Distance flown vs points earned](imagenes/image-2.png)
*Perfectly proportional relationship between distance flown and points earned*

![Customers by gender and marital status](imagenes/image-3.png)
*Number of customers by gender and marital status*

![Flight bookings over the year](imagenes/image-4.png)
*Flight bookings throughout the year, comparing two years*

## 👤 Author

Module 3 project of the Data Analytics course by **Elena Pavón Fernández**.
