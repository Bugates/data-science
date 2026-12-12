Massachusetts Highway Stops
================
Navya Tiwari

- [Resubmission Updates](#resubmission-updates)
- [Purpose](#purpose)
- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
- [Background](#background)
- [Setup](#setup)
  - [**q1** Go to the Stanford Open Policing Project page and download
    the Massachusetts State Police records in `Rds` format. Move the
    data to your `data` folder and match the `filename` to load the
    data.](#q1-go-to-the-stanford-open-policing-project-page-and-download-the-massachusetts-state-police-records-in-rds-format-move-the-data-to-your-data-folder-and-match-the-filename-to-load-the-data)
- [EDA](#eda)
  - [**q2** Do your “first checks” on the dataset. What are the basic
    facts about this
    dataset?](#q2-do-your-first-checks-on-the-dataset-what-are-the-basic-facts-about-this-dataset)
  - [**q3** Check the set of factor levels for `subject_race` and
    `raw_Race`. What do you note about overlap / difference between the
    two
    sets?](#q3-check-the-set-of-factor-levels-for-subject_race-and-raw_race-what-do-you-note-about-overlap--difference-between-the-two-sets)
  - [**q4** Check whether `subject_race` and `raw_Race` match for a
    large fraction of cases. Which of the two hypotheses above is most
    likely, based on your
    results?](#q4-check-whether-subject_race-and-raw_race-match-for-a-large-fraction-of-cases-which-of-the-two-hypotheses-above-is-most-likely-based-on-your-results)
  - [Visualization](#visualization)
    - [**q5** Compare the *arrest rate*—the fraction of total cases in
      which the subject was arrested—across different factors. Create as
      many visuals (or tables) as you need, but make sure to check the
      trends across all of the `subject` variables. Answer the questions
      under *observations*
      below.](#q5-compare-the-arrest-ratethe-fraction-of-total-cases-in-which-the-subject-was-arrestedacross-different-factors-create-as-many-visuals-or-tables-as-you-need-but-make-sure-to-check-the-trends-across-all-of-the-subject-variables-answer-the-questions-under-observations-below)
- [Modeling](#modeling)
  - [**q6** Run the following code and interpret the regression
    coefficients. Answer the questions under *observations*
    below.](#q6-run-the-following-code-and-interpret-the-regression-coefficients-answer-the-questions-under-observations-below)
  - [**q7** Re-fit the logistic regression from q6 setting `"white"` as
    the reference level for `subject_race`. Interpret the model terms
    and answer the questions
    below.](#q7-re-fit-the-logistic-regression-from-q6-setting-white-as-the-reference-level-for-subject_race-interpret-the-model-terms-and-answer-the-questions-below)
  - [**q8** Re-fit the model using a factor indicating the presence of
    contraband in the subject’s vehicle. Answer the questions under
    *observations*
    below.](#q8-re-fit-the-model-using-a-factor-indicating-the-presence-of-contraband-in-the-subjects-vehicle-answer-the-questions-under-observations-below)
  - [**q9** Go deeper: Pose at least one more question about the data
    and fit at least one more model in support of answering that
    question.](#q9-go-deeper-pose-at-least-one-more-question-about-the-data-and-fit-at-least-one-more-model-in-support-of-answering-that-question)
- [Summary of Model Results](#summary-of-model-results)
- [Conclusion](#conclusion)
- [Further Reading](#further-reading)

# Resubmission Updates

**Grader Comment:** Please submit the .md file! I cannot currently
download the Mass data to run in the .Rmd file for general grading.

**Update made:** I downloaded the Massachusetts State Police dataset
from the Stanford Open Policing Project and completed the analysis
locally. The knitted Markdown report includes the code, numerical
results, visualizations, and observations for all nine questions.

I will submit the link to the knitted Markdown report along with its
supporting figure files so that the analysis can be reviewed without
having to download the original dataset.

I also expanded my observations to include numerical comparisons,
explained the interpretation of logistic regression coefficients, and
discussed the limitations of using recorded police stops to understand
differences in arrest and search outcomes.

**Further updates:** I restored the grading rubric and full question
prompts, explicitly compared the two raw-race hypotheses, clarified the
unknown category and nonlinear age pattern, and separated the
searched-sample selection effect from the effect of adding contraband.

# Purpose

In this challenge, we use logistic regression to study police stops in
Massachusetts and understand how different factors relate to the
probability of being arrested.

<!-- include-rubric -->

# Grading Rubric

<!-- -------------------------------------------------- -->

Unlike exercises, **challenges will be graded**. The following rubrics
define how you will be graded, both on an individual and team basis.

## Individual

<!-- ------------------------- -->

| Category | Needs Improvement | Satisfactory |
|----|----|----|
| Effort | Some task **q**’s left unattempted | All task **q**’s attempted |
| Observed | Did not document observations, or observations incorrect | Documented correct observations based on analysis |
| Supported | Some observations not clearly supported by analysis | All observations clearly supported by analysis (table, graph, etc.) |
| Assessed | Observations include claims not supported by the data, or reflect a level of certainty not warranted by the data | Observations are appropriately qualified by the quality & relevance of the data and (in)conclusiveness of the support |
| Specified | Uses the phrase “more data are necessary” without clarification | Any statement that “more data are necessary” specifies which *specific* data are needed to answer what *specific* question |
| Code Styled | Violations of the [style guide](https://style.tidyverse.org/) hinder readability | Code sufficiently close to the [style guide](https://style.tidyverse.org/) |

## Submission

<!-- ------------------------- -->

Make sure to commit both the challenge report (`report.md` file) and
supporting files (`report_files/` folder) when you are done! Then submit
a link to Canvas. **Your Challenge submission is not complete without
all files uploaded to GitHub.**

# Background

We will use data from the [Stanford Open Policing
Project](https://openpolicing.stanford.edu/data/), specifically the
Massachusetts State Police police stops dataset.

``` r
library(tidyverse)
library(broom)

theme_set(theme_minimal())

options(scipen = 999)

knitr::opts_chunk$set(
  echo = TRUE,
  fig.width = 9,
  fig.height = 6
)

# clean category labels for comparisons

clean_category <- function(x) {
  x %>%
    as.character() %>%
    str_trim() %>%
    str_to_lower() %>%
    na_if("")
}

# summarize logistic regression coefficients and odds ratios

odds_table <- function(model) {
  tidy(model) %>%
    mutate(
      odds_ratio = exp(estimate),
      lower = exp(estimate - qnorm(0.975) * std.error),
      upper = exp(estimate + qnorm(0.975) * std.error)
    )
}

# summarize the number of stops and observed outcomes

outcome_summary <- function(data, group, outcome) {
  data %>%
    filter(
      !is.na({{ group }}),
      !is.na({{ outcome }})
    ) %>%
    group_by({{ group }}) %>%
    summarize(
      total = n(),
      events = sum({{ outcome }}),
      rate = mean({{ outcome }}),
      .groups = "drop"
    )
}
```

# Setup

### **q1** Go to the [Stanford Open Policing Project](https://openpolicing.stanford.edu/data/) page and download the Massachusetts State Police records in `Rds` format. Move the data to your `data` folder and match the `filename` to load the data.

``` r
filename <- "data/yg821jf8611_ma_statewide_2020_04_01.rds"

df_data <- readRDS(filename)
```

``` r
tibble(
  observations = nrow(df_data),
  variables = ncol(df_data),
  file_size_MB = file.info(filename)$size / 1024^2
) %>%
  knitr::kable(digits = 2)
```

| observations | variables | file_size_MB |
|-------------:|----------:|-------------:|
|      3416238 |        24 |        27.79 |

**Observations:**

- I downloaded the Massachusetts State Police dataset from the Stanford
  Open Policing Project.

- The dataset contains 3,416,238 recorded police stops.

- The original dataset contains 24 variables describing the stops and
  their outcomes.

- I saved the dataset locally so that the analysis can be reproduced
  without downloading the data every time the report is knitted.

# EDA

### **q2** Do your “first checks” on the dataset. What are the basic facts about this dataset?

``` r
dim(df_data)
```

    ## [1] 3416238      24

``` r
names(df_data)
```

    ##  [1] "raw_row_number"             "date"                      
    ##  [3] "location"                   "county_name"               
    ##  [5] "subject_age"                "subject_race"              
    ##  [7] "subject_sex"                "type"                      
    ##  [9] "arrest_made"                "citation_issued"           
    ## [11] "warning_issued"             "outcome"                   
    ## [13] "contraband_found"           "contraband_drugs"          
    ## [15] "contraband_weapons"         "contraband_alcohol"        
    ## [17] "contraband_other"           "frisk_performed"           
    ## [19] "search_conducted"           "search_basis"              
    ## [21] "reason_for_stop"            "vehicle_type"              
    ## [23] "vehicle_registration_state" "raw_Race"

``` r
head(df_data)
```

    ## # A tibble: 6 × 24
    ##   raw_row_number date       location      county_name   subject_age subject_race
    ##   <chr>          <date>     <chr>         <chr>               <int> <fct>       
    ## 1 1              2007-06-06 MIDDLEBOROUGH Plymouth Cou…          33 white       
    ## 2 2              2007-06-07 SEEKONK       Bristol Coun…          36 white       
    ## 3 3              2007-06-07 MEDFORD       Middlesex Co…          56 white       
    ## 4 4              2007-06-07 MEDFORD       Middlesex Co…          37 white       
    ## 5 5              2007-06-07 EVERETT       Middlesex Co…          22 hispanic    
    ## 6 6              2007-06-07 MEDFORD       Middlesex Co…          34 white       
    ## # ℹ 18 more variables: subject_sex <fct>, type <fct>, arrest_made <lgl>,
    ## #   citation_issued <lgl>, warning_issued <lgl>, outcome <fct>,
    ## #   contraband_found <lgl>, contraband_drugs <lgl>, contraband_weapons <lgl>,
    ## #   contraband_alcohol <lgl>, contraband_other <lgl>, frisk_performed <lgl>,
    ## #   search_conducted <lgl>, search_basis <fct>, reason_for_stop <chr>,
    ## #   vehicle_type <chr>, vehicle_registration_state <fct>, raw_Race <chr>

``` r
glimpse(df_data)
```

    ## Rows: 3,416,238
    ## Columns: 24
    ## $ raw_row_number             <chr> "1", "2", "3", "4", "5", "6", "7", "8", "9"…
    ## $ date                       <date> 2007-06-06, 2007-06-07, 2007-06-07, 2007-0…
    ## $ location                   <chr> "MIDDLEBOROUGH", "SEEKONK", "MEDFORD", "MED…
    ## $ county_name                <chr> "Plymouth County", "Bristol County", "Middl…
    ## $ subject_age                <int> 33, 36, 56, 37, 22, 34, 54, 31, 21, 56, 56,…
    ## $ subject_race               <fct> white, white, white, white, hispanic, white…
    ## $ subject_sex                <fct> male, male, female, male, female, male, mal…
    ## $ type                       <fct> vehicular, vehicular, vehicular, vehicular,…
    ## $ arrest_made                <lgl> FALSE, FALSE, FALSE, FALSE, FALSE, FALSE, F…
    ## $ citation_issued            <lgl> TRUE, FALSE, FALSE, FALSE, TRUE, TRUE, TRUE…
    ## $ warning_issued             <lgl> FALSE, TRUE, TRUE, TRUE, FALSE, FALSE, FALS…
    ## $ outcome                    <fct> citation, warning, warning, warning, citati…
    ## $ contraband_found           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_drugs           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_weapons         <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_alcohol         <lgl> FALSE, FALSE, FALSE, FALSE, FALSE, FALSE, F…
    ## $ contraband_other           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ frisk_performed            <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ search_conducted           <lgl> FALSE, TRUE, FALSE, FALSE, FALSE, FALSE, FA…
    ## $ search_basis               <fct> NA, other, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ reason_for_stop            <chr> "Speed", NA, NA, NA, NA, "Speed", NA, NA, N…
    ## $ vehicle_type               <chr> "Passenger", "Commercial", "Passenger", "Co…
    ## $ vehicle_registration_state <fct> MA, MA, MA, MA, MA, MA, MA, MA, MA, MA, MA,…
    ## $ raw_Race                   <chr> "White", "White", "White", "White", "Hispan…

``` r
summary(df_data)
```

    ##    raw_row_number         date                 location      
    ##  Length   :3416238   Min.   :2007-01-01   Length   :3416238  
    ##  N.unique :3416238   1st Qu.:2009-04-22   N.unique :    350  
    ##  N.blank  :      0   Median :2011-07-08   N.blank  :      0  
    ##  Min.nchar:      1   Mean   :2011-07-16   Min.nchar:      3  
    ##  Max.nchar:      7   3rd Qu.:2013-08-27   Max.nchar:     18  
    ##                      Max.   :2015-12-31   NAs      :   6666  
    ##                                                              
    ##     county_name       subject_age                     subject_race    
    ##  Length   :3416238   Min.   :10.00    asian/pacific islander: 166842  
    ##  N.unique :     14   1st Qu.:25.00    black                 : 351610  
    ##  N.blank  :      0   Median :34.00    hispanic              : 338317  
    ##  Min.nchar:     12   Mean   :36.47    white                 :2529780  
    ##  Max.nchar:     17   3rd Qu.:46.00    other                 :  11008  
    ##  NAs      :   6666   Max.   :94.00    unknown               :  17017  
    ##                      NAs    :158006   NAs                   :   1664  
    ##  subject_sex              type         arrest_made     citation_issued
    ##  male  :2362238   pedestrian:      0   Mode :logical   Mode :logical  
    ##  female:1038377   vehicular :3416238   FALSE:3323303   FALSE:1244039  
    ##  NAs   :  15623                        TRUE :92019     TRUE :2171283  
    ##                                        NAs  :916       NAs  :916      
    ##                                                                       
    ##                                                                       
    ##                                                                       
    ##  warning_issued      outcome        contraband_found contraband_drugs
    ##  Mode :logical   warning :1146078   Mode :logical    Mode :logical   
    ##  FALSE:2269244   citation:2171283   FALSE:28256      FALSE:36296     
    ##  TRUE :1146078   summons :      0   TRUE :27474      TRUE :19434     
    ##  NAs  :916       arrest  :  92019   NAs  :3360508    NAs  :3360508   
    ##                  NAs     :   6858                                    
    ##                                                                      
    ##                                                                      
    ##  contraband_weapons contraband_alcohol contraband_other frisk_performed
    ##  Mode :logical      Mode :logical      Mode :logical    Mode :logical  
    ##  FALSE:53237        FALSE:3400070      FALSE:51708      FALSE:51029    
    ##  TRUE :2493         TRUE :16168        TRUE :4022       TRUE :3602     
    ##  NAs  :3360508                         NAs  :3360508    NAs  :3361607  
    ##                                                                        
    ##                                                                        
    ##                                                                        
    ##  search_conducted         search_basis      reason_for_stop   
    ##  Mode :logical    k9            :      0   Length   :3416238  
    ##  FALSE:3360508    plain view    :      0   N.unique :      7  
    ##  TRUE :55730      consent       :   6903   N.blank  :      0  
    ##                   probable cause:  25898   Min.nchar:      5  
    ##                   other         :  18228   Max.nchar:     24  
    ##                   NAs           :3365209   NAs      :1659589  
    ##                                                               
    ##     vehicle_type     vehicle_registration_state      raw_Race      
    ##  Length   :3416238   MA     :3053713            Length   :3416238  
    ##  N.unique :      7   CT     :  82906            N.unique :      8  
    ##  N.blank  :      0   NY     :  69059            N.blank  :      0  
    ##  Min.nchar:      2   NH     :  51514            Min.nchar:      1  
    ##  Max.nchar:     11   RI     :  39375            Max.nchar:     45  
    ##  NAs      :   4963   (Other): 109857            NAs      :   1664  
    ##                      NAs    :   9814

I examined the amount of missing information in each variable because
different parts of the analysis may require different subsets of the
original dataset.

``` r
df_missing <-
  df_data %>%
  summarize(
    across(
      everything(),
      ~ sum(is.na(.))
    )
  ) %>%
  pivot_longer(
    cols = everything(),
    names_to = "variable",
    values_to = "missing"
  ) %>%
  mutate(
    available = nrow(df_data) - missing,
    missing_percentage = 100 * missing / nrow(df_data)
  ) %>%
  arrange(desc(missing))

df_missing %>%
  knitr::kable(digits = 2)
```

| variable                   | missing | available | missing_percentage |
|:---------------------------|--------:|----------:|-------------------:|
| search_basis               | 3365209 |     51029 |              98.51 |
| frisk_performed            | 3361607 |     54631 |              98.40 |
| contraband_found           | 3360508 |     55730 |              98.37 |
| contraband_drugs           | 3360508 |     55730 |              98.37 |
| contraband_weapons         | 3360508 |     55730 |              98.37 |
| contraband_other           | 3360508 |     55730 |              98.37 |
| reason_for_stop            | 1659589 |   1756649 |              48.58 |
| subject_age                |  158006 |   3258232 |               4.63 |
| subject_sex                |   15623 |   3400615 |               0.46 |
| vehicle_registration_state |    9814 |   3406424 |               0.29 |
| outcome                    |    6858 |   3409380 |               0.20 |
| location                   |    6666 |   3409572 |               0.20 |
| county_name                |    6666 |   3409572 |               0.20 |
| vehicle_type               |    4963 |   3411275 |               0.15 |
| subject_race               |    1664 |   3414574 |               0.05 |
| raw_Race                   |    1664 |   3414574 |               0.05 |
| arrest_made                |     916 |   3415322 |               0.03 |
| citation_issued            |     916 |   3415322 |               0.03 |
| warning_issued             |     916 |   3415322 |               0.03 |
| raw_row_number             |       0 |   3416238 |               0.00 |
| date                       |       0 |   3416238 |               0.00 |
| type                       |       0 |   3416238 |               0.00 |
| contraband_alcohol         |       0 |   3416238 |               0.00 |
| search_conducted           |       0 |   3416238 |               0.00 |

``` r
df_missing %>%
  filter(missing > 0) %>%
  ggplot(
    mapping = aes(
      x = reorder(variable, missing_percentage),
      y = missing_percentage
    )
  ) +
  geom_col(fill = "steelblue") +
  coord_flip() +
  labs(
    title = "Missing Information in Police Stop Records",
    x = "Variable",
    y = "Missing observations (%)"
  )
```

![](c12-policing-assignment_files/figure-gfm/q2-missing-plot-1.png)<!-- -->

``` r
df_dates <-
  df_data %>%
  summarize(
    first = min(date, na.rm = TRUE),
    last = max(date, na.rm = TRUE)
  )

df_dates %>%
  knitr::kable()
```

| first      | last       |
|:-----------|:-----------|
| 2007-01-01 | 2015-12-31 |

I also examined the number of recorded arrests, searches, and contraband
findings.

``` r
df_outcomes <-
  df_data %>%
  summarize(
    across(
      c(
        arrest_made,
        search_conducted,
        contraband_found
      ),
      list(
        available = ~ sum(!is.na(.)),
        events = ~ sum(. == TRUE, na.rm = TRUE),
        rate = ~ mean(., na.rm = TRUE)
      ),
      .names = "{.col}__{.fn}"
    )
  ) %>%
  pivot_longer(
    cols = everything(),
    names_to = c("outcome", ".value"),
    names_sep = "__"
  )

df_outcomes %>%
  mutate(
    rate = scales::percent(rate, accuracy = 0.01)
  ) %>%
  knitr::kable()
```

| outcome          | available | events | rate   |
|:-----------------|----------:|-------:|:-------|
| arrest_made      |   3415322 |  92019 | 2.69%  |
| search_conducted |   3416238 |  55730 | 1.63%  |
| contraband_found |     55730 |  27474 | 49.30% |

``` r
df_age_summary <-
  df_data %>%
  summarize(
    available_ages = sum(!is.na(subject_age)),
    minimum_age = min(subject_age, na.rm = TRUE),
    maximum_age = max(subject_age, na.rm = TRUE),
    mean_age = mean(subject_age, na.rm = TRUE),
    median_age = median(subject_age, na.rm = TRUE),
    standard_deviation = sd(subject_age, na.rm = TRUE)
  )

df_age_summary %>%
  knitr::kable(digits = 2)
```

| available_ages | minimum_age | maximum_age | mean_age | median_age | standard_deviation |
|---------------:|------------:|------------:|---------:|-----------:|-------------------:|
|        3258232 |          10 |          94 |    36.47 |         34 |              13.54 |

``` r
df_yearly_stops <-
  df_data %>%
  filter(!is.na(date)) %>%
  mutate(
    year = format(date, "%Y")
  ) %>%
  count(
    year,
    name = "recorded_stops"
  )

df_yearly_stops %>%
  knitr::kable()
```

| year | recorded_stops |
|:-----|---------------:|
| 2007 |         247357 |
| 2008 |         468131 |
| 2009 |         428714 |
| 2010 |         388280 |
| 2011 |         335974 |
| 2012 |         418846 |
| 2013 |         400931 |
| 2014 |         384468 |
| 2015 |         343537 |

``` r
df_yearly_stops %>%
  ggplot(
    mapping = aes(
      x = year,
      y = recorded_stops
    )
  ) +
  geom_col(fill = "steelblue") +
  scale_y_continuous(
    labels = scales::label_comma()
  ) +
  labs(
    title = "Recorded Police Stops by Year",
    x = "Year",
    y = "Number of recorded stops"
  )
```

![](c12-policing-assignment_files/figure-gfm/q2-yearly-stops-1.png)<!-- -->

**Observations:**

- The dataset contains 3,416,238 rows and 24 columns.

- The records cover the period from 2007-01-01 to 2015-12-31.

- Each row represents a recorded police stop rather than a unique
  person. The same person could potentially appear in multiple records.

- The median recorded age is 34 years, while the mean recorded age is
  approximately 36.5 years.

- The dataset contains information about the person who was stopped,
  including their age, race, and sex.

- It also contains information about what happened during the stop, such
  as whether a search was conducted, whether contraband was found, and
  whether an arrest was made.

- Among stops with a known arrest outcome, the observed arrest rate is
  2.69%.

- Among stops with a known search outcome, the observed search rate is
  1.63%.

- Some variables have missing values. The missing-data table shows that
  the availability of information differs across variables.

- I will use records with the information necessary for each analysis
  rather than removing every observation that has a missing value in any
  column.

- The yearly stop counts describe the records included in this dataset.
  A change in the number of recorded stops does not necessarily mean
  that police behavior changed because the completeness of the data may
  also vary across years.

- The dataset only includes people who were stopped by the police. It
  does not represent everyone driving in Massachusetts or the entire
  population of Massachusetts.

The two columns `subject_race` and `raw_Race` could represent different
people (the subject and the officer), or `raw_Race` could be the
original, unprocessed version of `subject_race`. I compared the
categories and their agreement within the same stop to distinguish these
explanations.

### **q3** Check the set of factor levels for `subject_race` and `raw_Race`. What do you note about overlap / difference between the two sets?

``` r
normalized_names <-
  names(df_data) %>%
  str_to_lower() %>%
  str_remove_all("[^a-z0-9]")

raw_candidates <-
  names(df_data)[
    normalized_names %in% c(
      "rawrace",
      "raceraw",
      "rawsubjectrace",
      "subjectraceraw"
    )
  ]

raw_name <- if (length(raw_candidates) > 0) {
  raw_candidates[1]
} else {
  NA_character_
}

raw_name
```

    ## [1] "raw_Race"

``` r
race <-
  clean_category(df_data$subject_race) %>%
  na.omit() %>%
  unique() %>%
  sort()

raw <- if (!is.na(raw_name)) {
  clean_category(df_data[[raw_name]]) %>%
    na.omit() %>%
    unique() %>%
    sort()
} else {
  character(0)
}

race
```

    ## [1] "asian/pacific islander" "black"                  "hispanic"              
    ## [4] "other"                  "unknown"                "white"

``` r
raw
```

    ## [1] "a"                                            
    ## [2] "american indian or alaskan native"            
    ## [3] "asian or pacific islander"                    
    ## [4] "black"                                        
    ## [5] "hispanic"                                     
    ## [6] "middle eastern or east indian (south asian)"  
    ## [7] "none - for no operator present citations only"
    ## [8] "white"

``` r
overlap <- intersect(race, raw)

race_only <- setdiff(race, raw)

raw_only <- setdiff(raw, race)

tibble(
  comparison = c(
    "Subject race categories",
    "Raw race categories",
    "Categories in both",
    "Subject race only",
    "Raw race only"
  ),
  categories = c(
    paste(race, collapse = ", "),
    paste(raw, collapse = ", "),
    paste(overlap, collapse = ", "),
    paste(race_only, collapse = ", "),
    paste(raw_only, collapse = ", ")
  )
) %>%
  knitr::kable()
```

| comparison | categories |
|:---|:---|
| Subject race categories | asian/pacific islander, black, hispanic, other, unknown, white |
| Raw race categories | a, american indian or alaskan native, asian or pacific islander, black, hispanic, middle eastern or east indian (south asian), none - for no operator present citations only, white |
| Categories in both | black, hispanic, white |
| Subject race only | asian/pacific islander, other, unknown |
| Raw race only | a, american indian or alaskan native, asian or pacific islander, middle eastern or east indian (south asian), none - for no operator present citations only |

``` r
df_subject_race_counts <-
  df_data %>%
  transmute(
    race = clean_category(subject_race)
  ) %>%
  count(race, sort = TRUE) %>%
  mutate(
    proportion = n / sum(n)
  )

df_subject_race_counts %>%
  mutate(
    proportion = scales::percent(
      proportion,
      accuracy = 0.01
    )
  ) %>%
  knitr::kable()
```

| race                   |       n | proportion |
|:-----------------------|--------:|:-----------|
| white                  | 2529780 | 74.05%     |
| black                  |  351610 | 10.29%     |
| hispanic               |  338317 | 9.90%      |
| asian/pacific islander |  166842 | 4.88%      |
| unknown                |   17017 | 0.50%      |
| other                  |   11008 | 0.32%      |
| NA                     |    1664 | 0.05%      |

``` r
if (!is.na(raw_name)) {
  df_raw_race_counts <-
    df_data %>%
    transmute(
      raw_race = clean_category(.data[[raw_name]])
    ) %>%
    count(raw_race, sort = TRUE) %>%
    mutate(
      proportion = n / sum(n)
    )

  df_raw_race_counts %>%
    mutate(
      proportion = scales::percent(
        proportion,
        accuracy = 0.01
      )
    ) %>%
    knitr::kable()
}
```

| raw_race                                      |       n | proportion |
|:----------------------------------------------|--------:|:-----------|
| white                                         | 2529780 | 74.05%     |
| black                                         |  351610 | 10.29%     |
| hispanic                                      |  338317 | 9.90%      |
| asian or pacific islander                     |  102292 | 2.99%      |
| middle eastern or east indian (south asian)   |   64550 | 1.89%      |
| none - for no operator present citations only |   17017 | 0.50%      |
| american indian or alaskan native             |   11006 | 0.32%      |
| NA                                            |    1664 | 0.05%      |
| a                                             |       2 | 0.00%      |

**Observations:**

- The unique nonmissing values for subject race are asian/pacific
  islander, black, hispanic, other, unknown, white.

- The raw race column is named raw_Race and contains the following
  categories: a, american indian or alaskan native, asian or pacific
  islander, black, hispanic, middle eastern or east indian (south
  asian), none - for no operator present citations only, white

- The subject race variable has 6 observed nonmissing categories.

- The identified raw race variable has 8 observed nonmissing categories.

- The categories that appear in both variables after standardizing
  capitalization and whitespace are black, hispanic, white.

- The categories that only appear in subject race are asian/pacific
  islander, other, unknown.

- The categories that only appear in raw race are a, american indian or
  alaskan native, asian or pacific islander, middle eastern or east
  indian (south asian), none - for no operator present citations only.

- Some of the differences could be due to how race was originally
  recorded and how the categories were later cleaned and organized.

- Differences in the names of categories do not necessarily mean that
  the variables describe different people or different characteristics.

- To understand the relationship between the variables, I need to
  compare their values within the same police stop records.

### **q4** Check whether `subject_race` and `raw_Race` match for a large fraction of cases. Which of the two hypotheses above is most likely, based on your results?

``` r
check <- if (!is.na(raw_name)) {
  df_data %>%
    transmute(
      race = clean_category(subject_race),
      raw = clean_category(.data[[raw_name]])
    ) %>%
    drop_na()
} else {
  tibble(
    race = character(),
    raw = character()
  )
}

exact_match <- if (nrow(check) > 0) {
  mean(check$race == check$raw)
} else {
  NA_real_
}

tibble(
  total_records = nrow(df_data),
  comparable_records = nrow(check),
  excluded_records = nrow(df_data) - nrow(check),
  exact_matching_fraction = exact_match
) %>%
  knitr::kable(digits = 4)
```

| total_records | comparable_records | excluded_records | exact_matching_fraction |
|--------------:|-------------------:|-----------------:|------------------------:|
|       3416238 |            3414574 |             1664 |                  0.9429 |

The direct comparison only identifies categories with matching labels
after removing differences in capitalization and whitespace.

To investigate whether the categories correspond even when they have
different labels, I calculated how frequently each raw race category
maps to each cleaned subject race category.

``` r
race_match <-
  check %>%
  count(raw, race) %>%
  group_by(raw) %>%
  mutate(
    fraction = n / sum(n)
  ) %>%
  arrange(raw, desc(fraction)) %>%
  ungroup()

race_match %>%
  knitr::kable(digits = 4)
```

| raw | race | n | fraction |
|:---|:---|---:|---:|
| a | other | 2 | 1 |
| american indian or alaskan native | other | 11006 | 1 |
| asian or pacific islander | asian/pacific islander | 102292 | 1 |
| black | black | 351610 | 1 |
| hispanic | hispanic | 338317 | 1 |
| middle eastern or east indian (south asian) | asian/pacific islander | 64550 | 1 |
| none - for no operator present citations only | unknown | 17017 | 1 |
| white | white | 2529780 | 1 |

``` r
mapping <-
  race_match %>%
  group_by(raw) %>%
  slice_max(
    n,
    n = 1,
    with_ties = FALSE
  ) %>%
  ungroup()

mapped_match <- if (nrow(check) > 0) {
  sum(mapping$n) / nrow(check)
} else {
  NA_real_
}

mapping %>%
  knitr::kable(digits = 4)
```

| raw | race | n | fraction |
|:---|:---|---:|---:|
| a | other | 2 | 1 |
| american indian or alaskan native | other | 11006 | 1 |
| asian or pacific islander | asian/pacific islander | 102292 | 1 |
| black | black | 351610 | 1 |
| hispanic | hispanic | 338317 | 1 |
| middle eastern or east indian (south asian) | asian/pacific islander | 64550 | 1 |
| none - for no operator present citations only | unknown | 17017 | 1 |
| white | white | 2529780 | 1 |

``` r
tibble(
  direct_label_agreement = exact_match,
  most_common_mapping_agreement = mapped_match
) %>%
  knitr::kable(digits = 4)
```

| direct_label_agreement | most_common_mapping_agreement |
|-----------------------:|------------------------------:|
|                 0.9429 |                             1 |

``` r
if (nrow(race_match) > 0) {
  race_match %>%
    ggplot(
      mapping = aes(
        x = race,
        y = raw,
        fill = fraction
      )
    ) +
    geom_tile(color = "white") +
    scale_fill_gradient(
      low = "white",
      high = "steelblue",
      labels = scales::label_percent()
    ) +
    labs(
      title = "Relationship Between Raw and Cleaned Race Categories",
      x = "Subject race",
      y = "Raw race",
      fill = "Fraction of raw category"
    ) +
    theme(
      axis.text.x = element_text(
        angle = 30,
        hjust = 1
      )
    )
}
```

![](c12-policing-assignment_files/figure-gfm/q4-heatmap-1.png)<!-- -->

**Observations:**

- There are 3,414,574 records where both race variables are available
  for comparison.

- The fraction of comparable records in which the category labels match
  is 94.29%.

- The fraction of comparable records that follow the most common mapping
  between raw and cleaned categories is 100.00%.

- The strong relationship between the categories suggests that raw race
  may be an unprocessed version of subject race.

- A difference between direct label agreement and mapping agreement
  could indicate that the data cleaning process changed category names
  or combined multiple original categories.

- The mapping was constructed using the same observations on which it
  was evaluated. The resulting agreement is therefore descriptive rather
  than an independently validated measure.

- The unprocessed-subject-race explanation is much more plausible than
  the officer-race explanation: 100.00% of the 3,414,574 comparable
  records follow a consistent category mapping. The documentation would
  be needed to confirm the original coding process.

- This comparison provides evidence about how the variables are related,
  but the original data documentation would be needed to confirm exactly
  how the raw categories were converted into the standardized
  categories.

## Visualization

### **q5** Compare the *arrest rate*—the fraction of total cases in which the subject was arrested—across different factors. Create as many visuals (or tables) as you need, but make sure to check the trends across all of the `subject` variables. Answer the questions under *observations* below.

For this question, I calculated arrest rates by dividing the number of
recorded arrests by the number of stops with known arrest outcomes in
each group.

I did not compare the total number of arrests alone because different
groups have different numbers of recorded stops.

``` r
df_subject <-
  df_data %>%
  transmute(
    subject_age = subject_age,
    subject_race = clean_category(subject_race),
    subject_sex = clean_category(subject_sex),
    arrest_made = arrest_made,
    search_conducted = search_conducted,
    contraband_found = contraband_found
  )
```

#### Arrest rate by age

``` r
age <-
  df_subject %>%
  filter(
    is.finite(subject_age),
    subject_age >= 0,
    !is.na(arrest_made)
  ) %>%
  mutate(
    group = cut(
      subject_age,
      breaks = c(
        -Inf, 18, 25, 35, 45, 55, 65, Inf
      ),
      labels = c(
        "under 18",
        "18-24",
        "25-34",
        "35-44",
        "45-54",
        "55-64",
        "65+"
      ),
      right = FALSE
    )
  ) %>%
  group_by(group) %>%
  summarize(
    total = n(),
    arrests = sum(arrest_made),
    arrest_rate = mean(arrest_made),
    .groups = "drop"
  )

age %>%
  mutate(
    arrest_rate = scales::percent(
      arrest_rate,
      accuracy = 0.01
    )
  ) %>%
  knitr::kable()
```

| group    |  total | arrests | arrest_rate |
|:---------|-------:|--------:|:------------|
| under 18 |  21604 |     513 | 2.37%       |
| 18-24    | 719832 |   19880 | 2.76%       |
| 25-34    | 955283 |   33804 | 3.54%       |
| 35-44    | 650475 |   19011 | 2.92%       |
| 45-54    | 531753 |   12113 | 2.28%       |
| 55-64    | 275192 |    3925 | 1.43%       |
| 65+      | 103864 |     748 | 0.72%       |

``` r
age %>%
  ggplot(
    mapping = aes(
      x = group,
      y = arrest_rate
    )
  ) +
  geom_col(fill = "steelblue") +
  geom_text(
    aes(
      label = scales::percent(
        arrest_rate,
        accuracy = 0.01
      )
    ),
    vjust = -0.5,
    size = 3.5
  ) +
  scale_y_continuous(
    labels = scales::label_percent(),
    expand = expansion(mult = c(0, 0.15))
  ) +
  labs(
    title = "Arrest Rate by Age",
    x = "Age group",
    y = "Arrest rate"
  )
```

![](c12-policing-assignment_files/figure-gfm/q5-age-plot-1.png)<!-- -->

I also examined the age relationship without combining ages into broad
groups.

``` r
df_individual_age <-
  df_subject %>%
  filter(
    is.finite(subject_age),
    subject_age >= 0,
    !is.na(arrest_made)
  ) %>%
  group_by(subject_age) %>%
  summarize(
    stops = n(),
    arrest_rate = mean(arrest_made),
    .groups = "drop"
  )
```

``` r
df_individual_age %>%
  filter(stops >= 100) %>%
  ggplot(
    mapping = aes(
      x = subject_age,
      y = arrest_rate
    )
  ) +
  geom_line(color = "steelblue") +
  geom_point(
    mapping = aes(size = stops),
    color = "steelblue",
    alpha = 0.6
  ) +
  scale_y_continuous(
    labels = scales::label_percent()
  ) +
  labs(
    title = "Arrest Rate by Recorded Age",
    x = "Age",
    y = "Arrest rate",
    size = "Recorded stops"
  )
```

![](c12-policing-assignment_files/figure-gfm/q5-individual-age-plot-1.png)<!-- -->

For the individual-age visualization, I only displayed ages with at
least 100 recorded stops to avoid emphasizing rates calculated from very
small groups. The age-group analysis above retains all nonnegative
finite ages with known arrest outcomes.

#### Arrest rate by sex

``` r
sex <-
  outcome_summary(
    df_subject,
    subject_sex,
    arrest_made
  ) %>%
  rename(
    arrests = events,
    arrest_rate = rate
  )

sex %>%
  mutate(
    arrest_rate = scales::percent(
      arrest_rate,
      accuracy = 0.01
    )
  ) %>%
  knitr::kable()
```

| subject_sex |   total | arrests | arrest_rate |
|:------------|--------:|--------:|:------------|
| female      | 1038114 |   16005 | 1.54%       |
| male        | 2361589 |   75920 | 3.21%       |

``` r
sex %>%
  ggplot(
    mapping = aes(
      x = subject_sex,
      y = arrest_rate
    )
  ) +
  geom_col(fill = "steelblue") +
  geom_text(
    aes(
      label = scales::percent(
        arrest_rate,
        accuracy = 0.01
      )
    ),
    vjust = -0.5
  ) +
  scale_y_continuous(
    labels = scales::label_percent(),
    expand = expansion(mult = c(0, 0.15))
  ) +
  labs(
    title = "Arrest Rate by Sex",
    x = "Recorded subject sex",
    y = "Arrest rate"
  )
```

![](c12-policing-assignment_files/figure-gfm/q5-sex-plot-1.png)<!-- -->

#### Arrest rate by race

``` r
race_rates <-
  outcome_summary(
    df_subject,
    subject_race,
    arrest_made
  ) %>%
  rename(
    arrests = events,
    arrest_rate = rate
  ) %>%
  arrange(desc(arrest_rate))

race_rates %>%
  mutate(
    arrest_rate = scales::percent(
      arrest_rate,
      accuracy = 0.01
    )
  ) %>%
  knitr::kable()
```

| subject_race           |   total | arrests | arrest_rate |
|:-----------------------|--------:|--------:|:------------|
| hispanic               |  338213 |   20085 | 5.94%       |
| black                  |  351536 |   12225 | 3.48%       |
| other                  |   11000 |     310 | 2.82%       |
| white                  | 2529107 |   56540 | 2.24%       |
| asian/pacific islander |  166794 |    2748 | 1.65%       |
| unknown                |   17013 |      69 | 0.41%       |

``` r
race_rates %>%
  ggplot(
    mapping = aes(
      x = reorder(subject_race, arrest_rate),
      y = arrest_rate
    )
  ) +
  geom_col(fill = "steelblue") +
  geom_text(
    aes(
      label = scales::percent(
        arrest_rate,
        accuracy = 0.01
      )
    ),
    hjust = -0.15,
    size = 3.5
  ) +
  coord_flip() +
  scale_y_continuous(
    labels = scales::label_percent(),
    expand = expansion(mult = c(0, 0.2))
  ) +
  labs(
    title = "Arrest Rate by Race",
    x = "Recorded subject race",
    y = "Arrest rate"
  )
```

![](c12-policing-assignment_files/figure-gfm/q5-race-plot-1.png)<!-- -->

``` r
df_rate_comparison <-
  bind_rows(
    age %>%
      transmute(
        variable = "Age",
        group = as.character(group),
        total,
        arrest_rate
      ),
    sex %>%
      transmute(
        variable = "Sex",
        group = subject_sex,
        total,
        arrest_rate
      ),
    race_rates %>%
      transmute(
        variable = "Race",
        group = subject_race,
        total,
        arrest_rate
      )
  ) %>%
  group_by(variable) %>%
  summarize(
    highest_group = group[which.max(arrest_rate)],
    highest_rate = max(arrest_rate),
    lowest_group = group[which.min(arrest_rate)],
    lowest_rate = min(arrest_rate),
    difference_percentage_points =
      100 * (highest_rate - lowest_rate),
    .groups = "drop"
  )

df_rate_comparison %>%
  mutate(
    highest_rate = scales::percent(
      highest_rate,
      accuracy = 0.01
    ),
    lowest_rate = scales::percent(
      lowest_rate,
      accuracy = 0.01
    )
  ) %>%
  knitr::kable(digits = 2)
```

| variable | highest_group | highest_rate | lowest_group | lowest_rate | difference_percentage_points |
|:---|:---|:---|:---|:---|---:|
| Age | 25-34 | 3.54% | 65+ | 0.72% | 2.82 |
| Race | hispanic | 5.94% | unknown | 0.41% | 5.53 |
| Sex | male | 3.21% | female | 1.54% | 1.67 |

**Observations:**

- How does arrest rate tend to vary with subject age?

  - Arrest rates vary across the different age groups.

  - The highest observed arrest rate is among people in the 25-34 age
    group, at approximately 3.54%.

  - The lowest observed arrest rate is among people in the 65+ age
    group, at approximately 0.72%.

  - The difference between the highest and lowest age-group arrest rates
    is approximately 2.82 percentage points.

  - This suggests that age is associated with arrest outcomes among
    recorded police stops.

  - The individual-age visualization also helps us examine whether the
    relationship is approximately linear or whether it changes across
    different ages.

  - The grouped arrest rate rises from the youngest groups to its peak
    at ages 25–34, then declines in the older groups. This suggests that
    a single linear age term on the log-odds scale may not fully capture
    the observed age pattern.

- How does arrest rate tend to vary with subject sex?

  - The highest observed arrest rate is among subjects recorded as male,
    at approximately 3.21%.

  - The lowest observed arrest rate is among subjects recorded as
    female, at approximately 1.54%.

  - The difference between these rates is approximately 1.67 percentage
    points.

  - These are unadjusted rates. Differences in age, stop circumstances,
    and other factors could contribute to the observed relationship.

- How does arrest rate tend to vary with subject race?

  - Arrest rates differ across the recorded racial groups.

  - The highest observed arrest rate is among hispanic subjects, at
    approximately 5.94%.

  - The lowest observed arrest rate is among unknown subjects, at
    approximately 0.41%.

  - Some groups have fewer recorded stops than others. Rates calculated
    from smaller groups can be more sensitive to individual
    observations.

  - The `unknown` category maps to the raw label “None - for no operator
    present citations only.” It should not be treated as an ordinary
    demographic group. Among the other categories, the Asian/Pacific
    Islander group has the lowest observed arrest rate in this dataset.

  - These differences do not establish that race itself causes
    differences in arrest outcomes.

  - I will use logistic regression in the following questions to examine
    the associations after accounting for age and sex.

# Modeling

### **q6** Run the following code and interpret the regression coefficients. Answer the questions under *observations* below.

The response variable in this model is whether an arrest was made. Since
the response has two possible outcomes, arrest or no arrest, logistic
regression is appropriate.

The model estimates the log odds of arrest as a linear function of age,
race, and sex.

$$
\log\left(\frac{p}{1-p}\right)
=
\beta_0 +
\beta_1 Age +
\beta_2 Race +
\beta_3 Sex
$$

Here, race and sex are represented using indicator variables for their
respective categories.

I restricted the analysis to the three racial categories specified in
the assignment: white, black, and Hispanic.

``` r
df_model <-
  df_subject %>%
  filter(
    subject_race %in% c(
      "white",
      "black",
      "hispanic"
    ),
    is.finite(subject_age),
    subject_age >= 0,
    !is.na(subject_sex),
    !is.na(arrest_made)
  ) %>%
  mutate(
    subject_race = factor(subject_race),
    subject_sex = factor(subject_sex)
  )

tibble(
  original_observations = nrow(df_data),
  model_observations = nrow(df_model),
  excluded_observations =
    nrow(df_data) - nrow(df_model)
) %>%
  knitr::kable()
```

| original_observations | model_observations | excluded_observations |
|----------------------:|-------------------:|----------------------:|
|               3416238 |            3082260 |                333978 |

Since the dataset contains millions of records, I grouped observations
with identical predictor values before fitting the model.

For each combination of age, race, and sex, I retained the number of
arrests and the total number of stops.

This is a grouped binomial logistic regression. It provides the same
coefficient estimates and model-based standard errors as fitting the
equivalent individual-stop logistic regression, while requiring less
memory.

``` r
df_model_counts <-
  df_model %>%
  group_by(
    subject_age,
    subject_race,
    subject_sex
  ) %>%
  summarize(
    total = n(),
    arrests = sum(arrest_made),
    non_arrests = total - arrests,
    .groups = "drop"
  )

tibble(
  individual_records = nrow(df_model),
  grouped_records = nrow(df_model_counts),
  represented_stops = sum(df_model_counts$total),
  represented_arrests = sum(df_model_counts$arrests)
) %>%
  knitr::kable()
```

| individual_records | grouped_records | represented_stops | represented_arrests |
|-------------------:|----------------:|------------------:|--------------------:|
|            3082260 |             491 |           3082260 |               87027 |

``` r
fit_q6 <-
  glm(
    formula =
      cbind(arrests, non_arrests) ~
      subject_age + subject_race + subject_sex,
    data = df_model_counts,
    family = binomial()
  )

summary(fit_q6)
```

    ## 
    ## Call:
    ## glm(formula = cbind(arrests, non_arrests) ~ subject_age + subject_race + 
    ##     subject_sex, family = binomial(), data = df_model_counts)
    ## 
    ## Coefficients:
    ##                        Estimate Std. Error z value            Pr(>|z|)    
    ## (Intercept)          -3.4246435  0.0150262 -227.91 <0.0000000000000002 ***
    ## subject_age          -0.0141646  0.0002805  -50.51 <0.0000000000000002 ***
    ## subject_racehispanic  0.5129181  0.0118556   43.26 <0.0000000000000002 ***
    ## subject_racewhite    -0.3797289  0.0102705  -36.97 <0.0000000000000002 ***
    ## subject_sexmale       0.7550037  0.0090978   82.99 <0.0000000000000002 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## (Dispersion parameter for binomial family taken to be 1)
    ## 
    ##     Null deviance: 28004.6  on 490  degrees of freedom
    ## Residual deviance:  5060.2  on 486  degrees of freedom
    ## AIC: 7239.7
    ## 
    ## Number of Fisher Scoring iterations: 4

``` r
fit_q6$xlevels
```

    ## $subject_race
    ## [1] "black"    "hispanic" "white"   
    ## 
    ## $subject_sex
    ## [1] "female" "male"

``` r
df_q6_odds <- odds_table(fit_q6)

df_q6_odds %>%
  knitr::kable(digits = 5)
```

| term | estimate | std.error | statistic | p.value | odds_ratio | lower | upper |
|:---|---:|---:|---:|---:|---:|---:|---:|
| (Intercept) | -3.42464 | 0.01503 | -227.91086 | 0 | 0.03256 | 0.03162 | 0.03353 |
| subject_age | -0.01416 | 0.00028 | -50.50535 | 0 | 0.98594 | 0.98539 | 0.98648 |
| subject_racehispanic | 0.51292 | 0.01186 | 43.26391 | 0 | 1.67016 | 1.63180 | 1.70942 |
| subject_racewhite | -0.37973 | 0.01027 | -36.97290 | 0 | 0.68405 | 0.67041 | 0.69796 |
| subject_sexmale | 0.75500 | 0.00910 | 82.98753 | 0 | 2.12762 | 2.09002 | 2.16590 |

``` r
tibble(
  represented_stops = sum(df_model_counts$total),
  grouped_observations = nobs(fit_q6),
  model_converged = fit_q6$converged,
  predictor_variables = length(attr(terms(fit_q6), "term.labels")),
    nonintercept_coefficients = length(coef(fit_q6)) - 1
) %>%
  knitr::kable()
```

| represented_stops | grouped_observations | model_converged | predictor_variables | nonintercept_coefficients |
|---:|---:|:---|---:|---:|
| 3082260 | 491 | TRUE | 3 | 4 |

``` r
age_coefficient <- unname(
  coef(fit_q6)["subject_age"]
)

df_age_effect <-
  tibble(
    age_difference = c(1, 5, 10, 20),
    odds_ratio = exp(
      age_coefficient * age_difference
    )
  ) %>%
  mutate(
    percentage_change_in_odds =
      100 * (odds_ratio - 1)
  )

df_age_effect %>%
  knitr::kable(digits = 4)
```

| age_difference | odds_ratio | percentage_change_in_odds |
|---------------:|-----------:|--------------------------:|
|              1 |     0.9859 |                   -1.4065 |
|              5 |     0.9316 |                   -6.8373 |
|             10 |     0.8679 |                  -13.2071 |
|             20 |     0.7533 |                  -24.6700 |

``` r
df_q6_odds %>%
  filter(term != "(Intercept)") %>%
  ggplot(
    mapping = aes(
      x = reorder(term, odds_ratio),
      y = odds_ratio
    )
  ) +
  geom_hline(
    yintercept = 1,
    linetype = "dashed",
    color = "gray50"
  ) +
  geom_errorbar(
    aes(
      ymin = lower,
      ymax = upper
    ),
    width = 0.15,
    color = "steelblue"
  ) +
  geom_point(
    size = 3,
    color = "steelblue"
  ) +
  coord_flip() +
  labs(
    title = "Estimated Odds Ratios for Arrest",
    x = "Model predictor",
    y = "Odds ratio with 95% confidence interval"
  )
```

![](c12-policing-assignment_files/figure-gfm/q6-odds-plot-1.png)<!-- -->

**Observations:**

- Which subject race levels are included in fitting the model?

  - The model includes the following racial categories: black, hispanic,
    white.

  - The model represents 3,082,260 individual police stop records.

- Which subject race levels have terms in the model?

  - The racial categories hispanic and white have their own regression
    coefficients.

  - The category black is used as the reference level.

  - The reference category does not have a separate race coefficient
    because the coefficients for the other groups are measured relative
    to it.

  - The reference level for subject sex is female.

- How should we interpret the regression coefficients?

  - The estimated coefficient for age is -0.01416.

  - A one-year increase in age is associated with an estimated odds
    ratio of 0.9859 while holding race and sex constant.

  - A ten-year increase in age is associated with an estimated odds
    ratio of 0.8679.

  - The model therefore estimates lower arrest odds for older subjects,
    holding race and sex constant.

  - Positive coefficients indicate higher estimated odds, while negative
    coefficients indicate lower estimated odds relative to the relevant
    reference category or predictor value.

  - The coefficients represent changes in log odds rather than direct
    changes in probability.

  - Exponentiating a coefficient converts it into an odds ratio, which
    is often easier to interpret.

  - An odds ratio of two means that the estimated odds are twice as
    large. It does not necessarily mean that the probability is twice as
    large.

  - The model assumes that the age relationship is linear on the
    log-odds scale and that the estimated associations do not vary
    across interactions between age, race, and sex.

  - The model-based confidence intervals assume independent
    observations. Repeated stops involving the same individuals or
    officers could violate this assumption.

### **q7** Re-fit the logistic regression from q6 setting `"white"` as the reference level for `subject_race`. Interpret the model terms and answer the questions below.

``` r
df_model_white <-
  df_model_counts %>%
  mutate(
    subject_race = fct_relevel(
      subject_race,
      "white"
    )
  )

fit_q7 <-
  glm(
    formula =
      cbind(arrests, non_arrests) ~
      subject_age + subject_race + subject_sex,
    data = df_model_white,
    family = binomial()
  )

odds_table(fit_q7) %>%
  knitr::kable(digits = 5)
```

| term | estimate | std.error | statistic | p.value | odds_ratio | lower | upper |
|:---|---:|---:|---:|---:|---:|---:|---:|
| (Intercept) | -3.80437 | 0.01278 | -297.71260 | 0 | 0.02227 | 0.02172 | 0.02284 |
| subject_age | -0.01416 | 0.00028 | -50.50535 | 0 | 0.98594 | 0.98539 | 0.98648 |
| subject_raceblack | 0.37973 | 0.01027 | 36.97290 | 0 | 1.46189 | 1.43275 | 1.49161 |
| subject_racehispanic | 0.89265 | 0.00859 | 103.88377 | 0 | 2.44158 | 2.40081 | 2.48305 |
| subject_sexmale | 0.75500 | 0.00910 | 82.98753 | 0 | 2.12762 | 2.09002 | 2.16590 |

``` r
race_fit <-
  odds_table(fit_q7) %>%
  filter(
    str_detect(term, "^subject_race")
  ) %>%
  transmute(
    race = str_remove(
      term,
      "^subject_race"
    ),
    estimate,
    odds_ratio,
    lower,
    upper
  ) %>%
  bind_rows(
    tibble(
      race = "white",
      estimate = 0,
      odds_ratio = 1,
      lower = 1,
      upper = 1
    )
  ) %>%
  arrange(desc(estimate))

race_fit %>%
  knitr::kable(digits = 4)
```

| race     | estimate | odds_ratio |  lower |  upper |
|:---------|---------:|-----------:|-------:|-------:|
| hispanic |   0.8926 |     2.4416 | 2.4008 | 2.4831 |
| black    |   0.3797 |     1.4619 | 1.4328 | 1.4916 |
| white    |   0.0000 |     1.0000 | 1.0000 | 1.0000 |

``` r
race_fit %>%
  ggplot(
    mapping = aes(
      x = reorder(race, odds_ratio),
      y = odds_ratio
    )
  ) +
  geom_hline(
    yintercept = 1,
    linetype = "dashed",
    color = "gray50"
  ) +
  geom_errorbar(
    aes(
      ymin = lower,
      ymax = upper
    ),
    width = 0.15,
    color = "steelblue"
  ) +
  geom_point(
    color = "steelblue",
    size = 3
  ) +
  coord_flip() +
  labs(
    title = "Arrest Odds Relative to White Subjects",
    x = "Recorded race",
    y = "Adjusted odds ratio"
  )
```

![](c12-policing-assignment_files/figure-gfm/q7-odds-plot-1.png)<!-- -->

Changing the reference category should change the interpretation of the
coefficients without changing the fitted probabilities.

``` r
df_reference_check <-
  tibble(
    original_prediction = predict(
      fit_q6,
      newdata = df_model_counts,
      type = "response"
    ),
    new_reference_prediction = predict(
      fit_q7,
      newdata = df_model_counts,
      type = "response"
    )
  ) %>%
  summarize(
    maximum_absolute_difference = max(
      abs(
        original_prediction -
          new_reference_prediction
      )
    )
  )

df_reference_check %>%
  knitr::kable(digits = 12)
```

| maximum_absolute_difference |
|----------------------------:|
|                           0 |

To understand the difference between odds and probabilities, I also
calculated predicted arrest probabilities for subjects with the same age
and sex.

I used the median age of the model observations as a representative age.

``` r
reference_age <- median(df_model$subject_age)

df_probability <-
  expand_grid(
    subject_age = reference_age,
    subject_race =
      fit_q7$xlevels$subject_race,
    subject_sex =
      fit_q7$xlevels$subject_sex
  ) %>%
  mutate(
    predicted_probability = predict(
      fit_q7,
      newdata = pick(
        subject_age,
        subject_race,
        subject_sex
      ),
      type = "response"
    )
  )

df_probability %>%
  mutate(
    predicted_probability = scales::percent(
      predicted_probability,
      accuracy = 0.01
    )
  ) %>%
  knitr::kable()
```

| subject_age | subject_race | subject_sex | predicted_probability |
|------------:|:-------------|:------------|:----------------------|
|          34 | white        | female      | 1.36%                 |
|          34 | white        | male        | 2.84%                 |
|          34 | black        | female      | 1.97%                 |
|          34 | black        | male        | 4.10%                 |
|          34 | hispanic     | female      | 3.25%                 |
|          34 | hispanic     | male        | 6.67%                 |

``` r
df_probability %>%
  ggplot(
    mapping = aes(
      x = subject_race,
      y = predicted_probability,
      fill = subject_sex
    )
  ) +
  geom_col(
    position = position_dodge(width = 0.8)
  ) +
  scale_y_continuous(
    labels = scales::label_percent()
  ) +
  labs(
    title = paste(
      "Predicted Arrest Probability at Age",
      reference_age
    ),
    x = "Recorded race",
    y = "Predicted probability of arrest",
    fill = "Recorded sex"
  )
```

![](c12-policing-assignment_files/figure-gfm/q7-probability-plot-1.png)<!-- -->

I also calculated the predicted probabilities across the middle 90% of
observed ages to avoid extrapolating to ages that are poorly represented
in the data.

``` r
age_limits <-
  quantile(
    df_model$subject_age,
    probs = c(0.05, 0.95),
    na.rm = TRUE
  )

df_age_predictions <-
  expand_grid(
    subject_age = seq(
      floor(age_limits[1]),
      ceiling(age_limits[2]),
      by = 1
    ),
    subject_race =
      fit_q7$xlevels$subject_race,
    subject_sex =
      fit_q7$xlevels$subject_sex
  )

df_age_predictions$probability <-
  predict(
    fit_q7,
    newdata = df_age_predictions,
    type = "response"
  )
```

``` r
df_age_predictions %>%
  ggplot(
    mapping = aes(
      x = subject_age,
      y = probability,
      color = subject_race
    )
  ) +
  geom_line(linewidth = 1) +
  facet_wrap(~ subject_sex) +
  scale_y_continuous(
    labels = scales::label_percent()
  ) +
  labs(
    title = "Predicted Arrest Probability Across Ages",
    x = "Age",
    y = "Predicted probability of arrest",
    color = "Recorded race"
  )
```

![](c12-policing-assignment_files/figure-gfm/q7-age-probability-plot-1.png)<!-- -->

**Observations:**

- Which subject race level has the highest probability of being
  arrested? Which has the lowest probability?

  - According to the model, hispanic subjects have the highest estimated
    probability of arrest when comparing subjects of the same age and
    sex.

  - The lowest estimated probability is for white subjects under the
    same comparison.

  - The estimated arrest odds for black subjects are 1.462 times those
    of white subjects of the same age and sex.

  - The estimated arrest odds for Hispanic subjects are 2.442 times
    those of white subjects of the same age and sex.

  - The predicted probability table gives examples of what these
    differences mean in terms of probability rather than odds.

  - Changing the reference level to white makes it easier to compare the
    other two groups directly with white subjects.

  - The maximum absolute difference between the predictions before and
    after changing the reference category is 1.249e-16.

  - This shows that changing the reference category changes how the
    coefficients are expressed rather than changing the underlying
    fitted model.

- What could explain this difference in probabilities of arrest across
  race?

  - Different groups may be stopped for different reasons.

  - There may be differences in where and when police stops occur.

  - Some groups may be searched more often than others, which could
    affect how often contraband is found.

  - Police officers may make different decisions about whether to arrest
    someone under similar circumstances.

  - Racial bias could also contribute to these differences.

  - There may be additional factors that are not recorded in the
    dataset.

  - The regression model identifies differences in recorded arrest
    outcomes after accounting for age and sex, but it does not establish
    which explanation is responsible for those differences.

- Do any of the columns relate to the potential explanations listed
  above?

  - Yes. The `search_conducted` and `contraband_found` variables could
    help us investigate whether differences in searches and recorded
    contraband discoveries are associated with arrest outcomes.

  - Information about the reason, location, and timing of stops could
    also help us examine the circumstances surrounding arrests.

``` r
names(df_data)
```

    ##  [1] "raw_row_number"             "date"                      
    ##  [3] "location"                   "county_name"               
    ##  [5] "subject_age"                "subject_race"              
    ##  [7] "subject_sex"                "type"                      
    ##  [9] "arrest_made"                "citation_issued"           
    ## [11] "warning_issued"             "outcome"                   
    ## [13] "contraband_found"           "contraband_drugs"          
    ## [15] "contraband_weapons"         "contraband_alcohol"        
    ## [17] "contraband_other"           "frisk_performed"           
    ## [19] "search_conducted"           "search_basis"              
    ## [21] "reason_for_stop"            "vehicle_type"              
    ## [23] "vehicle_registration_state" "raw_Race"

``` r
potential_variables <-
  names(df_data)[
    str_detect(
      names(df_data),
      regex(
        "search|contraband|reason|violation|location|county|officer|date|time",
        ignore_case = TRUE
      )
    )
  ]

tibble(
  available_variable = potential_variables
) %>%
  knitr::kable()
```

| available_variable |
|:-------------------|
| date               |
| location           |
| county_name        |
| contraband_found   |
| contraband_drugs   |
| contraband_weapons |
| contraband_alcohol |
| contraband_other   |
| search_conducted   |
| search_basis       |
| reason_for_stop    |

### **q8** Re-fit the model using a factor indicating the presence of contraband in the subject’s vehicle. Answer the questions under *observations* below.

For this question, I wanted to examine how the estimated relationship
between race and arrest changes when the model includes information
about whether contraband was found.

An important consideration is that contraband information may not be
available for every police stop.

I therefore used the same set of observations for both the model with
contraband and the model without contraband. This makes it possible to
compare the coefficients without introducing differences caused by using
different observations.

``` r
data8 <-
  df_model %>%
  filter(
    !is.na(contraband_found)
  ) %>%
  mutate(
    subject_race = fct_relevel(
      subject_race,
      "white"
    ),
    contraband_found = factor(
      contraband_found,
      levels = c(FALSE, TRUE)
    )
  ) %>%
  droplevels()

df_q8_sample <-
  tibble(
    q7_observations = nrow(df_model),
    q8_observations = nrow(data8),
    excluded_observations =
      nrow(df_model) - nrow(data8),
    retained_fraction =
      nrow(data8) / nrow(df_model)
  )

df_q8_sample %>%
  knitr::kable(digits = 4)
```

| q7_observations | q8_observations | excluded_observations | retained_fraction |
|----------------:|----------------:|----------------------:|------------------:|
|         3082260 |           53230 |               3029030 |            0.0173 |

``` r
df_q8_counts <-
  data8 %>%
  group_by(
    subject_age,
    subject_race,
    subject_sex,
    contraband_found
  ) %>%
  summarize(
    total = n(),
    arrests = sum(arrest_made),
    non_arrests = total - arrests,
    .groups = "drop"
  )
```

``` r
fit_q8 <-
  glm(
    formula =
      cbind(arrests, non_arrests) ~
      subject_age +
      subject_race +
      subject_sex +
      contraband_found,
    data = df_q8_counts,
    family = binomial()
  )

odds_table(fit_q8) %>%
  knitr::kable(digits = 5)
```

| term | estimate | std.error | statistic | p.value | odds_ratio | lower | upper |
|:---|---:|---:|---:|---:|---:|---:|---:|
| (Intercept) | -2.02868 | 0.03918 | -51.77832 | 0.000 | 0.13151 | 0.12179 | 0.14201 |
| subject_age | 0.02254 | 0.00087 | 26.03131 | 0.000 | 1.02279 | 1.02106 | 1.02453 |
| subject_raceblack | -0.05109 | 0.02695 | -1.89571 | 0.058 | 0.95019 | 0.90130 | 1.00173 |
| subject_racehispanic | 0.22052 | 0.02369 | 9.30694 | 0.000 | 1.24672 | 1.19015 | 1.30598 |
| subject_sexmale | 0.30638 | 0.02573 | 11.90900 | 0.000 | 1.35850 | 1.29170 | 1.42875 |
| contraband_foundTRUE | 0.60869 | 0.01918 | 31.74054 | 0.000 | 1.83802 | 1.77022 | 1.90842 |

Before interpreting the regression coefficients, I examined the
relationship between searches and recorded contraband findings.

``` r
df_search_contraband <-
  df_data %>%
  count(
    search_conducted,
    contraband_found,
    name = "recorded_stops"
  )

df_search_contraband %>%
  knitr::kable()
```

| search_conducted | contraband_found | recorded_stops |
|:-----------------|:-----------------|---------------:|
| FALSE            | NA               |        3360508 |
| TRUE             | FALSE            |          28256 |
| TRUE             | TRUE             |          27474 |

``` r
df_contraband_arrest <-
  df_subject %>%
  filter(
    !is.na(contraband_found),
    !is.na(arrest_made)
  ) %>%
  group_by(contraband_found) %>%
  summarize(
    stops = n(),
    arrests = sum(arrest_made),
    arrest_rate = mean(arrest_made),
    .groups = "drop"
  )

df_contraband_arrest %>%
  mutate(
    arrest_rate = scales::percent(
      arrest_rate,
      accuracy = 0.01
    )
  ) %>%
  knitr::kable()
```

| contraband_found | stops | arrests | arrest_rate |
|:-----------------|------:|--------:|:------------|
| FALSE            | 28251 |    7579 | 26.83%      |
| TRUE             | 27471 |   10571 | 38.48%      |

``` r
df_contraband_arrest %>%
  mutate(
    contraband = if_else(
      contraband_found,
      "Contraband found",
      "No contraband recorded as found"
    )
  ) %>%
  ggplot(
    mapping = aes(
      x = contraband,
      y = arrest_rate
    )
  ) +
  geom_col(fill = "steelblue") +
  geom_text(
    aes(
      label = scales::percent(
        arrest_rate,
        accuracy = 0.01
      )
    ),
    vjust = -0.5
  ) +
  scale_y_continuous(
    labels = scales::label_percent(),
    expand = expansion(mult = c(0, 0.15))
  ) +
  labs(
    title = "Arrest Rate by Recorded Contraband Outcome",
    x = NULL,
    y = "Arrest rate"
  )
```

![](c12-policing-assignment_files/figure-gfm/q8-contraband-plot-1.png)<!-- -->

I then fitted the baseline model using the same grouped observations as
the model with contraband.

``` r
fit_before <-
  glm(
    formula =
      cbind(arrests, non_arrests) ~
      subject_age +
      subject_race +
      subject_sex,
    data = df_q8_counts,
    family = binomial()
  )

odds_table(fit_before) %>%
  knitr::kable(digits = 5)
```

| term | estimate | std.error | statistic | p.value | odds_ratio | lower | upper |
|:---|---:|---:|---:|---:|---:|---:|---:|
| (Intercept) | -1.59447 | 0.03603 | -44.25122 | 0.00000 | 0.20302 | 0.18917 | 0.21787 |
| subject_age | 0.01840 | 0.00085 | 21.72492 | 0.00000 | 1.01857 | 1.01688 | 1.02026 |
| subject_raceblack | -0.07670 | 0.02667 | -2.87587 | 0.00403 | 0.92617 | 0.87900 | 0.97587 |
| subject_racehispanic | 0.16341 | 0.02338 | 6.98943 | 0.00000 | 1.17752 | 1.12478 | 1.23274 |
| subject_sexmale | 0.34029 | 0.02549 | 13.35106 | 0.00000 | 1.40535 | 1.33687 | 1.47733 |

``` r
before <-
  odds_table(fit_before) %>%
  filter(
    str_detect(term, "^subject_race")
  ) %>%
  transmute(
    term,
    before = estimate,
    before_odds = odds_ratio,
    before_lower = lower,
    before_upper = upper
  )

after <-
  odds_table(fit_q8) %>%
  filter(
    str_detect(term, "^subject_race")
  ) %>%
  transmute(
    term,
    after = estimate,
    after_odds = odds_ratio,
    after_lower = lower,
    after_upper = upper
  )

compare <-
  before %>%
  inner_join(
    after,
    by = "term"
  ) %>%
  mutate(
    change = after - before,
    odds_ratio_change =
      after_odds - before_odds,
    change_in_absolute_coefficient =
      abs(after) - abs(before)
  )

compare %>%
  knitr::kable(digits = 5)
```

| term | before | before_odds | before_lower | before_upper | after | after_odds | after_lower | after_upper | change | odds_ratio_change | change_in_absolute_coefficient |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| subject_raceblack | -0.07670 | 0.92617 | 0.87900 | 0.97587 | -0.05109 | 0.95019 | 0.90130 | 1.00173 | 0.02561 | 0.02402 | -0.02561 |
| subject_racehispanic | 0.16341 | 1.17752 | 1.12478 | 1.23274 | 0.22052 | 1.24672 | 1.19015 | 1.30598 | 0.05710 | 0.06920 | 0.05710 |

``` r
df_q8_plot <-
  bind_rows(
    compare %>%
      transmute(
        race = str_remove(
          term,
          "^subject_race"
        ),
        model = "Without contraband",
        odds_ratio = before_odds,
        lower = before_lower,
        upper = before_upper
      ),
    compare %>%
      transmute(
        race = str_remove(
          term,
          "^subject_race"
        ),
        model = "With contraband",
        odds_ratio = after_odds,
        lower = after_lower,
        upper = after_upper
      )
  )

df_q8_plot %>%
  ggplot(
    mapping = aes(
      x = race,
      y = odds_ratio,
      color = model
    )
  ) +
  geom_hline(
    yintercept = 1,
    linetype = "dashed",
    color = "gray50"
  ) +
  geom_errorbar(
    aes(
      ymin = lower,
      ymax = upper
    ),
    position = position_dodge(width = 0.5),
    width = 0.15
  ) +
  geom_point(
    position = position_dodge(width = 0.5),
    size = 3
  ) +
  scale_color_manual(
    values = c(
      "Without contraband" = "steelblue",
      "With contraband" = "darkorange"
    )
  ) +
  labs(
    title = "Estimated Racial Differences in Arrest Odds",
    x = "Recorded race",
    y = "Odds ratio relative to white subjects",
    color = "Model"
  )
```

![](c12-policing-assignment_files/figure-gfm/q8-plot-1.png)<!-- -->

I also examined the estimated coefficient associated with recorded
contraband findings.

``` r
df_q8_selection <- bind_rows(
  odds_table(fit_q7) %>% mutate(model = "All eligible stops", stops = nrow(df_model)),
  odds_table(fit_before) %>% mutate(model = "Contraband-complete subset", stops = nrow(data8)),
  odds_table(fit_q8) %>% mutate(model = "Same subset, with contraband", stops = nrow(data8))
) %>%
  filter(str_detect(term, "^subject_race")) %>%
  select(model, stops, term, odds_ratio, lower, upper)

knitr::kable(df_q8_selection, digits = 4)
```

| model | stops | term | odds_ratio | lower | upper |
|:---|---:|:---|---:|---:|---:|
| All eligible stops | 3082260 | subject_raceblack | 1.4619 | 1.4328 | 1.4916 |
| All eligible stops | 3082260 | subject_racehispanic | 2.4416 | 2.4008 | 2.4831 |
| Contraband-complete subset | 53230 | subject_raceblack | 0.9262 | 0.8790 | 0.9759 |
| Contraband-complete subset | 53230 | subject_racehispanic | 1.1775 | 1.1248 | 1.2327 |
| Same subset, with contraband | 53230 | subject_raceblack | 0.9502 | 0.9013 | 1.0017 |
| Same subset, with contraband | 53230 | subject_racehispanic | 1.2467 | 1.1901 | 1.3060 |

Contraband information is available only for searched stops in this
dataset, as the search-by-contraband table shows. The full arrest model
uses 3,082,260 stops; the contraband-complete models use 53,230 stops
(1.73% of the eligible full sample). Most of the change from the
original racial odds ratios occurs when we restrict the analysis to the
searched subset, before adding contraband. The final two rows for each
race compare the same records, isolating the model specification change
from the sample change. This remains an observational comparison;
selection into searches and noncollapsibility of odds ratios prevent
causal interpretation.

``` r
df_contraband_effect <-
  odds_table(fit_q8) %>%
  filter(
    str_detect(term, "^contraband_found")
  )

df_contraband_effect %>%
  knitr::kable(digits = 5)
```

| term | estimate | std.error | statistic | p.value | odds_ratio | lower | upper |
|:---|---:|---:|---:|---:|---:|---:|---:|
| contraband_foundTRUE | 0.60869 | 0.01918 | 31.74054 | 0 | 1.83802 | 1.77022 | 1.90842 |

Both models were fitted using the same records, so I can also compare
their likelihood-based measures of fit.

``` r
df_q8_models <-
  tibble(
    model = c(
      "Without contraband",
      "With contraband"
    ),
    represented_stops = c(
      sum(df_q8_counts$total),
      sum(df_q8_counts$total)
    ),
    AIC = c(
      AIC(fit_before),
      AIC(fit_q8)
    ),
    residual_deviance = c(
      deviance(fit_before),
      deviance(fit_q8)
    ),
    converged = c(
      fit_before$converged,
      fit_q8$converged
    )
  )

df_q8_models %>%
  knitr::kable(digits = 2)
```

| model              | represented_stops |     AIC | residual_deviance | converged |
|:-------------------|------------------:|--------:|------------------:|:----------|
| Without contraband |             53230 | 4877.53 |           2746.43 | TRUE      |
| With contraband    |             53230 | 3853.78 |           1720.68 | TRUE      |

``` r
anova(
  fit_before,
  fit_q8,
  test = "Chisq"
)
```

    ## Analysis of Deviance Table
    ## 
    ## Model 1: cbind(arrests, non_arrests) ~ subject_age + subject_race + subject_sex
    ## Model 2: cbind(arrests, non_arrests) ~ subject_age + subject_race + subject_sex + 
    ##     contraband_found
    ##   Resid. Df Resid. Dev Df Deviance              Pr(>Chi)    
    ## 1       674     2746.4                                      
    ## 2       673     1720.7  1   1025.8 < 0.00000000000000022 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

**Observations:**

- How does controlling for found contraband affect the subject race
  terms in the model?

  - Before including contraband, the black subject coefficient was
    -0.0767.

  - After including contraband, the coefficient became -0.0511.

  - The corresponding odds ratio changed from 0.926 to 0.95.

  - Before including contraband, the Hispanic subject coefficient was
    0.1634.

  - After including contraband, the coefficient became 0.2205.

  - The corresponding odds ratio changed from 1.178 to 1.247.

  - Including contraband affects the estimated differences in arrest
    odds differently across the racial groups.

  - The comparison is based on 53,230 recorded stops.

  - Both models use the same observations, so the differences between
    their coefficients cannot be attributed to using different subsets
    of the data.

  - However, logistic regression odds ratios can change when additional
    predictors are included even in the absence of confounding. This
    property is known as noncollapsibility.

  - Therefore, the change in the race coefficients cannot be directly
    interpreted as the proportion of racial differences in arrests
    caused by contraband.

- What does the finding of contraband tell us about the stop?

  - It tells us that the police recorded finding something classified as
    contraband during the stop.

  - The estimated odds ratio associated with finding contraband is 1.838
    when holding age, race, and sex constant.

  - The observed arrest rate for stops where contraband was recorded as
    found is 38.48%.

  - The corresponding rate for stops where contraband was recorded as
    not found is 26.83%.

  - Recorded contraband findings may be relevant to why an arrest was
    made, but the model does not establish the causal relationship
    between these events.

- What does it not tell us about the stop?

  - It does not tell us whether every person who was stopped was equally
    likely to be searched.

  - It does not tell us whether someone who was not searched actually
    possessed contraband.

  - A recorded value of false does not necessarily establish that no
    contraband was present.

  - It also does not necessarily tell us the type or amount of
    contraband or whether finding contraband was the reason for the
    arrest.

  - Since finding contraband depends partly on police decisions about
    whom to search, it is not a neutral measure of whether someone
    committed an offense.

  - Including contraband in a regression model may also introduce
    selection-related complications because it describes an event that
    can occur after the stop begins.

  - The model with contraband is useful for describing associations
    between recorded stop outcomes, but it should not be interpreted as
    proving that the differences in arrest rates are justified or
    unjustified.

  - To better understand these relationships, I would want information
    about the reason for each search, when the search took place
    relative to the arrest, what evidence was available before the
    search, and the type of contraband recorded.

### **q9** Go deeper: Pose at least one more question about the data and fit at least one more model in support of answering that question.

**Research question:**

Does the probability of being searched during a police stop vary across
racial groups even after accounting for age and sex?

I chose this question because the discovery of contraband depends partly
on whether a person is searched.

If search rates differ across groups, this could be important when
interpreting the relationships examined in the previous question.

I will use logistic regression with `search_conducted` as the response
variable.

``` r
search <-
  df_subject %>%
  filter(
    subject_race %in% c(
      "white",
      "black",
      "hispanic"
    ),
    is.finite(subject_age),
    subject_age >= 0,
    !is.na(subject_sex),
    !is.na(search_conducted)
  ) %>%
  mutate(
    subject_race = factor(
      subject_race,
      levels = c(
        "white",
        "black",
        "hispanic"
      )
    ),
    subject_sex = factor(subject_sex)
  )

tibble(
  original_stops = nrow(df_data),
  search_model_stops = nrow(search),
  searched_stops = sum(search$search_conducted),
  observed_search_rate = mean(search$search_conducted)
) %>%
  knitr::kable(digits = 4)
```

| original_stops | search_model_stops | searched_stops | observed_search_rate |
|---------------:|-------------------:|---------------:|---------------------:|
|        3416238 |            3082479 |          53234 |               0.0173 |

Unlike the arrest models, this model does not require a known arrest
outcome. I retained records with known search outcomes and the predictor
information needed for this specific research question.

``` r
df_search_counts <-
  search %>%
  group_by(
    subject_age,
    subject_race,
    subject_sex
  ) %>%
  summarize(
    total = n(),
    searched = sum(search_conducted),
    not_searched = total - searched,
    .groups = "drop"
  )
```

``` r
fit_q9 <-
  glm(
    formula =
      cbind(searched, not_searched) ~
      subject_age +
      subject_race +
      subject_sex,
    data = df_search_counts,
    family = binomial()
  )

summary(fit_q9)
```

    ## 
    ## Call:
    ## glm(formula = cbind(searched, not_searched) ~ subject_age + subject_race + 
    ##     subject_sex, family = binomial(), data = df_search_counts)
    ## 
    ## Coefficients:
    ##                        Estimate Std. Error z value            Pr(>|z|)    
    ## (Intercept)          -3.4914771  0.0163598 -213.42 <0.0000000000000002 ***
    ## subject_age          -0.0378638  0.0004064  -93.17 <0.0000000000000002 ***
    ## subject_raceblack     0.4604582  0.0124103   37.10 <0.0000000000000002 ***
    ## subject_racehispanic  0.6853124  0.0112680   60.82 <0.0000000000000002 ***
    ## subject_sexmale       0.7285507  0.0114127   63.84 <0.0000000000000002 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## (Dispersion parameter for binomial family taken to be 1)
    ## 
    ##     Null deviance: 21471.4  on 490  degrees of freedom
    ## Residual deviance:  1031.8  on 486  degrees of freedom
    ## AIC: 3005.1
    ## 
    ## Number of Fisher Scoring iterations: 4

``` r
odds_table(fit_q9) %>%
  knitr::kable(digits = 5)
```

| term | estimate | std.error | statistic | p.value | odds_ratio | lower | upper |
|:---|---:|---:|---:|---:|---:|---:|---:|
| (Intercept) | -3.49148 | 0.01636 | -213.41835 | 0 | 0.03046 | 0.02949 | 0.03145 |
| subject_age | -0.03786 | 0.00041 | -93.16601 | 0 | 0.96284 | 0.96208 | 0.96361 |
| subject_raceblack | 0.46046 | 0.01241 | 37.10280 | 0 | 1.58480 | 1.54672 | 1.62382 |
| subject_racehispanic | 0.68531 | 0.01127 | 60.81924 | 0 | 1.98439 | 1.94105 | 2.02870 |
| subject_sexmale | 0.72855 | 0.01141 | 63.83665 | 0 | 2.07208 | 2.02624 | 2.11895 |

``` r
search_fit <-
  odds_table(fit_q9) %>%
  filter(
    str_detect(term, "^subject_race")
  ) %>%
  mutate(
    race = str_remove(
      term,
      "^subject_race"
    )
  ) %>%
  select(
    race,
    estimate,
    odds_ratio,
    lower,
    upper,
    p.value
  )

search_fit %>%
  knitr::kable(digits = 5)
```

| race     | estimate | odds_ratio |   lower |   upper | p.value |
|:---------|---------:|-----------:|--------:|--------:|--------:|
| black    |  0.46046 |    1.58480 | 1.54672 | 1.62382 |       0 |
| hispanic |  0.68531 |    1.98439 | 1.94105 | 2.02870 |       0 |

``` r
search_fit %>%
  ggplot(
    mapping = aes(
      x = race,
      y = odds_ratio
    )
  ) +
  geom_hline(
    yintercept = 1,
    linetype = "dashed",
    color = "gray50"
  ) +
  geom_errorbar(
    aes(
      ymin = lower,
      ymax = upper
    ),
    width = 0.15,
    color = "steelblue"
  ) +
  geom_point(
    size = 3,
    color = "steelblue"
  ) +
  labs(
    title = "Estimated Search Odds by Race",
    x = "Recorded race",
    y = "Odds ratio relative to white subjects"
  )
```

![](c12-policing-assignment_files/figure-gfm/q9-plot-1.png)<!-- -->

I also calculated the observed search rate for each of the three racial
groups.

``` r
df_search_rates <-
  search %>%
  group_by(subject_race) %>%
  summarize(
    total = n(),
    searched = sum(search_conducted),
    search_rate = mean(search_conducted),
    .groups = "drop"
  )

df_search_rates %>%
  mutate(
    search_rate = scales::percent(
      search_rate,
      accuracy = 0.01
    )
  ) %>%
  knitr::kable()
```

| subject_race |   total | searched | search_rate |
|:-------------|--------:|---------:|:------------|
| white        | 2411422 |    34024 | 1.41%       |
| black        |  341664 |     8329 | 2.44%       |
| hispanic     |  329393 |    10881 | 3.30%       |

``` r
df_search_rates %>%
  ggplot(
    mapping = aes(
      x = subject_race,
      y = search_rate
    )
  ) +
  geom_col(fill = "steelblue") +
  geom_text(
    aes(
      label = scales::percent(
        search_rate,
        accuracy = 0.01
      )
    ),
    vjust = -0.5
  ) +
  scale_y_continuous(
    labels = scales::label_percent(),
    expand = expansion(mult = c(0, 0.15))
  ) +
  labs(
    title = "Observed Search Rates by Race",
    x = "Recorded race",
    y = "Observed search rate"
  )
```

![](c12-policing-assignment_files/figure-gfm/q9-rate-plot-1.png)<!-- -->

To make the regression results easier to interpret, I calculated
predicted search probabilities at the same age for each race and sex
category.

``` r
search_reference_age <-
  median(search$subject_age)

df_search_probability <-
  expand_grid(
    subject_age = search_reference_age,
    subject_race =
      fit_q9$xlevels$subject_race,
    subject_sex =
      fit_q9$xlevels$subject_sex
  )

df_search_probability$predicted_probability <-
  predict(
    fit_q9,
    newdata = df_search_probability,
    type = "response"
  )

df_search_probability %>%
  mutate(
    predicted_probability = scales::percent(
      predicted_probability,
      accuracy = 0.01
    )
  ) %>%
  knitr::kable()
```

| subject_age | subject_race | subject_sex | predicted_probability |
|------------:|:-------------|:------------|:----------------------|
|          34 | white        | female      | 0.83%                 |
|          34 | white        | male        | 1.71%                 |
|          34 | black        | female      | 1.31%                 |
|          34 | black        | male        | 2.69%                 |
|          34 | hispanic     | female      | 1.64%                 |
|          34 | hispanic     | male        | 3.34%                 |

``` r
df_search_probability %>%
  ggplot(
    mapping = aes(
      x = subject_race,
      y = predicted_probability,
      fill = subject_sex
    )
  ) +
  geom_col(
    position = position_dodge(width = 0.8)
  ) +
  scale_y_continuous(
    labels = scales::label_percent()
  ) +
  labs(
    title = paste(
      "Predicted Search Probability at Age",
      search_reference_age
    ),
    x = "Recorded race",
    y = "Predicted probability of being searched",
    fill = "Recorded sex"
  )
```

![](c12-policing-assignment_files/figure-gfm/q9-probability-plot-1.png)<!-- -->

#### Comparing contraband findings among searched subjects

I also wanted to examine the fraction of searched subjects for whom
contraband was recorded as found.

This is different from the overall fraction of stopped subjects for whom
contraband was found because the comparison is restricted to stops
involving a search.

``` r
df_hit_rates <-
  df_subject %>%
  filter(
    subject_race %in% c(
      "white",
      "black",
      "hispanic"
    ),
    search_conducted == TRUE,
    !is.na(contraband_found)
  ) %>%
  group_by(subject_race) %>%
  summarize(
    searches = n(),
    contraband_findings = sum(contraband_found),
    hit_rate = mean(contraband_found),
    .groups = "drop"
  )

df_hit_rates %>%
  mutate(
    hit_rate = scales::percent(
      hit_rate,
      accuracy = 0.01
    )
  ) %>%
  knitr::kable()
```

| subject_race | searches | contraband_findings | hit_rate |
|:-------------|---------:|--------------------:|:---------|
| black        |     8428 |                4080 | 48.41%   |
| hispanic     |    10944 |                4870 | 44.50%   |
| white        |    34435 |               17865 | 51.88%   |

``` r
df_hit_rates %>%
  ggplot(
    mapping = aes(
      x = subject_race,
      y = hit_rate
    )
  ) +
  geom_col(fill = "steelblue") +
  geom_text(
    aes(
      label = scales::percent(
        hit_rate,
        accuracy = 0.1
      )
    ),
    vjust = -0.5
  ) +
  scale_y_continuous(
    labels = scales::label_percent(),
    expand = expansion(mult = c(0, 0.15))
  ) +
  labs(
    title = "Recorded Contraband Findings Among Searched Subjects",
    x = "Recorded race",
    y = "Fraction of searches with contraband found"
  )
```

![](c12-policing-assignment_files/figure-gfm/q9-hit-rate-plot-1.png)<!-- -->

**Observations:**

- I wanted to investigate whether different racial groups were more or
  less likely to be searched because finding contraband depends partly
  on whether a search was conducted in the first place.

- I used a logistic regression model with `search_conducted` as the
  response variable and age, race, and sex as explanatory variables.

- The search model represents 3,082,479 recorded police stops.

- The observed search rate for white subjects in the model dataset is
  1.41%.

- The observed search rate for black subjects is 2.44%.

- The observed search rate for Hispanic subjects is 3.30%.

- After accounting for age and sex, the estimated search odds for black
  subjects are 1.585 times those of white subjects.

- The estimated search odds for Hispanic subjects are 1.984 times those
  of white subjects.

- The model-based 95% confidence interval for the black subject odds
  ratio extends from 1.547 to 1.624.

- The corresponding interval for the Hispanic subject odds ratio extends
  from 1.941 to 2.029.

- The dashed horizontal line in the odds ratio graph represents an odds
  ratio of one, which corresponds to equal estimated search odds
  relative to white subjects of the same age and sex.

- Both model-based confidence intervals exclude one, providing evidence
  of differences in search odds under the assumptions of the fitted
  model.

- Because the dataset is large, even small associations can be
  statistically significant. The sizes of the estimated effects are
  therefore important in addition to the p-values.

- Among searches with recorded contraband outcomes, the highest observed
  contraband hit rate is for white subjects, at approximately 51.9%.

- The lowest observed contraband hit rate is for hispanic subjects, at
  approximately 44.5%.

- These hit rates only describe subjects who were searched and had a
  recorded contraband outcome. They do not estimate the prevalence of
  contraband possession across all stopped subjects.

- Differences in hit rates do not independently establish whether police
  applied different search thresholds. The distributions of risk and
  circumstances among searched subjects may also differ across groups.

- The search analysis is important when interpreting the previous model
  because differences in search decisions can affect how often
  contraband is discovered.

- However, the model does not prove that race causes differences in
  search decisions.

- Information about the reason for each search, the evidence available
  to the officer before the search, the applicable legal circumstances,
  and the identity of the officer would help investigate why these
  differences exist.

- Officer information could also help account for similarities between
  stops conducted by the same officer, rather than assuming that every
  observation is independent.

# Summary of Model Results

To bring together the different parts of the analysis, I compared the
estimated racial odds ratios from the arrest and search models.

``` r
df_final_comparison <-
  bind_rows(
    odds_table(fit_q7) %>%
      filter(
        str_detect(term, "^subject_race")
      ) %>%
      mutate(
        model = "Arrest: age, race, sex"
      ),
    odds_table(fit_before) %>%
      filter(
        str_detect(term, "^subject_race")
      ) %>%
      mutate(
        model = "Arrest: contraband-complete subset"
      ),
    odds_table(fit_q8) %>%
      filter(
        str_detect(term, "^subject_race")
      ) %>%
      mutate(
        model = "Arrest: including contraband"
      ),
    odds_table(fit_q9) %>%
      filter(
        str_detect(term, "^subject_race")
      ) %>%
      mutate(
        model = "Search: age, race, sex"
      )
  ) %>%
  mutate(
    race = str_remove(
      term,
      "^subject_race"
    )
  ) %>%
  select(
    model,
    race,
    estimate,
    odds_ratio,
    lower,
    upper
  )

df_final_comparison %>%
  knitr::kable(digits = 4)
```

| model                              | race     | estimate | odds_ratio |  lower |  upper |
|:-----------------------------------|:---------|---------:|-----------:|-------:|-------:|
| Arrest: age, race, sex             | black    |   0.3797 |     1.4619 | 1.4328 | 1.4916 |
| Arrest: age, race, sex             | hispanic |   0.8926 |     2.4416 | 2.4008 | 2.4831 |
| Arrest: contraband-complete subset | black    |  -0.0767 |     0.9262 | 0.8790 | 0.9759 |
| Arrest: contraband-complete subset | hispanic |   0.1634 |     1.1775 | 1.1248 | 1.2327 |
| Arrest: including contraband       | black    |  -0.0511 |     0.9502 | 0.9013 | 1.0017 |
| Arrest: including contraband       | hispanic |   0.2205 |     1.2467 | 1.1901 | 1.3060 |
| Search: age, race, sex             | black    |   0.4605 |     1.5848 | 1.5467 | 1.6238 |
| Search: age, race, sex             | hispanic |   0.6853 |     1.9844 | 1.9410 | 2.0287 |

``` r
df_final_comparison %>%
  ggplot(
    mapping = aes(
      x = model,
      y = odds_ratio,
      color = race
    )
  ) +
  geom_hline(
    yintercept = 1,
    linetype = "dashed",
    color = "gray50"
  ) +
  geom_errorbar(
    aes(
      ymin = lower,
      ymax = upper
    ),
    position = position_dodge(width = 0.5),
    width = 0.15
  ) +
  geom_point(
    position = position_dodge(width = 0.5),
    size = 3
  ) +
  coord_flip() +
  labs(
    title = "Comparison of Arrest and Search Regression Models",
    x = "Model",
    y = "Odds ratio relative to white subjects",
    color = "Recorded race"
  )
```

![](c12-policing-assignment_files/figure-gfm/final-model-plot-1.png)<!-- -->

The final comparison brings together the estimated associations from the
different models.

However, the arrest and search models have different response variables
and may use different subsets of observations. Their odds ratios should
therefore not be interpreted as directly interchangeable measurements of
the same outcome.

# Conclusion

Overall, this analysis helped me understand how age, sex, and race are
associated with the outcomes of recorded police stops in Massachusetts.

The exploratory analysis showed that observed arrest rates differ across
demographic groups. Logistic regression allowed me to examine these
relationships while accounting for age and sex.

I also learned that logistic regression coefficients represent changes
in log odds rather than direct changes in probability. Exponentiating
the coefficients made it easier to compare the estimated odds across
different groups, while calculating predicted probabilities helped me
understand what these associations mean in more familiar terms.

Changing the reference category demonstrated that we can express the
same model in different ways without changing its fitted predictions.

The contraband analysis showed why it is important to use the same
observations when comparing regression models. It also highlighted the
difficulties of interpreting a variable that depends on police decisions
made during a stop.

Finally, investigating search outcomes helped me examine another part of
the process that can influence whether contraband is discovered and
whether an arrest is made.

One of the main limitations of this dataset is that it only describes
recorded police stops. It does not provide a complete picture of
everyone driving in Massachusetts or all the information police officers
had when making their decisions.

The models also do not account for every relevant factor, including
differences in stop circumstances, repeated observations, the decisions
of individual officers, and possible changes in policing practices over
time.

Because of these limitations, the models are useful for identifying and
quantifying relationships in the recorded data, but they cannot
independently establish what caused those relationships.

# Further Reading

- Stanford Open Policing Project. [Dataset
  downloads](https://openpolicing.stanford.edu/data/).

- Stanford Open Policing Project. [Research
  findings](https://openpolicing.stanford.edu/findings/).
