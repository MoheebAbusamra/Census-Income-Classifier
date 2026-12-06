# Column Guide: Census-Income (KDD)

Source: `census-income.names` (UCI Machine Learning Repository, donated by Terran Lane and Ronny Kohavi). The data comes from the US Census Bureau's **Current Population Survey (CPS)** for 1994 and 1995. Each row is one person.

The data file has **no header row**. The notebook assigns these names in this order. The file marks a missing answer with `?`. **"Not in universe"** means the question didn't apply to that person (for example, occupation for someone not working). It is a real answer, not a missing value.

**Status** shows what happens to each column in the notebook (Section 1.2). Rules A–F are explained there.

## Target

| # | Column | Meaning | Values |
|---|---|---|---|
| 42 | `income` | Total person income for the year, split at $50,000 | `- 50000` (≤ $50k) → **0**, `50000+` (> $50k) → **1** |

## Kept features (21)

| # | Column | Meaning | Type in notebook | Notes |
|---|---|---|---|---|
| 1 | `age` | Age in years (0–90) | numeric | Rows under 18 are removed (rule A) |
| 2 | `class_of_worker` | Employer type: private, federal/state/local government, self-employed, never worked, without pay | categorical (9) | "Not in universe" = not working |
| 5 | `education` → `education_level` | Highest education reached | numeric (1–16) | Turned into an ordered level (rule E): 9 = high school graduate, 13 = bachelor's, 16 = doctorate |
| 6 | `wage_per_hour` | Hourly wage for hourly-paid workers (appears to be in cents: the median non-zero value is 805) | numeric | 0 for anyone not paid by the hour (92% of adults) |
| 7 | `enrolled_in_edu` | Enrolled in high school or college last week | categorical (3) | 94.9% "Not in universe" |
| 8 | `marital_status` | Never married, married (spouse present or absent), separated, divorced, widowed | categorical (7) | |
| 9 | `major_industry` | Industry group of the job (24 groups) | categorical | "Not in universe or children" = not working |
| 10 | `major_occupation` | Occupation group of the job (15 groups) | categorical | "Not in universe" = not working |
| 11 | `race` | White, Black, Asian or Pacific Islander, American Indian/Aleut/Eskimo, Other | categorical (5) | |
| 12 | `hispanic_origin` | Hispanic origin (Mexican, Puerto Rican, Cuban, …, "All other") | categorical (9) | 0.47% missing |
| 13 | `sex` | Female / Male | binary | |
| 14 | `union_member` | Member of a labor union | categorical (3) | 87% "Not in universe" |
| 17 | `capital_gains` | Capital gains in the year ($) | numeric | 99,999 is the survey's top code, the highest value it records |
| 18 | `capital_losses` | Capital losses in the year ($) | numeric | |
| 19 | `dividends` | Dividends from stocks ($) | numeric | 99,999 is the top code |
| 20 | `tax_filer_status` | Joint (both under 65, one 65+, both 65+), single, head of household, nonfiler | categorical (6) | |
| 24 | `household_summary` | Role in the household: householder, spouse, child, other relative, nonrelative, group quarters | categorical | |
| 31 | `num_persons_worked_for_employer` | Size of the employer, coded 0–6 (0 = none) | numeric | Code, but the order matters |
| 35 | `country_self` | Country of birth | categorical (42) | 2.07% missing |
| 37 | `own_business` | Own business or self-employed, coded 0 / 1 / 2 | categorical | Codes, not amounts |
| 40 | `weeks_worked` | Weeks worked in the year (0–52) | numeric | |

Added in Section 3: **`segment`**, a KMeans cluster (Capital gains, Capital losses, Dividends, Salaried workers, Hourly paid, Not working). It's a candidate feature, and feature selection decides whether it's kept.

## Removed columns (20)

| # | Column | Meaning | Why removed |
|---|---|---|---|
| 25 | `instance_weight` | How many people in the US population this row represents (survey sampling weight) | The documentation says it must not be used in classifiers. Removed before the split. |
| 21 | `prev_region` | Region of residence a year ago | Rule B: only recorded in 1994 |
| 22 | `prev_state` | State of residence a year ago | Rule B: only recorded in 1994 |
| 26 | `migration_msa` | Moved between metropolitan areas | Rule B: only recorded in 1994 |
| 27 | `migration_reg` | Moved between regions | Rule B: only recorded in 1994 |
| 28 | `migration_within_reg` | Moved within a region | Rule B: only recorded in 1994 |
| 29 | `same_house_1yr_ago` | Lived in the same house a year ago | Rule B: only recorded in 1994 |
| 30 | `prev_res_sunbelt` | Previous residence in the Sunbelt | Rule B: only recorded in 1994 |
| 16 | `employment_status` | Full-time, part-time, unemployed, not in labor force | Rule B: only recorded in 1995 (in 1994, every adult has a placeholder) |
| 41 | `year` | Survey year (94 or 95) | Rule B: it labels the survey, not the person |
| 32 | `family_under_18` | Which parents are present (children only) | Rule C: 100% one value among adults |
| 38 | `veterans_questionnaire` | Filled in the veterans' income questionnaire | Rule C: 98.6% one value |
| 39 | `veterans_benefits` | Receives veterans' benefits (coded 0/1/2) | Rule C: 98.6% one value |
| 15 | `unemployment_reason` | Reason for unemployment | Rule C: 96.2% one value |
| 3 | `industry_code` | Detailed industry code (52 values) | Rule D: same information as `major_industry` (Cramér's V = 1.0) |
| 4 | `occupation_code` | Detailed occupation code (47 values) | Rule D: same information as `major_occupation` (Cramér's V = 1.0) |
| 23 | `household_detail` | Detailed household and family status (38 values) | Rule D: same information as `household_summary` (0.976) |
| 33 | `country_father` | Father's country of birth | Rule D: overlaps with the person's own country (0.76–0.84) |
| 34 | `country_mother` | Mother's country of birth | Rule D: overlaps with the person's own country (0.79–0.84) |
| 36 | `citizenship` | Citizenship status (native-born, naturalized, not a citizen) | Rule D: overlaps with the person's own country (0.75) |

## Rows

- **Removed:** people under 18 (rule A). Nobody under 16 earns more than $50k.
- **Kept:** duplicate rows (rule F). They are different people with identical answers, mostly retired or not working.
