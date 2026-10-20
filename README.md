# National Trends in Oral Cavity Cancer, Sepsis, and CDI Hospitalizations (2011–2020)

An administrative healthcare informatics and longitudinal epidemiological pipeline tracking divergent trends, economic utilization, and classification discontinuities across infectious and oncologic burdens in the United States.

## 📌 Project Overview
This repository hosts the data-processing architecture and trend-modeling logic used to analyze a decade of parallel healthcare surveillance data. The study contrasts the longitudinal trajectories of three high-burden, policy-relevant indicators: **Sepsis hospitalizations**, **Clostridioides difficile infections (CDI)**, and **Oral cavity/pharyngeal cancer incidence**. 

The engineering framework actively addresses multi-registry integration and handles structural shifts caused by national diagnostic coding transitions.

## 🛠️ Data Infrastructure & Integration Logic
The data pipeline synthesizes information across four major national administrative health registries using distinct population- and discharge-based denominators:

1. **Healthcare Cost and Utilization Project (HCUP)**: Extracted longitudinal inpatient data via the National Inpatient Sample (NIS) and HCUP Fast Stats to isolate discharge-based rates per 10,000 discharges.
2. **CDC WONDER**: Ingested age-adjusted oral cavity and pharyngeal cancer incidence data (ICD-O-3 site codes C00–C14) mapped relative to the general U.S. population (per 100,000 residents).
3. **AHRQ Infrastructure Redesign**: Implemented longitudinal discharge weights to sustain statistical consistency across the historical survey redesign window.
## 📊 ICD-9 to ICD-10 Coding Discontinuity Mitigation
A core component of this pipeline is its accounting for the mandatory October 2015 nationwide transition from ICD-9-CM to ICD-10-CM coding maps. Sepsis data integration handles this structural boundary by bridging legacy frameworks:
* **Pre-2016 Mapping**: HCUP Clinical Classifications Software (CCS) Category 2 (Septicemia).
* **Post-2016 Mapping**: HCUP CCS Refined (CCSR) Category INF002 (Septicemia).

## 🚀 Statistical Implementation & Biostatistical Insights
* **Trend Analysis**: Temporal analytics executed via ordinary least squares (OLS) linear modeling to characterize decade-long directional vectors.
* **Economic Normalization**: Inflation-adjusted mean hospitalization costs per stay using the Medical Consumer Price Index (expressed in 2020 USD).
* **Key Findings**: 
  * Sepsis hospitalizations demonstrated an aggressive annual escalation ($\beta = +46.51$ per 10,000 discharges/year, $R^2 = 0.977, P < .001$).
  * CDI hospitalizations displayed a significant post-2015 peak-and-decline contraction ($\beta = -4.03, $R^2 = 0.679, P = .003$), tracking institutional antimicrobial stewardship policies.
  * Oral cancer baselines remained statistically stable ($\beta = +0.055, P = .058$), reflecting counterbalancing currents of rising HPV-mediated and falling tobacco-related head and neck malignancies.

## 📁 Repository Schema
## 📜 Academic Reference & Preprint
This descriptive surveillance framework highlights parallel public health indicators to inform resource planning, infection control barriers, and oncology-associated complication vulnerabilities.

