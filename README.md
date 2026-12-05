# 13-Week Cash Flow & Liquidity Forecasting Engine

![Liquidity Cash Flow Engine CI](https://github.com/stefan931025-sys/13-Week-Cash-Flow-Direct-Indirect-Forecasting-Engine/actions/workflows/ci.yml/badge.svg)
![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)
![License MIT](https://img.shields.io/badge/License-MIT-green.svg)

A short-term treasury liquidity projection engine designed for trade operations, cash management, and working capital monitoring to prevent settlement friction and funding shortfalls.

---

## Core Features

* **Rolling Cash Flow Projections:** Simulates 13-week direct and indirect cash flows incorporating recurring customer receipts, vendor disbursements, payroll, and debt service obligations.
* **Liquidity Warning Triggers:** Automatically flags weeks where ending cash balances drop below predefined operational threshold reserves.
* **Variance & Scenario Auditing:** Tracks baseline projections against simulated actual settlements to maintain clean audit trails and stress-test cash conversion cycles.

---

## Treasury & Liquidity Mathematics

### 1. Direct & Indirect Cash Flow Roll-Forward

$$\text{Ending Cash}_t = \text{Beginning Cash}_t + \text{Operating Receipts}_t - \text{Cash Disbursements}_t \pm \text{Financing Cash Flow}_t$$

### 2. Working Capital Burn Rate & Runway

$$\text{Runway (Weeks)} = \frac{\text{Current Liquid Reserves}}{\text{Average Weekly Net Cash Burn}}$$

---

## Repository Structure

```text
13-Week-Cash-Flow-Direct-Indirect-Forecasting-Engine/
├── .github/
│   └── workflows/
│       └── ci.yml                  # GitHub Actions automated test workflow
├── core/
│   └── scenario_engine.py          # Cash flow simulation & scenario engine
├── src/
│   ├── indirect_cash_flow.py       # Direct/Indirect reconciliation engine
│   └── liquidity_model.py          # Working capital & liquidity buffer logic
├── tests/
│   └── test_cashflow.py            # Automated pytest suite
├── liquidity-cashflow-engine.py    # Standalone engine entrypoint
├── main.py                         # Main execution pipeline script
├── repo_auditor.py                 # Static AST analysis governance tool
├── requirements.txt                # Python dependencies
├── LICENSE
└── README.md                       # System documentation
