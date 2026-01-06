# 📉 Climate-Adjusted Credit Risk Modelling  
**PD, LGD & Expected Loss with Income and Temperature Dynamics**

## 📌 Project Overview
This project develops an advanced **credit risk analytics framework** that integrates **borrower-level characteristics**, **regional income dynamics**, and **climate (temperature) effects** to model mortgage credit risk across economic cycles.

Moving beyond traditional static models, the analysis captures how **macroeconomic conditions and climate variability** influence:
- Probability of Default (PD)
- Loss Given Default (LGD)
- Expected Loss (EL)

The framework aligns closely with **IFRS 9, CECL, and Basel III** requirements and demonstrates how climate resilience increasingly translates into **financial resilience**.

---

## 🎯 Business & Policy Motivation
Traditional credit risk models rely heavily on borrower-specific metrics such as credit scores and leverage. However, real-world defaults are also shaped by:
- Regional economic growth
- Income volatility
- Macroeconomic cycles
- Climate-driven shocks

This project answers a critical question:

> *How do income growth and climate change reshape long-term credit risk and loss profiles across regions?*

The results provide actionable insights for **banks, regulators, risk managers, and policymakers**.

---

## 🗂️ Data Sources
The project combines multiple datasets (2001–2015):

### 1️⃣ Credit Risk Data
- Mortgage-level data including:
  - FICO score
  - Loan-to-Value (LTV)
  - Default indicator
  - Time periods

### 2️⃣ Income Data
- State-level household income
- Quarterly and yearly income growth rates
- Captures economic cycles including the **Global Financial Crisis (2008–2009)**

### 3️⃣ Climate (Temperature) Data
- Yearly average temperature by U.S. state
- Used to model climate → income → credit risk transmission

All datasets were cleaned, merged, and transformed into a final modelling table.

---

## 🧹 Data Preparation & Engineering
Key preprocessing steps include:

- Calculation of quarterly and yearly income growth rates
- Merging regional income growth with mortgage data
- Cleaning and standardising climate variables
- Construction of final modelling dataset
- Careful handling of economic cycles and temporal alignment

This ensured **economic interpretability and modelling stability**.

---

## 📊 Methodology

### 🔹 1. Probability of Default (PD)
Two logistic regression models were estimated:

**Model 2A**
- PD ~ FICO + LTV  
- Captures borrower-level structural risk

**Model 2B**
- PD ~ FICO + LTV + Income Growth  
- Introduces macroeconomic sensitivity

📈 Result:
- Improved AUC and Pseudo-R²
- Better tracking of credit cycles
- Stronger economic realism during downturns

---

### 🔹 2. Loss Given Default (LGD)
LGD was modelled using:
- LTV
- FICO
- Regional income growth

Key insights:
- LGD is **countercyclical**
- Higher income growth stabilises collateral values
- Economic downturns amplify loss severity

---

### 🔹 3. Expected Loss (EL)
Expected Loss was calculated as:EL = PD × LGD × EAD

Findings:
- EL ranges between **1%–3%**, averaging ~2%
- Losses spike during recessions
- Income growth dampens portfolio-level risk

This produces a **forward-looking loss profile** suitable for provisioning and stress testing.

---

## 🌡️ Climate–Income–Credit Risk Link
A key innovation of this project is modelling how **temperature affects income growth**, which then feeds into credit risk.

### Climate → Income
- Adaptive states (e.g. California, Nevada) benefit from moderate warming
- Vulnerable states (e.g. Louisiana, Ohio) face income stagnation

### Income → Credit Risk
- Higher income growth lowers PD and LGD
- Climate-resilient regions show declining long-term credit risk
- Climate-vulnerable regions retain structural fragility

---

## 🔮 Forward-Looking Projections (2016–2045)
Using temperature projections:
- Income growth paths were forecast
- PD and LGD term structures were generated
- Expected Loss trajectories were analysed for a representative mortgage

### Key Result:
> **Climate resilience = financial resilience**

Regions that adapt economically experience declining default risk and loss severity over time.

---

## 📈 Results
- Income growth significantly improves PD model accuracy
- LGD responds strongly to macroeconomic and climate conditions
- Expected Loss is procyclical and climate-sensitive
- Climate-adjusted models outperform static credit risk models
- Long-term regional credit inequality emerges under climate change

---

## 🧠 Key Takeaways
- Borrower fundamentals drive long-term risk
- Macroeconomic income dynamics explain credit cycles
- Climate change introduces **persistent regional credit risk divergence**
- Climate-integrated models are essential for modern risk management

---

## 🛠️ Tools & Technologies
- **Python:** pandas, numpy, matplotlib, seaborn, statsmodels
- **Modelling:** Logistic Regression, OLS
- **Evaluation:** AUC, calibration curves, RMSE
- **Environment:** Jupyter Notebook

---

## 🚀 How to Run
1. Clone the repository
2. Install required Python libraries
3. Open `Code.ipynb`
4. Run cells sequentially to reproduce results

---

## 🤝 Contributing
Contributions are welcome.  
Feel free to fork the repository and submit a pull request.

---

## 📜 License
This project is available under the **MIT License**.

---

## 📬 Contact
For questions or discussions, feel free to reach out.

📧 Email: rathore10.sonu@gmail.com
