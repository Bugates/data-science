US Income
================
Navya Tiwari

- [Resubmission Updates](#resubmission-updates)
- [Purpose](#purpose)
  - [Reading](#reading)
- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
- [Setup](#setup)
  - [**q1** Load the population data from c06; simply replace
    `filename_pop`
    below.](#q1-load-the-population-data-from-c06-simply-replace-filename_pop-below)
  - [**q2** Obtain median income data from the Census
    Bureau:](#q2-obtain-median-income-data-from-the-census-bureau)
  - [**q3** Tidy the `df_income` dataset by completing the code below.
    Pivot and rename the columns to arrive at the column names
    `id, geographic_area_name, category, income_estimate, income_moe`.](#q3-tidy-the-df_income-dataset-by-completing-the-code-below-pivot-and-rename-the-columns-to-arrive-at-the-column-names-id-geographic_area_name-category-income_estimate-income_moe)
  - [**q4** Convert the margin of error to standard error. Additionally,
    compute a 99% confidence interval on income, and normalize the
    standard error to `income_CV = income_SE / income_estimate`. Provide
    these columns with the names
    `income_SE, income_lo, income_hi, income_CV`.](#q4-convert-the-margin-of-error-to-standard-error-additionally-compute-a-99-confidence-interval-on-income-and-normalize-the-standard-error-to-income_cv--income_se--income_estimate-provide-these-columns-with-the-names-income_se-income_lo-income_hi-income_cv)
  - [**q5** Join `df_q4` and `df_pop`.](#q5-join-df_q4-and-df_pop)
- [Analysis](#analysis)
  - [**q6** Study the following graph, making sure to note what you can
    *and can’t* conclude based on the estimates and confidence
    intervals. Document your observations below and answer the
    questions.](#q6-study-the-following-graph-making-sure-to-note-what-you-can-and-cant-conclude-based-on-the-estimates-and-confidence-intervals-document-your-observations-below-and-answer-the-questions)
  - [**q7** Plot the standard error against population for all counties.
    Create a visual that effectively highlights the trends in the data.
    Answer the questions under *observations*
    below.](#q7-plot-the-standard-error-against-population-for-all-counties-create-a-visual-that-effectively-highlights-the-trends-in-the-data-answer-the-questions-under-observations-below)
- [Going Further](#going-further)
  - [**q8** Pose your own question about the data. Create a
    visualization (or table) here, and document your
    observations.](#q8-pose-your-own-question-about-the-data-create-a-visualization-or-table-here-and-document-your-observations)
- [Overall Reflection](#overall-reflection)
- [References](#references)

# Resubmission Updates

**Grader Comment:** Only an RMarkdown file was submitted, and the
questions were not attempted.

**Update made:** I completed all eight questions, including downloading
the required Census datasets, tidying the data, calculating standard
errors and confidence intervals, joining the datasets, creating
visualizations, and documenting my observations.

I also included supporting tables to make sure that my observations are
supported by the analysis.

I updated the data import procedure to read the original Census values
as characters before converting the required columns into numeric
values. This prevents automatic type inference from incorrectly handling
special Census values. Unavailable numerical estimates are retained as
missing values rather than being replaced with zero.

I will submit the knitted Markdown report and its supporting files
rather than only submitting the RMarkdown source.

**Further updates:** I restored the full assignment question wording,
included the exact Census table and filename instructions, and added a
same-county comparison of family income and interval width.

# Purpose

In this challenge, we use Census data to investigate income across
counties and county equivalents in the United States. We use standard
errors, confidence intervals, and coefficients of variation to
understand how much uncertainty exists in the reported estimates.

## Reading

- [Using ACS Estimates and Margin of
  Error](https://www.census.gov/data/academy/webinars/2020/calculating-margins-of-error-acs.html)
- [Patterns and Causes of Uncertainty in the American Community
  Survey](https://doi.org/10.1016/j.apgeog.2013.11.002)

# Grading Rubric

## Individual

| Category | Needs Improvement | Satisfactory |
|----|----|----|
| Effort | Some questions are incomplete | All questions are attempted |
| Observed | Observations are missing or incorrect | Observations accurately describe the analysis |
| Supported | Observations lack supporting evidence | Observations are supported by tables, graphs, or calculations |
| Assessed | Conclusions overstate the available evidence | Conclusions appropriately acknowledge uncertainty |
| Specified | Requests for additional data are vague | Specific additional data and their purpose are identified |
| Code Styled | Code formatting makes the analysis difficult to follow | Code is readable and follows the tidyverse style guide |

## Submission

Submit the knitted Markdown report and all supporting figure files to
GitHub. Submit the link to the knitted report on Canvas.

# Setup

``` r
library(tidyverse)

options(scipen = 999)

knitr::opts_chunk$set(
  echo = TRUE,
  fig.width = 9,
  fig.height = 6
)

# convert valid census estimates into numbers
# unavailable or censored estimates remain missing

acs_number <- function(x) {
  value <- suppressWarnings(
    as.numeric(
      str_remove_all(as.character(x), ",")
    )
  )

  if_else(
    is.finite(value) & value >= 0,
    value,
    NA_real_
  )
}
```

To reproduce this report, download both tables from data.census.gov,
select the 2018 ACS five-year estimates and the geography “All counties
in United States,” and extract the ZIPs into `challenges/data/`. Keep
the original CSV names:

- [B01003: Total
  Population](https://data.census.gov/table/ACSDT5Y2018.B01003?g=010XX00US%240500000),
  file `ACSDT5Y2018.B01003-Data.csv`.
- [S1903: Median Income in the Past 12
  Months](https://data.census.gov/table/ACSST5Y2018.S1903?g=010XX00US%240500000),
  file `ACSST5Y2018.S1903-Data.csv`.

Use the data CSV, not the column metadata file. The two imports below
preserve the Census column labels.

### **q1** Load the population data from c06; simply replace `filename_pop` below.

Load Table B01003 from the 2018 ACS five-year estimates.

``` r
filename_pop <- "./data/ACSDT5Y2018.B01003-Data.csv"

df_pop <-
  read_csv(
    filename_pop,
    skip = 1,
    col_types = cols(.default = col_character()),
    show_col_types = FALSE
  ) %>%
  rename(
    population_estimate = `Estimate!!Total`
  ) %>%
  mutate(
    population_estimate = acs_number(population_estimate)
  )
```

    ## New names:
    ## • `` -> `...5`

``` r
df_pop
```

    ## # A tibble: 3,220 × 5
    ##    Geography   `Geographic Area Name` population_estimate Margin of Error!!Tot…¹
    ##    <chr>       <chr>                                <dbl> <chr>                 
    ##  1 0500000US0… Autauga County, Alaba…               55200 *****                 
    ##  2 0500000US0… Baldwin County, Alaba…              208107 *****                 
    ##  3 0500000US0… Barbour County, Alaba…               25782 *****                 
    ##  4 0500000US0… Bibb County, Alabama                 22527 *****                 
    ##  5 0500000US0… Blount County, Alabama               57645 *****                 
    ##  6 0500000US0… Bullock County, Alaba…               10352 *****                 
    ##  7 0500000US0… Butler County, Alabama               20025 *****                 
    ##  8 0500000US0… Calhoun County, Alaba…              115098 *****                 
    ##  9 0500000US0… Chambers County, Alab…               33826 *****                 
    ## 10 0500000US0… Cherokee County, Alab…               25853 *****                 
    ## # ℹ 3,210 more rows
    ## # ℹ abbreviated name: ¹​`Margin of Error!!Total`
    ## # ℹ 1 more variable: ...5 <chr>

``` r
df_pop_summary <-
  df_pop %>%
  summarize(
    number_of_counties = n_distinct(Geography),
    missing_population = sum(is.na(population_estimate)),
    minimum_population = min(population_estimate, na.rm = TRUE),
    maximum_population = max(population_estimate, na.rm = TRUE)
  )

df_pop_summary %>%
  knitr::kable()
```

| number_of_counties | missing_population | minimum_population | maximum_population |
|-------------------:|-------------------:|-------------------:|-------------------:|
|               3220 |                  0 |                 75 |           10098052 |

I also checked the geographic coverage of the dataset. This is important
because the Census includes county equivalents, which are geographic
areas treated similarly to counties for statistical purposes.

``` r
df_geographic_coverage <-
  df_pop %>%
  mutate(
    region = case_when(
      str_detect(Geography, "^0500000US72") ~ "Puerto Rico",
      str_detect(Geography, "^0500000US") ~ "Other US county areas",
      TRUE ~ "Other geographic areas"
    )
  ) %>%
  group_by(region) %>%
  summarize(
    geographic_records = n_distinct(Geography),
    .groups = "drop"
  )

df_geographic_coverage %>%
  knitr::kable()
```

| region                | geographic_records |
|:----------------------|-------------------:|
| Other US county areas |               3142 |
| Puerto Rico           |                 78 |

``` r
n_puerto_rico <-
  sum(
    str_detect(
      df_pop$Geography,
      "^0500000US72"
    ),
    na.rm = TRUE
  )
```

**Observations:**

- I downloaded the total population dataset from the Census Bureau using
  the 2018 ACS five-year estimates and the all-counties geographic
  selection.

- The dataset contains 3,220 distinct geographic identifiers
  representing counties and county equivalents.

- The dataset contains 78 records from Puerto Rico. I retained all
  geographic records provided by the downloaded dataset for the
  analysis.

- The smallest recorded population is 75, while the largest is
  10,098,052.

- This shows that there is considerable variation in population across
  counties and county equivalents.

- There are 0 missing population estimates.

- Some population margins of error are represented by five asterisks.
  These indicate estimates controlled to independent population
  estimates, for which the sampling standard error can be treated as
  zero according to Census documentation.

- This does not mean that every possible source of error in the
  population data has been eliminated.

### **q2** Obtain median income data from the Census Bureau:

Download Table S1903 using the same year, survey type, and geographic
selection as the population dataset.

``` r
filename_income <- "./data/ACSST5Y2018.S1903-Data.csv"

df_income <-
  read_csv(
    filename_income,
    skip = 1,
    col_types = cols(.default = col_character()),
    show_col_types = FALSE
  )
```

    ## New names:
    ## • `` -> `...243`

``` r
df_income
```

    ## # A tibble: 3,220 × 243
    ##    Geography      `Geographic Area Name`   Estimate!!Number!!HOUSEHOLD INCOME …¹
    ##    <chr>          <chr>                    <chr>                                
    ##  1 0500000US01001 Autauga County, Alabama  21115                                
    ##  2 0500000US01003 Baldwin County, Alabama  78622                                
    ##  3 0500000US01005 Barbour County, Alabama  9186                                 
    ##  4 0500000US01007 Bibb County, Alabama     6840                                 
    ##  5 0500000US01009 Blount County, Alabama   20600                                
    ##  6 0500000US01011 Bullock County, Alabama  3609                                 
    ##  7 0500000US01013 Butler County, Alabama   6708                                 
    ##  8 0500000US01015 Calhoun County, Alabama  45033                                
    ##  9 0500000US01017 Chambers County, Alabama 13516                                
    ## 10 0500000US01019 Cherokee County, Alabama 10606                                
    ## # ℹ 3,210 more rows
    ## # ℹ abbreviated name:
    ## #   ¹​`Estimate!!Number!!HOUSEHOLD INCOME BY RACE AND HISPANIC OR LATINO ORIGIN OF HOUSEHOLDER!!Households`
    ## # ℹ 240 more variables:
    ## #   `Margin of Error!!Number MOE!!HOUSEHOLD INCOME BY RACE AND HISPANIC OR LATINO ORIGIN OF HOUSEHOLDER!!Households` <chr>,
    ## #   `Estimate!!Number!!HOUSEHOLD INCOME BY RACE AND HISPANIC OR LATINO ORIGIN OF HOUSEHOLDER!!Households!!One race--!!White` <chr>,
    ## #   `Margin of Error!!Number MOE!!HOUSEHOLD INCOME BY RACE AND HISPANIC OR LATINO ORIGIN OF HOUSEHOLDER!!Households!!One race--!!White` <chr>, …

Some Census columns contain special symbols in addition to numerical
values. Reading the original columns as characters allows me to preserve
these values before converting the columns needed for the analysis.

``` r
df_import_problems <- problems(df_income)

tibble(
  parsing_problems = nrow(df_import_problems)
) %>%
  knitr::kable()
```

| parsing_problems |
|-----------------:|
|                0 |

``` r
assertthat::assert_that(
  nrow(df_import_problems) == 0
)
```

    ## [1] TRUE

Use the following test to confirm that the correct dataset was
downloaded.

``` r
assertthat::assert_that(
  df_income %>%
    filter(Geography == "0500000US01001") %>%
    pull(
      `Estimate!!Percent Distribution!!FAMILY INCOME BY FAMILY SIZE!!2-person families`
    ) %>%
    as.numeric() == 45.6
)
```

    ## [1] TRUE

``` r
print("Well done!")
```

    ## [1] "Well done!"

``` r
tibble(
  number_of_rows = nrow(df_income),
  number_of_columns = ncol(df_income),
  number_of_counties = n_distinct(df_income$Geography)
) %>%
  knitr::kable()
```

| number_of_rows | number_of_columns | number_of_counties |
|---------------:|------------------:|-------------------:|
|           3220 |               243 |               3220 |

**Observations:**

- The income dataset contains 3220 rows and 243 columns, which makes it
  difficult to work with in its original format.

- The dataset provides income estimates for different population groups
  along with the margins of error associated with those estimates.

- The validation test confirms that two-person families represent 45.6%
  of families in Autauga County, Alabama.

- I checked the imported dataset for parsing problems before beginning
  the analysis.

- I will focus on median family income by family size rather than trying
  to analyze every category in the original dataset.

### **q3** Tidy the `df_income` dataset by completing the code below. Pivot and rename the columns to arrive at the column names `id, geographic_area_name, category, income_estimate, income_moe`.

Reorganize the dataset so that each row represents one county or county
equivalent and one family size. Keep the geographic identifier,
geographic name, family size category, income estimate, and income
margin of error.

``` r
df_q3 <-
  df_income %>%
  select(
    Geography,
    contains("Geographic"),
    contains("median") &
      matches("\\d-person families") &
      !contains("Annotation of")
  ) %>%
  rename(
    geographic_area_name = `Geographic Area Name`
  ) %>%
  mutate(
    across(
      contains("median"),
      acs_number
    )
  ) %>%
  pivot_longer(
    cols = contains("median"),
    names_to = c(".value", "category"),
    names_pattern =
      "^(Estimate|Margin of Error)!!.*!!(\\d-person families)$"
  ) %>%
  rename(
    income_estimate = Estimate,
    income_moe = `Margin of Error`
  ) %>%
  select(
    Geography,
    geographic_area_name,
    category,
    income_estimate,
    income_moe
  )

df_q3
```

    ## # A tibble: 16,100 × 5
    ##    Geography      geographic_area_name    category    income_estimate income_moe
    ##    <chr>          <chr>                   <chr>                 <dbl>      <dbl>
    ##  1 0500000US01001 Autauga County, Alabama 2-person f…           64947       6663
    ##  2 0500000US01001 Autauga County, Alabama 3-person f…           80172      14181
    ##  3 0500000US01001 Autauga County, Alabama 4-person f…           85455      10692
    ##  4 0500000US01001 Autauga County, Alabama 5-person f…           88601      20739
    ##  5 0500000US01001 Autauga County, Alabama 6-person f…          103787      12387
    ##  6 0500000US01003 Baldwin County, Alabama 2-person f…           63975       2297
    ##  7 0500000US01003 Baldwin County, Alabama 3-person f…           79390       8851
    ##  8 0500000US01003 Baldwin County, Alabama 4-person f…           88458       5199
    ##  9 0500000US01003 Baldwin County, Alabama 5-person f…           91259       7011
    ## 10 0500000US01003 Baldwin County, Alabama 6-person f…           69609      23175
    ## # ℹ 16,090 more rows

Use the following tests to check the tidied data.

``` r
assertthat::assert_that(
  setequal(
    names(df_q3),
    c(
      "Geography",
      "geographic_area_name",
      "category",
      "income_estimate",
      "income_moe"
    )
  )
)
```

    ## [1] TRUE

``` r
assertthat::assert_that(
  df_q3 %>%
    filter(
      Geography == "0500000US01001",
      category == "2-person families"
    ) %>%
    pull(income_moe)
  == 6663
)
```

    ## [1] TRUE

``` r
print("Nice!")
```

    ## [1] "Nice!"

I summarized the availability of estimates for each family-size category
to understand how much missing data we have.

``` r
df_q3_summary <-
  df_q3 %>%
  group_by(category) %>%
  summarize(
    county_records = n(),
    valid_income_estimates = sum(!is.na(income_estimate)),
    missing_income_estimates = sum(is.na(income_estimate)),
    missing_margins_of_error = sum(is.na(income_moe)),
    missing_percentage =
      100 * missing_income_estimates / county_records,
    .groups = "drop"
  )

df_q3_summary %>%
  knitr::kable(digits = 2)
```

| category | county_records | valid_income_estimates | missing_income_estimates | missing_margins_of_error | missing_percentage |
|:---|---:|---:|---:|---:|---:|
| 2-person families | 3220 | 3219 | 1 | 1 | 0.03 |
| 3-person families | 3220 | 3194 | 26 | 26 | 0.81 |
| 4-person families | 3220 | 3173 | 47 | 47 | 1.46 |
| 5-person families | 3220 | 3047 | 173 | 173 | 5.37 |
| 6-person families | 3220 | 2653 | 567 | 567 | 17.61 |

``` r
assertthat::assert_that(
  nrow(df_q3) ==
    n_distinct(df_q3$Geography) *
    n_distinct(df_q3$category)
)
```

    ## [1] TRUE

``` r
assertthat::assert_that(
  nrow(df_q3) ==
    nrow(
      df_q3 %>%
        distinct(Geography, category)
    )
)
```

    ## [1] TRUE

**Observations:**

- After tidying the data, each row represents a specific family size
  within a particular geographic area.

- The tidied dataset contains 16,100 records.

- The selected categories cover families containing two through six
  people. The column selection does not include the seven-or-more-person
  category.

- The new structure makes it easier to compare income across counties
  and family sizes because all the income estimates are stored in a
  single column.

- The margin of error for two-person families in Autauga County is
  \$6,663, which agrees with the validation test.

- Some estimates or margins of error are unavailable. I retained these
  as missing values rather than replacing them with zero.

- The two-person family category has 1 missing income estimates.

- There are 567 missing income estimates for six-person families.

- This suggests that income estimates are less consistently available
  for some of the larger family-size categories.

- Values that cannot be represented as exact numerical estimates are
  also treated as missing.

- The later analysis therefore describes the available numerical
  estimates rather than every family-size category in every county.

### **q4** Convert the margin of error to standard error. Additionally, compute a 99% confidence interval on income, and normalize the standard error to `income_CV = income_SE / income_estimate`. Provide these columns with the names `income_SE, income_lo, income_hi, income_CV`.

The Census Bureau reports margins of error using a 90% confidence level.
We can convert these margins of error to standard errors using

$$
SE = \frac{MOE}{1.645}.
$$

A normal approximation for a 99% confidence interval is

$$
\hat{\theta} \pm z_{0.995}SE.
$$

The coefficient of variation is calculated using

$$
CV = \frac{SE}{\hat{\theta}}.
$$

``` r
z_99 <- qnorm(0.995)

df_q4 <-
  df_q3 %>%
  mutate(
    income_SE = income_moe / 1.645,
    income_lo = income_estimate - z_99 * income_SE,
    income_hi = income_estimate + z_99 * income_SE,
    income_CV = if_else(
      income_estimate > 0,
      income_SE / income_estimate,
      NA_real_
    )
  )

df_q4
```

    ## # A tibble: 16,100 × 9
    ##    Geography  geographic_area_name category income_estimate income_moe income_SE
    ##    <chr>      <chr>                <chr>              <dbl>      <dbl>     <dbl>
    ##  1 0500000US… Autauga County, Ala… 2-perso…           64947       6663     4050.
    ##  2 0500000US… Autauga County, Ala… 3-perso…           80172      14181     8621.
    ##  3 0500000US… Autauga County, Ala… 4-perso…           85455      10692     6500.
    ##  4 0500000US… Autauga County, Ala… 5-perso…           88601      20739    12607.
    ##  5 0500000US… Autauga County, Ala… 6-perso…          103787      12387     7530.
    ##  6 0500000US… Baldwin County, Ala… 2-perso…           63975       2297     1396.
    ##  7 0500000US… Baldwin County, Ala… 3-perso…           79390       8851     5381.
    ##  8 0500000US… Baldwin County, Ala… 4-perso…           88458       5199     3160.
    ##  9 0500000US… Baldwin County, Ala… 5-perso…           91259       7011     4262.
    ## 10 0500000US… Baldwin County, Ala… 6-perso…           69609      23175    14088.
    ## # ℹ 16,090 more rows
    ## # ℹ 3 more variables: income_lo <dbl>, income_hi <dbl>, income_CV <dbl>

Use the following tests to check the calculations.

``` r
assertthat::assert_that(
  setequal(
    names(df_q4),
    c(
      "Geography",
      "geographic_area_name",
      "category",
      "income_estimate",
      "income_moe",
      "income_SE",
      "income_lo",
      "income_hi",
      "income_CV"
    )
  )
)
```

    ## [1] TRUE

``` r
assertthat::assert_that(
  abs(
    df_q4 %>%
      filter(
        Geography == "0500000US01001",
        category == "2-person families"
      ) %>%
      pull(income_SE) - 4050.456
  ) / 4050.456 < 1e-3
)
```

    ## [1] TRUE

``` r
assertthat::assert_that(
  abs(
    df_q4 %>%
      filter(
        Geography == "0500000US01001",
        category == "2-person families"
      ) %>%
      pull(income_lo) - 54513.72
  ) / 54513.72 < 1e-3
)
```

    ## [1] TRUE

``` r
assertthat::assert_that(
  abs(
    df_q4 %>%
      filter(
        Geography == "0500000US01001",
        category == "2-person families"
      ) %>%
      pull(income_hi) - 75380.28
  ) / 75380.28 < 1e-3
)
```

    ## [1] TRUE

``` r
assertthat::assert_that(
  abs(
    df_q4 %>%
      filter(
        Geography == "0500000US01001",
        category == "2-person families"
      ) %>%
      pull(income_CV) - 0.06236556
  ) / 0.06236556 < 1e-3
)
```

    ## [1] TRUE

``` r
print("Nice!")
```

    ## [1] "Nice!"

I used Autauga County as an example to understand what these different
quantities tell us.

``` r
df_autauga <-
  df_q4 %>%
  filter(
    Geography == "0500000US01001",
    category == "2-person families"
  )

df_autauga %>%
  select(
    income_estimate,
    income_moe,
    income_SE,
    income_lo,
    income_hi,
    income_CV
  ) %>%
  knitr::kable(digits = 4)
```

| income_estimate | income_moe | income_SE | income_lo | income_hi | income_CV |
|----------------:|-----------:|----------:|----------:|----------:|----------:|
|           64947 |       6663 |  4050.456 |  54513.72 |  75380.28 |    0.0624 |

I also compared the original 90% confidence interval with the calculated
99% confidence interval.

``` r
tibble(
  confidence_level = c("90%", "99%"),
  lower_bound = c(
    df_autauga$income_estimate - df_autauga$income_moe,
    df_autauga$income_lo
  ),
  upper_bound = c(
    df_autauga$income_estimate + df_autauga$income_moe,
    df_autauga$income_hi
  )
) %>%
  mutate(
    interval_width = upper_bound - lower_bound
  ) %>%
  knitr::kable(digits = 2)
```

| confidence_level | lower_bound | upper_bound | interval_width |
|:-----------------|------------:|------------:|---------------:|
| 90%              |    58284.00 |    71610.00 |       13326.00 |
| 99%              |    54513.72 |    75380.28 |       20866.57 |

**Observations:**

- The estimated median income for two-person families in Autauga County
  is \$64,947.

- The standard error is approximately \$4,050.46.

- The 99% confidence interval extends from approximately \$54,514 to
  \$75,380.

- The coefficient of variation is approximately 6.24%. This means that
  the standard error is about this percentage of the estimated median
  income.

- A larger coefficient of variation indicates greater uncertainty
  relative to the size of the estimate.

- Increasing the confidence level from 90% to 99% produces a wider
  confidence interval because we are using a larger critical value.

- The confidence interval estimates uncertainty in the population
  median. It does not describe the range of incomes earned by individual
  families.

- If we repeated the sampling process many times and constructed
  confidence intervals using the same procedure, approximately 99% of
  those intervals would contain the true population median under the
  assumptions of the method.

- If an interval extends below zero, I retain the calculated value
  because it comes from the requested normal approximation. Such an
  endpoint should not be interpreted as evidence that the actual median
  income must be negative.

### **q5** Join `df_q4` and `df_pop`.

``` r
df_pop_join <-
  df_pop %>%
  select(
    Geography,
    population_estimate
  )

assertthat::assert_that(
  !anyDuplicated(df_pop_join$Geography)
)
```

    ## [1] TRUE

``` r
df_data <-
  df_q4 %>%
  left_join(
    df_pop_join,
    by = "Geography"
  )

df_data
```

    ## # A tibble: 16,100 × 10
    ##    Geography  geographic_area_name category income_estimate income_moe income_SE
    ##    <chr>      <chr>                <chr>              <dbl>      <dbl>     <dbl>
    ##  1 0500000US… Autauga County, Ala… 2-perso…           64947       6663     4050.
    ##  2 0500000US… Autauga County, Ala… 3-perso…           80172      14181     8621.
    ##  3 0500000US… Autauga County, Ala… 4-perso…           85455      10692     6500.
    ##  4 0500000US… Autauga County, Ala… 5-perso…           88601      20739    12607.
    ##  5 0500000US… Autauga County, Ala… 6-perso…          103787      12387     7530.
    ##  6 0500000US… Baldwin County, Ala… 2-perso…           63975       2297     1396.
    ##  7 0500000US… Baldwin County, Ala… 3-perso…           79390       8851     5381.
    ##  8 0500000US… Baldwin County, Ala… 4-perso…           88458       5199     3160.
    ##  9 0500000US… Baldwin County, Ala… 5-perso…           91259       7011     4262.
    ## 10 0500000US… Baldwin County, Ala… 6-perso…           69609      23175    14088.
    ## # ℹ 16,090 more rows
    ## # ℹ 4 more variables: income_lo <dbl>, income_hi <dbl>, income_CV <dbl>,
    ## #   population_estimate <dbl>

I checked whether joining the datasets introduced additional rows or
left any geographic areas without matching population estimates.

``` r
df_unmatched <-
  df_q4 %>%
  distinct(Geography) %>%
  anti_join(
    df_pop_join,
    by = "Geography"
  )

df_join_summary <-
  tibble(
    income_rows_before_join = nrow(df_q4),
    rows_after_join = nrow(df_data),
    counties_after_join = n_distinct(df_data$Geography),
    unmatched_counties = nrow(df_unmatched),
    counties_without_population = n_distinct(
      df_data$Geography[is.na(df_data$population_estimate)]
    )
  )

df_join_summary %>%
  knitr::kable()
```

| income_rows_before_join | rows_after_join | counties_after_join | unmatched_counties | counties_without_population |
|---:|---:|---:|---:|---:|
| 16100 | 16100 | 3220 | 0 | 0 |

``` r
assertthat::assert_that(
  nrow(df_data) == nrow(df_q4)
)
```

    ## [1] TRUE

``` r
assertthat::assert_that(
  nrow(df_unmatched) == 0
)
```

    ## [1] TRUE

**Observations:**

- I joined the two datasets using the Census geographic identifier
  rather than the county name.

- This is important because counties in different states can have the
  same name.

- The joined dataset contains 16,100 geographic area and family-size
  records.

- The number of rows remained unchanged after the join, which confirms
  that the population dataset did not introduce duplicate matches.

- There are 0 geographic areas without a matching record in the
  population dataset.

- There are 0 geographic areas without a usable population estimate.

- We can now investigate the relationship between county population,
  median income, and uncertainty.

# Analysis

### **q6** Study the following graph, making sure to note what you can *and can’t* conclude based on the estimates and confidence intervals. Document your observations below and answer the questions.

The following graph compares median family income estimates and their
99% confidence intervals for Massachusetts counties.

``` r
wid <- 0.6

df_ma <-
  df_data %>%
  filter(
    str_detect(
      geographic_area_name,
      ", Massachusetts$"
    ),
    is.finite(income_estimate),
    is.finite(income_lo),
    is.finite(income_hi)
  ) %>%
  mutate(
    county = str_remove(
      geographic_area_name,
      " County,.*$"
    ),
    interval_width = income_hi - income_lo
  )

df_ma %>%
  mutate(
    county = fct_reorder(
      county,
      income_estimate,
      .fun = median
    )
  ) %>%
  ggplot(
    mapping = aes(
      x = county,
      y = income_estimate,
      color = category
    )
  ) +
  geom_errorbar(
    aes(
      ymin = income_lo,
      ymax = income_hi
    ),
    position = position_dodge(width = wid),
    width = 0.3
  ) +
  geom_point(
    position = position_dodge(width = wid),
    size = 2
  ) +
  coord_flip() +
  scale_y_continuous(
    labels = scales::label_dollar()
  ) +
  labs(
    title = "Median Family Income in Massachusetts",
    x = "County",
    y = "Median family income",
    color = "Family size"
  ) +
  theme_minimal()
```

![](c09-income-assignment_files/figure-gfm/q6-task-1.png)<!-- -->

I summarized the highest and lowest available income estimates for each
family-size category to support my observations about the graph.

``` r
df_ma_income_summary <-
  df_ma %>%
  group_by(category) %>%
  summarize(
    highest_county = county[which.max(income_estimate)],
    highest_income = max(income_estimate),
    lowest_county = county[which.min(income_estimate)],
    lowest_income = min(income_estimate),
    .groups = "drop"
  )

df_ma_income_summary %>%
  knitr::kable(digits = 0)
```

| category          | highest_county | highest_income | lowest_county | lowest_income |
|:------------------|:---------------|---------------:|:--------------|--------------:|
| 2-person families | Nantucket      |         116174 | Hampden       |         60187 |
| 3-person families | Norfolk        |         130908 | Hampden       |         70308 |
| 4-person families | Norfolk        |         157808 | Suffolk       |         77743 |
| 5-person families | Norfolk        |         158949 | Suffolk       |         78964 |
| 6-person families | Norfolk        |         145879 | Suffolk       |         80929 |

I also calculated the widths of the confidence intervals to identify
which estimates have the greatest absolute uncertainty.

``` r
df_widest <-
  df_ma %>%
  arrange(desc(interval_width)) %>%
  select(
    county,
    category,
    income_estimate,
    interval_width
  ) %>%
  slice_head(n = 10)

df_widest %>%
  knitr::kable(digits = 0)
```

| county    | category          | income_estimate | interval_width |
|:----------|:------------------|----------------:|---------------:|
| Nantucket | 5-person families |          123393 |         228740 |
| Dukes     | 5-person families |          104115 |         135860 |
| Nantucket | 3-person families |          108750 |         119017 |
| Hampshire | 6-person families |          142829 |         114091 |
| Berkshire | 6-person families |          128417 |          95874 |
| Dukes     | 4-person families |          116313 |          78850 |
| Dukes     | 3-person families |           99643 |          69909 |
| Nantucket | 4-person families |          124000 |          64162 |
| Franklin  | 6-person families |           88750 |          62067 |
| Franklin  | 5-person families |          102708 |          59114 |

``` r
df_county_width <-
  df_ma %>%
  group_by(county) %>%
  summarize(
    available_categories = n(),
    median_interval_width = median(interval_width),
    maximum_interval_width = max(interval_width),
    .groups = "drop"
  ) %>%
  arrange(desc(median_interval_width))

df_county_width %>%
  knitr::kable(digits = 0)
```

| county | available_categories | median_interval_width | maximum_interval_width |
|:---|---:|---:|---:|
| Nantucket | 4 | 91590 | 228740 |
| Dukes | 4 | 74380 | 135860 |
| Berkshire | 5 | 34627 | 95874 |
| Barnstable | 5 | 20463 | 48826 |
| Hampshire | 5 | 19720 | 114091 |
| Franklin | 5 | 17860 | 62067 |
| Plymouth | 5 | 15502 | 35852 |
| Hampden | 5 | 15220 | 34477 |
| Norfolk | 5 | 13930 | 29234 |
| Suffolk | 5 | 13726 | 23099 |
| Bristol | 5 | 11854 | 29106 |
| Essex | 5 | 10328 | 27465 |
| Worcester | 5 | 10047 | 30982 |
| Middlesex | 5 | 7823 | 22126 |

``` r
df_county_width %>%
  ggplot(
    mapping = aes(
      x = fct_reorder(county, median_interval_width),
      y = median_interval_width
    )
  ) +
  geom_col(fill = "steelblue") +
  coord_flip() +
  scale_y_continuous(
    labels = scales::label_dollar()
  ) +
  labs(
    title = "Typical Confidence Interval Width by County",
    x = "County",
    y = "Median width of available 99% confidence intervals"
  ) +
  theme_minimal()
```

![](c09-income-assignment_files/figure-gfm/q6-width-plot-1.png)<!-- -->

``` r
df_ma_family_summary <- df_ma %>%
  group_by(category) %>%
  summarize(counties = n_distinct(county),
            median_of_county_income_estimates = median(income_estimate),
            median_interval_width = median(interval_width), .groups = "drop") %>%
  arrange(category)

knitr::kable(df_ma_family_summary, digits = 0)
```

| category | counties | median_of_county_income_estimates | median_interval_width |
|:---|---:|---:|---:|
| 2-person families | 14 | 80176 | 7316 |
| 3-person families | 14 | 98522 | 11091 |
| 4-person families | 14 | 114818 | 15738 |
| 5-person families | 14 | 115235 | 24160 |
| 6-person families | 12 | 122021 | 32729 |

``` r
df_ma_complete <- df_ma %>%
  group_by(county) %>%
  filter(n_distinct(category) == 5) %>% ungroup()

df_ma_paired <- df_ma_complete %>%
  select(county, category, income_estimate, interval_width) %>%
  pivot_wider(names_from = category, values_from = c(income_estimate, interval_width)) %>%
  summarize(counties = n(),
            higher_income_six_vs_two = sum(`income_estimate_6-person families` >
                                          `income_estimate_2-person families`),
            wider_interval_six_vs_two = sum(`interval_width_6-person families` >
                                            `interval_width_2-person families`))

knitr::kable(df_ma_paired)
```

| counties | higher_income_six_vs_two | wider_interval_six_vs_two |
|---------:|-------------------------:|--------------------------:|
|       12 |                       12 |                        12 |

The table compares the median of the county-level income estimates and
the typical 99% interval width for each family size. Among the 12
counties with all five estimates available, 12 have a higher six-person
than two-person income estimate, and 12 have a wider six-person
interval. Comparing the same counties helps avoid changes in county
composition. These are unweighted summaries of county-level estimates,
not estimates of statewide median family income. A wider confidence
interval indicates less precision, not a wider range of individual
families’ incomes.

#### Suffolk County

I wanted to examine Suffolk County separately to determine how much the
confidence intervals overlap across different family sizes.

``` r
df_suffolk <-
  df_ma %>%
  filter(county == "Suffolk") %>%
  arrange(category)

df_suffolk %>%
  select(
    category,
    income_estimate,
    income_SE,
    income_lo,
    income_hi,
    interval_width
  ) %>%
  knitr::kable(digits = 2)
```

| category | income_estimate | income_SE | income_lo | income_hi | interval_width |
|:---|---:|---:|---:|---:|---:|
| 2-person families | 69602 | 1476.60 | 65798.54 | 73405.46 | 7606.92 |
| 3-person families | 73272 | 1798.18 | 68640.20 | 77903.80 | 9263.59 |
| 4-person families | 77743 | 3124.62 | 69694.51 | 85791.49 | 16096.98 |
| 5-person families | 78964 | 2664.44 | 72100.86 | 85827.14 | 13726.27 |
| 6-person families | 80929 | 4483.89 | 69379.26 | 92478.74 | 23099.47 |

``` r
df_suffolk %>%
  ggplot(
    mapping = aes(
      x = category,
      y = income_estimate
    )
  ) +
  geom_errorbar(
    aes(
      ymin = income_lo,
      ymax = income_hi
    ),
    width = 0.2,
    color = "steelblue"
  ) +
  geom_point(size = 3) +
  scale_y_continuous(
    labels = scales::label_dollar()
  ) +
  labs(
    title = "Median Family Income in Suffolk County",
    x = "Family size",
    y = "Median family income"
  ) +
  theme_minimal()
```

![](c09-income-assignment_files/figure-gfm/q6-suffolk-plot-1.png)<!-- -->

``` r
df_suffolk_pairs <-
  crossing(
    category_a = df_suffolk$category,
    category_b = df_suffolk$category
  ) %>%
  filter(category_a < category_b) %>%
  left_join(
    df_suffolk %>%
      transmute(
        category_a = category,
        lower_a = income_lo,
        upper_a = income_hi
      ),
    by = "category_a"
  ) %>%
  left_join(
    df_suffolk %>%
      transmute(
        category_b = category,
        lower_b = income_lo,
        upper_b = income_hi
      ),
    by = "category_b"
  ) %>%
  mutate(
    intervals_overlap =
      lower_a <= upper_b & lower_b <= upper_a
  )

df_suffolk_pairs %>%
  select(
    category_a,
    category_b,
    intervals_overlap
  ) %>%
  knitr::kable()
```

| category_a        | category_b        | intervals_overlap |
|:------------------|:------------------|:------------------|
| 2-person families | 3-person families | TRUE              |
| 2-person families | 4-person families | TRUE              |
| 2-person families | 5-person families | TRUE              |
| 2-person families | 6-person families | TRUE              |
| 3-person families | 4-person families | TRUE              |
| 3-person families | 5-person families | TRUE              |
| 3-person families | 6-person families | TRUE              |
| 4-person families | 5-person families | TRUE              |
| 4-person families | 6-person families | TRUE              |
| 5-person families | 6-person families | TRUE              |

``` r
n_overlapping <-
  sum(df_suffolk_pairs$intervals_overlap)

n_pairs <-
  nrow(df_suffolk_pairs)
```

**Observations:**

- What patterns are visible across Massachusetts counties?

  - The graph shows that median family income varies across both
    counties and family sizes.

  - For two-person families, the highest available median income
    estimate is in Nantucket County, at \$116,174.

  - The lowest available estimate for the same family size is in Hampden
    County, at \$60,187.

  - Norfolk County has the highest available income estimates for 4 out
    of the five family-size categories.

  - Comparing families of the same size helps make the comparison more
    meaningful because we are not mixing different family-size
    categories.

  - The confidence intervals also vary considerably in width, which
    shows that some income estimates are much more precise than others.

  - A county having a higher estimated median income does not
    necessarily mean that its true median income is higher. We need to
    consider the uncertainty associated with both estimates.

- Can you confidently distinguish between incomes for different family
  sizes in Suffolk County? Why or why not?

  - There are 10 pairwise comparisons between the available family-size
    categories in Suffolk County.

  - Of these, 10 pairs have overlapping 99% confidence intervals.

  - All of the available pairwise confidence intervals overlap, so the
    graph does not provide clear visual separation between the
    categories.

  - The estimated median income for two-person families in Suffolk
    County is \$69,602, while the estimate for six-person families is
    \$80,929.

  - Although the point estimates increase with family size in Suffolk
    County, the uncertainty associated with these estimates makes it
    difficult to distinguish between the categories using the graph
    alone.

  - Overlapping confidence intervals do not prove that the population
    medians are equal.

  - Similarly, comparing separate confidence intervals is not the same
    as constructing a confidence interval for the difference between two
    median income estimates.

  - To formally determine whether specific family sizes differ, I would
    need an appropriate standard error for the difference, accounting
    for any dependence between the estimates.

- Which counties have the widest confidence intervals?

  - The widest individual confidence interval belongs to Nantucket
    County for 5-person families.

  - Its width is approximately \$228,740.

  - When comparing counties using their median confidence interval
    width, Nantucket, Dukes, Berkshire have the three largest typical
    widths among the available estimates.

  - Wider confidence intervals indicate greater absolute uncertainty in
    the reported median incomes.

  - This could be related to smaller survey samples or greater income
    variability within those family-size categories.

  - Some counties do not have usable estimates for every family-size
    category. The median interval width comparison therefore uses the
    available categories for each county.

  - We would need information about the actual survey sample sizes and
    the distribution of family incomes to determine which explanation
    contributes more to the observed uncertainty.

### **q7** Plot the standard error against population for all counties. Create a visual that effectively highlights the trends in the data. Answer the questions under *observations* below.

Plot income standard error against county population for all available
counties.

``` r
df_q7 <-
  df_data %>%
  filter(
    is.finite(population_estimate),
    is.finite(income_SE),
    population_estimate > 0,
    income_SE > 0
  )

df_q7 %>%
  ggplot(
    mapping = aes(
      x = population_estimate,
      y = income_SE
    )
  ) +
  geom_point(
    alpha = 0.25,
    size = 1,
    color = "steelblue"
  ) +
  geom_smooth(
    method = "lm",
    formula = y ~ x,
    se = FALSE,
    color = "darkorange"
  ) +
  facet_wrap(~ category) +
  scale_x_log10(
    labels = scales::label_comma()
  ) +
  scale_y_log10(
    labels = scales::label_dollar()
  ) +
  labs(
    title = "Population and Uncertainty in Median Family Income",
    x = "County population (log scale)",
    y = "Income standard error (log scale)"
  ) +
  theme_minimal()
```

![](c09-income-assignment_files/figure-gfm/q7-task-1.png)<!-- -->

I used logarithmic scales because county populations and standard errors
vary across several orders of magnitude. This makes it easier to examine
both smaller and larger counties on the same graph.

The orange lines summarize the relationship between population and
standard error on the logarithmic scales.

Only positive and finite values are included because zero and negative
values cannot be represented on logarithmic axes.

I also calculated Spearman correlations to determine whether there is an
overall increasing or decreasing relationship within each family-size
category.

``` r
df_q7_correlation <-
  df_q7 %>%
  group_by(category) %>%
  summarize(
    county_records = n(),
    spearman_correlation = cor(
      population_estimate,
      income_SE,
      method = "spearman"
    ),
    .groups = "drop"
  )

df_q7_correlation %>%
  knitr::kable(digits = 4)
```

| category          | county_records | spearman_correlation |
|:------------------|---------------:|---------------------:|
| 2-person families |           3219 |              -0.7118 |
| 3-person families |           3194 |              -0.6883 |
| 4-person families |           3173 |              -0.6615 |
| 5-person families |           3047 |              -0.5457 |
| 6-person families |           2653 |              -0.3297 |

``` r
n_negative <-
  sum(df_q7_correlation$spearman_correlation < 0)
```

To further support the comparison between small and large counties, I
divided counties into four groups based on their population.

``` r
df_population_groups <-
  df_pop_join %>%
  filter(
    is.finite(population_estimate),
    population_estimate > 0
  ) %>%
  mutate(
    population_group = ntile(population_estimate, 4),
    population_group = factor(
      population_group,
      levels = 1:4,
      labels = c(
        "Smallest 25%",
        "Second 25%",
        "Third 25%",
        "Largest 25%"
      )
    )
  ) %>%
  select(
    Geography,
    population_group
  )

df_q7_grouped <-
  df_q7 %>%
  left_join(
    df_population_groups,
    by = "Geography"
  )

df_q7_group_summary <-
  df_q7_grouped %>%
  group_by(
    category,
    population_group
  ) %>%
  summarize(
    median_SE = median(income_SE),
    county_records = n(),
    .groups = "drop"
  )

df_q7_group_summary %>%
  knitr::kable(digits = 2)
```

| category          | population_group | median_SE | county_records |
|:------------------|:-----------------|----------:|---------------:|
| 2-person families | Smallest 25%     |   4745.90 |            805 |
| 2-person families | Second 25%       |   3260.18 |            805 |
| 2-person families | Third 25%        |   2351.67 |            804 |
| 2-person families | Largest 25%      |   1541.64 |            805 |
| 3-person families | Smallest 25%     |   9051.67 |            781 |
| 3-person families | Second 25%       |   6572.64 |            804 |
| 3-person families | Third 25%        |   4644.98 |            804 |
| 3-person families | Largest 25%      |   2796.96 |            805 |
| 4-person families | Smallest 25%     |  10579.33 |            763 |
| 4-person families | Second 25%       |   7784.80 |            801 |
| 4-person families | Third 25%        |   5493.62 |            804 |
| 4-person families | Largest 25%      |   3149.54 |            805 |
| 5-person families | Smallest 25%     |  13461.09 |            672 |
| 5-person families | Second 25%       |  11347.11 |            772 |
| 5-person families | Third 25%        |   8492.40 |            798 |
| 5-person families | Largest 25%      |   4877.81 |            805 |
| 6-person families | Smallest 25%     |  14827.36 |            467 |
| 6-person families | Second 25%       |  14596.35 |            650 |
| 6-person families | Third 25%        |  13422.80 |            732 |
| 6-person families | Largest 25%      |   8066.57 |            804 |

``` r
df_q7_group_summary %>%
  ggplot(
    mapping = aes(
      x = population_group,
      y = median_SE,
      color = category,
      group = category
    )
  ) +
  geom_line(linewidth = 0.8) +
  geom_point(size = 2.5) +
  scale_y_continuous(
    labels = scales::label_dollar()
  ) +
  labs(
    title = "Typical Standard Error by County Population",
    x = "County population group",
    y = "Median income standard error",
    color = "Family size"
  ) +
  theme_minimal() +
  theme(
    axis.text.x = element_text(
      angle = 20,
      hjust = 1
    )
  )
```

![](c09-income-assignment_files/figure-gfm/q7-group-plot-1.png)<!-- -->

``` r
df_q7_two_person <-
  df_q7_group_summary %>%
  filter(category == "2-person families")

small_county_SE <-
  df_q7_two_person %>%
  filter(population_group == "Smallest 25%") %>%
  pull(median_SE)

large_county_SE <-
  df_q7_two_person %>%
  filter(population_group == "Largest 25%") %>%
  pull(median_SE)

tibble(
  smallest_counties_median_SE = small_county_SE,
  largest_counties_median_SE = large_county_SE,
  ratio = small_county_SE / large_county_SE
) %>%
  knitr::kable(digits = 2)
```

| smallest_counties_median_SE | largest_counties_median_SE | ratio |
|----------------------------:|---------------------------:|------:|
|                      4745.9 |                    1541.64 |  3.08 |

**Observations:**

- What overall trend do you see between standard error and population?
  Why might this trend exist?

  - The Spearman correlation is negative for 5 out of 5 family-size
    categories.

  - For two-person families, the correlation between county population
    and standard error is -0.712.

  - For six-person families, the corresponding correlation is -0.33.

  - The negative relationship is stronger for two-person families than
    for six-person families. This suggests that population alone may be
    less informative about uncertainty for larger family-size
    categories.

  - The median standard error for two-person families in the smallest
    population quartile is \$4,746.

  - In the largest population quartile, the corresponding median
    standard error is \$1,542.

  - The median standard error in the smallest population quartile is
    approximately 3.08 times that of the largest population quartile.

  - These comparisons allow us to examine the relationship without
    relying only on the visual appearance of the scatterplots.

  - Larger counties may have larger effective survey sample sizes, which
    would help explain lower standard errors.

  - Standard error also depends on the variability of the quantity being
    measured. Two counties with similar populations can therefore have
    different standard errors.

  - County population is not the same thing as the number of families
    sampled by the ACS. It is only an approximate indicator of the
    number of people who could contribute to the survey estimates.

- What does this overall trend tell you about the relative ease of
  studying small and large counties?

  - Studying smaller counties may be more difficult when fewer survey
    observations are available.

  - Greater uncertainty can make it harder to distinguish between county
    income estimates or between different family-size categories within
    the same county.

  - Larger counties may provide more precise estimates, but this is not
    guaranteed for every county.

  - Some family-size categories may be uncommon even in relatively large
    counties.

  - The population group table also shows that estimates for larger
    families are less consistently available in smaller counties.

  - To investigate this further, I would want the actual ACS sample
    sizes, survey weights, and income variability within each county and
    family-size category.

  - These would help determine whether the observed differences in
    standard error are primarily explained by sample size, income
    variability, or survey design.

# Going Further

### **q8** Pose your own question about the data. Create a visualization (or table) here, and document your observations.

**My question:** Is family size associated with the relative uncertainty
of median income estimates?

For the previous question, I investigated how the population of a county
relates to the standard error of its income estimates.

I now want to see whether estimates for larger families tend to have
greater relative uncertainty than estimates for smaller families.

I chose to use the coefficient of variation instead of standard error
because median income can differ substantially between family sizes.

The coefficient of variation allows me to compare uncertainty relative
to the size of each estimate.

``` r
df_q8_available <-
  df_data %>%
  filter(
    is.finite(income_CV),
    income_CV >= 0,
    income_estimate > 0
  )

df_q8_availability <-
  df_q8_available %>%
  group_by(category) %>%
  summarize(
    available_counties = n_distinct(Geography),
    .groups = "drop"
  )

df_q8_availability %>%
  knitr::kable()
```

| category          | available_counties |
|:------------------|-------------------:|
| 2-person families |               3219 |
| 3-person families |               3194 |
| 4-person families |               3173 |
| 5-person families |               3047 |
| 6-person families |               2653 |

To make the comparison more consistent, I restricted the main analysis
to counties with usable estimates for all five family-size categories.

``` r
n_categories <-
  n_distinct(df_q3$category)

df_complete_counties <-
  df_q8_available %>%
  group_by(Geography) %>%
  summarize(
    available_categories = n_distinct(category),
    .groups = "drop"
  ) %>%
  filter(
    available_categories == n_categories
  )

df_q8 <-
  df_q8_available %>%
  semi_join(
    df_complete_counties,
    by = "Geography"
  )

assertthat::assert_that(
  nrow(df_q8) > 0
)
```

    ## [1] TRUE

``` r
nrow(df_complete_counties)
```

    ## [1] 2568

I calculated how many geographic areas were retained and excluded from
this complete-case analysis.

``` r
df_q8_coverage <-
  tibble(
    total_counties = n_distinct(df_data$Geography),
    included_counties = nrow(df_complete_counties)
  ) %>%
  mutate(
    excluded_counties = total_counties - included_counties,
    percentage_included =
      100 * included_counties / total_counties
  )

df_q8_coverage %>%
  knitr::kable(digits = 2)
```

| total_counties | included_counties | excluded_counties | percentage_included |
|---------------:|------------------:|------------------:|--------------------:|
|           3220 |              2568 |               652 |               79.75 |

``` r
df_q8_summary <-
  df_q8 %>%
  group_by(category) %>%
  summarize(
    counties = n_distinct(Geography),
    median_income = median(income_estimate),
    median_SE = median(income_SE),
    median_CV = median(income_CV),
    lower_quartile_CV = quantile(income_CV, 0.25),
    upper_quartile_CV = quantile(income_CV, 0.75),
    .groups = "drop"
  )

df_q8_summary %>%
  mutate(
    across(
      contains("CV"),
      ~ 100 * .x
    )
  ) %>%
  rename(
    median_CV_percent = median_CV,
    lower_quartile_percent = lower_quartile_CV,
    upper_quartile_percent = upper_quartile_CV
  ) %>%
  knitr::kable(digits = 2)
```

| category | counties | median_income | median_SE | median_CV_percent | lower_quartile_percent | upper_quartile_percent |
|:---|---:|---:|---:|---:|---:|---:|
| 2-person families | 2568 | 57765.0 | 2371.73 | 4.25 | 2.73 | 6.56 |
| 3-person families | 2568 | 65633.5 | 4634.65 | 7.33 | 4.57 | 11.85 |
| 4-person families | 2568 | 75417.0 | 5397.26 | 7.33 | 4.45 | 12.35 |
| 5-person families | 2568 | 73186.0 | 7913.68 | 11.07 | 6.39 | 18.97 |
| 6-person families | 2568 | 72480.0 | 11753.50 | 16.97 | 9.45 | 28.79 |

``` r
df_q8 %>%
  ggplot(
    mapping = aes(
      x = category,
      y = income_CV
    )
  ) +
  geom_boxplot(
    fill = "lightblue",
    outlier.alpha = 0.2
  ) +
  scale_y_continuous(
    labels = scales::label_percent()
  ) +
  labs(
    title = "Relative Income Uncertainty by Family Size",
    x = "Family size",
    y = "Coefficient of variation"
  ) +
  theme_minimal()
```

![](c09-income-assignment_files/figure-gfm/q8-visualization-1.png)<!-- -->

The boxplots show the distribution of coefficients of variation across
the same set of counties for each family size.

The middle line in each box represents the median coefficient of
variation. The box contains the middle 50% of observations.

``` r
df_q8_summary %>%
  ggplot(
    mapping = aes(
      x = category,
      y = median_CV,
      group = 1
    )
  ) +
  geom_line(
    color = "steelblue",
    linewidth = 1
  ) +
  geom_point(
    color = "steelblue",
    size = 3
  ) +
  geom_text(
    aes(
      label = scales::percent(
        median_CV,
        accuracy = 0.1
      )
    ),
    vjust = -1
  ) +
  scale_y_continuous(
    labels = scales::label_percent(),
    expand = expansion(mult = c(0.05, 0.2))
  ) +
  labs(
    title = "Typical Relative Uncertainty by Family Size",
    x = "Family size",
    y = "Median coefficient of variation"
  ) +
  theme_minimal()
```

![](c09-income-assignment_files/figure-gfm/q8-median-comparison-1.png)<!-- -->

I also compared two-person and six-person families within each county
rather than only comparing the overall distributions. This helps account
for differences in which counties are represented in each category.

``` r
df_q8_paired <-
  df_q8 %>%
  filter(
    category %in% c(
      "2-person families",
      "6-person families"
    )
  ) %>%
  select(
    Geography,
    category,
    income_CV
  ) %>%
  pivot_wider(
    names_from = category,
    values_from = income_CV
  ) %>%
  mutate(
    difference =
      `6-person families` - `2-person families`
  )

df_q8_paired_summary <-
  df_q8_paired %>%
  summarize(
    counties = n(),
    counties_higher_for_six = sum(difference > 0),
    counties_higher_for_two = sum(difference < 0),
    counties_equal = sum(difference == 0),
    proportion_higher_for_six =
      mean(difference > 0),
    median_difference =
      median(difference)
  )

df_q8_paired_summary %>%
  knitr::kable(digits = 4)
```

| counties | counties_higher_for_six | counties_higher_for_two | counties_equal | proportion_higher_for_six | median_difference |
|---:|---:|---:|---:|---:|---:|
| 2568 | 2423 | 145 | 0 | 0.9435 | 0.1238 |

``` r
df_q8_low <-
  df_q8_summary %>%
  slice_min(
    median_CV,
    n = 1,
    with_ties = FALSE
  )

df_q8_high <-
  df_q8_summary %>%
  slice_max(
    median_CV,
    n = 1,
    with_ties = FALSE
  )
```

**Observations:**

- The analysis includes 2,568 counties and county equivalents with
  available estimates for all five family-size categories.

- This represents approximately 79.75% of the geographic areas in the
  original dataset.

- A total of 652 geographic areas were excluded because they did not
  have usable coefficients of variation for all five categories.

- The family-size category with the lowest median coefficient of
  variation is 2-person families, with a median CV of 4.25%.

- The category with the highest median coefficient of variation is
  6-person families, with a median CV of 16.97%.

- The highest median coefficient of variation is approximately 3.99
  times the lowest median coefficient of variation.

- The median coefficients of variation for three-person and four-person
  families are quite similar. The increase in relative uncertainty is
  therefore not necessarily equally large between every successive
  family-size category.

- When comparing two-person and six-person families within the same
  county, 94.4% of counties have a higher coefficient of variation for
  six-person families.

- This corresponds to 2,423 out of 2,568 geographic areas in the
  comparison.

- The median difference between the coefficients of variation for
  six-person and two-person families is 12.38 percentage points.

- This supports the idea that estimates for larger families tend to have
  greater relative uncertainty in the counties included in the analysis.

- One possible explanation is that larger families may be less common,
  resulting in fewer survey observations for these categories.

- However, this analysis does not establish that family size itself
  causes greater uncertainty.

- The variability of income within each family-size category may also
  contribute to the differences.

- Restricting the analysis to counties with all five categories makes
  the comparison more consistent, but it may exclude counties with
  smaller populations or fewer available estimates.

- Each county contributes equally to this analysis. The results
  therefore describe patterns across the included geographic areas
  rather than across all individual families in the United States.

- To better understand the reason for these differences, I would want to
  compare the actual survey sample sizes and income variability for each
  family-size category within each county.

# Overall Reflection

This challenge helped me understand why it is important to consider the
uncertainty associated with an estimate rather than looking only at the
estimated value.

When comparing median income across Massachusetts counties, I found that
the confidence intervals were important for understanding how
confidently we could distinguish between estimates. Even when the
estimated incomes were different, the confidence intervals sometimes
overlapped considerably.

I also learned that standard error and the coefficient of variation
provide different information. Standard error describes uncertainty in
the original units of the estimate, while the coefficient of variation
describes uncertainty relative to the size of the estimate.

The population analysis showed that estimates from smaller counties tend
to have larger standard errors. However, population is not the same as
the actual survey sample size, so we cannot use this relationship alone
to explain the differences in uncertainty.

Comparing family-size categories showed me that uncertainty can vary
across different subgroups even when we are studying the same counties.
In particular, the estimates for six-person families generally had
greater relative uncertainty than those for two-person families.

I also learned that missing data can affect which observations are
included in an analysis. Restricting my comparison to counties with
complete estimates allowed me to compare the same geographic areas
across all five family-size categories, but it also limited the
population to which I could generalize my observations.

Overall, this challenge made it clear that a reported estimate should
not be interpreted without considering its uncertainty, the sampling
process, and the population it represents.

# References

- United States Census Bureau. American Community Survey, 2018 Five-Year
  Estimates, Table B01003: Total Population.

  <https://data.census.gov/table/ACSDT5Y2018.B01003>

- United States Census Bureau. American Community Survey, 2018 Five-Year
  Estimates, Table S1903: Median Income in the Past 12 Months.

  <https://data.census.gov/table/ACSST5Y2018.S1903>

- United States Census Bureau. Using ACS Estimates and Margin of Error.

  <https://www.census.gov/data/academy/webinars/2020/calculating-margins-of-error-acs.html>

- Spielman, S. E., Folch, D. C., and Nagle, N. N. Patterns and Causes of
  Uncertainty in the American Community Survey. Applied Geography, 46,
  147â€“157.

  <https://doi.org/10.1016/j.apgeog.2013.11.002>
