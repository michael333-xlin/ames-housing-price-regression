# Residential Property Price Prediction
 
Multiple linear regression analysis of house sale prices in Ames, Iowa. Final project for ADSP 31014 Statistical Models for Data Science, MS in Applied Data Science, University of Chicago (Autumn 2026).
 
**Research question:** How are property characteristics associated with residential sale prices in Ames, Iowa, and how accurately can multiple linear regression predict prices for unseen properties?
 
## Team (Group 3)
 
- Michael Lin
- Sophie Jiang
- Yaxing Huang
 
## Key results
 
| | Training | Test |
|---|---|---|
| Sales | 1,164 | 292 |
| RMSE (USD) | 25,920 | 25,779 |
| MAE (USD) | 18,012 | 18,645 |
| MAPE | 10.66% | 11.67% |
| R² (dollar scale) | 0.889 | 0.873 |
 
- **Accuracy.** A prediction is typically about $18,600 away from the sale price (11.7%). 84% of test predictions are within 20% of the sale price, and test error is almost the same as training error.
- **What matters.** Holding the other characteristics fixed: one more quality point goes with an 8.9% higher price, 100 sq ft of living area with 2.8%, one garage space with 6.9%, 100 sq ft of basement with 1.6%, and ten more years of age with 2.2% less.
- **Location.** The same house differs from 19% below to 17% above the reference neighborhood (NAmes), depending on where it stands.
- **Reliability.** The linear form holds, but the error variance is not constant and the residuals have a heavy left tail. Inference therefore uses HC3 robust standard errors, and 95% prediction intervals cover 93.5% of test prices.
 
![Estimated effects](notebooks/figures/05_effects.png)
 
![Test-set predictions](notebooks/figures/07_test_predictions.png)
 
## Data
 
- **Source:** Kaggle competition [House Prices - Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/overview).
- **Original dataset:** the Ames Housing dataset, compiled by Dean De Cock from Ames City Assessor's Office records of residential sales from 2006 to 2010.
- **File used:** `train.csv` (1,460 sales with sale prices). Kaggle's `test.csv` has no sale prices, so it is not used.
- **Study population:** 1,456 sales, after removing 4 homes above 4,000 sq ft of living area as the dataset author recommends. 80% are used for training and 20% are held out as a test set.
- **Variables used:** `SalePrice` (response) and six predictors: `GrLivArea` (living area), `OverallQual` (overall quality), `HouseAge` (`YrSold − YearBuilt`), `TotalBsmtSF` (basement area), `GarageCars` (garage capacity) and `Neighborhood`. Neighborhoods with fewer than 10 training sales are pooled into one `Other` level.
 
The data are not included in this repository. See *How to run* for the download steps.
 
## Approach
 
- **Model:** ordinary least squares on log sale price, with neighborhood as dummy variables. OLS is implemented from the matrix formulas and cross-checked against scikit-learn.
- **Variable selection:** six candidate specifications compared with nested F-tests, adjusted R², AIC, BIC and 5-fold cross-validation. A term is kept only if its F-test is significant at 5% and it lowers the cross-validated RMSE. Modelling log price lowers the cross-validated RMSE by 15.9% compared with price in dollars.
- **Inference:** HC3 robust standard errors and confidence intervals.
- **Diagnostics:** residual plots, Breusch–Pagan and Jarque–Bera tests, variance inflation factors, Cook's distance, and a refit without the influential sales.
- **Evaluation:** RMSE, MAE, MAPE and R² in dollars on the held-out test set, with Duan's smearing correction for dollar predictions and a check of prediction-interval coverage.
- **Sensitivity analysis:** predicted price as living area, overall quality and neighborhood vary, other characteristics held fixed.
 
## Repository contents
 
| Path | Contents |
|---|---|
| `notebooks/final_report.ipynb` | Final report: the full analysis, reproducing every result in the slides |
| `notebooks/figures/` | Figures exported by the notebook |
| `slides/` | Final presentation |
| `data/` | Local only; place `train.csv` here (not tracked by Git) |
 
## How to run
 
1. Install the dependencies:
```
pip install numpy pandas scipy scikit-learn matplotlib jupyter
```
2. Download `train.csv` from the [Kaggle data page](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data) (free account required) and save it as `data/train.csv` in the repository root.
3. Open `notebooks/final_report.ipynb` and choose *Kernel → Restart & Run All*. A fixed random seed makes the results identical on every run.
 
The results above were produced with Python 3.12.3, NumPy 2.3.4, pandas 2.3.3, SciPy 1.16.3, scikit-learn 1.7.2 and Matplotlib 3.10.6.
 
## Tools
 
| Purpose | Tool |
|---|---|
| Language | Python |
| Report and analysis | Jupyter Notebook |
| Data handling | pandas, NumPy |
| Model estimation and statistical tests | NumPy and SciPy |
| Train/test split and cross-validation | scikit-learn |
| Figures | Matplotlib |
| Version control | Git and GitHub |
 
## Limitations
 
The results describe associations in Ames, Iowa between 2006 and 2010 for homes up to 4,000 sq ft. They are not causal effects and should not be transferred to other cities, other periods or larger homes. Predictors outside the six used here, such as lot size, bathrooms and sale type, are omitted.
 
## Use of generative AI
 
Claude (Anthropic) was used to draft the notebook's structure, code and commentary and to review the analysis against the project guidance. The team ran the notebook, checked the results and is accountable for all code and conclusions.
 
## References
 
- De Cock, D. (2011). Ames, Iowa: Alternative to the Boston Housing Data as an End of Semester Regression Project. *Journal of Statistics Education*, 19(3).
- Duan, N. (1983). Smearing Estimate: A Nonparametric Retransformation Method. *Journal of the American Statistical Association*, 78(383).
- Montoya, A., & DataCanary. (2016). *House Prices - Advanced Regression Techniques*. Kaggle. https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques
- Wooldridge, J. M. (2012). *Introductory Econometrics: A Modern Approach* (5th ed.). South-Western Cengage Learning.
 