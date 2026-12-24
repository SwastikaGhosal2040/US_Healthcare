# 02 · US Healthcare Analysis

**Analysis, notebook and dashboard by:** Swastika Ghosal

**Module:** Excel  **Dataset:** [Healthcare Dataset (Kaggle, prasad22)](https://www.kaggle.com/datasets/prasad22/healthcare-dataset)  **Column profile:** [DATA_PROFILE.md](DATA_PROFILE.md)

> ⚠️ **This dataset is synthetic.** Values are randomly generated, so almost every group looks the same. That is itself the lesson: an analyst must say "no meaningful difference" when the data shows none, instead of inventing a story.

![US Healthcare Admissions Dashboard: slicers, six KPI cards and six charts](deliverables/Dashboard.png)

*Interactive version: Dashboard sheet in [Healthcare_Analysis.xlsx](deliverables/Healthcare_Analysis.xlsx)*

---

## 1. Project description

**Business context.** A US hospital network wants a single view of its admissions: who is admitted, for what, for how long, how much is billed, and to which insurers. Management wants to know where revenue comes from and whether any condition, insurer or admission type costs more.

**Objective.** Clean 55,500 admission records, build KPIs and an interactive Excel dashboard, and test whether the apparent differences between groups are real.

**Stakeholders.** Hospital operations, finance (billing), insurance-relations team.

**Key questions**
1. What are admission volume, total billing, average bill and average length of stay (LOS)?
2. How do bill and LOS vary by medical condition, admission type, insurer and age group?
3. Which insurers bring the most revenue?
4. Are test results related to condition or medication?
5. Are there trends or seasonality in admissions?

## 2. Dataset

`healthcare_dataset.csv`: 55,500 rows × 15 columns, 1 row = 1 admission, May 2019 – May 2024.

| Column | Notes |
|---|---|
| `Name` | Random casing (`DAvId muNoZ`) |
| `Age` | 13–89 in the raw file, 18–85 after cleaning (see step 3b) |
| `Gender`, `Blood Type` | 2 and 8 categories |
| `Medical Condition` | Arthritis, Asthma, Cancer, Diabetes, Hypertension, Obesity |
| `Date of Admission`, `Discharge Date` | ISO text dates |
| `Doctor`, `Hospital` | ~40k unique values each, so useless for grouping |
| `Insurance Provider` | Aetna, Blue Cross, Cigna, Medicare, UnitedHealthcare |
| `Billing Amount` | −2,008 to 52,764 |
| `Room Number` | 101–500 |
| `Admission Type` | Elective / Urgent / Emergency |
| `Medication` | Aspirin, Ibuprofen, Lipitor, Paracetamol, Penicillin |
| `Test Results` | Normal / Abnormal / Inconclusive |

---

## 3. Data cleaning

| # | Step | How (Excel) | Result |
|---|---|---|---|
| 1 | Import | Power Query; set the two date columns to Date and `Billing Amount` to Decimal | |
| 2 | Fix name casing | Power Query → Transform → Format → **Capitalize Each Word** (or `=PROPER()`) | `David Munoz` |
| 3a | Remove exact duplicates | Home → Remove Rows → Remove Duplicates (all columns) | **534 removed → 54,966 rows** |
| 3b | Remove near duplicates | Select every column **except `Age`** → Remove Duplicates (keeps the first copy) | **4,966 more removed → 50,000 rows.** Same patient, doctor, room, dates and bill to the cent, but a different age. They cannot be two admissions |
| 4 | Negative bills | Filter `Billing Amount < 0` → add a flag column `Is_Refund` | **96 rows** (108 before removing duplicates). Exclude them from averages; keep them in a "Refunds" note |
| 5 | Round money | `=ROUND(Billing,2)` | |
| 6 | Length of stay | `LOS = Discharge Date − Date of Admission` | 1–30 days, mean 15.5 |
| 7 | Validate dates | Check that `Discharge ≥ Admission` | 0 violations |
| 8 | Age groups | `=IFS(Age<18,"<18",Age<=30,"18-30",Age<=45,"31-45",Age<=60,"46-60",Age<=75,"61-75",TRUE,"75+")` | `<18` is empty after step 3b, because those ages appear only in the duplicate copies |
| 9 | Date parts | `Year`, `Month`, `Quarter`, `YearMonth` | 2019 and 2024 are partial years |
| 10 | Bill band | <10k / 10–25k / 25–40k / 40k+ | |
| 11 | Drop analysis-useless columns from pivots | Doctor, Hospital, Room Number (keep them in the data) | |

---

## 4. Exploratory data analysis (EDA)

**Univariate**
- Histograms of Age, Billing Amount and LOS. All three are **flat (uniform)**, the fingerprint of synthetic data.
- Count of admissions by Condition, Admission Type, Insurer, Medication and Test Result. Each splits almost evenly.

**Bivariate**
- Average bill by Condition / Insurer / Admission Type / Medication (bar charts; zoom the axis to see how tiny the gaps are)
- Average LOS by Admission Type
- Test Results by Condition (100% stacked bar)
- Age vs Billing scatter (r ≈ 0)

**Time**
- Monthly admissions trend (line). Mark 2019 and 2024 as partial years.
- Revenue by Year × Insurer (clustered column)

**Multivariate**
- Condition × Age-group heat map of admission counts
- Condition × Insurer pivot of average bill

**Dashboard**
- Slicers: Year, Condition, Insurer, Gender, Admission Type
- KPI cards: Admissions, Revenue, Average bill, Average LOS, % Emergency, % Abnormal
- Charts: monthly trend, revenue by insurer, condition mix, test-result mix, age groups, admission-type share

---

## 5. Testing

**A. Data-validation tests**

| Test | Pass condition |
|---|---|
| Row count after dedup | 50,000 (54,966 means step 3b was skipped) |
| `COUNTIFS` of duplicates on all columns except `Age` | 0 |
| No Discharge before Admission | 0 rows |
| Pivot revenue = `SUMIFS` on the clean table | Equal |
| Every category value is valid (pivot of distinct values) | 6 conditions, 5 insurers, 3 admission types |

**B. Statistical tests** (ToolPak: ANOVA Single Factor, t-Test; Chi-square with `CHISQ.TEST`)

| Hypothesis | Test | Result |
|---|---|---|
| H₀: average bill is the same across the 6 conditions | One-way ANOVA | p = 0.15. **Fail to reject:** the gap is only $25,285 (Cancer) to $25,838 (Obesity), about 2.2% |
| H₀: test result is independent of condition | Chi-square (`CHISQ.TEST`) | p = 0.21. **Fail to reject:** no relationship |
| H₀: LOS is the same for Emergency vs Elective | t-test | 15.60 vs 15.52 days, p = 0.40. No difference |
| H₀: Age and bill are uncorrelated | `CORREL` | r = −0.001. No relationship |

**Teaching point:** run the ANOVA again on the 54,966 rows left after step 3a and p drops to about 0.047, which looks "significant". The near duplicates create that result by counting the same bills twice. Clean first, then test, and always report the size of the difference as well as the p-value.

---

## 6. Observations (from this data)

1. **Volume and revenue:** 50,000 admissions after cleaning; **$1.28 billion billed**; average bill **$25,606**; average stay **15.5 days**.
2. **Every group is almost identical:** average bill by condition ranges only $25.3k–$25.8k; by insurer $25.5k–$25.7k; by admission type $25.6k–$25.7k.
3. **Balanced mix:** each condition is about 16.6% of admissions, each insurer about 20%, each admission type about 33%.
4. **Test results** are about one-third Normal / Abnormal / Inconclusive for every condition (chi-square p = 0.21).
5. **Volume trend:** about 10k admissions in each full year (2020–2023), with no growth and no seasonality.
6. **Data quality:** 5,500 duplicate rows (10%), of which only 534 are exact copies. The other 4,966 differ in age alone and would overstate billing by $126 million. There are also 96 negative bills after cleaning. Name casing and hospital names ("LLC Smith") show the data is generated.
7. Average patient age is about 51.5 in every condition, which is medically unrealistic (asthma usually skews younger). This is more evidence that the data is synthetic.

## 7. Recommendations

1. **Fix data capture first:** dedupe at source by matching on patient, doctor, dates and bill instead of the whole row, block negative bills unless they are coded as refunds, and standardise names.
2. **Don't make pricing or insurer decisions from this data.** No group differs by more than ~2.2%, and none of the gaps is statistically significant.
3. **Add the fields that would make the analysis actionable:** diagnosis codes (ICD), procedure codes, readmission flag, cost (not only billing), payer-paid amount and real hospital IDs.
4. **Monitor capacity:** about 10k admissions a year with a stable 15.5-day stay gives a predictable bed-day demand (~420 beds occupied on average) for planning.
5. **Reuse the dashboard** as a template. It will become insightful once it's connected to real data.

## 8. Deliverables

| File | What it contains |
|---|---|
| [deliverables/Healthcare_Analysis.xlsx](deliverables/Healthcare_Analysis.xlsx) | **Required.** Excel workbook: Raw → Clean → Pivots → EDA → Tests → Dashboard → Insights. Needs Excel 2021 or Microsoft 365; click **Enable Editing** so the pivots and slicers load |
| [deliverables/LIMITATIONS.md](deliverables/LIMITATIONS.md) | **Required.** Short note on the limitations of synthetic data |
| [deliverables/Dashboard.png](deliverables/Dashboard.png) | Extra: image of the Excel dashboard |
| [US_Healthcare_Analysis.ipynb](US_Healthcare_Analysis.ipynb) | Extra: Python notebook covering the same analysis in 23 steps, with charts and statistical tests |
| [data/healthcare_dataset_cleaned.csv](data/healthcare_dataset_cleaned.csv) | Extra: cleaned dataset, 50,000 rows × 24 columns |
