# CPC152 - Introduction to Data Science (Assignment 1)

<p align="center">
  <img src="https://img.shields.io/badge/Language-Python%20(DataScience)-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Language" />
  <img src="https://img.shields.io/badge/Course-CPC152-24292e?style=for-the-badge" alt="Course" />
  <a href="https://github.com/ahmedtags">
    <img src="https://img.shields.io/badge/Profile-ahmedtags-D9A34A?style=for-the-badge&logo=github&logoColor=white" alt="Profile" />
  </a>
  <a href="https://blxman-37fy.vercel.app/">
    <img src="https://img.shields.io/badge/Portfolio-blxman--37fy-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" />
  </a>
</p>

---

This repository contains the Jupyter Notebook implementation for **CPC152: Introduction to Data Science - Assignment 1** at Universiti Sains Malaysia (USM).

## Course Details
- **Course Code:** CPC152
- **Course Name:** Introduction to Data Science
- **Semester:** Year 1, Semester 2 (2023/2024)

---

## Assignment Overview

The assignment applies introductory data science techniques to a real-world automotive dataset (used car sales):
1. **Data Loading & Exploration:** Loading a large-scale used car sales CSV dataset using `pandas`.
2. **Data Cleaning:** Renaming columns, handling missing values, and verifying data integrity.
3. **Exploratory Data Analysis (EDA):**
   - Analyzing top-selling car makes by volume.
   - Exploring distribution of car years, models, and sale prices.
4. **Visualization:** Plotting bar charts and histograms using `matplotlib` to communicate findings.

---

## What I Did
- Loaded and explored a real-world used car dataset with over **558,000 records**.
- Cleaned and renamed columns for clarity.
- Produced bar charts of top-selling car makes and analyzed year/price distributions.
- Written in [`assiamnt_1_cpc152.ipynb`](assiamnt_1_cpc152.ipynb).

---

## Tools & Tech Stack
- **Language:** Python 3
- **Libraries:** `pandas`, `matplotlib`
- **Environment:** Jupyter Notebook

---

## How to Run

1. Install the required libraries:
   ```bash
   pip install pandas matplotlib jupyter
   ```
2. Launch Jupyter Notebook:
   ```bash
   jupyter notebook assiamnt_1_cpc152.ipynb
   ```
3. Run all cells from top to bottom to reproduce the EDA results and charts.

---

## 📸 Sample Output

**Dataset Overview:**
```
Columns: year, make, model, trim, body, transmission, vin, state,
         condition, odometer, color, interior, seller, mmr,
         sellingprice, saledate
Total Records: 558,837
```

**Top 10 Car Makes by Sales Volume:**
```
Top Sold Car Makes:
Ford:        93,554 sales
Chevrolet:   60,197 sales
Nissan:      53,946 sales
Toyota:      39,871 sales
Dodge:       30,710 sales
Honda:       27,206 sales
Hyundai:     21,816 sales
BMW:         20,719 sales
Kia:         18,077 sales
Chrysler:    17,276 sales
```

**Sample Records (df.head()):**
```
   year make    model        trim  body  transmission  condition  odometer  sellingprice
0  2015  Kia  Sorento      3.3L V6  SUV     automatic       5.0    16639         21500
1  2015  Kia  Sorento      3.3L V6  SUV     automatic       4.1    9393          21500
2  2014  BMW      328  328i SULEV  Sedan     automatic       4.7    1331          30000
3  2015  Volvo  S60     T5 Drive-E  Sedan     automatic       4.7    1776          27900
4  2014  BMW      328   328i xDrive  Sedan     automatic       4.3    2518          26000
```
