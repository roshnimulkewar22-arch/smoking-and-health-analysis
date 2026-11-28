# Smoking and Health Analysis: Cholesterol, Blood Pressure and Heart Health

A patient-level analytics project. It explores how smoking status, age, cholesterol and blood pressure relate to each other and to health conditions. It has two parts:

1. **Power BI report** (built by following the steps below) for interactive analysis.
2. **Web dashboard** (`index.html`) that shows the same analysis in any browser.

**Live demo:** https://roshnimulkewar22-arch.github.io/smoking-and-health-analysis/

**All patient data is synthetic and for learning only. It is not real patient data, and nothing here is medical advice.**

## Files
| File | Purpose |
|---|---|
| `patient_health_data.csv` | 2,000 synthetic patients, ready to load into Power BI |
| `index.html` | Web dashboard (HTML, CSS and JavaScript, no libraries) |
| `README.md` | This guide |

## Coverage of the project brief
| Brief | Where it is covered |
|---|---|
| Smoking patterns | Smoking status split, smoking status by age group, current smoker % |
| Health conditions | Heart disease, diabetes and hypertension rates by smoking status |
| Cholesterol | Averages, categories by age group, heatmap, and by cigarettes per day |
| Blood pressure | Averages, categories by smoking status, heatmap, and by cigarettes per day |
| Trends across age groups | Five age groups compared in heatmaps and stacked charts (the data has no dates, so this is a comparison between groups, not change over time) |
| Interactive dashboard | Filters in the web dashboard, slicers and cross-filtering in Power BI |
| Data-driven insights | Written insights in the dashboard and six questions below |

## Dataset dictionary
| Column | Meaning |
|---|---|
| PatientID | Unique ID |
| Age | Age in years (18 to 85) |
| Gender | Male or Female |
| SmokingStatus | Never, Former or Current |
| CigarettesPerDay | Cigarettes per day (0 for non-current smokers) |
| BMI | Body mass index |
| TotalCholesterol | Total cholesterol in mg/dL |
| SystolicBP / DiastolicBP | Blood pressure in mmHg |
| Diabetes / HeartDisease | Yes or No |

## Derived fields
- **Age group:** 18-29, 30-44, 45-59, 60-74, 75+
- **Cholesterol category:** Desirable (below 200), Borderline (200 to 239), High (240 or more)
- **BP category:** Hypertension (140 or more systolic, or 90 or more diastolic), Pre-hypertension (120/80 or more), otherwise Normal

## Build the report in Power BI Desktop
Power BI Desktop runs on Windows. On Mac or phone, use a Windows PC or a virtual machine.

1. **Load the data.** Home → Get data → Text/CSV → choose `patient_health_data.csv` → Transform Data. In Power Query check the types: Age, Cholesterol and BP as Whole number, BMI as Decimal, the rest as Text. Rename the query `patient_health_data` and choose Close & Apply.
2. **Add calculated columns.** Table tools → New column, once for each formula below.
3. **Add measures.** Home → New measure, once for each formula below.
4. **Sort age groups.** Select the `AgeGroup` column → Column tools → Sort by column → `AgeGroupOrder`.
5. **Build the pages** (see the layout below).
6. **Make it interactive.** Insert slicers for Gender, SmokingStatus and AgeGroup. Use View → Sync slicers so they filter every page, and click a chart to cross-filter the others.
7. **Save and share.** Save as `.pbix`. Use File → Export → PDF for a printable copy, or take screenshots. Publishing to the Power BI Service needs a work or school account.

### DAX: calculated columns
```
AgeGroup =
SWITCH(TRUE(),
  patient_health_data[Age] < 30, "18-29",
  patient_health_data[Age] < 45, "30-44",
  patient_health_data[Age] < 60, "45-59",
  patient_health_data[Age] < 75, "60-74",
  "75+")

AgeGroupOrder =
SWITCH(TRUE(),
  patient_health_data[Age] < 30, 1,
  patient_health_data[Age] < 45, 2,
  patient_health_data[Age] < 60, 3,
  patient_health_data[Age] < 75, 4,
  5)

CholCategory =
SWITCH(TRUE(),
  patient_health_data[TotalCholesterol] < 200, "Desirable",
  patient_health_data[TotalCholesterol] < 240, "Borderline",
  "High")

CigsGroup =
SWITCH(TRUE(),
  patient_health_data[SmokingStatus] <> "Current", "0 (Never or Former)",
  patient_health_data[CigarettesPerDay] <= 10, "1-10",
  patient_health_data[CigarettesPerDay] <= 20, "11-20",
  "21+")

BPCategory =
IF(patient_health_data[SystolicBP] >= 140 || patient_health_data[DiastolicBP] >= 90, "Hypertension",
  IF(patient_health_data[SystolicBP] >= 120 || patient_health_data[DiastolicBP] >= 80, "Pre-hypertension", "Normal"))
```

### DAX: measures
```
Total Patients = COUNTROWS(patient_health_data)

Current Smoker % =
DIVIDE(CALCULATE([Total Patients], patient_health_data[SmokingStatus] = "Current"), [Total Patients])

Avg Cholesterol = AVERAGE(patient_health_data[TotalCholesterol])
Avg Systolic BP = AVERAGE(patient_health_data[SystolicBP])
Avg Diastolic BP = AVERAGE(patient_health_data[DiastolicBP])
Avg BMI = AVERAGE(patient_health_data[BMI])

High BP % =
DIVIDE(CALCULATE([Total Patients], patient_health_data[BPCategory] = "Hypertension"), [Total Patients])

High Cholesterol % =
DIVIDE(CALCULATE([Total Patients], patient_health_data[CholCategory] = "High"), [Total Patients])

Heart Disease % =
DIVIDE(CALCULATE([Total Patients], patient_health_data[HeartDisease] = "Yes"), [Total Patients])

Diabetes % =
DIVIDE(CALCULATE([Total Patients], patient_health_data[Diabetes] = "Yes"), [Total Patients])
```

### Suggested report pages
| Page | Visuals |
|---|---|
| 1. Overview | Cards: Total Patients, Current Smoker %, Avg Cholesterol, Avg Systolic BP, Avg BMI, High BP %. Donut: patients by SmokingStatus. 100% stacked column: SmokingStatus by AgeGroup. Slicers: Gender, SmokingStatus, AgeGroup. |
| 2. Cholesterol and BP | 100% stacked column: CholCategory by AgeGroup. 100% stacked bar: BPCategory by SmokingStatus. Two matrices: AgeGroup (rows) by SmokingStatus (columns), one with Avg Systolic BP and one with Avg Cholesterol, each with Format → Cell elements → Background color as a gradient. Scatter: X Age, Y TotalCholesterol, legend SmokingStatus. |
| 3. Health conditions and heavy smoking | Clustered column: Heart Disease % and Diabetes % by SmokingStatus. Clustered column: Avg Cholesterol and Avg Systolic BP by CigsGroup. Table: SmokingStatus with Total Patients, Avg Cholesterol, Avg Systolic BP, Avg BMI, High BP %, High Cholesterol %. |

## Questions to answer in your report
1. How many patients are current, former and never smokers, and how does this change with age?
2. Do smokers have higher cholesterol and blood pressure than never-smokers?
3. Which age group has the most hypertension and high cholesterol?
4. Is heart disease more common among smokers?
5. Does smoking affect different age groups in the same way?
6. What would you recommend to a health programme based on these findings?

## Web dashboard
Open `index.html` in a browser. Use the filters, or click **Load your CSV** to analyse your own file with the same columns. Click **Download sample CSV** to get the template.

## Deploy on GitHub Pages
Settings → Pages → Deploy from branch → main / (root).