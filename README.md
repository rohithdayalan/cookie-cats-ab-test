# Cookie Cats Mobile Game A/B Test Analysis

Real-world product experimentation analysis on **90,189 mobile game players** from the Cookie Cats dataset, evaluating whether moving the first progression gate from Level 30 (`gate_30`) to Level 40 (`gate_40`) impacts Day 1 retention, Day 7 retention, and player engagement.

**Tools & Stack:** Python (`pandas`, `numpy`, `statsmodels`, `scipy`, `matplotlib`)

---

## Business Question
Should the product team move the first progression gate from **Level 30** (Control) to **Level 40** (Treatment) to improve player retention?

---

## Data Quality & Experiment Validation
- **Dataset Size:** 90,189 unique players | 0 missing values | 0 duplicate user IDs
- **Outlier Removed:** 1 extreme outlier removed from `sum_gamerounds` prior to analysis (`n = 90,188`)
- **Sample Ratio Mismatch (SRM) Check:**
  - `gate_30` (Control): **44,699** players | `gate_40` (Treatment): **45,489** players
  - Chi-square test (50/50 split): **$\chi^2 = 6.92$, $p = 0.0085$** — **SRM detected.** Assignment imbalance is flagged as a caveat for engineering to investigate logging or bucketing logic before rolling out future experiments.

---

## Key Results (Two-Proportion Z-Tests)

| Metric | `gate_30` (Control) | `gate_40` (Treatment) | Diff (`gate_40 - gate_30`) | `z` / `p-value` | Result |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Day 1 Retention** | 44.82% | 44.23% | -0.59 pp | `z = -1.79`, `p = 0.074` | Not significant |
| **Day 7 Retention** | **19.02%** | **18.20%** | **-0.82 pp** | `z = -3.16`, **`p = 0.0016`** | **Significant drop** |
| **Avg Game Rounds** | 51.34 (median 17.0) | 51.30 (median 16.0) | -0.04 rounds | — | No engagement lift |

![Cookie Cats Retention Comparison](cookie_cats_retention.jpg)

---

## Product Recommendation: **Keep `gate_30` (Do Not Ship `gate_40`)**
- Moving the gate to Level 40 caused a **statistically significant 0.82 pp drop in Day 7 retention** (`p = 0.0016`) with no measurable upside in average game rounds played.
- Investigate the **Sample Ratio Mismatch (`p = 0.0085`)** in the experimentation assignment pipeline before running follow-up tests.

---

## Files Included
- `cookie_cats_ab_test.ipynb` — Complete executable analysis notebook (data validation, SRM check, two-proportion z-tests, 95% CIs, and visualization)
- `cookie_cats_retention.jpg` — Retention comparison chart
