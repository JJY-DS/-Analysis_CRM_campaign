# 📊  CRM Campaign Analysis

> **End-to-end marketing campaign ROI analysis using Python — from raw CRM data to actionable business insights.**

---

## 🎯 Business Objective

Evaluate the effectiveness of a May's email mailing campaign across the **DACH region** (Germany, Austria, Switzerland) by measuring customer response, revenue attribution, and return on investment.

---

## 📈 Key Results

| Metric | Value |
|--------|-------|
| Customers Targeted (Mailing List) | 17,852 |
| Customers Who Purchased (DACH, May 2025) | 18,746 |
| Mailing List Customers Who Converted | 1,213 |
| Total Revenue — May 2025 | €3,090,433.65 |
| Revenue Attributed to Campaign | €208,304.01 |
| Campaign Cost | €14,306.78 |
| **Profitability** | **€193,997.23** |
| **ROI** | **1,355.98%** |

**Conclusion:** The mailing campaign delivered a **1,355% ROI**, generating nearly €194K in net profit from a €14K investment.

---

## 🛠️ Tech Stack

- **Python** (Pandas, NumPy)
- **Jupyter Notebook**
- Data sources: CRM mailing list + retail web sales data (DACH region)

---

## 🔍 Analysis Workflow

1. **Data Ingestion** — Loaded CRM mailing list and May 2025 retail sales data
2. **Data Cleaning** — Handled missing values, standardized customer IDs (`Kontakt_ID`), resolved data type inconsistencies
3. **Data Merging** — Joined mailing list against sales transactions using unique customer identifiers
4. **Segmentation** — Filtered DACH region (DE, AT, CH) and isolated campaign-attributed purchases
5. **KPI Calculation** — Computed response rate, revenue attribution, campaign profitability, and ROI
6. **Output** — Delivered results as a structured DataFrame, exportable to CSV for stakeholder reporting

---

## 📂 Repository Structure

```
├── Mothers_day_campaign_analysis.ipynb   # Main analysis notebook
├── README.md                             # Project documentation
└── data/                                 # (data not included — proprietary)
```

---

## 💡 Skills Demonstrated

- Real-world CRM data wrangling with messy, multi-source inputs
- Business KPI definition and calculation (ROI, response rate, revenue attribution)
- Cross-dataset merging and customer-level segmentation
- Translating raw data into a board-ready business conclusion
- Working with German-language enterprise data fields (`Kontakt_ID`, `Geschlecht`, `PLZ`, `Stadt`, `Land`)

---



## 👩‍💻 Author

**Dr. Jyoti Pabbi** — Data & BI Analyst | PhD Mathematics | DACH Region  
[LinkedIn](https://www.linkedin.com/in/drjyoti25)
