# Budget vs. Actual Expenses in Excel

LunchBox Noida is a fictional tiffin delivery startup. This project uses 720 simulated expense records from April 2021 to March 2026 to answer two questions. When did spending go over budget, and which costs explain the difference?

[Download the Excel workbook](https://github.com/Ayushv25/Budget-vs-Actual-MIS-Excel/raw/refs/heads/main/Budget_vs_Actual_MIS.xlsx) · [Read the formula notes](MIS_Project_Guide.txt)

## What happened in FY 2025–26?

The startup spent **₹1,65,630 more than planned (2.10%)**. Kitchen spending alone exceeded budget by ₹2,36,010. Lower spending in Delivery and Marketing offset ₹70,380 of that overrun.

| Department | Budget | Actual | Actual minus budget |
|---|---:|---:|---:|
| Kitchen | ₹48,21,800 | ₹50,57,810 | +₹2,36,010 |
| Delivery | ₹15,02,900 | ₹14,73,960 | −₹28,940 |
| Marketing | ₹6,07,600 | ₹5,66,160 | −₹41,440 |
| Admin | ₹9,60,000 | ₹9,60,000 | ₹0 |
| **Total** | **₹78,92,300** | **₹80,57,930** | **+₹1,65,630** |

Ingredients accounted for ₹2,26,760 of the Kitchen overrun. To find out why, the owner could compare supplier prices, meals delivered and food waste by month.

## Explore the workbook

1. In **Dashboard**, choose a financial year in cell C5 to update the department table and monthly chart.
2. In **Monthly**, follow column I. In October 2025, cumulative spending went from ₹9,840 under budget to ₹34,550 over.
3. In **Ledger**, filter by financial year and expense item to check the underlying figures.

The workbook uses SUMIFS, IF, IFERROR, conditional formatting and a dropdown. Positive expense variances mean spending exceeded the budget.
