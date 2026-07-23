# Company Bankruptcy Prediction with R

You can explore the interactive and executable version of this project on Kaggle by clicking [here](https://www.kaggle.com/code/emanersu/company-bankruptcy-prediction).

## Overview
This project aims to predict the bankruptcy of companies using financial data. Identifying early warning signs of financial distress is a critical task in risk management and corporate finance. The model leverages machine learning techniques to accurately classify companies as either "Bankrupted" or "Non-Bankrupted."

## Class Imbalance
One of the major challenges in this dataset is the massive class imbalance. The number of non-bankrupted companies heavily outweighs the number of bankrupt ones. 
To prevent the model from simply guessing "Non-Bankrupted" every time and looking artificially successful, I utilized **SMOTE (Synthetic Minority Over-sampling Technique)** to balance the training data, allowing the algorithm to properly learn the characteristics of failing companies.

## Methodology
- **Language:** R
- **Framework:** `tidyverse` & `tidymodels`
- **Algorithm:** Random Forest (`ranger` engine) with 100 trees
- **Data Preprocessing:** Resampling via `step_smote` (from the `themis` package)

## Key Results
Since predicting actual bankruptcies is more crucial than predicting healthy companies, **Sensitivity** was closely monitored alongside overall **Accuracy**:
- **Accuracy:** ~94.7%
- **Sensitivity:** ~52.9% *(Detection rate of actual bankruptcies in the test set)*

## How to Run the Code
1. Clone the repository or download the `.Rmd` and `data.csv` files.
2. Ensure you have the following R packages installed: `tidyverse`, `tidymodels`, `ranger`, `themis`.
3. Update the `read.csv` path in the script to match your local directory.
4. Run the code chunks in RStudio or "Knit" the Markdown file to generate the HTML report.

## AI Acknowledgment
This project was developed with the assistance of AI (Google Gemini). AI was utilized as a pair-programming assistant to troubleshoot R Markdown compilation errors, refine syntax, and structure the final report documentation. All underlying analytical logic, strategic modeling decisions (such as using SMOTE for class imbalance), and code executions were independently directed and verified.
