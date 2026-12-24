# Limitations: this dataset is synthetic

The records in `healthcare_dataset.csv` are randomly generated. They do not describe real patients, hospitals or insurers. Use `Healthcare_Analysis.xlsx` as a demonstration of method and a dashboard template, not as evidence about US healthcare.

## Signs that the data is generated

- **Flat distributions.** Age (18 to 85), bill (up to $50k) and length of stay (1 to 30 days) are spread almost evenly. Real bills and stays are usually skewed, with many small values and a few very large ones.
- **Near-equal groups.** Each condition is about 17% of admissions, each insurer about 20% and each admission type about 33%.
- **No clinical pattern.** Average age is between 51.4 and 51.7 for every condition, and test results split roughly into thirds whatever the condition or medication.
- **Implausible names.** Hospitals have names such as "LLC Smith", and there are about 40,000 different ones for 50,000 admissions.

## What this means for the results

- **No group difference is large or statistically significant.** Average bills differ by at most 2.2% between conditions (p = 0.15), 0.9% between insurers (p = 0.80) and 0.4% between admission types (p = 0.78).
- **Cleaning changes the conclusion.** If only exact duplicates are removed (54,966 rows), the test of bill by condition gives p = 0.047 and looks significant. The near duplicates cause this by counting the same bills twice.
- **Do not use the results** for pricing, insurer negotiations, clinical decisions or real capacity planning.

## Choices made in the analysis

- **Exact duplicates:** 534 rows were removed, leaving 54,966.
- **Near duplicates:** 4,966 more rows were removed, leaving 50,000. They match another row in every column except age, so they cannot be separate admissions. The first copy was kept, but the data does not show which age is correct. Keeping them would overstate billing by about $126 million.
- **Negative bills:** treated as refunds, although the source does not explain them. There are 108 in the raw data and 96 after removing duplicates. They are excluded from average bills and included in total billing.
- **Partial years:** the data runs from 8 May 2019 to 7 May 2024, so 2019 and 2024 should not be compared with full years.
- **Name casing:** names were converted to proper case, which turns a name like "McDonald" into "Mcdonald".

## What real analysis would need

Diagnosis (ICD) and procedure codes, a readmission flag, cost as well as billing, the amount paid by the insurer, and real hospital IDs.
