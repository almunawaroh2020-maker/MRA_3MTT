# Multiple Linear Regression – Multi-Channel Marketing Analysis

## Project Overview

This project demonstrates the application of **Multiple Linear Regression (MLR)** to evaluate the impact of different marketing channels on product sales using Python and the `statsmodels` library.

Unlike Simple Linear Regression, Multiple Linear Regression allows several independent variables to be analyzed simultaneously while controlling for the effects of the other predictors. This provides a more realistic representation of how multiple marketing strategies influence sales.

The project includes data cleaning, exploratory data analysis, multicollinearity assessment, model development, diagnostic testing, statistical interpretation, and business recommendations for marketing budget allocation.

---

## Objectives

The objectives of this project are to:

* Load and clean the marketing dataset.
* Perform Exploratory Data Analysis (EDA).
* Examine relationships among predictor variables.
* Detect multicollinearity using Correlation Matrix and Variance Inflation Factor (VIF).
* Build a Multiple Linear Regression model using Ordinary Least Squares (OLS).
* Evaluate model performance using R-squared and Adjusted R-squared.
* Test regression assumptions using diagnostic plots and statistical tests.
* Interpret regression coefficients in business terms.
* Recommend an optimal marketing budget allocation strategy.

---

## Dataset Description

The dataset contains **572 marketing campaigns** with the following variables:

| Variable     | Description                                    |
| ------------ | ---------------------------------------------- |
| TV           | TV advertising level (Low, Medium, High)       |
| Radio        | Radio advertising expenditure                  |
| Social Media | Social Media advertising expenditure           |
| Influencer   | Influencer category (Mega, Micro, Nano, Macro) |
| Sales        | Product sales (Target Variable)                |

---

## Technologies Used

* Python 3
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Statsmodels
* SciPy

---

## Installation

Clone the repository:
```
Move into the project directory:

```bash
cd your-repository-name
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels
```

Or install using:

```bash
pip install -r requirements.txt
```

---

## Exploratory Data Analysis

The following analyses were performed:

* Dataset inspection
* Missing value detection
* Summary statistics
* Distribution plots
* Count plots for categorical variables
* Correlation matrix
* Scatter plots

---

## Multicollinearity Assessment

Multicollinearity was evaluated using:

* Correlation Matrix
* Variance Inflation Factor (VIF)

### VIF Results

| Variable           |  VIF |
| ------------------ | ---: |
| Radio              | 3.48 |
| Social Media       | 1.67 |
| TV (Low)           | 4.08 |
| TV (Medium)        | 2.23 |
| Influencer (Mega)  | 1.59 |
| Influencer (Micro) | 1.62 |
| Influencer (Nano)  | 1.63 |

The VIF values were below the commonly accepted threshold of 5, indicating that multicollinearity was not a significant concern.

---

## Multiple Linear Regression Model

The model was developed using Ordinary Least Squares (OLS).

### Regression Equation

Sales = 217.478 − 154.574(TV Low) − 75.595(TV Medium) + 2.974(Radio) − 0.139(Social Media) + 2.495(Influencer Mega) + 2.939(Influencer Micro) + 0.802(Influencer Nano)

**Reference Categories**

* TV = High
* Influencer = Macro

---

## Model Performance

| Metric             | Value |
| ------------------ | ----- |
| R-squared          | 0.904 |
| Adjusted R-squared | 0.903 |

The model explains approximately **90.3%** of the variation in Sales, indicating an excellent fit.

---

## Regression Assumption Checks

The following assumptions were evaluated:

### Linearity

Residual plots indicated no obvious systematic patterns, suggesting that the linearity assumption was satisfied.

### Normality

Residual normality was evaluated using:

* Q-Q Plot
* Shapiro-Wilk Test

Although the Shapiro-Wilk test indicated a statistically significant result due to the sample size, the Q-Q plot showed that the residuals closely followed the reference line, indicating that the residuals were approximately normally distributed.

### Homoscedasticity

The Breusch-Pagan test produced a p-value greater than 0.05, indicating constant variance of residuals and satisfying the homoscedasticity assumption.

---

## Interpretation of Coefficients

Holding all other variables constant:

* Campaigns with **Low TV advertising** produced approximately **154.57 fewer sales units** than campaigns with **High TV advertising**.
* Campaigns with **Medium TV advertising** produced approximately **75.60 fewer sales units** than campaigns with **High TV advertising**.
* Each additional unit of **Radio spending** increased Sales by approximately **2.97 units**.
* **Social Media spending** was not statistically significant.
* **Influencer type** was not statistically significant after accounting for the other variables.

---

## Business Recommendation

The analysis indicates that **High TV advertising** and **Radio advertising** have the greatest influence on Sales.

Organizations aiming to maximize sales should prioritize investment in these channels. Although Social Media and Influencer marketing may support broader objectives such as brand awareness and customer engagement, they did not significantly improve Sales prediction in this dataset.

Marketing managers should therefore allocate a larger proportion of their advertising budget toward TV and Radio campaigns while continuously evaluating the performance of other marketing channels.

---

## Conclusion

A Multiple Linear Regression model was successfully developed to evaluate the combined effects of TV advertising, Radio spending, Social Media spending, and Influencer type on Sales.

The model demonstrated strong predictive performance with an Adjusted R-squared of **0.903**, explaining over **90%** of the variation in Sales. Diagnostic tests confirmed that the model satisfied the key assumptions of linear regression, including linearity and homoscedasticity, while visual inspection supported approximate normality of residuals.

Overall, the analysis provides strong evidence that TV advertising and Radio spending are the primary drivers of Sales, making them the most effective channels for marketing investment.

---

## Repository Structure

```
├── multiple_regression_analysis.ipynb
├── marketing.csv
├── README.md
└── requirements.txt
```

---

## Author

**Moshood Abeeb**

3MTT AI/ML program
