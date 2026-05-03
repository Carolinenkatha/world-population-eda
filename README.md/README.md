#  World Population Analysis (EDA Project)

## Project Overview
This project explores a global population dataset containing demographic information for 234 countries and territories. The analysis focuses on understanding population trends, distribution, growth patterns, and relationships between key variables such as area, density, and population share.

The dataset includes historical population data from 1970 to 2022, along with geographical and statistical indicators.

---

##  Dataset Description

The dataset contains the following features:

###  Country Information
- Rank
- CCA3 (Country Code)
- Country
- Capital
- Continent

###  Population Data (Time Series)
- 1970 Population
- 1980 Population
- 1990 Population
- 2000 Population
- 2010 Population
- 2015 Population
- 2020 Population
- 2022 Population

###  Geographic & Statistical Features
- Area (km²)
- Density (per km²)
- Growth Rate
- World Population Percentage

---

##  Objectives

The main goals of this analysis are:

- Understand global population distribution
- Analyze population growth trends over time
- Explore relationships between demographic variables
- Compare population characteristics across continents
- Identify missing values, duplicates, and outliers
- Perform correlation analysis between numerical features

---

##  Data Cleaning Steps

The following preprocessing steps were applied:

- Handled missing values using:
  - Row-wise mean for population columns
  - Formula-based imputation for density and area
- Dropped remaining missing values after imputation
- Reset index after cleaning
- Checked and confirmed absence of duplicates
- Ensured correct data types for numerical analysis

---

##  Exploratory Data Analysis (EDA)

The analysis includes:

- Descriptive statistics (`describe()`)
- Data structure exploration (`info()`, `shape`)
- Missing value analysis
- Correlation analysis (Pearson & Spearman)
- Visualization using heatmaps and distribution plots
- Grouped analysis by continent

---

##  Key Insights Explored

- Population growth trends across decades
- Relationship between population, area, and density
- Distribution of growth rates and population share
- Regional comparisons between continents
- Strong correlations between historical population values

---

##  Technologies Used

- Python 🐍
- Pandas 📊
- NumPy 🔢
- Matplotlib 📈
- Seaborn 🎨

---

##  Author

**Caroline Nkatha**  
Bachelor of Financial Engineering  
Data Science & Analytics Enthusiast  

