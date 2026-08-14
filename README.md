# Econometric Forecasting: Extended Phillips Curve via Constrained Least Squares (CLS) Regression

An econometric modeling project analyzing Turkish inflation dynamics (1990–2025) using **Constrained Least Squares (CLS)** and a **KKT Matrix System** to enforce theoretical long-run economic constraints.

---

## 📌 Executive Summary

Standard OLS models often fail on volatile Turkish macroeconomic data due to structural crises. By applying a **Karush-Kuhn-Tucker (KKT)** constrained optimization framework with a Lagrange multiplier ($\lambda = 2.45$), this project locks long-run inflation expectations ($\beta = 1.00$) to produce stable, non-divergent inflation forecasts for 2027–2028.

---

## 📐 Mathematical Formulation

### 1. Extended Non-Linear Phillips Curve
$$ \pi_t = a_0 + \beta \pi_{t-1} + \alpha_1 U_t + \alpha_2 U_t^2 $$

### 2. KKT Constrained Optimization
To enforce the long-run expectation constraint ($\beta = 1.00$), the parameter vector $\mathbf{w}_{\text{cls}} = [a_0, \beta, \alpha_1, \alpha_2, \lambda]^T$ is computed by solving the linear KKT system:

$$ \mathbf{K} \cdot \mathbf{w}_{\text{cls}} = \mathbf{d} $$

* **Data & Constraint Matrix ($\mathbf{K}$):** $5 \times 5$ system integrating empirical sums and the structural constraint.
* **Target Vector ($\mathbf{d}$):** Historical macroeconomic indicators anchored by the restriction $\beta = 1.00$.

---

## 📊 Empirical Results & Forecasts

### Calibrated Model Equation
$$ \pi_t = 1.20 + 1.00 \cdot \pi_{t-1} - 0.15 \cdot U_t + 0.01 \cdot U_t^2 $$

### Inflation Forecasts (Anchored on TÜİK May 2026: 32.61%)
* **2027 Projection:** $\pi_{2027} = 33.26\%$ *(Assumed Unemployment: $8.5\%$)*
* **2028 Projection:** $\pi_{2028} = 33.90\%$ *(Assumed Unemployment: $8.2\%$)*

---

## 🛠️ Tech Stack & Data

* **Language:** Python
* **Libraries:** NumPy, Pandas, SciPy, Matplotlib
* **Data Sources:** World Bank API (`wbdata`), TÜİK (Turkish Statistical Institute)

---

## 👤 Author

* **Elif Gül Temizel** — Department of Mathematics, Istanbul Bilgi University
* **Course:** MATH 373
