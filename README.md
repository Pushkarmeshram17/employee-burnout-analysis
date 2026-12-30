# Employee Burnout Analysis and Prediction

A supervised learning (regression) project that analyzes **22,750 employee records** to predict **Burn Rate (`0.0` to `1.0`)**, identify the strongest drivers of burnout, and recommend practical, ethical actions for organizations.

> **Ethical Principle:** Burnout predictions must only be used to **support employees** (workload rebalancing, WFH access, confidential check-ins) — never to punish, rank, evaluate, or terminate them.

---

## Project Structure

```text
employee-burnout-analysis/
├── data/
│   └── employee_burnout.xlsx                      # Raw dataset (22,750 rows × 9 cols)
├── notebooks/
│   └── employee_burnout_analysis.ipynb            # Fully executed analysis notebook
├── reports/
│   ├── employee_burnout_analysis.html             # Exported HTML report
│   ├── figures/                                   # 10 high-DPI EDA & evaluation charts
│   ├── metrics_summary.json                       # Key final metrics & best params
│   ├── model_comparison_cv.csv                    # 5-fold CV comparison (all 7 models)
│   ├── imputation_comparison.csv                  # Leakage-free imputation experiment
│   ├── test_evaluation.csv                        # Untouched test-set metrics
│   ├── test_completeness_audit.csv                # Test error by feature completeness
│   ├── test_subgroup_audit.csv                    # Fairness/bias audit across subgroups
│   ├── permutation_importance.csv                 # Model-agnostic test importance
│   └── ridge_coefficients.csv                     # Standardized linear coefficients
├── presentation/
│   ├── Employee_Burnout_Analysis_and_Prediction.pptx  # Final 16:9 PowerPoint (with clickable GitHub link)
│   ├── Employee_Burnout_Presentation.pdf              # Final 12-slide PDF deck
│   ├── Employee_Burnout_Presentation.html             # Interactive browser slide deck
│   ├── screenshots/                                   # Executed notebook screenshots
│   └── slides_preview/                                # Rendered slide PNGs
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Key Results Summary

- **Dataset:** 22,750 unique employees (9 columns), 0 duplicates. Dropped `Employee ID` and **1,124 rows** missing target `Burn Rate` (never impute target labels). Kept **21,626 labeled rows** (80/20 stratified split: `17,300` train / `4,326` test).
- **Date of Joining:** All dates fall within 2008 and show zero signal (`|r| < 0.01`, `p > 0.4`), so date-derived columns were excluded after EDA verification.
- **Imputation Without Leakage:** All preprocessing (`IterativeImputer` + `StandardScaler` + `OneHotEncoder`) is fitted strictly inside scikit-learn `Pipeline`s. On 5-fold CV, `IterativeImputer` reduced Ridge RMSE by **13.1%** vs. median imputation (`0.0711 → 0.0618`).
- **Best Model:** **Tuned `HistGradientBoostingRegressor`** (`learning_rate=0.03`, `max_iter=450`, `max_depth=8`, `max_leaf_nodes=31`, `min_samples_leaf=40`).

| Model | Test MAE | Test RMSE | Test R² |
| --- | ---: | ---: | ---: |
| Baseline (`DummyRegressor`, mean) | 0.16004 | 0.19925 | 0.0000 |
| Tuned Ridge | 0.04877 | 0.06093 | 0.9065 |
| **Tuned HistGradientBoosting (clipped `[0, 1]`)** | **0.04637** | **0.05845** | **0.9140** |

- **Error reduction vs. Baseline:** **−71.0% MAE**, **−70.7% RMSE**.
- **Completeness Audit (Test R²):** Complete rows `0.9297` (`n=3,714`) · Missing `Resource Allocation` only `0.9224` (`n=228`) · Missing `Mental Fatigue Score` only `0.8044` (`n=349`) · Missing both `0.5300` (`n=35`).
- **Subgroup Fairness Audit:** Absolute prediction bias `< 0.0015` across `Gender`, `Company Type`, and `WFH Setup Available`.
- **Operational Check (Without Mental Fatigue Score):** `5-Fold CV R² = 0.7388`, `RMSE = 0.1011`, `MAE = 0.0811`.

---

## Top Drivers & Recommendations

1. **Mental Fatigue Score** is the dominant predictor (permutation ΔRMSE `+0.1714`, standardized Ridge `+0.1399`).
2. **Resource Allocation** is the strongest controllable lever (ΔRMSE `+0.0528`, Ridge `+0.0569`). Moving from level 1 → 10 raises average Burn Rate from `~0.14` to `~0.90`.
3. **Seniority nuance:** Raw `Designation` correlates `+0.74` with Burn Rate, but its conditional Ridge coefficient is `−0.0045` once workload and fatigue are accounted for — **overload drives senior burnout, not title alone**.
4. **WFH Setup Available** reduces average Burn Rate overall (`0.518 → 0.396`), with the biggest buffer at **mid-level Designations 2–3 (~0.08–0.09 gap)**.

### Practical Actions
1. **Cap and rebalance high `Resource Allocation` (≥ 7)** before fatigue compounds.
2. **Expand WFH setup availability**, prioritizing the 46% without WFH and mid-level roles (Designations 2–3).
3. **Run short, voluntary, confidential fatigue check-ins** (lifts predictive R² from `0.74 → 0.93`).
4. **Monitor team-level workload equity** rather than spotlighting individuals.
5. **Enforce strict support-only governance** (no punitive use, regular fairness audits).

---

## How to Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/Pushkarmeshram17/employee-burnout-analysis.git
cd employee-burnout-analysis

# 2. (Optional) Create & activate a virtual environment
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# macOS / Linux:
# source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Open and run the Jupyter notebook
jupyter notebook notebooks/employee_burnout_analysis.ipynb
```

To re-execute the notebook headlessly from top to bottom:

```bash
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=300 notebooks/employee_burnout_analysis.ipynb
```

---

## Limitations

- Single-year (`2008`) cross-sectional snapshot; no multi-year tenure or trend tracking.
- Missing organizational variables such as overtime hours, manager support, leave history, and compensation.
- Observational correlations indicate association rather than proof of causation; interventions should be piloted and evaluated over time.
