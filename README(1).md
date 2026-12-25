# Smoking and Health Analysis Dashboard

**Project:** Sapphire IQ — Smoking and Health Analysis Dashboard  
**Domain:** Healthcare Analytics  
**Workbook:** Microsoft Excel (`.xlsx`)  
**Dataset:** Patient-level CSV supplied with the project brief  
**Scope:** Educational and exploratory analysis; not a diagnostic or causal study.

## 1. Project overview

This project turns the supplied patient-level dataset into an interactive Excel dashboard for exploring smoking status, recorded health conditions, organ categories, blood pressure, cholesterol, age groups and estimated smoking exposure. The workbook contains a dashboard, cleaned data, objective-level analysis, pivot-style summary tables and a separate untouched copy of the source data.

## 2. Problem statement

Management needs a clear overview of patient smoking habits and selected health indicators, with the ability to compare patterns across age groups and clinical categories. The analysis is descriptive: the data do not establish that smoking caused any recorded condition and should not be used to diagnose an individual.

## 3. Project objectives

1. **Overall patient health KPIs:** total patients, current smokers, patients with a recorded organ category and patients with a recorded health condition.
2. **Calculated columns:** age groups and blood-pressure risk categories, plus an estimated smoking-exposure measure to support Objective 4.
3. **Smoking patterns and health indicators:** average cigarettes per day by smoking status, organ-wise condition distribution, smoking-status distribution and average cholesterol by BP risk category.
4. **Demographics and health patterns:** current smokers by age group and recorded-condition distribution across estimated smoking-exposure levels.

All four objectives are addressed in the `Data Analysis`, `Pivot Tables - Summary` and `Dashboard` worksheets.

## 4. Dataset description

- **Rows:** 10,000 patient records
- **Original columns:** 15
- **Patient ID:** unique for all 10,000 rows
- **Age range:** 18–85 years
- **Diagnosis date range:** 2021-01-01 to 2026-09-30
- **Fields:** patient ID, age, gender, region, diagnosis date, smoking status, cigarettes per day, years smoking, diagnosed organ, health condition, total cholesterol, systolic and diastolic BP, BMI and resting heart rate.

The original CSV is preserved as `Original_Dataset.csv` and is also included in the workbook's `Original Data` sheet. The source file was not edited.

## 5. Data cleaning and preparation

- Checked all columns for missing values: **0 missing cells** were present in the source; no imputation was required.
- Checked exact duplicate rows and duplicate patient IDs: **0 duplicate rows** and **0 duplicate IDs** were found.
- Parsed `Diagnosis_Date` as a date and retained numeric measurements as numeric values.
- Preserved the source's categorical labels, including `No Recorded Organ Condition` and `No Diagnosed Condition`.
- Added `Age_Group`, `BP_Risk_Category`, `Estimated_Smoking_Exposure_Pack_Years`, `Smoking_Exposure_Level`, `Diagnosis_Year`, `Diagnosis_Month`, `Has_Recorded_Organ` and `Has_Health_Condition`.
- No records were removed based on statistical outlier rules; no validated exclusion thresholds were provided in the brief.

### Calculated-column definitions

**Age Group**
- 18–29
- 30–44
- 45–59
- 60+

**BP Risk Category** (operational grouping for this dashboard; the brief does not specify numeric cut-offs)
- **High:** systolic BP ≥130 mmHg **or** diastolic BP ≥80 mmHg.
- **Elevated:** systolic BP 120–129 mmHg **and** diastolic BP <80 mmHg.
- **Lower Range:** systolic BP <120 mmHg **and** diastolic BP <80 mmHg.

**Estimated smoking exposure**
- Pack-years = `(Cigarettes_Per_Day × Years_Smoking) ÷ 20`.
- Exposure bands: Low (<5), Moderate (5–15), High (>15).
- Never-smokers are assigned zero pack-years.
- **Former smokers are marked “Not estimable”.** The supplied file records zero current cigarettes per day for former smokers but does not provide their historical average daily cigarette consumption. Treating that zero as lifetime smoking intensity would understate their past exposure. Consequently, former smokers are excluded from pack-year band comparisons rather than assigned a misleading estimate.

## 6. KPI definitions

| KPI | Definition |
|---|---|
| Total patients | Count of nonblank patient records (Patient_ID is unique) |
| Current smokers | Count where `Smoking_Status = Current Smoker` |
| Patients with recorded organ category | Count where `Diagnosed_Organ` is not `No Recorded Organ Condition` |
| Patients with recorded health condition | Count where `Health_Condition` is not `No Diagnosed Condition` |
| Average cigarettes/day | Arithmetic mean of `Cigarettes_Per_Day` within each smoking-status group |
| Average cholesterol by BP category | Arithmetic mean of `Total_Cholesterol_mg_dL` within each BP Risk Category |

Dashboard KPI cards are formula-linked to the cleaned data and respond to the Gender, Region and Smoking Status dropdown filters. The workbook uses Excel dropdown filters rather than native Power BI slicers; chart summaries are full-dataset views and the dashboard dropdowns dynamically filter the KPI cards.

## 7. Key findings

1. **Smoking status:** 3,015 patients (30.1%) are current smokers, 2,722 (27.2%) are former smokers and 4,263 (42.6%) have never smoked.
2. **Smoking intensity:** current smokers report an average of **17.1 cigarettes per day**. Former and never smokers have zero in the current-cigarettes-per-day field, which is not a measure of former smokers' historical intensity.
3. **Organ records:** among patients with both a recorded organ category and a recorded health condition, **Lungs** are the most frequent organ category (1,956 of 4,535 records, 43.1%), followed by Heart (1,218), Liver (769) and Kidneys (592).
4. **BP and cholesterol:** average cholesterol is 195.4 mg/dL for Lower Range, 195.7 mg/dL for Elevated and 197.8 mg/dL for High BP risk. The observed group means are relatively close.
5. **Age and exposure:** the 60+ group contains the largest number of current smokers (1,124; 37.3% of current smokers). Recorded-condition counts across the estimable exposure bands are Low: 3,093, Moderate: 563 and High: 566. The Low band includes never-smokers with zero estimated pack-years, so these counts must not be interpreted as a dose-response comparison.

## 8. Recommendations

1. **Prioritize follow-up review of patients with recorded lung conditions.** Lung conditions are the largest organ-specific group in this dataset. Review the underlying clinical categories and care pathways with qualified clinical stakeholders rather than inferring causation from this descriptive analysis.
2. **Improve smoking-history capture.** Collect historical average cigarettes per day and quit date for former smokers so cumulative exposure can be estimated more credibly. Current daily consumption alone cannot reconstruct former smokers' pack-years.
3. **Use the age and BP summaries to guide further investigation, not clinical decisions.** The 60+ age band has the largest count of current smokers, while mean cholesterol differs only modestly by the dashboard's BP bands. Validate patterns against a larger, clinically contextualized dataset before policy or care changes.

## 9. Dashboard features

- Four KPI cards: total patients, current smokers, recorded organ category and recorded health condition.
- Dropdown filters for Gender, Region and Smoking Status (KPI cards recalculate).
- Charts for smoking-status distribution, average cigarettes/day by status, recorded conditions by organ, average cholesterol by BP risk, current smokers by age group and recorded conditions by estimated exposure band.
- `Cleaned Data` and `Original Data` are separate filterable Excel tables.
- `Data Analysis` documents all four objectives, calculated-column rules, quality checks and key outputs.
- `Pivot Tables - Summary` contains pivot-style cross-tabulations and grouped summaries used to support the charts.

## 10. How to use the workbook

1. Open `Smoking_Health_Analysis_Dashboard.xlsx` in Microsoft Excel (desktop Excel recommended).
2. Select values in the yellow dropdown cells beside Gender, Region and Smoking Status at the top of the Dashboard. Choose `All` to reset a filter.
3. The four KPI cards update based on the selected filters. The charts show overall dataset summaries.
4. Use the `Cleaned Data` and `Original Data` table filter arrows to inspect individual records.
5. Review `Data Analysis` for objective-by-objective definitions and findings; use `Pivot Tables - Summary` for the underlying grouped counts and means.

## 11. Limitations

- The dataset is a single patient-level extract; no sampling design, follow-up outcomes or population weights are supplied.
- The BP cut-offs are explicit dashboard conventions because the brief does not define thresholds.
- Former-smoker historical cigarettes/day are unavailable, so their pack-years cannot be estimated. Exposure-band summaries therefore exclude former smokers.
- The Low exposure band combines never-smokers (zero pack-years) and current smokers with estimated exposure below five pack-years; group counts are not a clean dose-response comparison.
- The brief requests Power BI, but this deliverable is implemented in Excel as requested for submission. Native Power BI slicers are not present; Excel dropdown filters control the KPI formulas.
- The analysis is descriptive and cannot establish causality, risk prediction or diagnosis.

## 12. Tools and technologies

- Python, pandas and NumPy for validation, cleaning and statistical summaries.
- openpyxl for Excel workbook creation, formulas, tables, charts and dropdown validation.
- Matplotlib for the dashboard PNG preview.
- ReportLab for PDF export.
- Microsoft Excel-compatible `.xlsx`, CSV and Markdown deliverables.

## 13. GitHub submission structure

Recommended repository layout:

```text
smoking-health-analysis-dashboard/
├── README.md
├── Original_Dataset.csv
├── Smoking_Health_Analysis_Dashboard.xlsx
├── Dashboard_Screenshot.png
└── Smoking_Health_Dashboard.pdf
```

The GitHub submission guide requires a **public repository**, a complete README, the working dashboard file, a screenshot or PDF export and the untouched original dataset. Upload these five deliverables, check the public repository in an incognito window, and submit the repository's main page URL (not an individual file or cloud-drive link).
