# measles-outbreak-risk-by-region
Logistic regression and chi-square analysis of whether measles outbreak risk differs by WHO region at similar vaccine coverage (WHO data, 2024).

# At Similar Vaccine Coverage, Does Measles Outbreak Risk Differ by Region?

## Research question

After accounting for measles vaccine (MCV1) coverage, is WHO region still associated with whether a country had a large measles outbreak in 2024?

A **large outbreak** is defined as at least 20 cases per million people, the threshold WHO's Immunization Agenda 2030 uses for a large or disruptive measles outbreak.

## Key findings

- **Higher vaccine coverage is associated with a lower risk of large outbreaks.** Each 10-percentage-point increase in MCV1 coverage is associated with about 36% lower odds of a large outbreak, after accounting for region.
- **At similar coverage, the Americas stand out.** Coverage in the Americas is similar to Europe's, yet none of the 33 countries in the Americas had a large outbreak in 2024, while 21 of 52 European countries did.
- **The regional effect is driven by the Americas.** Adding WHO region significantly improves the model (p < 0.001), but after removing the Americas, region is no longer significant (p = 0.12). Africa's high outbreak rate is mostly explained by its lower coverage.

## Data

182 countries, one row per country, 2024 only. All data were downloaded from the [WHO Immunization Data portal](https://immunizationdata.who.int/) on Nov 18, 2026:

- Measles reported cases and incidence (per 1,000,000 population)
- Measles vaccination coverage (WHO/UNICEF estimates, WUENIC)

The United States is not included, because it does not appear in WHO's 2024 measles case data.

| Variable | Description |
|---|---|
| `who_region` | WHO region (AFRO, AMRO, EMRO, EURO, SEARO, WPRO) |
| `country`, `iso3` | Country name and ISO code |
| `measles_cases` | Reported measles cases, 2024 |
| `measles_incidence_per_million` | Cases per 1,000,000 population |
| `mcv1_coverage` | % of children with the first dose of measles vaccine |
| `mcv2_coverage` | % of children with the second dose (4 missing; not used) |
| `large_outbreak` | "Yes" if incidence ≥ 20 per million |

## Methods

1. **Chi-square test** of WHO region vs. large outbreak. One expected count was below 5, so I used a permutation test.
2. **Logistic regression** with three models: coverage only, coverage + region, and coverage × region. Models were compared with likelihood ratio tests and AIC.
3. **Sensitivity check** without the Americas, because no country there had a large outbreak (quasi-complete separation).

## Files

| File | Description |
|---|---|
| `FinalProject.Rmd` | R Markdown source with all code and explanations |
| `FinalProject.html` | Knitted report |
| `measles_vaccine_2024.csv` | Cleaned dataset |

## How to reproduce

Open `FinalProject.Rmd` in RStudio, keep it in the same folder as `measles_vaccine_2024.csv`, and click **Knit**.

Required packages: `tidyverse`, `mosaic`, `infer`.

```r
install.packages(c("tidyverse", "mosaic", "infer"))
```

## Limitations

This is an observational study, so the results show associations, not causes. Other limitations include the missing United States, very small countries crossing the outbreak threshold with only a few cases, using only one year of data, and few countries in some regions.
