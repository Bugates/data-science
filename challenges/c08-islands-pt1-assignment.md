The Islands, Part 1: Design
================
Navya Tiwari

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
  - [**q9** Discover possible
    measurements](#q9-discover-possible-measurements)
  - [**q10** Planning a study
    (TEAMWORK)](#q10-planning-a-study-teamwork)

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
```

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ## ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ## ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ## ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ## ✔ purrr     1.2.2     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(rsample)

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

**Observations**:

- What is the total number of homes in Helvig?
  - 626
- What is the number of unoccupied homes? (*Hint*: This is not given
  anywhere. You will have to count them!)
  - I manually counted all the houses and maybe this was me being not as
    vigilant, but I counted 0 unoccupied homes
- What percent of homes are *occupied*?
  - 100 percent of the homes are occupied.
- Are there any sources of *real* uncertainty in the percent occupied
  you calculated?
  - Yes, people could move out right after I checked the occupancy of
    each home. Or a sole resident may pass away.
- Are there any sources of *erroneous* uncertainty in the percent
  occupied you calculated?
  - I might have missed empty houses or double counted non empty houses
    making my percentage less accurate.

Zach looked at the first 25 homes in Helvig and recorded the `age` and
`name` of every person in those homes. These people are provided in
`helvig-seq.csv`.

``` r
## NOTE: Do not edit this
df_sample_seq <- read_csv("./data/helvig-seq.csv")
```

    ## Rows: 63 Columns: 3
    ## ── Column specification ────────────────────────────────────────────────────────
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
df_sample_seq <- read_csv("./data/helvig-seq.csv")
```

    ## Rows: 63 Columns: 3
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr (1): name
    ## dbl (2): house, age
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
df_q3 <-
  df_sample_seq %>%
  mutate(last = str_extract(name, "\\w+$")) %>%
  count(last, name = "n") %>%
  mutate(p = n / sum(n)) %>%
  arrange(desc(p))

df_q3
```

    ## # A tibble: 28 × 3
    ##    last         n      p
    ##    <chr>    <int>  <dbl>
    ##  1 Sorensen     8 0.127 
    ##  2 Lund         6 0.0952
    ##  3 Solberg      5 0.0794
    ##  4 Eklund       4 0.0635
    ##  5 Blomgren     3 0.0476
    ##  6 Carlsen      3 0.0476
    ##  7 Jansen       3 0.0476
    ##  8 Morris       3 0.0476
    ##  9 Banerjee     2 0.0317
    ## 10 Chunduri     2 0.0317
    ## # ℹ 18 more rows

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

*Observations*

- What last name is most prevalent in `df_sample_seq`?
  - Sorensen! This shows up eight times!
- Is this sample representative of *all* houses in Helvig? Why or why
  not?
  - o, because we only sampled the first 20 houses and people with same
    names may or may not live closer to each other

In the exercises, we talked about the importance of random sampling. In
the previous challenge, we were able to *simulate* a random sample by
running a few lines of code. But in the real world, we have to work
harder to gather a random sample. We’ll do this in two stages: *plan*
then *collect*.

### **q4** Plan a random sample

Complete the code below to draw a sample of size `n=25`. Replace
`n_houses` with the (current) total number in Helvig.

``` r
# Sample parameters
n_houses <- 626
n_sample <- 25

# Reproducible random selection
set.seed(101)

# Select 25 unique houses
df_numbers_random <-
  tibble(
    house = sample(
      1:n_houses,
      n_sample,
      replace = FALSE
    )
  ) %>%
  arrange(house)

# Display selected houses
df_numbers_random %>%
  pull(house)
```

    ##  [1]  14  95  97 117 131 204 209 240 244 246 315 316 351 352 355 430 442 454 474
    ## [20] 483 504 521 557 571 625

Use the following code to check your results.

``` r
## NOTE: No need to change this
assertthat::assert_that(
  all(dim(df_numbers_random) == c(25, 1))
)
```

    ## [1] TRUE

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

    ## Rows: 67 Columns: 3
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr (1): name
    ## dbl (2): house, age
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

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

*Observations*

- Which sample—sequential or random—is more *representative* of all
  homes Helvig? Why?
  - random sample
  - I think the random sample is more representative because every house
    in Helvig has an equal chance of being selected. The sequential
    sample only looks at the first 25 houses, which might be close to
    each other or have people from the same families. This could make
    certain last names appear more common than they actually are. Random
    sampling helps reduce this bias and gives us a better picture of the
    town overall.

### **q6** Find common names: Random sample

``` r
df_sample_random <- read_csv(filename_random)
```

    ## Rows: 67 Columns: 3
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr (1): name
    ## dbl (2): house, age
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
df_sample_random
```

    ## # A tibble: 67 × 3
    ##    house   age name             
    ##    <dbl> <dbl> <chr>            
    ##  1    14    34 Kazuya McCarthy  
    ##  2    95    32 David Carlsen    
    ##  3    95    26 Viktoria Blomgren
    ##  4    95     3 Anund Blomgren   
    ##  5    95     2 Kelda Blomgren   
    ##  6    97    24 Gana Varma       
    ##  7    97    24 Halden Carlsen   
    ##  8    97     5 Anushka Varma    
    ##  9    97     3 Mishka Varma     
    ## 10   117    42 Hiro Edwards     
    ## # ℹ 57 more rows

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

    ## # A tibble: 28 × 3
    ##    last         n      p
    ##    <chr>    <int>  <dbl>
    ##  1 Sato         9 0.134 
    ##  2 Collins      6 0.0896
    ##  3 Jensen       5 0.0746
    ##  4 Blomgren     4 0.0597
    ##  5 Wilson       4 0.0597
    ##  6 Carlsen      3 0.0448
    ##  7 Edwards      3 0.0448
    ##  8 Hall         3 0.0448
    ##  9 Kimura       3 0.0448
    ## 10 Varma        3 0.0448
    ## # ℹ 18 more rows

*Observations*

- Did you find any highly prevalent names using `df_sample_random` that
  you *didn’t* find in q3 (using `df_sample_seq`)? Write them here.
  - Yes! Collins appeared 6 times, Jensen appeared 5 times, and Wilson
    appeared 4 times in the random sample, but none of these names
    appeared in the sequential sample. Sato also appeared much more
    frequently in the random sample, with 9 occurrences compared to just
    1 in the sequential sample.
- Is there any reason that people with the same last name might tend to
  *live near each other*?
  - Yes, people with the same last name might be related and live in the
    same household or close to their family members. This could explain
    why certain names appear more often in specific areas. It also shows
    why sampling houses that are close together might not give us a very
    representative picture of the entire town.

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
    tibble(name = c("James")) %>% name_prevalence(., last = "James") %>% names(),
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
  name_prevalence(df_sample_random, last = last_most) %>% pull(estimate) ==
    mean(str_detect(df_sample_random$name, last_most), na.rm = TRUE),
  msg = "Your code computed the wrong value"
)
```

    ## [1] TRUE

``` r
print("Nice!")
```

    ## [1] "Nice!"

### **q8** Construct a bootstrap confidence interval

Choose a prevalent name that you found in q6. Use bootstrap resampling
with your helper function to construct a confidence interval for the
prevalence of that name. Answer the questions below.

*Hint*: We learned how to do resampling-based inference in `e-stat09`.

``` r
# TASK: Complete the code below to compute a bootstrap-based confidence interval
# bootstrap confidence interval for Sato
set.seed(101)

df_interval_bootstrap <-
  df_sample_random %>%
  bootstraps(times = 1000) %>%
  mutate(
    estimate = map(
      splits,
      function(split_df) {
        name_prevalence(
          analysis(split_df),
          last = "Sato"
        )
      }
    )
  ) %>%
  int_pctl(estimate)

df_interval_bootstrap
```

    ## # A tibble: 1 × 6
    ##   term       .lower .estimate .upper .alpha .method   
    ##   <chr>       <dbl>     <dbl>  <dbl>  <dbl> <chr>     
    ## 1 prevalence 0.0597     0.135  0.224   0.05 percentile

**Observations**:

- What is highest possible prevalence for your chosen name, based on the
  confidence interval you constructed?
  - I chose Sato, and the upper bound of my 95% confidence interval was
    about 22.39%. This suggests that the prevalence of Sato in Helvig
    could be as high as 22.39% within our estimated interval.
- Note that we used the *random* sample with the bootstrap procedure in
  this task. Could we use the bootstrap to make a confidence interval
  using the sequential sample (`df_sample_seq`) that would be
  representative of all of Helvig? Why or why not?
  - No, because the sequential sample only includes the first 25 houses
    in Helvig. People living near each other might be related or share
    the same last name, so certain names could appear more frequently in
    this sample. Bootstrapping wouldn’t fix this sampling bias because
    it only resamples the data we already collected. A random sample
    would be more representative of the entire town.

### **q9** Discover possible measurements

Click on a single islander (you can do this from one of the houses), and
take a look at what info they can provide. Write down three pieces of
info that you’re particularly interested in; this will inform your
quantity of interest for the final task.

*Hint*: The videos from the [Visitor
Center](https://islands.smp.uq.edu.au/visitors.php) will be especially
helpful for getting some ideas.

1.  Heart rate: I’m interested in seeing how heart rate varies across
    different Islanders and whether age affects it.

2.  Blood pressure: I’d like to see whether older Islanders tend to have
    higher blood pressure than younger Islanders.

3.  Age: I’m interested in looking at how age relates to different
    physiological measurements, especially heart rate and blood
    pressure.

### **q10** Planning a study (TEAMWORK)

Challenge 10 will be a team assignment where you plan and execute a
statistical study using The Islands. You should meet with your learning
team for Challenge 10 to complete the steps below—though everyone is
responsible for including the plan in their individual Challenge 08
submission.

#### Population

- Bjurholm

#### Quantity of interest

- how much does performance improve on arm curl test if offered monetary
  incentive

<!-- -->

- We take number of arm curls before (x number of times to get an
  accurate measure) then give monetary incentive and make them do x
  number of curls

#### Observation or experiment?

The Islands allows you to ask islanders to complete tasks. If you just
take measurements on your participants, then it’s an *observational
study*. But if you also introduce something that’s meant to change the
outcome of a measurement (e.g., drinking coffee before taking a test),
that’s called an *experimental study*. You need to decide whether your
study is observational or experimental.

- Experimental

#### Question / Hypothesis

- What effect does monetary gain have on the output produced by an
  islander
  - This could be an observational question, like “How are X and Y
    related in the population?”
  - This could be an experimental question, like “What effect does X
    have on Y in the population?”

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
  group will not. Both groups will then complete the arm curl test two
  more times. We will compare their results with their earlier
  performance to see whether offering money made a difference.

- **How will you ensure the data is representative of your chosen
  population?**

  We will randomly select people from across Bjurholm instead of
  choosing participants from just a few houses. This way, every eligible
  adult has an equal chance of being selected. We hope this will give us
  a better representation of the adult population rather than only
  looking at people from one part of the town.

- **How will you ensure any effects you observe are due to the treatment
  and not other factors?**

  We will try to keep everything the same for both groups except for the
  monetary incentive. Everyone will complete the same test, with the
  same instructions, number of trials, and rest periods.

  We will also measure everyone’s performance before introducing the
  incentive, since some people might naturally be better at arm curls
  than others. People might also improve simply because they have
  already practiced the test, or they might get tired after repeating
  it. By comparing how much each group improves, we can get a better
  idea of whether the money actually made a difference.

- **How will you choose your sample size?**

  We decided to have 60 participants in total, with 30 people in each
  group. We think this is a reasonable number because it gives us enough
  people to compare the two groups without making data collection too
  difficult for our team.

  Since each person will complete the test four times, we will have 240
  measurements altogether. A larger sample could give us more precise
  results, but we think 60 participants is a good starting point
  considering the time we have available.
