# 13-Week Cash Flow & Liquidity Forecasting Engine

[![Liquidity Cash Flow Engine CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/stefan931025-sys/13-Week-Cash-Flow-Direct-Indirect-Forecasting-Engine/actions)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A short-term corporate treasury and liquidity projection model in Python for forecasting 13-week direct and indirect cash flows, working capital burn rates, and cash runway.

---

## Core Features

* **Rolling 13-Week Projections:** Models direct and indirect cash flows incorporating customer receipts, vendor disbursements, payroll, and debt service obligations.
* **Liquidity Warning Triggers:** Flags weeks where projected ending cash balances drop below defined operational reserve thresholds.
* **Working Capital & Burn Analytics:** Estimates weekly net cash burn, liquid reserves, and runway duration under baseline and stressed cash conversion scenarios.
* **Variance & Scenario Auditing:** Compares baseline forecasts against simulated actual settlements to track forecast accuracy and liquidity resilience.

---

## Treasury & Liquidity Mathematics

### 1. Direct & Indirect Cash Flow Roll-Forward

$$\begin{aligned} \text{Ending Cash}_t &= \text{Beginning Cash}_t + \text{Operating Receipts}_t \\ &\quad - \text{Cash Disbursements}_t \pm \text{Financing Flows}_t \end{aligned}$$

### 2. Working Capital Burn Rate & Runway

$$\text{Runway (Weeks)} = \frac{\text{Current Liquid Reserves}}{\text{Average Weekly Net Cash Burn}}$$

---

## Repository Structure

```text
13-Week-Cash-Flow-Direct-Indirect-Forecasting-Engine/
├── .github/
│   └── workflows/
│       └── ci.yml                      # GitHub Actions automated test workflow
├── core/
│   └── scenario_engine.py              # Cash flow simulation & scenario modeling
├── src/
│   ├── indirect_cash_flow.py           # Direct/indirect reconciliation
│   └── liquidity_model.py              # Working capital & liquidity forecasting
├── tests/
│   └── test_cashflow.py                # Automated pytest suite
├── .gitignore
├── LICENSE                             # MIT License
├── liquidity-cashflow-engine.py        # Standalone engine entrypoint
├── main.py                             # Main execution pipeline script
├── README.md                           # System documentation
├── repo_auditor.py                     # Static AST analysis governance tool
└── requirements.txt                    # Python dependencies
