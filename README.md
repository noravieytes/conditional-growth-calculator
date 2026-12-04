# Conditional Growth Calculator for English language proficiency

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24506706.svg)](https://doi.org/10.5281/zenodo.24506706)

Part of the Longitudinal Growth Stagnation Framework (LGSF), developed by Nora S. Vieytes Cichero, data scientist ([ORCID 0009-0005-8499-1781](https://orcid.org/0009-0005-8499-1781)).

**Live tool:** https://noravieytes.github.io/conditional-growth-calculator/

A free, open tool for schools and districts. It compares each multilingual learner's year-to-year change in English language proficiency with the change typical for students in the same grade, at the same prior level, in the same school year, estimated from the district's own records.

**Privacy:** everything runs in the user's browser. No file is uploaded, stored or transmitted.

## Use it
Open `index.html` (or the hosted page) and drop a CSV with one row per student per year:

| student_id | school_year | grade | overall_level |
|---|---|---|---|
| S0001 | 2022-23 | 3 | 2.4 |
| S0001 | 2023-24 | 4 | 2.9 |

Grade: PK, K or 1–12. Year: `2023-24` or `2024`. Level: ACCESS for ELLs Overall proficiency level, 1.0–6.0. Use de-identified IDs. `sample_data_synthetic.csv` contains synthetic records, not real students.

## Method
For each pair of consecutive years: `change ~ grade entered + prior level + prior level² + school year` (ordinary least squares). A student's conditional growth is the mean residual across their year pairs. Students whose mean residual falls below a chosen number of residual standard deviations (default −1.0) are marked "below expected."

Validated against the analysis code of Vieytes Cichero (under review): on the same records it reproduces the model reported in the manuscript exactly (572 changes, R² = .366).

## Scope
- Annual changes contain measurement error; results from a single year pair are the least reliable.
- The tool flags students for educator review; it makes no determination about any student.
- Not affiliated with or endorsed by WIDA.

## Cite
Vieytes Cichero, N. S. (2026). *Conditional Growth Calculator for English language proficiency* (Version 1.1) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.24506706

## License
MIT. Copyright © 2026 Nora S. Vieytes Cichero.
