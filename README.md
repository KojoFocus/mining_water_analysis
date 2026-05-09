# Volta River Basin — Water Quality Analysis
### Ghana · Environmental Data Science · 2025

---

## Research Question

Which sampling sites in the Volta River Basin have water contamination above WHO safe drinking water limits — and is contamination worsening over time?

---

## Background

This analysis examines water quality data collected near a gold mining operation in the Volta River Basin, Ghana. Water samples were collected from six sites at varying distances from the mine discharge point over four months. The study applies computational data analysis methods to answer a real public health question: is the water safe to drink, and is the situation improving or deteriorating?

This project is part of a broader portfolio applying data science methods to resource and environmental science — developed as preparation for PhD research in computational geoscience and environmental engineering.

---

## Dataset

| Item | Detail |
|---|---|
| Samples | 48 (6 sites × 2 readings per month × 4 months) |
| Sites | 6 (mine discharge point, downstream, upstream, village well, borehole, control) |
| Parameters | pH, turbidity, lead, arsenic, dissolved oxygen, iron, manganese, nitrate, temperature, conductivity |
| Period | January – April 2025 |
| Missing values | 3 (imputed using site-level means — equipment failure) |

**Site map:**

| Site | Description | Distance from mine |
|---|---|---|
| Site A | Upstream river — 2 km north | 2.0 km |
| Site B | Village well | 0.5 km |
| Site C | Mine discharge point — direct | 0.0 km |
| Site D | Control site | 15.0 km |
| Site E | Downstream river | 1.0 km |
| Site F | Community borehole | 3.0 km |

---

## Key Findings

**Two of six sites exceeded WHO safe drinking water limits across all four months.**

| Site | Mean Lead (ppb) | WHO Limit | Status | Total Violations |
|---|---|---|---|---|
| Site C | 21.75 | 10 ppb | ⛔ EXCEEDS — 117.5% above limit | 42 |
| Site E | 15.82 | 10 ppb | ⛔ EXCEEDS — 58.2% above limit | 22 |
| Site A | 9.00 | 10 ppb | ⚠️ Borderline (3 violations in April) | 3 |
| Site F | 5.45 | 10 ppb | ✅ Safe | 0 |
| Site B | 3.32 | 10 ppb | ✅ Safe | 0 |
| Site D | 1.49 | 10 ppb | ✅ Safe — control baseline | 0 |

**Lead at Site C is increasing.** Concentrations rose from 19.35 ppb in January to 25.05 ppb in April — a 29.5% increase over four months. The peak reading of 25.80 ppb is 158% above the WHO threshold.

**Contamination is strongly correlated with mine proximity.** Lead, arsenic, iron, and conductivity all correlate at r ≥ 0.97 — consistent with acid mine drainage releasing multiple heavy metals simultaneously from the same source.

![Lead concentration by site](charts/chart_lead_by_site.png)

---

## Charts

| Chart | What it shows |
|---|---|
| `chart_lead_by_site.png` | Mean lead concentration per site vs WHO limit |
| `chart_lead_trend.png` | Lead trend January–April for all six sites |
| `chart_heatmap.png` | All contamination parameters by site — colour-coded severity |

![Lead trend over time](charts/chart_lead_trend.png)

---

## Methods

**Tools:** Python 3 · pandas · NumPy · Matplotlib · Jupyter Notebook

**Approach:**
1. Loaded and inspected the dataset (48 rows, 16 columns)
2. Identified and imputed 3 missing values using site-level means
3. Ran descriptive statistics and grouped summaries by site and month
4. Flagged all samples exceeding WHO limits across 6 parameters
5. Analysed trend over time for each site
6. Computed Pearson correlation matrix across key parameters
7. Produced 3 publication-quality charts

**WHO limits applied:**

| Parameter | Limit |
|---|---|
| Lead | 10 ppb |
| Arsenic | 10 ppb |
| Turbidity | 5 NTU |
| Iron | 300 ppb |
| Nitrate | 10 ppm |
| pH | 6.5 – 8.5 |

---

## Repository Structure

```
volta-water-quality-analysis/
│
├── README.md                    ← You are here
├── analysis.ipynb               ← Full Jupyter notebook
│
├── data/
│   ├── volta_water_samples.csv  ← Original raw dataset (48 samples)
│   └── volta_water_cleaned.csv  ← Cleaned dataset (missing values imputed)
│
├── charts/
│   ├── chart_lead_by_site.png
│   ├── chart_lead_trend.png
│   └── chart_heatmap.png
│
└── findings/
    └── summary_report.md        ← Formal written finding (3 paragraphs)
```

---

## Formal Finding

> Water samples from 48 collection points across six sites in the Volta River Basin were analysed over four months for eleven contamination parameters. Three missing values were imputed using site-level means following documented field equipment failures.
>
> Sites C and E — located at the mine discharge point and 1 km downstream respectively — exceeded WHO safe drinking water limits for lead and arsenic across all four sampling months. Site C recorded mean lead of 21.75 ppb, representing a 117.5% exceedance of the WHO threshold of 10 ppb, with a peak reading of 25.80 ppb in April. Lead concentrations at Site C increased by 29.5% over the study period (19.35 ppb in January to 25.05 ppb in April), indicating active and worsening contamination. Lead, arsenic, iron, and conductivity were highly intercorrelated (r ≥ 0.97), consistent with a single contamination source. Sites B, D, and F recorded zero violations across all parameters.
>
> The spatial pattern of contamination — highest at the mine discharge point, decreasing with distance, and absent at the control site 15 km away — is consistent with acid mine drainage as the primary contamination source. The increasing trend at Site C over the four-month period suggests escalating rather than stable contamination. Immediate assessment of the mine discharge effluent and identification of alternative water sources for communities near Sites C and E is recommended.

---

## Skills Demonstrated

- Data cleaning and imputation strategy with documented decisions
- Descriptive statistics using pandas and NumPy
- WHO guideline-based violation flagging with boolean logic
- Time series trend analysis across multiple groups
- Pearson correlation matrix interpretation
- Publication-quality data visualisation with Matplotlib
- Research-quality written findings in the three-paragraph scientific format

---

## About

**Author:** BSc Laboratory Technology · Building computational skills for research applications in petroleum, mining, and environmental science.

**Portfolio:** [github.com/resource-science-portfolio](https://github.com/resource-science-portfolio)

This analysis is one of four projects in a computational geoscience portfolio. Other projects include well log lithology prediction, mineral grade forecasting from geochemical data, and analytical chemistry data pipelines — all applying Python-based data science methods to resource and environmental science problems.
