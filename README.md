# Auto Loan Securitisation - Power BI Dashboard

Power BI Dashboard to analyse a **₹317.79M pool of 500 Auto Loans** for Securitisation & Portfolio Risk Monitoring.

## 📸 Dashboard Preview
![Page 1](Page1_Overview.png)
![Page 2](Page2_Risk.png)

## Key Metrics
- **Total Pool:** ₹317.79M | 500 Loans
- **Total ECL:** ₹11.66M
- **Overall ECL %:** 3.67%
- **Avg CIBIL:** 739.24

## Main Insight - Stage-wise ECL %
| Stage | ECL % | Meaning |
| --- | --- | --- |
| Stage 1 | 1.02% | Healthy Loans |
| Stage 2 | 6.07% | Watchlist |
| Stage 3 | 40.81% | Defaulted |

As loans move from Stage 1 to Stage 3, ECL % increases 40x - from 1.02% to 40.81%.

DPD Analysis also shows 90+ DPD loans carry the highest ECL %.

## What I Built
- **Page 1 - Portfolio Overview:** Total Pool, ECL, CIBIL, State-wise exposure
- **Page 2 - Risk Analysis:** Stage-wise ECL %, DPD vs ECL %

## DAX Measures Used
ECL % = DIVIDE(SUM(ECL_Provision), SUM(CurrentBalance), 0)
Stage 3 ECL % = CALCULATE([ECL %], IFRS9_Stage = "Stage 3")

## Tools Used
Power BI | DAX | Excel
