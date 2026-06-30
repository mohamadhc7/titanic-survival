# Titanic Survival Analysis

Exploratory data analysis on the Titanic dataset, examining which passenger characteristics were most associated with survival.

## Key Finding

Women survived at roughly **4x the rate of men** (≈74% vs. ≈19%), and this gap held true across every passenger class — meaning sex was a stronger and more independent predictor of survival than wealth or ticket class alone.

## What This Project Covers

- Loading and inspecting a real-world dataset (891 passengers, 15 features)
- Identifying and handling missing data (age, embarked, deck)
- Removing duplicate records
- Exploratory visualizations: survival distribution, survival by sex, age distribution, survival by class
- Cross-tabulation analysis combining class and sex to test whether the survival gap was independent of wealth
- Quantified key insights with summary statistics

## Tools Used

Python, pandas, seaborn, matplotlib

## Next Steps

With more time, I'd build a simple logistic regression model using sex, class, and age to predict survival, and compare its accuracy against the basic "women and children first" heuristic alone.

## Files

- `titanic_survival_eda.ipynb` — full analysis notebook
