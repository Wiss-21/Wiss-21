<div align="center">
  <img src="assets/banner.svg" alt="Wissam Ezzedine checks the numbers. Data Analyst, Machine Learning, SQL, Claude tools." width="100%">
</div>

<div align="center">

[![Portfolio](https://img.shields.io/badge/PORTFOLIO-14171C?style=for-the-badge&logo=netlify&logoColor=4FACF5)](https://wissam-ezzedine.netlify.app)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-14171C?style=for-the-badge&logo=linkedin&logoColor=4FACF5)](https://www.linkedin.com/in/wissam-ezzedine)
[![Email](https://img.shields.io/badge/EMAIL-14171C?style=for-the-badge&logo=microsoftoutlook&logoColor=4FACF5)](mailto:wissamezzedine123@outlook.com)
[![CV](https://img.shields.io/badge/CV-14171C?style=for-the-badge&logoColor=4FACF5)](https://github.com/Wiss-21/Wiss-21/raw/main/Wissam-Ezzedine-CV.pdf)

</div>

```js
const wissam = {
  studying: "MSc Business Analytics & Data Science @ IE University, Madrid (2026-2027)",
  before:   "BCom Business Technology Management @ Concordia (2022-2026)",
  focus:    ["decision-ready analysis", "applied machine learning", "SQL on messy multi-table data"],
  stack:    ["Python", "SQL (DuckDB)", "LightGBM", "scikit-learn", "Streamlit", "Tableau"],
  habit:    "state what each result cannot say, then have a reviewer agent try to break it",
};
```

## ◆ Featured

<table>
<tr>
<td width="62%" valign="top">

**[Luxury Resale ML](https://github.com/Wiss-21/luxury-resale-ml)**: price and sell-through models on 934,815 luxury resale listings. Four reproducible notebooks, every score measured on products the model never saw.

- **Price model:** R² 0.51 (range 0.50 to 0.53) against 0.39 for the best simple baseline. Typical error is 9.8 points.
- **Intervals:** my 80% prediction intervals covered 74% of listings until I calibrated them, then 81%.
- **Sell-through:** listing attributes alone reach an AUC of 0.73. Adding same-day price signals lifts it to 0.82, which describes a snapshot and cannot forecast a sale.
- **Reviewed:** three rounds by my own reviewer agent, which flagged overstated claims in my first drafts.

[→ Repository](https://github.com/Wiss-21/luxury-resale-ml)

</td>
<td width="38%" valign="top">

**Question**<br>
How much of its estimated retail price does a listing ask for, and what goes with a listing being marked sold?

**Stack**<br>
`Python` `LightGBM` `SHAP` `k-means` `association rules` `conformal intervals`

**Limit**<br>
Asking prices on one day, not sale prices. No condition, age or listing date in the data.

</td>
</tr>
</table>

## ◆ More builds

<table>
<tr>
<td width="50%" valign="top">

**[Gucci Across Markets](https://github.com/Wiss-21/gucci-market-analysis)**<br>
The same Gucci item across seven websites (32,449 listings). For the typical item, Hong Kong is 44% above Germany before tax and the US 40%.<br>
`Python` `DuckDB` `ECB API`

</td>
<td width="50%" valign="top">

**[Bank Loans](https://github.com/Wiss-21/bank-loan-targeting)**<br>
Which clients should a bank lend to? Among 36 to 60 month loans, the top third by loan size against balance is 27.9% bad, the bottom third 4.8%.<br>
`Python` `DuckDB` `k-means` `logistic regression`

</td>
</tr>
<tr>
<td valign="top">

**[Olist Review Risk](https://github.com/Wiss-21/olist-review-dashboard)** · [live app](https://olist-review-wissam.streamlit.app)<br>
LightGBM review-risk model on 94k orders. Orders more than 7 days late get a 79.8% bad-review rate, against 8.9% for orders 7+ days early.<br>
`Streamlit` `LightGBM` `VADER`

</td>
<td valign="top">

**[Lucent Nudge Lab](https://github.com/Wiss-21/lucent-nudge-experiment)** · [live app](https://lucent-nudge-wissam-ezzedine.streamlit.app/)<br>
Power-analysis and experiment planner for the beta of my iOS app. It shows how checking results daily inflates false positives from 5% to over 20%.<br>
`Streamlit` `statsmodels` `scipy`

</td>
</tr>
<tr>
<td valign="top">

**[Madrid Airbnb](https://github.com/Wiss-21/madrid-airbnb-sql)**<br>
SQL deep-dive on 23k listings and 8.4M calendar rows. The top 10% of hosts list 53.3% of all listings.<br>
`DuckDB` `CTEs` `window functions`

</td>
<td valign="top">

**[Europe's Top 5 Leagues](https://github.com/Wiss-21/top5-leagues-dashboard)** · [live dashboard](https://public.tableau.com/app/profile/wissam.ezzedine2939/viz/EuropesTop5Leagues-2025_26/SeasonSnapshot)<br>
Tableau dashboard on data I pulled from a REST API. Home win rate runs from 49% (La Liga) to 39% (Serie A), but the gap is not statistically significant (p = 0.07).<br>
`Tableau` `Python` `REST API`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[Cars 2025](https://github.com/Wiss-21/cars-2025-analysis)**<br>
Exploratory analysis of 1,218 cars: electric cars have the fastest median 0-100 km/h time (about 5.2 s) and diesel the slowest (about 11 s).<br>
`pandas` `seaborn`

</td>
</tr>
</table>

## ◆ Claude tools I built

Small, reusable pieces for working with Claude on my own analyses. Details and one-line explanations on my [portfolio](https://wissam-ezzedine.netlify.app/#tools).

| Type | Name | What it does |
| --- | --- | --- |
| MCP server | [data-explorer](https://github.com/Wiss-21/data-explorer-mcp) | Lets Claude profile and query a folder of CSV or Parquet files with SQL, read-only and confined to that folder |
| MCP server | [fx-rates](https://github.com/Wiss-21/fx-rates-mcp) | Official ECB exchange rates for any date, validating every input and contacting only one host |
| MCP server | [portfolio-check](https://github.com/Wiss-21/portfolio-toolkit) | Checks a project before it goes public: raw data, secrets, personal paths, failing notebooks, untraceable README numbers |
| MCP server | [berka-bank](https://github.com/Wiss-21/bank-loan-targeting/tree/main/mcp-server) | Read-only queries over the bank dataset, with a bad-loan-rate calculator that always returns a 95% range |
| Skill | [question-first-analysis](https://github.com/Wiss-21/bank-loan-targeting/tree/main/claude-tools/skills/question-first-analysis) | Start from the business decision, check the data before modelling, end with a recommendation and its limits |
| Skill | [dataset-audit](https://github.com/Wiss-21/portfolio-toolkit/tree/main/skill/dataset-audit) | A fixed first-pass audit of any new dataset, ending with what the data cannot answer |
| Skill | [case-study-writer](https://github.com/Wiss-21/portfolio-toolkit/tree/main/skill/case-study-writer) | Turns a finished project into a checked write-up, with every number traced to results |
| Agent | [analysis-reviewer](https://github.com/Wiss-21/bank-loan-targeting/tree/main/claude-tools/agents) | A read-only second Claude that audits a finished analysis against an eight-point checklist |
| Agent | [ml-model-reviewer](https://github.com/Wiss-21/luxury-resale-ml/tree/main/claude-tools/agents) | The same for machine-learning projects: leakage, validation, baselines, uncertainty, claims against evidence |

## ◆ Toolkit

![Python](https://img.shields.io/badge/Python-14171C?style=flat-square&logo=python&logoColor=4FACF5)
![SQL](https://img.shields.io/badge/SQL-14171C?style=flat-square&logo=postgresql&logoColor=4FACF5)
![DuckDB](https://img.shields.io/badge/DuckDB-14171C?style=flat-square&logo=duckdb&logoColor=4FACF5)
![pandas](https://img.shields.io/badge/pandas-14171C?style=flat-square&logo=pandas&logoColor=4FACF5)
![scikit-learn](https://img.shields.io/badge/scikit--learn-14171C?style=flat-square&logo=scikitlearn&logoColor=4FACF5)
![LightGBM](https://img.shields.io/badge/LightGBM-14171C?style=flat-square&logoColor=4FACF5)
![Streamlit](https://img.shields.io/badge/Streamlit-14171C?style=flat-square&logo=streamlit&logoColor=4FACF5)
![Tableau](https://img.shields.io/badge/Tableau-14171C?style=flat-square&logo=tableau&logoColor=4FACF5)
![Power BI](https://img.shields.io/badge/Power_BI-14171C?style=flat-square&logo=powerbi&logoColor=4FACF5)
![Jupyter](https://img.shields.io/badge/Jupyter-14171C?style=flat-square&logo=jupyter&logoColor=4FACF5)
![Git](https://img.shields.io/badge/Git-14171C?style=flat-square&logo=git&logoColor=4FACF5)
![MCP](https://img.shields.io/badge/MCP-14171C?style=flat-square&logoColor=4FACF5)

Also: Swift / Xcode · SHAP · statsmodels · REST APIs · Excel

## ◆ Background

| | |
| --- | --- |
| **IE University**, Madrid | MSc Business Analytics & Data Science · 2026-2027 |
| **Concordia University** | BCom Business Technology Management · 2022-2026 |
| **Languages** | English, French, Arabic (native or bilingual) |

---

<div align="center">
<sub>Every number in these projects traces to a results file in the repository. If one doesn't, tell me.</sub>
</div>
