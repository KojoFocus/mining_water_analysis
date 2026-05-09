# Summary of Findings
## Volta River Basin Water Quality Analysis
**Ghana · January – April 2025**

---

## Study Overview

Forty-eight water samples were collected from six sites in the Volta River Basin over four months (January through April 2025), at a frequency of two samples per site per month. Each sample was tested for eleven parameters: pH, turbidity, lead, arsenic, dissolved oxygen, iron, manganese, nitrate, temperature, and electrical conductivity. Three missing values — two in turbidity and one in pH — were identified and imputed using site-level means, a decision justified by the fact that the missing readings resulted from documented field equipment failures rather than random absence. All remaining 48 records were complete after cleaning.

---

## Key Findings

**Two of six sites — Site C and Site E — consistently exceeded WHO safe drinking water limits across all four months of the study.**

Site C, located at the mine discharge point, recorded the highest mean lead concentration of 21.75 ppb — 117.5% above the WHO safe limit of 10 ppb. Peak lead at this site reached 25.80 ppb in April, the highest single reading in the entire dataset. Site C also exceeded WHO limits for arsenic (mean 14.91 ppb, limit 10 ppb), turbidity (mean 15.43 NTU, limit 5 NTU), and iron (mean 419.88 ppb, limit 300 ppb). Across all parameters combined, Site C accumulated 42 individual WHO violations — more than all other sites combined.

Site E, located 1 km downstream of the mine, recorded mean lead of 15.82 ppb (58.2% above the WHO limit) and mean arsenic of 10.81 ppb — marginally above the WHO threshold. All 8 samples from Site E exceeded WHO limits for at least one parameter.

Lead concentrations at Site C showed an increasing trend over the study period, rising from 19.35 ppb in January to 25.05 ppb in April — an increase of 29.5% across four months. This trend was not observed at sites further from the discharge point, where readings remained stable or slightly variable.

**The pattern of contamination correlates strongly with proximity to the mine discharge point.** Lead, arsenic, iron, and electrical conductivity were all highly intercorrelated (r ≥ 0.97), indicating a common contamination source. Electrical conductivity at Site C ranged from 620 to 712 µS/cm — two to three times the readings at the control site — confirming the presence of elevated dissolved solids consistent with mining runoff.

**Sites B, D, and F recorded zero WHO violations across all parameters and all months.** Site D — the control site located 15 km from the mine — recorded mean lead of 1.49 ppb, the lowest in the study, and serves as the baseline for what uncontaminated water in this basin looks like. Site A (located 2 km upstream) recorded borderline readings in April, with 3 violations, suggesting possible upstream migration of contamination.

---

## Interpretation

The spatial pattern of contamination — highest at the mine discharge point, decreasing with distance, and absent at the control site 15 km away — is consistent with the mine discharge as the primary contamination source. The strong co-occurrence of lead, arsenic, and iron (all correlated at r ≥ 0.99 with each other) is characteristic of acid mine drainage, where oxidation of sulphide minerals releases heavy metals into waterways simultaneously.

The increasing trend at Site C over the four-month period is particularly concerning. It suggests that contamination is not merely persistent but actively worsening, which may indicate escalating discharge volumes, progressive leaching from tailings, or both.

Communities drawing water from Sites C and E are consuming water with lead concentrations that are, on average, between 1.5 and 2.2 times the WHO safe limit — and up to 2.6 times at peak readings. Chronic low-level lead exposure is associated with irreversible neurological damage, particularly in children.

---

## Recommendations

1. **Immediate:** Sites C and E should be classified as unsafe for drinking and domestic use pending remediation. Alternative water supply should be identified for communities relying on these sources.
2. **Short-term:** A targeted investigation of the mine discharge point should quantify the volume and composition of effluent entering the river system.
3. **Long-term:** Monthly monitoring at all six sites should continue to track whether contamination is spreading upstream to Site A, which showed borderline readings in April.

---

## Data and Methods

| Item | Detail |
|---|---|
| Dataset | 48 samples, 6 sites, 4 months, 11 parameters |
| Missing values | 3 imputed using site-level means (equipment failure) |
| WHO limits applied | Lead 10 ppb, Arsenic 10 ppb, Turbidity 5 NTU, Iron 300 ppb, Nitrate 10 ppm, pH 6.5–8.5 |
| Tools | Python 3, pandas, NumPy, Matplotlib |
| Analysis | Descriptive statistics, WHO violation flagging, trend analysis, Pearson correlation |
| Total violations flagged | 67 across all sites and parameters |

---

*Analysis conducted as part of a computational environmental science portfolio. Dataset and full Jupyter notebook available in this repository.*
