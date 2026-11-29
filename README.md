# Bank Loan Analytics Dashboard

An interactive two-page Power BI dashboard that analyses 38,576 bank loan applications to track lending performance, measure loan risk, and understand what drives loan demand.

## About the Project

Banks need a clear view of how their loan portfolio is performing: how much money is lent, how much is repaid, and which loans turn into losses. This project turns raw loan data into an easy-to-use dashboard that answers those questions in seconds.

The dashboard separates loans into Good Loans (Fully Paid and Current) and Bad Loans (Charged Off), compares the amount funded with the amount received, and breaks applications down by month, term, home ownership and loan purpose. Users can filter everything by loan purpose and reset with one click.

## Problem Statement

The bank wants to monitor and assess its lending activity, track the health of its loan portfolio, and identify trends that can guide lending strategy. The requirements are split into two dashboards:

1. Summary Dashboard: key KPIs, good vs bad loans, and repayment by loan status.
2. Overview Dashboard: monthly trend, term, home ownership and loan purpose analysis.

Full brief: docs/Problem_Statement.pptx

## Key KPIs

- Total Loan Applications: 38,576
- Total Funded Amount: $435.8M
- Total Amount Received: $473.1M
- Average Interest Rate: 12.05%
- Average DTI (Debt-to-Income) Ratio: 13.33%

## Good Loan vs Bad Loan

- Good Loans (Fully Paid + Current): 33,243 applications, 86.18% of all loans, $370.2M funded, $435.8M received.
- Bad Loans (Charged Off): 5,333 applications, 13.82% of all loans, $65.5M funded, $37.3M received.

## Dashboard Pages

Page 1 - Summary
- KPI cards for applications, funded amount, amount received, interest rate and DTI
- Good Loan and Bad Loan summary with donut charts
- Funded Amount vs Amount Received by loan status
- Loan applications, average interest rate and average DTI by loan status

Page 2 - Overview
- Monthly loan applications trend
- Loan applications by term (36 vs 60 months)
- Loan applications by home ownership
- Loan applications by purpose (treemap)

Both pages include loan purpose filters, a Reset Filters button and page navigation buttons.

## Key Insights

- The portfolio is healthy: 86% of loans are Fully Paid or Current.
- Charged-off loans caused a shortfall of about $28.2M ($65.5M funded vs $37.3M received).
- Fully Paid loans have the lowest average interest rate (11.64%) and lowest DTI (13.17%).
- Charged-off loans carry a higher average DTI (14.00%), a sign that higher debt burden means higher risk.
- Loan applications almost doubled during the year, from 2,332 in January to 4,314 in December.
- 73.2% of applications are for 36-month loans, and 26.8% for 60-month loans.
- Borrowers who rent (18,439) or have a mortgage (17,198) make up about 92% of applications.
- Debt consolidation is the top loan purpose with about 18.2K applications (around 47%), followed by credit card (5.0K).

## Tools Used

- Power BI Desktop
- Power Query for data cleaning and transformation
- DAX for KPI and loan-status measures

## Dataset

Bank loan records with fields such as ID, issue date, purpose, grade, home ownership, state, loan status, term, annual income, DTI, interest rate, loan amount and total payment. All columns are described in docs/Bank_Loan_Dataset_Description.pdf. The data is embedded in the Power BI file.

## Project Structure

```
Bank-Loan-Analytics-Dashboard/
├── README.md
├── powerbi/
│   ├── Final_Dashboard.pbix
│   └── Dashboard_Draft.pbix
└── docs/
    ├── Problem_Statement.pptx
    └── Bank_Loan_Dataset_Description.pdf
```

## How to Open

1. Download powerbi/Final_Dashboard.pbix.
2. Open it in Power BI Desktop (free for Windows).
3. Click any loan purpose to filter the dashboard, and use Reset Filters to clear it.
4. Use the Dashboard and Overview buttons to switch pages.

## Author

Monali Padhi - Aspiring Data Analyst / Business Analyst

LinkedIn: https://www.linkedin.com/in/monalipadhi
GitHub: https://github.com/padhimonali9
Portfolio: https://monali-padhi-portfolio-website.lovable.app/
