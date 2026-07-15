# Banking Risk Analytics Dashboard

## Overview

The Banking Risk Analytics Dashboard is an end-to-end data analytics project that demonstrates how data-driven decision-making can help financial institutions evaluate customer profiles and reduce lending risk.

The project integrates **MySQL**, **Python**, and **Power BI** to build a complete analytics pipeline—from raw banking data to an interactive business intelligence dashboard. The dashboard enables stakeholders to monitor customer behavior, loan exposure, deposits, banking relationships, and financial KPIs that support informed lending decisions.

---

## Business Problem

Banks must assess customer creditworthiness before approving loans. Traditional decision-making based solely on manual evaluation can lead to increased financial risk and loan defaults.

The objective of this project is to leverage data analytics to:

- Analyze customer financial profiles
- Understand banking relationships
- Evaluate loan and deposit behavior
- Identify risk indicators
- Support data-driven lending decisions

---

## Project Architecture

```
Raw Banking Dataset
        │
        ▼
     MySQL Database
        │
        ▼
Python (Data Extraction & EDA)
        │
        ▼
Data Cleaning & Feature Engineering
        │
        ▼
Power BI Data Model
        │
        ▼
Interactive Dashboard
```

---

## Tech Stack

| Technology | Purpose |
|------------|----------|
| Power BI | Dashboard Development & Business Intelligence |
| Python | Data Cleaning, Feature Engineering & EDA |
| Pandas | Data Manipulation |
| NumPy | Numerical Computations |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Analysis & Heatmaps |
| MySQL | Database Management |
| SQL | Data Extraction |

---

## Dataset

The project uses a relational banking dataset consisting of multiple interconnected tables, including:

- Clients
- Client Banking
- Banking Relationship
- Investment Advisor
- Gender
- Period

The dataset contains customer demographic information, banking relationships, loans, deposits, investments, and account balances.

---

# Python Analysis

Python was used to perform exploratory data analysis before building the Power BI dashboard.

### Data Extraction

- Connected to MySQL database
- Retrieved customer records using SQL queries
- Imported data into Pandas DataFrames

### Data Validation

Dataset quality was inspected using:

- `head()`
- `info()`
- `describe()`
- `shape`

The analysis included:

- Missing value inspection
- Data type verification
- Statistical summaries
- Dataset consistency checks

### Feature Engineering

A new feature called **Income Band** was created by categorizing estimated income into:

- Low Income
- Medium Income
- High Income

This improved customer segmentation during dashboard analysis.

### Exploratory Data Analysis

Performed both categorical and numerical analysis.

#### Categorical Analysis

Variables analyzed include:

- Branch
- Gender
- Nationality
- Occupation
- Fee Structure
- Banking Relationship
- Risk Weighting
- Credit Cards
- Income Band

Methods used:

- Count plots
- Frequency tables
- Distribution analysis

#### Numerical Analysis

Analyzed variables such as:

- Estimated Income
- Bank Deposits
- Bank Loans
- Business Lending
- Credit Card Balance
- Savings Account
- Checking Account
- Foreign Currency Account

Visualizations included:

- Histograms
- Distribution plots

### Correlation Analysis

Generated a Pearson Correlation Matrix using Seaborn to understand relationships among banking products including:

- Bank Loans
- Bank Deposits
- Savings
- Checking Accounts
- Business Lending
- Credit Card Balance

The heatmap helped identify relationships useful for banking risk assessment.

---

# Power BI Development

## Data Cleaning

Several calculated columns were created including:

- Engagement Days
- Engagement Timeframe
- Income Band
- Processing Fees

---

## DAX Measures

Important business measures include:

- Total Clients
- Total Loan
- Bank Loan
- Business Lending
- Total Deposit
- Total Fees
- Bank Deposit
- Savings Account
- Checking Account
- Foreign Currency Account
- Credit Card Balance
- Engagement Length

The project also utilizes DAX functions such as:

- SUM()
- SUMX()
- DISTINCTCOUNT()
- SWITCH()
- DATEDIFF()

---

# Dashboard Pages

## Home Dashboard

Provides an overview of:

- Total Clients
- Total Loan
- Total Deposit
- Total Fees
- Credit Card Amount
- Savings Account

<img width="1920" height="1080" alt="Screenshot (275)" src="https://github.com/user-attachments/assets/c348029e-e56b-4a39-abd6-9f86eadf6c2a" />

---

## Loan Analysis

Analyzes:

- Loan distribution
- Banking relationships
- Income bands
- Nationality-wise loan distribution
- Business lending
- Credit card balances
  
<img width="1920" height="1080" alt="Screenshot (276)" src="https://github.com/user-attachments/assets/f42a6627-2579-4eaa-999d-ddffd9995f9c" />

---

## Deposit Analysis

Provides insights into:

- Total Deposits
- Savings Accounts
- Checking Accounts
- Foreign Currency Accounts
- Deposit trends

  <img width="1920" height="1080" alt="Screenshot (277)" src="https://github.com/user-attachments/assets/d55baa1e-8ad4-46ff-8781-bc643277741b" />


---

## Drill Through Dashboard

Allows detailed customer-level analysis by drilling into specific records and financial metrics.

<img width="1920" height="1080" alt="Screenshot (278)" src="https://github.com/user-attachments/assets/cea777b1-3894-46d1-8356-487d1d743156" />


---

## Summary Dashboard

Consolidates major banking KPIs into a single executive dashboard for quick business monitoring.

---



# Key Business Insights

- Understand customer financial profiles before approving loans.
- Compare loan exposure across banking relationships.
- Analyze deposits and liabilities simultaneously.
- Identify customer segments based on income levels.
- Evaluate processing fees and customer engagement.
- Support strategic decision-making using interactive dashboards.

<img width="1920" height="1080" alt="Screenshot (279)" src="https://github.com/user-attachments/assets/a928de02-3219-4b5c-ab35-239648f6061a" />


---

# Project Highlights

- End-to-end Data Analytics Project
- Banking Domain Case Study
- Relational Database Design
- SQL Data Extraction
- Python Data Analysis
- Feature Engineering
- Exploratory Data Analysis (EDA)
- Correlation Analysis
- DAX Calculations
- Interactive Power BI Dashboard
- Business KPI Reporting

---

# Future Improvements

Potential enhancements include:

- Credit Risk Prediction using Machine Learning
- Loan Default Prediction
- Customer Segmentation using Clustering
- Time-Series Forecasting for Deposits
- Real-time Database Integration
- Automated Data Refresh
- Role-Based Dashboard Security

---

# Project Structure

```
Banking-Risk-Analytics/
│
├── Dataset/
├── SQL/
├── Python/
│   ├── Data Extraction
│   ├── Data Cleaning
│   ├── Feature Engineering
│   └── EDA.ipynb
│
├── Power BI/
│   ├── Banking Dashboard.pbix
│   └── Images/
│
├── Report/
│   └── Banking Report.pdf
│
└── README.md
```

---

## Author

**Abhishek Sakhare**

NIT Agartala

Interested in Data Analytics, Business Intelligence, and Data Science.
