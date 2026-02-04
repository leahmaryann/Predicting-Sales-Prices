# Predicting House Sale Prices – Ames Housing Dataset

## Project Overview

This project analyses housing data from Ames, Iowa and builds a multiple linear regression model to predict house sale prices. The dataset contains information on residential property sales between 2006 and 2010.

The main objectives of this project are to:

- Understand the structure and characteristics of the dataset  
- Explore relationships between housing features and sale price  
- Identify the most important factors influencing house prices  
- Build a predictive model using machine learning  
- Evaluate model performance and interpret results  

The analysis was performed using Python and various data science libraries.

---
## Dataset

The dataset contains information about 2930 houses sold in Ames, Iowa. It includes 14 variables describing important characteristics of each property.

### Variables in the Dataset

- **Year_Built** – Year the house was originally constructed  
- **Year_Remod_Add** – Year the house was last remodelled  
- **Total_Bsmt_SF** – Total basement area in square feet  
- **First_Flr_SF** – First floor size in square feet  
- **Second_Flr_SF** – Second floor size in square feet  
- **Gr_Liv_Area** – Above ground living area in square feet  
- **Full_Bath** – Number of full bathrooms  
- **Half_Bath** – Number of half bathrooms  
- **Bedroom_AbvGr** – Number of bedrooms above ground  
- **Kitchen_AbvGr** – Number of kitchens above ground  
- **TotRms_AbvGrd** – Total number of rooms above ground  
- **Fireplaces** – Number of fireplaces  
- **Garage_Area** – Garage size in square feet  
- **Sale_Price** – Sale price of the house in dollars  

Dataset shape: **(2930, 14)**

Reference:  
De Cock, D. (2011). *Ames, Iowa: Alternative to the Boston Housing Data as an End of Semester Regression Project*, Journal of Statistics Education.

---

## Data Cleaning and Preparation

The following preprocessing steps were completed:

- Checked for missing values  
- Confirmed that no placeholder values such as '?' existed  
- Verified that all data types were correct  
- Inspected value ranges and distributions  
- Ensured dataset was clean and ready for analysis  

No major cleaning was required as the dataset was already well prepared.

---

## Exploratory Data Analysis

Exploratory analysis was performed to understand patterns and relationships in the data.

Key steps included:

- Descriptive statistics for all variables  
- Distribution analysis using histograms and boxplots  
- Correlation analysis between variables  
- Scatter plots to explore relationships with sale price  

### Important Insights

- Sale prices are right-skewed with most homes priced below $200,000  
- A small number of high-priced outliers exist  
- **Gr_Liv_Area** (ground living area) has the strongest correlation with sale price  
- **Garage_Area** also has a strong positive relationship with price  
- Larger homes and larger garages generally result in higher sale prices  

---

## Model Development

A multiple linear regression model was built using two predictor variables:

- **Gr_Liv_Area**
- **Garage_Area**

Target variable:

- **Sale_Price**

The dataset was split into:

- 75% training data  
- 25% testing data  

A linear regression model was trained on the training set and evaluated on the test set.

---

## Model Evaluation

The model achieved the following performance:

- **R² score: 0.57**

This means that approximately **57% of the variation in house prices** can be explained using only ground living area and garage area.

### Model Interpretation

- Coefficient for **Gr_Liv_Area ≈ 86**
  - For every additional square foot of living area, the sale price increases by about **$86**

- Coefficient for **Garage_Area ≈ 143**
  - For every additional square foot of garage space, the sale price increases by about **$143**

Both variables have a positive impact on house price, with garage area having a slightly larger effect per square foot.

---

## Key Findings

- Ground living area is the strongest predictor of house price  
- Garage size also significantly influences price  
- The model captures general trends effectively  
- Prediction errors increase for very large or expensive houses  
- Including additional features could improve model accuracy  

---

## Tools and Libraries Used

The project was implemented using:

- **Python**
- **pandas** – Data manipulation  
- **numpy** – Numerical computing  
- **seaborn** – Data visualisation  
- **matplotlib** – Plotting  
- **missingno** – Missing data analysis  
- **scikit-learn** – Machine learning and regression modelling  

---

## How to Run the Project

1. Ensure the file **ames.csv** is in the project directory  
2. Open **analysis.ipynb** in Jupyter Notebook  
3. Run the notebook cells to reproduce the analysis and model 

