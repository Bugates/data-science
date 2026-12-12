The Islands, Part 1: Design
================
Navya Tiwari

- [Resubmission Updates](#resubmission-updates)
- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
- [Setup](#setup)
  - [**q1** Orientation](#q1-orientation)
  - [**q2** Occupied homes](#q2-occupied-homes)
  - [**q3** Find common names: Sequential
    sample](#q3-find-common-names-sequential-sample)
  - [**q4** Plan a random sample](#q4-plan-a-random-sample)
  - [**q5** Collect the random sample](#q5-collect-the-random-sample)
  - [**q6** Find common names: Random
    sample](#q6-find-common-names-random-sample)
  - [**q7** Write a helper function](#q7-write-a-helper-function)
  - [**q8** Construct a bootstrap confidence
    interval](#q8-construct-a-bootstrap-confidence-interval)
  - [Supplementary household-level
    bootstrap](#supplementary-household-level-bootstrap)
  - [**q9** Discover possible
    measurements](#q9-discover-possible-measurements)
  - [**q10** Planning a study
    (TEAMWORK)](#q10-planning-a-study-teamwork)
- [Overall Reflection](#overall-reflection)

# Resubmission Updates

**Grader Comment:** The submission link points to the RMarkdown source
instead of the knitted Markdown report.

**Update made:** I updated the RMarkdown report and will submit the link
to the knitted `.md` file rather than the `.Rmd` source.

**Grader Comment:** Use complete sentences, correct spelling, and proper
punctuation in the q3 observations.

**Update made:** I rewrote the q3 observations in complete sentences and
reviewed my other responses for clarity.

**Grader Comment:** Check the inconsistent number of houses reported for
the sequential sample.

**Update made:** I corrected the reference to 20 houses and calculated
the actual number of houses and people directly from the sequential
dataset. I also excluded missing names from the prevalence calculations
so that empty houses do not count as people.

**Additional updates:** I counted the homes in Helvig again using the
current town map and collected a new sample of 25 randomly selected
houses. I checked the house numbers against the original draw and added
a household-level bootstrap to account for the fact that residents of
the same house are sampled together.

*Purpose*: So far in this class, I’ve handed you each dataset. But much
of the important work of statistics happens *before* data collection.
Issues with data collection generally can’t be fixed by fancy analysis
after the fact. Therefore, in this *two part* challenge, you will first
*plan* and then *execute* a statistical project.

To do this, we’ll make use of The Islands, an extremely detailed
simulation of a virtual population, developed by researchers at the
University of Queensland. This is a fascinating sandbox that helps
illustrate the difficulties and complexities of collecting real data,
while still being more tractable than collecting data from real humans.

This is part 1 of 2. In this part you will *plan* your statistical
project, particularly your data collection. Sound data collection is
called *statistical design*.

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

# Setup

<!-- ----------------------------------------------------------------------- -->

``` r
library(tidyverse)
library(rsample)

options(scipen = 999)

filename_random <- "./data/helvig-random.csv"
```

### **q1** Orientation

Log into [The Islands](https://islands.smp.uq.edu.au/index.php) and head
to the [Visitor Center](https://islands.smp.uq.edu.au/visitors.php) on
Providence island (to the east). Watch the first three videos on the
`Guides` tab.

*Note:* There is no deliverable for this task. BUT, you’ll need to be
oriented to The Islands in order to do *any* of the tasks below.

The Islands is an *incredibly* detailed simulation of a real population.
Islanders are born, die, and move around. The Islands was designed as a
teaching tool to help students learn how to apply statistics to
collecting data in the real world.

*Done*!

### **q2** Occupied homes

Find the total number of homes in Helvig, and count the number of
unoccupied homes. Answer the questions below.

NB. When Zach counted the homes (on 2025-01-08), he found 20 unoccupied
out of 536 total. That means the occupied percentage was about 96%. But
you still need to count, because your numbers *will* be different!

``` r
# count the numbered houses and greyed-out homes on the Helvig map
n_houses_counted <- 653L
empty_houses <- c(519, 523, 540, 555, 563, 593, 626, 631, 643, 646, 649)
n_unoccupied <- length(empty_houses)

tibble(
  total_houses = n_houses_counted,
  unoccupied_houses = n_unoccupied,
  occupied_houses = n_houses_counted - n_unoccupied,
  percentage_occupied =
    100 * (n_houses_counted - n_unoccupied) / n_houses_counted
) %>%
  knitr::kable()
```

| total_houses | unoccupied_houses | occupied_houses | percentage_occupied |
|-------------:|------------------:|----------------:|--------------------:|
|          653 |                11 |             642 |            98.31547 |

**Observations:**

- What is the total number of homes in Helvig?

  - I counted 653 numbered houses in Helvig. The town map also lists a
    population of 1,458 residents.

- What is the number of unoccupied homes? (*Hint*: This is not given
  anywhere. You will have to count them!)

  - I counted 11 unoccupied houses by looking for the greyed-out homes
    on the town map. I recorded their house numbers so the count can be
    checked.

- What percent of homes are *occupied*?

  - There are 642 occupied houses out of 653 total houses. This means
    98.32% of homes are occupied.

- Are there any sources of *real* uncertainty in the percent occupied
  you calculated?

  - Yes. Residents can move between houses, and the population can
    change while I am collecting the data. The occupancy count describes
    the town when it is observed.

- Are there any sources of *erroneous* uncertainty in the percent
  occupied you calculated?

  - I could overlook an empty house or count the same house twice.
    Recording each house number and occupancy status would help reduce
    these errors.

Zach looked at the first 25 homes in Helvig and recorded the `age` and
`name` of every person in those homes. These people are provided in
`helvig-seq.csv`.

``` r
## NOTE: Do not edit this
df_sample_seq <- read_csv("./data/helvig-seq.csv")
```

    ## Rows: 63 Columns: 3
    ## ── Column specification ────────────────────────────────────────────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr (1): name
    ## dbl (2): house, age
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
df_sample_seq
```

    ## # A tibble: 63 × 3
    ##    house   age name             
    ##    <dbl> <dbl> <chr>            
    ##  1     1    58 Arvid Thorn      
    ##  2     1    55 Benjamin Connolly
    ##  3     2    46 Remy Tiwari      
    ##  4     2    44 Sophia Solberg   
    ##  5     2    14 Illona Solberg   
    ##  6     2    12 William Tiwari   
    ##  7     2    10 Hans Solberg     
    ##  8     3    24 Kaya Carlsen     
    ##  9     3    23 Julian Eklund    
    ## 10     3     4 Katharina Carlsen
    ## # ℹ 53 more rows

You’ll use this dataset as a starting point to figure out prevalent
*last names* in Helvig.

### **q3** Find common names: Sequential sample

Complete the code below to find the prevalence of the most common *last
name* in Helvig using the sample `df_sample_seq`. Answer the questions
below.

Make sure to include in `df_q3` the counts as a column named `n`, and
the prevalence (number of occurrence divided by total people) as a
column `p`. Also, make sure to sort the data in *descending* order of
prevalence.

*Hint*: You will have to use what you’ve learned about string handling
to extract the *last names* only!

``` r
df_q3 <-
  df_sample_seq %>%
  mutate(last = str_extract(name, "\\w+$")) %>%
  filter(!is.na(last)) %>%
  count(last, name = "n") %>%
  mutate(p = n / sum(n)) %>%
  arrange(desc(p))

df_q3
```

    ## # A tibble: 27 × 3
    ##    last         n      p
    ##    <chr>    <int>  <dbl>
    ##  1 Sorensen     8 0.129 
    ##  2 Lund         6 0.0968
    ##  3 Solberg      5 0.0806
    ##  4 Eklund       4 0.0645
    ##  5 Blomgren     3 0.0484
    ##  6 Carlsen      3 0.0484
    ##  7 Jansen       3 0.0484
    ##  8 Morris       3 0.0484
    ##  9 Banerjee     2 0.0323
    ## 10 Chunduri     2 0.0323
    ## # ℹ 17 more rows

Use the following to check your work.

``` r
## NOTE: No need to change this
## Check that data has `p` column and is in descending order
assertthat::assert_that(
              all(df_q3 %>%
                 mutate(d = p - lead(p)) %>%
                 filter(!is.na(d)) %>%
                 pull(d) >= 0
              )
            )
```

    ## [1] TRUE

``` r
print("Very good!")
```

    ## [1] "Very good!"

I also calculated the number of houses and people included in the
sequential sample. I wanted to distinguish between the number of houses
sampled and the number of residents recorded in those houses.

``` r
df_seq_summary <-
  df_sample_seq %>%
  summarize(
    houses = n_distinct(house),
    people = sum(!is.na(name)),
    empty_house_rows = sum(is.na(name))
  )

df_seq_summary %>%
  knitr::kable()
```

| houses | people | empty_house_rows |
|-------:|-------:|-----------------:|
|     25 |     62 |                1 |

``` r
df_seq_top <-
  df_q3 %>%
  slice_max(n, with_ties = TRUE)

df_seq_top %>%
  knitr::kable(digits = 4)
```

| last     |   n |     p |
|:---------|----:|------:|
| Sorensen |   8 | 0.129 |

**Observations:**

- What last name is most prevalent in `df_sample_seq`?

  - The most prevalent last name is Sorensen. It appears 8 times,
    corresponding to 12.9% of the recorded people with surnames in the
    sequential sample.

- Is this sample representative of *all* houses in Helvig? Why or why
  not?

  - No. The sequential sample contains 25 houses and 62 records with
    names. The houses were selected from the beginning of the list
    rather than randomly from the entire town.

  - People with the same last name might live in the same household or
    near their relatives. This could make some surnames appear more
    often in the sequential sample than in the population as a whole.

  - The sample describes the residents who were recorded, but it does
    not necessarily represent all of Helvig.

  - I also excluded missing names from the prevalence calculation
    because unoccupied houses should not count as individuals.

In the exercises, we talked about the importance of random sampling. In
the previous challenge, we were able to *simulate* a random sample by
running a few lines of code. But in the real world, we have to work
harder to gather a random sample. We’ll do this in two stages: *plan*
then *collect*.

### **q4** Plan a random sample

Complete the code below to draw a sample of size `n=25`. Replace
`n_houses` with the (current) total number in Helvig.

``` r
# use the current count of houses in Helvig
n_houses <- n_houses_counted
n_sample <- 25

# use a fixed seed to reproduce the sample
sampling_seed <- 101L
set.seed(sampling_seed)

# select 25 unique houses
df_numbers_random <-
  tibble(
    house = sample(
      1:n_houses,
      n_sample,
      replace = FALSE
    )
  ) %>%
  arrange(house)

df_numbers_random %>%
  pull(house)
```

    ##  [1]  14  95  97 131 204 209 240 244 246 315 316 351 352 355 430 442 454 474 483
    ## [20] 504 521 557 571 640 652

Use the following code to check your results.

``` r
## NOTE: No need to change this
assertthat::assert_that(
  all(dim(df_numbers_random) == c(25, 1))
)
```

    ## [1] TRUE

**Observations:**

I used sampling without replacement so that each of the 25 selected
houses is unique. I used the current count of 653 houses and set the
seed to 101 before collecting the residents. Each numbered house,
including an empty one, had a 3.83% chance of selection. I then recorded
every resident listed in each of the selected houses.

### **q5** Collect the random sample

Gather the names of all people in the homes you listed in the previous
exercise. Match the same columns as `df_sample_seq`; those are, `house`,
`age`, `name`. Make sure to include `NA` rows for houses with no
occupants. Save your data as a CSV with the filename provided in the
variable `filename_random`. Answer the questions below.

``` r
## NOTE: Do not edit
filename_random
```

    ## [1] "./data/helvig-random.csv"

Note that this points to the `data/` subdirectory in your `challenges`
folder.

The following code will load your data.

``` r
## NOTE: Do not edit
df_sample_random <-
  read_csv(filename_random)
```

    ## Rows: 54 Columns: 3
    ## ── Column specification ────────────────────────────────────────────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr (1): name
    ## dbl (2): house, age
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
numVsamp <- anti_join(df_numbers_random, distinct(df_sample_random, house),
                     by = "house") %>% pull(house)
sampVnum <- anti_join(distinct(df_sample_random, house), df_numbers_random,
                     by = "house") %>% pull(house)

house_plan_matches <- length(numVsamp) == 0 && length(sampVnum) == 0

knitr::kable(tibble(
  sampling_frame = n_houses,
  seed = sampling_seed,
  matched_houses = sum(df_numbers_random$house %in% df_sample_random$house),
  missing_from_collection = paste(numVsamp, collapse = ", "),
  outside_plan = paste(sampVnum, collapse = ", "),
  plan_matches = house_plan_matches
))
```

| sampling_frame | seed | matched_houses | missing_from_collection | outside_plan | plan_matches |
|---:|---:|---:|:---|:---|:---|
| 653 | 101 | 25 |  |  | TRUE |

The following original checks must pass before the random-sample
analysis can proceed. If they fail, I need to check the collection
against the original list rather than change the sample after seeing the
data.

Use the following to check your work.

``` r
## NOTE: No need to change this
# Check that the dataset has the correct column names
assertthat::assert_that(setequal(
  df_sample_random %>% names(),
  df_sample_seq %>% names()
))
```

    ## [1] TRUE

``` r
# Check that all of the house numbers in the dataset match those that were planned
numVsamp <-
  anti_join(
    df_numbers_random,
    df_sample_random %>% distinct(house),
    by = "house"
  ) %>%
  pull(house)

assertthat::assert_that(
  length(numVsamp) == 0,
  msg = str_c("You are missing the houses: ", numVsamp)
)
```

    ## [1] TRUE

``` r
sampVnum <-
  anti_join(
    df_sample_random %>% distinct(house),
    df_numbers_random,
    by = "house"
  ) %>%
  pull(house)

assertthat::assert_that(
  length(sampVnum) == 0,
  msg = str_c("You have extra houses: ", sampVnum)
)
```

    ## [1] TRUE

``` r
print("Great work!")
```

    ## [1] "Great work!"

I collected new screenshots for all 25 selected houses and transcribed
the names and ages into the CSV. I did not reuse the earlier collection.
Each named resident has one row. All 25 selected houses were occupied. I
kept the recorded age of zero and kept both residents named Erik
Sorensen because they live in different houses and have different ages.

``` r
df_random_summary <-
  df_sample_random %>%
  summarize(
    houses = n_distinct(house),
    people = sum(!is.na(name)),
    empty_house_rows = sum(is.na(name))
  )

bind_rows(
  Sequential = df_seq_summary,
  Random = df_random_summary,
  .id = "sample"
) %>%
  knitr::kable()
```

| sample     | houses | people | empty_house_rows |
|:-----------|-------:|-------:|-----------------:|
| Sequential |     25 |     62 |                1 |
| Random     |     25 |     54 |                0 |

I also calculated how many of the selected houses matched the recorded
houses.

``` r
tibble(
  selected_houses = nrow(df_numbers_random),
  recorded_houses = n_distinct(df_sample_random$house),
  matching_houses = sum(
    df_numbers_random$house %in% df_sample_random$house
  ),
  missing_houses = length(numVsamp),
  extra_houses = length(sampVnum)
) %>%
  knitr::kable()
```

| selected_houses | recorded_houses | matching_houses | missing_houses | extra_houses |
|----------------:|----------------:|----------------:|---------------:|-------------:|
|              25 |              25 |              25 |              0 |            0 |

**Observations:**

- Which sample—sequential or random—is more *representative* of all
  homes Helvig? Why?

  - A correctly drawn random sample should be more representative of the
    sampling frame because every house has the same chance of selection.
    The sequential sample only looks at the first 25 houses, which may
    contain nearby relatives. This advantage depends on verifying the
    actual random draw.

  - Random sampling helps reduce this selection bias, but it does not
    guarantee that a particular sample will perfectly represent the
    population.

  - Both samples contain 25 houses, but the number of people differs
    because households have different numbers of residents.

  - The sequential sample includes 62 records with names, while the
    random sample includes 54 records with names.

  - All 25 recorded houses match the planned random draw.

  - The town map lists houses 1 through 653, so the sampling frame
    covers all numbered homes on that map. The population can still
    change over time, and a sample of 25 houses is subject to sampling
    variability.

### **q6** Find common names: Random sample

``` r
df_sample_random <- read_csv(filename_random)
```

    ## Rows: 54 Columns: 3
    ## ── Column specification ────────────────────────────────────────────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr (1): name
    ## dbl (2): house, age
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
df_sample_random
```

    ## # A tibble: 54 × 3
    ##    house   age name             
    ##    <dbl> <dbl> <chr>            
    ##  1    14    36 Kazuya McCarthy  
    ##  2    95    34 David Carlsen    
    ##  3    95    28 Viktoria Blomgren
    ##  4    95     5 Anund Blomgren   
    ##  5    95     3 Kelda Blomgren   
    ##  6    97    26 Gana Varma       
    ##  7    97    25 Halden Carlsen   
    ##  8    97     7 Anushka Varma    
    ##  9    97     4 Mishka Varma     
    ## 10   131    41 Sarah Morris     
    ## # ℹ 44 more rows

Run the code below to find the prevalence of the most common *last name*
in Helvig using the sample `df_sample_random`. Answer the questions
below.

``` r
# NOTE: No need to edit; run and answer the questions below
df_sample_random %>%
  mutate(last = str_extract(name, "\\w+$")) %>%
  count(last) %>%
  arrange(desc(n)) %>%
  mutate(p = n / sum(n))
```

    ## # A tibble: 27 × 3
    ##    last         n      p
    ##    <chr>    <int>  <dbl>
    ##  1 Jensen       5 0.0926
    ##  2 Blomgren     4 0.0741
    ##  3 Collins      4 0.0741
    ##  4 Carlsen      3 0.0556
    ##  5 Hall         3 0.0556
    ##  6 Kimura       3 0.0556
    ##  7 Lund         3 0.0556
    ##  8 McCarthy     3 0.0556
    ##  9 Morris       3 0.0556
    ## 10 Sorensen     3 0.0556
    ## # ℹ 17 more rows

I also calculated the prevalence after excluding missing names so that
the denominator represents recorded people with surnames.

``` r
df_q6 <-
  df_sample_random %>%
  mutate(last = str_extract(name, "\\w+$")) %>%
  filter(!is.na(last)) %>%
  count(last, name = "n") %>%
  arrange(desc(n)) %>%
  mutate(p = n / sum(n))

df_q6
```

    ## # A tibble: 27 × 3
    ##    last         n      p
    ##    <chr>    <int>  <dbl>
    ##  1 Jensen       5 0.0926
    ##  2 Blomgren     4 0.0741
    ##  3 Collins      4 0.0741
    ##  4 Carlsen      3 0.0556
    ##  5 Hall         3 0.0556
    ##  6 Kimura       3 0.0556
    ##  7 Lund         3 0.0556
    ##  8 McCarthy     3 0.0556
    ##  9 Morris       3 0.0556
    ## 10 Sorensen     3 0.0556
    ## # ℹ 17 more rows

I compared the two samples using both counts and percentages. I excluded
missing names from both calculations because an unoccupied house should
not count as a person.

``` r
df_name_comparison <-
  full_join(
    df_q3 %>%
      rename(n_seq = n, p_seq = p),
    df_q6 %>%
      rename(n_random = n, p_random = p),
    by = "last"
  ) %>%
  mutate(
    across(
      c(n_seq, p_seq, n_random, p_random),
      ~ replace_na(.x, 0)
    )
  ) %>%
  arrange(desc(n_random))

df_selected_names <-
  tibble(
    last = c(
      "Collins",
      "Jensen",
      "Jenson",
      "Wilson",
      "Sato", "Bager", "Blomgren", "Eklund", "McCarthy",
      "Solberg", "Lingutla", "Carlsen"
    )
  ) %>%
  left_join(
    df_name_comparison,
    by = "last"
  ) %>%
  mutate(
    across(
      c(n_seq, p_seq, n_random, p_random),
      ~ replace_na(.x, 0)
    )
  )

df_selected_names %>%
  transmute(
    last,
    n_seq,
    n_random,
    percentage_seq = 100 * p_seq,
    percentage_random = 100 * p_random
  ) %>%
  knitr::kable(digits = 2)
```

| last     | n_seq | n_random | percentage_seq | percentage_random |
|:---------|------:|---------:|---------------:|------------------:|
| Collins  |     0 |        4 |           0.00 |              7.41 |
| Jensen   |     0 |        5 |           0.00 |              9.26 |
| Jenson   |     0 |        0 |           0.00 |              0.00 |
| Wilson   |     0 |        0 |           0.00 |              0.00 |
| Sato     |     1 |        1 |           1.61 |              1.85 |
| Bager    |     0 |        1 |           0.00 |              1.85 |
| Blomgren |     3 |        4 |           4.84 |              7.41 |
| Eklund   |     4 |        1 |           6.45 |              1.85 |
| McCarthy |     1 |        3 |           1.61 |              5.56 |
| Solberg  |     5 |        1 |           8.06 |              1.85 |
| Lingutla |     0 |        0 |           0.00 |              0.00 |
| Carlsen  |     3 |        3 |           4.84 |              5.56 |

``` r
df_new_names <-
  df_name_comparison %>%
  filter(n_seq == 0, n_random > 0) %>%
  slice_max(n_random, n = 3, with_ties = TRUE)

df_new_names %>%
  select(last, n_random, p_random) %>%
  knitr::kable(digits = 4)
```

| last    | n_random | p_random |
|:--------|---------:|---------:|
| Jensen  |        5 |   0.0926 |
| Collins |        4 |   0.0741 |
| Hall    |        3 |   0.0556 |
| Kimura  |        3 |   0.0556 |
| Varma   |        3 |   0.0556 |

I also made a graph comparing the prevalence of the selected surnames in
the two samples.

``` r
df_selected_names %>%
  select(last, p_seq, p_random) %>%
  pivot_longer(
    cols = c(p_seq, p_random),
    names_to = "sample",
    values_to = "prevalence"
  ) %>%
  mutate(
    sample = recode(
      sample,
      p_seq = "Sequential",
      p_random = "Random"
    )
  ) %>%
  ggplot(
    mapping = aes(
      x = last,
      y = prevalence,
      fill = sample
    )
  ) +
  geom_col(position = "dodge") +
  scale_y_continuous(
    labels = scales::label_percent()
  ) +
  labs(
    title = "Surname Prevalence in the Two Samples",
    x = "Last name",
    y = "Prevalence",
    fill = "Sample"
  ) +
  theme_minimal() +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))
```

![](c08-islands-pt1-assignment_files/figure-gfm/q6-visualization-1.png)<!-- -->

**Observations:**

- Did you find any highly prevalent names using `df_sample_random` that
  you *didn’t* find in q3 (using `df_sample_seq`)? Write them here.

  - Yes. Surnames absent from the sequential sample include Jensen (5
    occurrences), Collins (4 occurrences), Hall (3 occurrences), Kimura
    (3 occurrences), Varma (3 occurrences).

  - The most frequent surname in the collected sample is Jensen, with 5
    occurrences out of 54 recorded residents (9.26%).

  - Sato occurred 1 times in the random sample and 1 times in the
    sequential sample.

  - The prevalence of Sato in the random sample was 1.85%, compared with
    1.61% in the sequential sample.

  - I kept Jensen and Jenson as separate last names because they have
    different spellings in the dataset. Combining them would require
    evidence that they refer to the same surname.

  - Comparing percentages is useful because the samples contain
    different numbers of people. The most common surname in the random
    sample, Jensen, occurred 0 times in the sequential sample.

  - A name being absent from one sample does not mean it is absent from
    the town. It simply means that nobody with that recorded surname
    appeared in that sample.

- Is there any reason that people with the same last name might tend to
  *live near each other*?

  - Yes. People with the same last name might be related and live in the
    same house or near other family members. This could explain why
    particular surnames are more common in some areas.

  - This is also a possible explanation for why the sequential sample
    and random sample contain different distributions of last names.

  - However, sharing a last name does not prove that two people are
    related. We would need household location and family relationship
    information to investigate this explanation.

You should have found some difference between the sequential and random
samples. This is because we’re only working with a *sample*—a limited
number of observations from the entire population. We could go to every
single house in Helvig and determine *exactly* how many people of each
name there are (that’s called a *census*), but the point of statistical
inference is that we can make statements about a population using only a
sample. What makes statistical inference powerful is that we can
determine *how confident* we should be in our results, based on the size
of our sample.

To do this, we’ll use the bootstrap approach that you saw in the
exercise sequence. We’ll start by building a helper function.

### **q7** Write a helper function

Complete the code below to write a helper function. Your function will
compute the proportion of people in a sample that have a user-specified
last name.

``` r
name_prevalence <- function(df, last = "Collins") {
  df %>%
    filter(!is.na(name)) %>%
    mutate(last_name = str_extract(name, "\\w+$")) %>%
    filter(!is.na(last_name)) %>%
    summarize(
      estimate = mean(last_name == last)
    ) %>%
    mutate(term = "prevalence") %>%
    select(term, estimate)
}
```

Use the following code to check your results.

``` r
## NOTE: No need to change this
# Find the most prevalent name in the data
last_most <-
  df_sample_random %>%
  mutate(last = str_extract(name, "\\w+$")) %>%
  count(last) %>%
  arrange(desc(n)) %>%
  slice(1) %>%
  pull(last)

# Ensure correct columns
assertthat::assert_that(
  setequal(
    tibble(name = c("James")) %>%
      name_prevalence(., last = "James") %>%
      names(),
    c("term", "estimate")
  ),
  msg = "Your code should result a dataframe with just two columns: `term` and `estimate`"
)
```

    ## [1] TRUE

``` r
# Ensure NA handling
assertthat::assert_that(
  !(tibble(name = c(NA_character_, "James")) %>%
    name_prevalence(., last = "James") %>%
    pull(estimate) %>%
    is.na()),
  msg = "Ensure your code properly ignores NA's"
)
```

    ## [1] TRUE

``` r
# Check for correctness
assertthat::assert_that(
  name_prevalence(df_sample_random, last = last_most) %>%
    pull(estimate) ==
    mean(str_detect(df_sample_random$name, last_most), na.rm = TRUE),
  msg = "Your code computed the wrong value"
)
```

    ## [1] TRUE

``` r
print("Nice!")
```

    ## [1] "Nice!"

I also checked the function using a small example where I already knew
what the result should be.

``` r
df_example <-
  tibble(
    name = c(
      "Anna Collins",
      "James Collins",
      "Mary Sato",
      NA_character_
    )
  )

df_example %>%
  name_prevalence(last = "Collins")
```

    ## # A tibble: 1 × 2
    ##   term       estimate
    ##   <chr>         <dbl>
    ## 1 prevalence    0.667

``` r
# the expected result for this example is 2 / 3
```

**Observations:**

The helper function extracts the last name from each recorded name and
checks whether it matches the surname I am interested in.

A matching surname contributes a value of one, while a nonmatching
surname contributes a value of zero. Taking the average of these values
gives me the prevalence of the selected surname.

I excluded missing names because unoccupied houses should not contribute
to the total number of individuals.

In my additional example, two out of the three recorded people have the
last name Collins. The expected prevalence is therefore approximately
66.67%. The missing name should not affect this calculation.

### **q8** Construct a bootstrap confidence interval

Choose a prevalent name that you found in q6. Use bootstrap resampling
with your helper function to construct a confidence interval for the
prevalence of that name. Answer the questions below.

*Hint*: We learned how to do resampling-based inference in `e-stat09`.

``` r
# bootstrap confidence interval for a prevalent surname
chosen_name <- df_q6$last[1]
set.seed(101)

df_bootstrap <-
  df_sample_random %>%
  bootstraps(times = 1000) %>%
  mutate(
    estimate = map(
      splits,
      function(split_df) {
        name_prevalence(
          analysis(split_df),
          last = chosen_name
        )
      }
    )
  )

df_interval_bootstrap <-
  df_bootstrap %>%
  int_pctl(estimate)

df_interval_bootstrap
```

    ## # A tibble: 1 × 6
    ##   term       .lower .estimate .upper .alpha .method   
    ##   <chr>       <dbl>     <dbl>  <dbl>  <dbl> <chr>     
    ## 1 prevalence 0.0185    0.0914  0.185   0.05 percentile

I also calculated the prevalence of the chosen surname in the original
random sample so that I could compare my point estimate with the
confidence interval.

``` r
df_chosen_estimate <-
  name_prevalence(
    df_sample_random,
    last = chosen_name
  )

tibble(
  surname = chosen_name,
  estimated_prevalence =
    100 * df_chosen_estimate$estimate,
  lower_bound =
    100 * df_interval_bootstrap$.lower,
  upper_bound =
    100 * df_interval_bootstrap$.upper
) %>%
  knitr::kable(digits = 2)
```

| surname | estimated_prevalence | lower_bound | upper_bound |
|:--------|---------------------:|------------:|------------:|
| Jensen  |                 9.26 |        1.85 |       18.52 |

I plotted the distribution of the bootstrap estimates to better
understand how much the estimated prevalence changes when we resample
the data.

``` r
df_bootstrap %>%
  select(estimate) %>%
  unnest(estimate) %>%
  ggplot(
    mapping = aes(x = estimate)
  ) +
  geom_histogram(
    binwidth = 0.015,
    fill = "steelblue",
    color = "white"
  ) +
  geom_vline(
    xintercept = df_chosen_estimate$estimate,
    color = "black",
    linewidth = 1
  ) +
  geom_vline(
    xintercept = c(
      df_interval_bootstrap$.lower,
      df_interval_bootstrap$.upper
    ),
    color = "darkorange",
    linetype = "dashed",
    linewidth = 1
  ) +
  scale_x_continuous(
    labels = scales::label_percent()
  ) +
  labs(
    title = paste("Bootstrap distribution of", chosen_name, "prevalence"),
    x = "Estimated prevalence",
    y = "Number of bootstrap samples"
  ) +
  theme_minimal()
```

![](c08-islands-pt1-assignment_files/figure-gfm/q8-visualization-1.png)<!-- -->

The solid black line represents the prevalence calculated from the
original random sample. The dashed orange lines represent the lower and
upper bounds of the bootstrap percentile confidence interval.

**Observations**:

- What is highest possible prevalence for your chosen name, based on the
  confidence interval you constructed?

  - I chose Jensen because it is the most frequent surname in the random
    sample.

  - Its estimated prevalence in the random sample is 9.26%.

  - The 95% bootstrap percentile confidence interval extends from 1.85%
    to 18.52%.

  - Based on the confidence interval, the upper estimated bound for the
    prevalence of Jensen is 18.52%.

  - This is the highest prevalence within my estimated confidence
    interval. It does not mean that the actual prevalence in Helvig
    cannot be higher than this value.

  - The bootstrap distribution shows how the estimated prevalence
    changes when different individuals from the original sample are
    selected during resampling.

  - One limitation is that the original sampling procedure selected
    houses, while this bootstrap resamples individual records.

  - People in the same household may share surnames, so their
    observations are not necessarily independent. Resampling whole
    households better reflects the intended sampling design, since
    residents of one house are selected together.

- Note that we used the *random* sample with the bootstrap procedure in
  this task. Could we use the bootstrap to make a confidence interval
  using the sequential sample (`df_sample_seq`) that would be
  representative of all of Helvig? Why or why not?

  - No. The sequential sample includes the first 25 houses rather than
    houses selected randomly across the town.

  - People living near each other might share last names or be related.
    This could make some last names appear more frequently in the
    sequential sample than in the overall population.

  - Bootstrapping only resamples the data already available. It cannot
    correct the selection bias introduced by the sequential sampling
    procedure.

  - Although we could calculate a confidence interval from the
    sequential sample, I would not consider it a reliable estimate of
    the uncertainty in surname prevalence across all of Helvig.

  - A random sample of houses from a complete sampling frame across
    Helvig, combined with a resampling procedure that accounts for
    household membership, would be more appropriate for estimating
    population prevalence.

### Supplementary household-level bootstrap

I also resampled the 25 observed households with replacement. Whenever a
household is selected, I include all of its residents, even when that
household is drawn more than once. The estimate in each resample is the
total number of residents with the selected surname divided by the total
number of named residents. Empty houses, if present, contribute zero
residents to both counts.

``` r
df_house_counts <- df_sample_random %>%
  mutate(last = str_extract(name, "\\w+$")) %>%
  group_by(house) %>%
  summarize(people = sum(!is.na(last)),
            matches = sum(last == chosen_name, na.rm = TRUE),
            .groups = "drop")

set.seed(102)
df_house_boot <- tibble(
  estimate = replicate(1000, {
    selected <- sample.int(nrow(df_house_counts), size = nrow(df_house_counts),
                           replace = TRUE)
    denominator <- sum(df_house_counts$people[selected])
    if (denominator > 0) sum(df_house_counts$matches[selected]) / denominator else NA_real_
  })
)

df_boot_comparison <- tibble(
  method = c("Individual bootstrap", "Household bootstrap"),
  estimate = rep(df_chosen_estimate$estimate, 2),
  lower = c(df_interval_bootstrap$.lower,
            quantile(df_house_boot$estimate, 0.025, na.rm = TRUE)),
  upper = c(df_interval_bootstrap$.upper,
            quantile(df_house_boot$estimate, 0.975, na.rm = TRUE))
) %>% mutate(width = upper - lower)

knitr::kable(df_boot_comparison, digits = 4)
```

| method               | estimate |  lower |  upper |  width |
|:---------------------|---------:|-------:|-------:|-------:|
| Individual bootstrap |   0.0926 | 0.0185 | 0.1852 | 0.1667 |
| Household bootstrap  |   0.0926 | 0.0000 | 0.2222 | 0.2222 |

``` r
bind_rows(
  df_bootstrap %>% select(estimate) %>% unnest(estimate) %>%
    select(estimate) %>% mutate(method = "Individual bootstrap"),
  df_house_boot %>% mutate(method = "Household bootstrap")
) %>%
  filter(is.finite(estimate)) %>%
  ggplot(mapping = aes(x = estimate)) +
  geom_histogram(binwidth = 0.02, fill = "steelblue", color = "white") +
  geom_vline(xintercept = df_chosen_estimate$estimate, linewidth = 0.8) +
  facet_wrap(~ method, ncol = 1) +
  scale_x_continuous(labels = scales::label_percent()) +
  labs(x = "Estimated surname prevalence", y = "Bootstrap samples") +
  theme_minimal()
```

![](c08-islands-pt1-assignment_files/figure-gfm/q8-household-bootstrap-1.png)<!-- -->

The individual bootstrap interval has width 16.67 percentage points, and
the household bootstrap interval has width 22.22 percentage points. The
household interval is wider in this sample, which is consistent with the
fact that some residents in the same house share a surname. With only 25
houses, a few large families can have substantial influence. The
household interval accounts for the grouping of residents within houses,
but it is still an approximate interval based on a small sample. Neither
method can correct a biased sampling procedure.

### **q9** Discover possible measurements

Click on a single islander (you can do this from one of the houses), and
take a look at what info they can provide. Write down three pieces of
info that you’re particularly interested in; this will inform your
quantity of interest for the final task.

*Hint*: The videos from the [Visitor
Center](https://islands.smp.uq.edu.au/visitors.php) will be especially
helpful for getting some ideas.

1.  **Heart rate:** I’m interested in seeing how heart rate varies
    across different Islanders and whether there is a relationship
    between age and heart rate.

2.  **Blood pressure:** I’d like to see whether older Islanders tend to
    have higher blood pressure than younger Islanders.

3.  **Age:** I’m interested in looking at how age relates to different
    physiological measurements, especially heart rate and blood
    pressure.

### **q10** Planning a study (TEAMWORK)

Challenge 10 will be a team assignment where you plan and execute a
statistical study using The Islands. You should meet with your learning
team for Challenge 10 to complete the steps below—though everyone is
responsible for including the plan in their individual Challenge 08
submission.

#### Population

Eligible residents of Bjurholm aged 18 or older who can complete the arm
curl task and agree to participate.

#### Quantity of interest

We want to measure how much performance on the arm curl test changes
when an Islander is offered a monetary incentive.

For each person, we will calculate the difference between their average
number of curls in the two trials after treatment and their average in
the two baseline trials.

We will compare the average change between the incentive and control
groups.

#### Observation or experiment?

The Islands allows you to ask islanders to complete tasks. If you just
take measurements on your participants, then it’s an *observational
study*. But if you also introduce something that’s meant to change the
outcome of a measurement (e.g., drinking coffee before taking a test),
that’s called an *experimental study*. You need to decide whether your
study is observational or experimental.

Our study is experimental because we will randomly assign participants
to receive or not receive a monetary incentive.

#### Question / Hypothesis

What effect does offering a monetary incentive have on the change in arm
curl performance?

Our null hypothesis is that the average change in performance is the
same in both groups.

Our alternative hypothesis is that the average change in performance
differs between the incentive and control groups.

We expect that participants who are offered a monetary incentive might
improve more because they have an additional reason to put effort into
the task. However, this is something we would need to test rather than
assume.

#### Sampling plan

- **What steps will you take to collect the data?**

  We will start by going through the houses in Bjurholm and making a
  list of all the adult Islanders who could participate. We will then
  randomly select 60 people for our study.

  First, we will ask each person to complete the arm curl test twice
  without any incentive. This will help us understand how they normally
  perform. We will record the number of curls completed in each trial
  and calculate their average performance.

  Next, we will randomly divide the 60 participants into two groups
  of 30. One group will be offered a monetary incentive, while the other
  group will not.

  Both groups will then complete the arm curl test two more times. We
  will calculate their average performance after the treatment.

  For each participant, we will subtract their average baseline
  performance from their average performance after the treatment.

  We will then compare the average improvement between the two groups to
  investigate whether the monetary incentive made a difference.

- **How will you ensure the data is representative of your chosen
  population?**

  We will randomly select people from across Bjurholm instead of
  choosing participants from just a few houses. This way, every eligible
  adult in our sampling frame has an equal chance of being selected.

  We hope this will give us a better representation of the adult
  population rather than only looking at people from one part of the
  town.

  However, random sampling does not guarantee that our sample will
  perfectly represent every characteristic of the population.

  We will also need to consider whether any participants are unable or
  unwilling to complete the study, since this could affect how
  representative our final sample is.

- **How will you ensure any effects you observe are due to the treatment
  and not other factors?**

  We will randomly assign the participants to either the incentive group
  or the control group.

  We propose offering the incentive group 5 units of the simulated
  currency for completing the post-treatment task, subject to confirming
  that this is supported in The Islands. The control group will receive
  no incentive. Both groups will follow the same arm curl task
  instructions, use the same task duration and complete the same number
  of trials. We propose a five-minute rest between trials to reduce
  fatigue, subject to checking how rest is implemented in the
  simulation. We will record any deviations from this procedure.

  We will also measure everyone’s performance before introducing the
  incentive, since some people might naturally be better at arm curls
  than others.

  People might also improve simply because they have already practiced
  the test, or they might get tired after repeating it.

  By comparing how much each group improves, we can get a better idea of
  whether the money actually made a difference.

  Having a control group is particularly important because it allows us
  to account for changes that might occur even without the monetary
  incentive.

  Random assignment also helps reduce systematic differences between the
  two groups in factors such as age and baseline physical ability.

- **How will you choose your sample size?**

  We initially decided to have 60 participants in total, with 30 people
  in each group.

  We think this is a reasonable starting point because it gives us
  enough people to plan a comparison between the two groups without
  making data collection too difficult for our team.

  Since each person will complete the test four times, we will have 240
  measurements if all participants complete the study.

  However, these are repeated measurements from 60 participants, not 240
  independent observations.

  A larger sample could give us more precise results.

  Before finalizing the sample size for Challenge 10, we would use a
  power analysis based on a meaningful difference in improvement, the
  expected variability of participant-level changes, and the desired
  statistical power.

  This would help us determine whether our proposed sample size is
  sufficient.

**Protocol status:** This is the proposed Challenge 10 study, not a
description of the eventual experiment. Any differences in eligibility,
sample size, incentive or number of trials should be reported separately
in Challenge 10.

# Overall Reflection

This challenge helped me understand how the way we collect data can
affect the conclusions that we are able to make.

Comparing the sequential and random samples showed me that different
sampling procedures can produce different estimates of surname
prevalence, even when the same number of houses are sampled.

I also realized that the number of houses sampled is not necessarily the
same as the number of people sampled. This is particularly important
when individuals within the same household share characteristics such as
their last names.

Checking the random sample against the selected house numbers also
helped me understand why it is important to document the sampling frame
and verify that the available data match the sampling procedure.

The bootstrap analysis helped me understand how we can quantify
uncertainty in an estimate. However, it also showed me that resampling
cannot automatically fix problems with how the original sample was
selected.

Finally, while planning our study for Challenge 10, I learned that
random sampling and random assignment serve different purposes.

Random sampling helps us obtain a sample that is more representative of
the population, while random assignment helps us investigate whether a
treatment causes a change in the outcome.

Thinking about these issues before collecting data should help us design
a more informative experiment.
