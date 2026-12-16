# Lending Club Loan Cohort & Credit Risk Analysis

An exploratory data analysis (EDA) and credit risk cohort study of **2,260,668 Lending Club loan records (145 raw features)**, examining how default rates vary across origination cohorts, credit grades, loan terms, and borrower income vs. debt-to-income (DTI) segments.

---

## Project Overview

This project processes raw Lending Club loan data and evaluates resolved loan outcomes across origination vintages and borrower risk segments to address three core questions:

1. **Origination Cohort Performance:** How do default rates behave across loan issuance cohorts, and how does right-censoring affect recent vintages?
2. **Grade & Term Risk:** How do resolved default rates change across loan grades (`A`–`G`) and loan terms (`36` vs. `60` months)?
3. **Income vs. DTI Interaction:** How do borrower income levels and debt-to-income (DTI) ratios combine to influence default rates?

---

## Repository Structure

```text
lending-club-loan-cohort-analysis/
├── assets/
│   ├── cohort_default_charts.png      # Origination cohort default rate charts
│   ├── grade_term_default.png         # Default rate comparison by loan grade & term
│  
├── notebooks/
│   ├── 01_eda_and_cleaning.ipynb      # Data loading, cleaning, cohort analysis & plotting
│   └── loan_cohort_slim.parquet       # Slim processed dataset saved from the workflow
├── data/
│   └── raw/                           # Local raw dataset directory (ignored via .gitignore)
├── .gitignore
└── README.md

```
## About Me

Hi, I'm **Afroj Ahmad Khan**, an aspiring Data Analyst who enjoys building data pipelines, writing performant SQL, and turning data into business insights.
