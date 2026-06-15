# Multiple Linear Regression – Multi-Channel Marketing Analysis

## Project Overview

This project applies **Multiple Linear Regression** to investigate how different marketing channels influence product sales. Using Python and the Statsmodels library, the analysis evaluates the combined effects of TV advertising, Radio advertising, Social Media advertising, and Influencer categories on Sales.

The project includes data cleaning, exploratory data analysis (EDA), categorical variable encoding, multicollinearity assessment, regression modeling, model refinement, diagnostic testing, model evaluation, and business recommendations.

---

## Objectives

The objectives of this project are to:

- Load and inspect the marketing dataset.
- Perform data cleaning and exploratory data analysis (EDA).
- Encode categorical variables for regression analysis.
- Assess multicollinearity using Correlation Matrix and Variance Inflation Factor (VIF).
- Develop a Multiple Linear Regression model using Statsmodels.
- Improve the regression model through variable selection based on p-values.
- Evaluate model performance using R², RMSE, and MAE.
- Validate regression assumptions using diagnostic plots.
- Interpret regression coefficients in a business context.
- Recommend the most effective marketing strategy based on statistical evidence.

---

## Dataset

The dataset contains **572 observations** and **5 variables**:

| Variable | Description |
|----------|-------------|
| TV | TV advertising category (Low, Medium, High) |
| Radio | Radio advertising expenditure |
| Social Media | Social media advertising expenditure |
| Influencer | Influencer category (Mega, Micro, Nano, etc.) |
| Sales | Product sales (Target Variable) |

---

## Methodology

The analysis followed these steps:

1. Data Inspection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Encoding Categorical Variables
5. Correlation Analysis
6. Multicollinearity Assessment (VIF)
7. Multiple Linear Regression
8. Model Refinement
9. Model Evaluation
10. Assumption Checking
11. Business Recommendation

---

## Model Performance

### Final Model

| Metric | Value |
|---------|------:|
| R² | **0.8968** |
| RMSE | **28.43** |
| MAE | **23.66** |

The refined regression model explained approximately **89.7%** of the variation in Sales while using only statistically significant predictors.

---

## Key Findings

- Radio advertising significantly increases Sales.
- High TV advertising performs substantially better than Medium and Low TV advertising.
- Social Media expenditure was not statistically significant after controlling for other variables.
- Influencer category did not significantly improve the prediction of Sales.
- No serious multicollinearity was detected (all VIF values < 5).
- The refined regression model was selected because it achieved the same predictive performance with fewer predictors.

---

## Technologies Used

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn
- SciPy
- Jupyter Notebook

---

## Repository Structure

```
├── Multiple_Linear_Regression.ipynb
├── Multiple_Linear_Regression.ipynb-Colab.pdf
├── marketing_sales_data.csv
├── README.md
└── requirements.txt
```

---

## How to Run the Project

Clone the repository

```bash
git clone https://github.com/yourusername/yourrepository.git
```

Move into the project directory

```bash
cd yourrepository
```

Install the required packages

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
Multiple_Linear_Regression.ipynb
```

Run all cells.

---

## Regression Techniques Applied

- Multiple Linear Regression
- Ordinary Least Squares (OLS)
- Correlation Analysis
- Variance Inflation Factor (VIF)
- Residual Analysis
- Model Refinement using p-values

---

## Author

**Shuaib Usman Karuma**

Graduate Research Assistant | Medical Biochemistry | Bioinformatics | Data Science
