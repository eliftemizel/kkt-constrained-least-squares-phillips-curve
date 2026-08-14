# Econometric Forecasting: Extended Phillips Curve via Constrained Least Squares (CLS) Regression

## 📌 Project Summary
Standard OLS models fail on volatile Turkish macroeconomic data (1990–2025) due to structural crises. This project uses **Constrained Least Squares (CLS) Regression** via a **5x5 KKT Matrix System** to enforce long-run economic rules ($\beta = 1.00$) and generate stable inflation forecasts for **2027–2028**.

---

## 🧮 Model & Results

* **Methodology:** Implemented a **Polynomial Regression Model** with integrated structural expectation constraints using Lagrange Multipliers ($\lambda = 2.45$).
* **Calibrated Model:** 
  $$\pi_t = 1.20 + 1.00 \cdot \pi_{t-1} - 0.15 \cdot U_t + 0.01 \cdot U_t^2$$
* **Forecasts (Anchored on TÜİK May 2026 Inflation: 32.61%):**
  * **2027:** $\pi_{2027} = 33.26\%$ (Unemployment: 8.5%)
  * **2028:** $\pi_{2028} = 33.90\%$ (Unemployment: 8.2%)

---

## 🛠 Tech Stack
* **Language:** Python
* **Libraries:** NumPy, Pandas, SciPy, Matplotlib
* **Data Sources:** World Bank API (`wbdata`), TÜİK

---

## 👤 Author
**Elif Gül Temizel** — Department of Mathematics, Istanbul Bilgi University
