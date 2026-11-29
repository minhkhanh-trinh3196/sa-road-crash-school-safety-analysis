# South Australia Road Crash & School Safety Analysis

**Temporal, spatial and statistical analysis of road crashes around government schools (2020-2024), built with Python, GeoPandas and SciPy**

---

## Project Overview

This project investigates whether road crash patterns in South Australia differ between school-term and non-term weekdays, whether crashes during school-travel periods are more concentrated near government schools, and which school areas may warrant further road-safety investigation.

It combines five years of crash records with government school locations and official school-term dates. Rather than only describing when and where crashes happen, it tests whether the observed differences are statistically meaningful, and it avoids causal claims the data cannot support.

| Scope | Detail |
|---|---|
| Location | South Australia |
| Period | 2020-2024 |
| Crash records | 63,239 |
| Government school locations | 522 |
| School-term weekdays | 994 |
| Unit of analysis | Individual road crash (`REPORT_ID`) |

---

## Research Questions

| # | Theme | Question | Approach |
|---|---|---|---|
| RQ1 | When? | How does average crash frequency by hour differ between school-term and non-term weekdays? | Hourly average crashes per weekday, adjusted for the different number of term and non-term days |
| RQ2 | Where? | At 8 AM and 3 PM, are crashes more concentrated near government schools during school terms? | Share of crashes within 250 m, 500 m and 1 km of the nearest school; chi-square test on distance bands |
| RQ3 | Priority | Which school areas show relatively high numbers of school-term travel-time crashes? | Crash counts within 500 m, share within 250 m, median distance and timing by school |
| RQ4 | Severity | Are crashes near schools more severe than crashes farther away? | Injury-or-fatal share within vs beyond 500 m; chi-square test |

---

## Tools

| Tool | Used for |
|---|---|
| Python (Pandas) | Data loading, quality checks, cleaning and aggregation |
| GeoPandas | Projection to EPSG:3577, nearest-school spatial join and distance calculation |
| SciPy | Chi-square tests of independence (`chi2_contingency`) |
| Matplotlib | Charts for each research question |
| Jupyter Notebook | End-to-end analysis and documentation |

---

## Data Sources

| Dataset | Description | Source | Format |
|---|---|---|---|
| South Australia Road Crash Data (2020-2024) | Individual crash records with date/time, location, severity, road conditions, crash type and coordinates | Government of South Australia / Data SA | CSV |
| South Australian Government Education Sites | Locations and attributes of government education sites | Government of South Australia / Data SA | GeoJSON |
| South Australian School Term Dates (2020-2024) | Official term dates, structured into a DataFrame in the notebook | Government of South Australia | Manual |

> This repository does not redistribute the raw datasets.

---

## Data Preparation

| Step | Stage | Work done |
|---|---|---|
| 1 | Quality check | Reviewed 63,239 crash rows × 34 columns: 0 duplicate rows, 9 records without coordinates; reviewed 1,259 education-site records |
| 2 | School terms | Classified each crash date as a school-term or non-term weekday using 20 official term periods |
| 3 | School filter | Kept 522 relevant government school locations |
| 4 | Projection | Projected crash and school locations to EPSG:3577 so distances are measured in metres |
| 5 | Spatial match | Matched each crash to its nearest eligible school and removed duplicate matches from schools sharing a location (63,230 spatial rows) |
| 6 | Scope rules | Kept all 63,239 records for temporal analysis and excluded the 9 records without coordinates only from spatial analysis |
| 7 | Validation | Added assertion checks to confirm each preparation step |

---

## Key Findings

### Headline results

| Research question | Key result | Statistical evidence |
|---|---|---|
| RQ1 - When? | 8 AM school-term crashes average **3.77 per day vs 1.80** on non-term weekdays (**2.1x**) | Pattern holds in every year 2020-2024 |
| RQ2 - Where? (3 PM) | **8.41% vs 5.54%** of crashes within 250 m of a school | χ² = 17.27, p = 0.0006 (significant) |
| RQ2 - Where? (8 AM) | 8.07% vs 5.01% within 250 m | χ² = 6.68, p = 0.083 (not significant) |
| RQ3 - Priority | 2,233 crashes within 500 m of **332 school locations** | Ranked by count and share within 250 m |
| RQ4 - Severity | 31.03% vs 30.96% injury or fatal crashes | χ² = 0.0017, p = 0.967 (no difference) |

### RQ1 - The 8 AM school-term signal is strong and consistent
- On school-term weekdays, **8 AM averages 3.77 crashes per day versus 1.80 on non-term weekdays**, about **2.1 times the non-term level (+109.6%)**.
- The pattern holds in **every year from 2020 to 2024**.
- 3 PM also shows a difference (4.09 vs 2.85, 1.44x), but afternoon traffic is elevated in both groups.

### RQ2 - At 3 PM, school-term crashes are significantly closer to schools
- **3 PM:** 8.41% of school-term crashes occur within 250 m of a school versus 5.54% in non-term periods (28.83% vs 23.84% within 500 m). The distance distribution differs significantly (**χ² = 17.27, df = 3, p = 0.0006**).
- **8 AM:** crashes within 250 m are also higher (8.07% vs 5.01%), but the overall distance distribution is **not statistically significant** (χ² = 6.68, df = 3, p = 0.083).
- In short, 8 AM shows the strongest increase in crash *frequency*, while 3 PM shows the strongest evidence of crashes being *concentrated near schools*.

### RQ3 - Priority school areas for further investigation
- 2,233 school-term crashes at 8 AM or 3 PM occurred within 500 m of **332 school locations**.
- Highest counts: **Prospect North Primary School (35)**, Sturt Street Community School (32) and Richmond Primary School (32).
- Count alone is not enough: Northern Adelaide Senior College recorded 29 crashes, **19 of them within 250 m** (median distance about 187 m), a tighter concentration than the highest-count school.

### RQ4 - No difference in severity near schools
- 31.03% of crashes within 500 m involved injury or fatality, versus 30.96% beyond 500 m.
- No significant association (**χ² = 0.0017, p = 0.967**).

> These findings are observational. They show when and where crashes are concentrated around government schools; they do not establish that school activity causes crashes.

---

## Visualizations

The full analysis is also available as a PDF: [SA Road Crash & School Safety Analysis (PDF)](reports/SA%20Road%20Crash%20School%20Safety%20Analysis.pdf)

### Road crashes by hour of day
![Road crashes by hour of day](images/01_hourly_crash_pattern.png)

### School-term vs non-term weekdays (RQ1)
![School-term vs non-term hourly crashes](images/02_term_vs_nonterm_hourly.png)

### Crash proximity to government schools at 8 AM and 3 PM (RQ2)
![Crash proximity to schools](images/03_distance_to_school_comparison.png)

### Top 10 government school areas (RQ3)
![Top 10 school areas](images/04_top10_school_areas.png)

### Injury or fatal crash share by proximity (RQ4)
![Severity comparison](images/05_severity_comparison.png)

---

## Recommendations

| # | Recommendation |
|---|---|
| 1 | Prioritize the 8 AM and 3 PM school-travel periods in road-safety assessments |
| 2 | Use the school-area ranking, especially schools with a high share of crashes within 250 m, to prioritize site-level reviews of nearby roads, intersections, crossings and access points |
| 3 | Focus on *why crashes occur* at these times and places, since severity near schools is not higher |
| 4 | Add traffic volume and road-network data in future work to measure exposure-adjusted risk |

---

## Repository Structure

```
sa-road-crash-school-safety-analysis/
├── .gitignore
├── README.md
├── SA_Road_Crash_School_Safety_Analysis.ipynb
├── images/
│   ├── 01_hourly_crash_pattern.png
│   ├── 02_term_vs_nonterm_hourly.png
│   ├── 03_distance_to_school_comparison.png
│   ├── 04_top10_school_areas.png
│   └── 05_severity_comparison.png
└── reports/
    └── SA Road Crash School Safety Analysis.pdf
```

---

## Project Status - Completed

- [x] Data loading and quality assessment
- [x] School-term classification and data cleaning
- [x] Geospatial preparation and nearest-school matching
- [x] RQ1 temporal analysis and year-by-year robustness check
- [x] RQ2 spatial proximity analysis and chi-square tests
- [x] RQ3 school-area hotspot ranking
- [x] RQ4 severity comparison and chi-square test
- [x] Findings, recommendations, visualizations and PDF report

---

## Limitations

- **No traffic exposure data:** results compare crash frequency, not risk per road user.
- **Nearest-school attribution:** a crash assigned to a school is not necessarily caused by or related to that school.
- **Government schools only:** non-government schools are not covered.
- **Straight-line distance:** does not reflect road networks, entrances or walking routes.
- **Observational analysis:** results show associations, not causation. RQ2 tests use periods selected from the same data, so they are treated as exploratory.

---

## Author

**Minh Khanh Trinh**<br>
Finance Data Analyst | Python · SQL · Power BI | Banking & Financial Analytics<br>
[LinkedIn](https://www.linkedin.com/in/trinh-minh-khanh/) · [GitHub](https://github.com/minhkhanh-trinh3196)

---

© 2026 Minh Khanh Trinh. All rights reserved. Source datasets remain subject to the Government of South Australia's data terms.
