# Limitations: this dataset is synthetic

The records in `data/healthcare_dataset.csv` are randomly generated. They do not describe real patients, hospitals or insurers. Use `Healthcare_Analysis.xlsx` as a demonstration of method and a dashboard template, not as evidence about US healthcare.

## Signs that the data is generated

- **Flat distributions.** Age (20 to 79), bill (up to $50k) and length of stay (1 to 30 days) are spread almost evenly. Real bills and stays are usually skewed, with many small values and a few very large ones.
- **Near-equal groups.** Each condition is about 17% of admissions, each insurer about 20% and each admission type about 33%.
- **No clinical pattern.** Average age is between 51.2 and 51.7 for every condition, and test results split roughly into thirds whatever the condition or medication.
- **Implausible names.** Hospitals have names such as "LLC Smith", and there are about 40,000 different ones for 55,500 admissions.

## What this means for the results

- **No group difference is both large and reliable enough to act on.** Average bills differ by at most 2.6% between conditions, 0.9% between insurers and 0.4% between admission types.
- **The under-18 average is unreliable.** It is higher ($28,513, against about $25,600 for adults) but is based on only 116 bills. The test across all age groups is not significant (p = 0.31).
- **One test falls just under 5%.** Average bill by condition gives p = 0.047. Ten tests were run, so one result like this can easily appear by chance, and it does not pass a Bonferroni-corrected threshold of 0.005.
- **Do not use the results** for pricing, insurer negotiations, clinical decisions or real capacity planning.

## Choices made in the analysis

- **Duplicates:** 534 exact duplicate rows were removed, leaving 54,966.
- **Negative bills:** treated as refunds, although the source does not explain them. There are 108 in the raw data and 106 after removing duplicates. They are excluded from average bills and included in total billing.
- **Partial years:** the data runs from 8 May 2019 to 7 May 2024, so 2019 and 2024 should not be compared with full years.
- **Name casing:** names were converted to proper case, which turns a name like "McDonald" into "Mcdonald".

## What real analysis would need

Diagnosis (ICD) and procedure codes, a readmission flag, cost as well as billing, the amount paid by the insurer, and real hospital IDs.
