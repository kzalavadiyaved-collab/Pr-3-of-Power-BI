<p align="center"><img src="assets/banner.svg" alt="HDFC Bank Analytics Dashboard" width="100%"></p>

<p align="center">
<img src="https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black">
<img src="https://img.shields.io/badge/DAX-Measures-1565C0">
<img src="https://img.shields.io/badge/Power%20Query-ETL-217346">
<img src="https://img.shields.io/badge/Data-2023--2025-555555">
</p>

<p align="center"><a href="#-overview">Overview</a> · <a href="#-dashboard-pages">Pages</a> · <a href="#-data-model">Data Model</a> · <a href="#-key-dax-measures">DAX</a> · <a href="#-how-to-run">Run</a></p>

## 📌 Overview
An interactive three-page Power BI report that analyses deposits against targets, the loan portfolio and branch performance for an HDFC Bank case-study dataset.

> This is an academic project and is not affiliated with or endorsed by HDFC Bank.

| 🏦 Branches | 🌆 Cities | 🧾 Transactions | 💳 Loan repayments | 👤 Accounts | 📅 Period |
|:-:|:-:|:-:|:-:|:-:|:-:|
| 500 | 8 | 5,00,000 | 1,50,000 | 1,00,000 | 2023–2025 |

## 📊 Dashboard Pages

### 1️⃣ Deposits vs Targets
- **KPIs:** Total Deposits, Total Deposit Target, Achievement %, YoY Growth
- **Visuals:** monthly deposits vs target, quarterly trend, product donut, city map, branch detail table

<img width="1187" height="666" alt="image" src="https://github.com/user-attachments/assets/1d3aed60-5763-4670-94fe-6b70a01a7446" />


### 2️⃣ Loan Portfolio
- **KPIs:** Total Loan Book (Cr), Active Loans, EMI Collection (Cr), NPA %
- **Visuals:** product bar chart, donut and treemap, repayment trend, city map, zone-to-branch matrix

<img width="1175" height="667" alt="image" src="https://github.com/user-attachments/assets/3673d87e-c50f-41eb-beae-ba26abfa2de9" />


### 3️⃣ Branch Performance
- **KPIs:** Total Branches, Best Performing City, Total Transactions, Avg Transaction Value
- **Visuals:** branch hierarchy drill-down, target vs actual by region, transaction type donut, transaction trend, map, ranked branch matrix

<img width="1160" height="654" alt="image" src="https://github.com/user-attachments/assets/478eed76-04fb-47f1-910b-47b6c896ec2c" />

[![Play Video](https://img.shields.io/badge/▶%20Play-Video-success?style=for-the-badge)](https://drive.google.com/file/d/1JitUey6MUSRBl64Cd_PizuOuzjRJ_hKH/view?usp=sharing)


**Filters on every page:** Financial Year, Quarter, Region, Zone, City, Product and a *Clear all slicers* button. Page 1 also has a Month slicer.

## 🗂 Data Model
```mermaid
erDiagram
    DimDate ||--o{ FactTransactions : DateKey
    DimDate ||--o{ FactLoanRepayments : DateKey
    DimBranch ||--o{ FactTransactions : BranchID
    DimBranch ||--o{ FactLoanRepayments : BranchID
    DimBranch ||--o{ BranchDepositTargets : BranchID
    DimBranch ||--o{ DimAccount : BranchID
    DimProduct ||--o{ FactTransactions : ProductCode
    DimProduct ||--o{ FactLoanRepayments : ProductCode
    DimProduct ||--o{ DimAccount : ProductCode
```

| Table | Rows | Description |
|---|--:|---|
| FactTransactions | 500,000 | Transaction type and amount |
| FactLoanRepayments | 150,000 | EMI amount and outstanding balance |
| BranchDepositTargets | 18,000 | Monthly target per branch |
| DimAccount | 100,000 | Account and customer |
| DimBranch | 500 | Branch, city, zone, region |
| DimDate | 1,096 | Calendar and financial year (April–March) |
| DimProduct | 10 | Deposit and loan products |

**Data preparation (Power Query):** CSV import, data type setting, trimming and cleaning of text, duplicate removal on targets.

## 🧮 Key DAX Measures
```dax
Total Deposits = SUM ( FactTransactions[Amount] ) / 10000000

Achievement % = DIVIDE ( [Actual Cr], [Target Cr] )

Total Loan Book (Cr) = DIVIDE ( SUM ( FactLoanRepayments[OutstandingBalance] ), 10000000 )

Branch Rank =
IF (
    ISINSCOPE ( DimBranch[BranchName] ),
    RANKX ( ALLSELECTED ( DimBranch[BranchName] ), [Achievement %], , DESC, DENSE )
)
```

## 📝 Assumptions and Limitations
- Deposit figures sum **all** transaction types, including withdrawals.
- **NPA %** is calculated as (Outstanding − EMI Collected) ÷ Outstanding. It is a project proxy, not the regulatory NPA ratio.
- YoY Growth compares January–April only.

## 🚀 How to Run
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Clone or download this repository.
3. Open `Pr_3.pbix`. The imported data is stored in the file.
4. To refresh, update the CSV file paths under **Transform data → Data source settings**.

## 📁 Project Structure
```
├── Pr_3.pbix
├── README.md
├── assets/banner.svg
└── screenshots/
```

## 👤 Author
**Your Name** · [GitHub](https://github.com/your-username)
