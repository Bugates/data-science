Antibiotics
================
(Navya Tiwari)

- [Resubmission Updates](#resubmission-updates)
- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
- [Visualization](#visualization)
  - [**q1** Prototype 5 visuals](#q1-prototype-5-visuals)
  - [**q2** Assess your visuals](#q2-assess-your-visuals)
- [Overall Reflection](#overall-reflection)
- [References](#references)

# Resubmission Updates

**Grader Comment:** Across all the visuals, it is difficult to compare
values against the MIC threshold of 0.1. Try adding some form of visual
guide, such as a horizontal or vertical line, or a color scale with a
midpoint at the threshold.

**Update made:** I added visual guides for the MIC threshold of 0.1
across all five visualizations. For visuals with MIC on an axis, I added
dashed reference lines. For the second visual, I used different text
colors to distinguish MIC values that meet the threshold from those that
do not. This makes it easier to identify which antibiotic and bacteria
combinations meet the threshold described in the assignment.

**Grader Comment:** For q1, the second visual has crowded axis labels
that make it difficult to read the antibiotic names. Additionally,
mapping fill to MIC is not particularly helpful for interpreting the
individual values.

**Update made:** I redesigned the second visualization to display the
actual MIC values within each cell instead of relying on a continuous
fill gradient. I also angled the antibiotic labels and arranged the Gram
stain categories vertically to provide more space. The text color now
indicates whether each MIC value meets the threshold of 0.1.

**Grader Comment:** For q1, the fifth visualization is cluttered because
all individual measurements are displayed on top of the boxplots.
Consider displaying only the outliers.

**Update made:** I removed the jittered points from the fifth
visualization and retained the boxplots with their default outlier
points. This reduces visual clutter while still allowing all
observations to contribute to the distributions. I also added a dashed
reference line at the MIC threshold of 0.1.

**Additional updates:** I expanded my observations for both guiding
questions and included numerical summaries to support the patterns
identified in the visualizations. I added points to Visual 4 to make
measurements that fall exactly on the MIC threshold visible. I also
corrected the bacteria name filters to match the spelling in the dataset
and clarified that similarities in antibiotic susceptibility alone are
not sufficient to establish a taxonomic relationship between bacteria.

**Further updates:** I widened the numeric tile plot and scatterplot,
improved the contrast and spacing of the bacterial labels, and retained
threshold guides and the boxplot based on all 16 bacteria.

*Purpose*: Creating effective data visualizations is an *iterative*
process; very rarely will the first graph you make be the most
effective. The most effective thing you can do to be successful in this
iterative process is to *try multiple graphs* of the same data.

Furthermore, judging the effectiveness of a visual is completely
dependent on *the question you are trying to answer*. A visual that is
totally ineffective for one question may be perfect for answering a
different question.

In this challenge, you will practice *iterating* on data visualization,
and will anchor the *assessment* of your visuals using two different
questions.

*Note*: Please complete your initial visual design **alone**. Work on
both of your graphs alone, and save a version to your repo *before*
coming together with your team. This way you can all bring a diversity
of ideas to the table!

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

``` r
library(tidyverse)
library(ggrepel)

options(scipen = 999)

MIC_THRESHOLD <- 0.1
```

*Background*: The data\[1\] we study in this challenge report the
[*minimum inhibitory
concentration*](https://en.wikipedia.org/wiki/Minimum_inhibitory_concentration)
(MIC) of three drugs for different bacteria. The smaller the MIC for a
given drug and bacteria pair, the lower the concentration required to
inhibit bacterial growth. An MIC value of at most 0.1 is the threshold
used in this challenge.

These data report MIC values for three antibiotics—penicillin,
streptomycin, and neomycin—on 16 bacteria. Bacteria are categorized into
a genus based on a number of biological characteristics.

``` r
filename <- "./data/antibiotics.csv"

df_antibiotics <-
  read_csv(filename) %>%
  rename_with(tolower)
```

    ## Rows: 16 Columns: 5
    ## ── Column specification ────────────────────────────────────────────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr (2): bacteria, gram
    ## dbl (3): penicillin, streptomycin, neomycin
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
if ("bacteria" %in% names(df_antibiotics)) {
  df_antibiotics <-
    df_antibiotics %>%
    rename(name = bacteria)
}

df_antibiotics %>%
  knitr::kable()
```

| name                            | penicillin | streptomycin | neomycin | gram     |
|:--------------------------------|-----------:|-------------:|---------:|:---------|
| Aerobacter aerogenes            |    870.000 |         1.00 |    1.600 | negative |
| Brucella abortus                |      1.000 |         2.00 |    0.020 | negative |
| Bacillus anthracis              |      0.001 |         0.01 |    0.007 | positive |
| Diplococcus pneumonia           |      0.005 |        11.00 |   10.000 | positive |
| Escherichia coli                |    100.000 |         0.40 |    0.100 | negative |
| Klebsiella pneumoniae           |    850.000 |         1.20 |    1.000 | negative |
| Mycobacterium tuberculosis      |    800.000 |         5.00 |    2.000 | negative |
| Proteus vulgaris                |      3.000 |         0.10 |    0.100 | negative |
| Pseudomonas aeruginosa          |    850.000 |         2.00 |    0.400 | negative |
| Salmonella (Eberthella) typhosa |      1.000 |         0.40 |    0.008 | negative |
| Salmonella schottmuelleri       |     10.000 |         0.80 |    0.090 | negative |
| Staphylococcus albus            |      0.007 |         0.10 |    0.001 | positive |
| Staphylococcus aureus           |      0.030 |         0.03 |    0.001 | positive |
| Streptococcus fecalis           |      1.000 |         1.00 |    0.100 | positive |
| Streptococcus hemolyticus       |      0.001 |        14.00 |   10.000 | positive |
| Streptococcus viridans          |      0.005 |        10.00 |   40.000 | positive |

``` r
df_long <-
  df_antibiotics %>%
  pivot_longer(
    cols = c(penicillin, streptomycin, neomycin),
    names_to = "antibiotic",
    values_to = "mic"
  ) %>%
  mutate(
    genus = word(name, 1),
    meets_threshold = if_else(
      mic <= MIC_THRESHOLD,
      "At or below 0.1",
      "Above 0.1"
    )
  )
```

# Visualization

<!-- -------------------------------------------------- -->

### **q1** Prototype 5 visuals

To start, construct **5 qualitatively different visualizations of the
data** `df_antibiotics`. These **cannot** be simple variations on the
same graph; for instance, if two of your visuals could be made identical
by calling `coord_flip()`, then these are *not* qualitatively different.

For all five of the visuals, you must show information on *all 16
bacteria*. For the first two visuals, you must *show all variables*.

*Hint 1*: Try working quickly on this part; come up with a bunch of
ideas, and don’t fixate on any one idea for too long. You will have a
chance to refine later in this challenge.

*Hint 2*: The data `df_antibiotics` are in a *wide* format; it may be
helpful to `pivot_longer()` the data to make certain visuals easier to
construct.

#### Visual 1 (All variables)

In this visual you must show *all three* effectiveness values for *all
16 bacteria*. This means **it must be possible to identify each of the
16 bacteria by name.** You must also show whether or not each bacterium
is Gram positive or negative.

``` r
df_long %>%
  ggplot(
    aes(
      x = mic,
      y = name,
      color = gram
    )
  ) +
  geom_vline(
    xintercept = MIC_THRESHOLD,
    linetype = "dashed",
    color = "gray40"
  ) +
  geom_point(size = 3) +
  facet_wrap(~ antibiotic) +
  scale_x_log10() +
  labs(
    x = "Minimum inhibitory concentration (MIC)",
    y = "Bacteria",
    color = "Gram stain",
    title = "Effectiveness of three antibiotics",
    caption = "Dashed line indicates the MIC threshold of 0.1."
  ) +
  theme_bw()
```

![](c05-antibiotics-assignment_files/figure-gfm/q1.1-1.png)<!-- -->

**Observations:**

- This visualization makes it easy to compare the MIC values of the
  three antibiotics for the same bacterium because the panels share the
  same horizontal scale.

- I added a dashed vertical line at an MIC of 0.1. Points on or to the
  left of this line meet the threshold described in the assignment.

- Penicillin appears to have a particularly large range of MIC values.
  Its effectiveness seems to vary considerably depending on the
  bacterium.

- The color representing Gram stain makes it possible to explore whether
  Gram-positive and Gram-negative bacteria tend to respond differently
  to the antibiotics.

- I used a logarithmic scale because the MIC values span several orders
  of magnitude. On a regular linear scale, many of the smaller MIC
  values would be difficult to distinguish.

#### Visual 2 (All variables)

In this visual you must show *all three* effectiveness values for *all
16 bacteria*. This means **it must be possible to identify each of the
16 bacteria by name.** You must also show whether or not each bacterium
is Gram positive or negative.

Note that your visual must be *qualitatively different* from *all* of
your other visuals.

``` r
df_long %>%
  ggplot(
    aes(
      x = antibiotic,
      y = name
    )
  ) +
  geom_tile(
    fill = "white",
    color = "gray85"
  ) +
  geom_text(
    aes(
      label = mic,
      color = meets_threshold
    ),
    size = 4
  ) +
  facet_grid(
    gram ~ .,
    scales = "free_y",
    space = "free_y"
  ) +
  scale_color_manual(
    values = c(
      "At or below 0.1" = "darkgreen",
      "Above 0.1" = "gray35"
    )
  ) +
  labs(
    x = "Antibiotic",
    y = "Bacteria",
    color = "MIC threshold",
    title = "Antibiotic effectiveness across bacteria"
  ) +
  theme_bw() +
  theme(
    axis.text.x = element_text(
      angle = 45,
      hjust = 1
    ),
    panel.grid = element_blank(),
    legend.position = "bottom"
  )
```

![](c05-antibiotics-assignment_files/figure-gfm/q1.2-1.png)<!-- -->

**Observations:**

- In my original visualization, I used a continuous fill gradient to
  represent the MIC values. This was useful for noticing general
  patterns, but it was difficult to determine the actual value for a
  particular antibiotic and bacterium.

- In this updated visualization, I decided to display the actual MIC
  values within the cells.

- The text color indicates whether each MIC value is at or below 0.1.
  This allows me to identify the combinations that meet the threshold
  without having to estimate values from a continuous color scale.

- Separating the Gram stain categories vertically also gives the
  antibiotic names more space. I angled the antibiotic labels to further
  improve readability.

- Unlike Visual 1, this visualization is particularly useful when I want
  to look up an exact MIC value or compare whether two specific
  antibiotics meet the threshold for a particular bacterium.

#### Visual 3 (Some variables)

In this visual you may show a *subset* of the variables (`penicillin`,
`streptomycin`, `neomycin`, `gram`), but you must still show *all 16
bacteria*.

Note that your visual must be *qualitatively different* from *all* of
your other visuals.

``` r
set.seed(101)

df_antibiotics %>%
  ggplot(
    aes(
      x = penicillin,
      y = streptomycin,
      color = gram
    )
  ) +
  geom_vline(
    xintercept = MIC_THRESHOLD,
    linetype = "dashed",
    color = "gray40"
  ) +
  geom_hline(
    yintercept = MIC_THRESHOLD,
    linetype = "dashed",
    color = "gray40"
  ) +
  geom_point(size = 3) +
  geom_text_repel(
    aes(label = name),
    size = 3.4,
    color = "gray20",
    max.overlaps = Inf,
    box.padding = 0.6,
    point.padding = 0.25,
    min.segment.length = 0,
    show.legend = FALSE
  ) +
  scale_x_log10(expand = expansion(mult = 0.12)) +
  scale_y_log10(expand = expansion(mult = 0.12)) +
  scale_color_manual(values = c(negative = "#B45309", positive = "#176B87")) +
  labs(
    x = "Penicillin MIC",
    y = "Streptomycin MIC",
    color = "Gram stain",
    title = "Penicillin vs Streptomycin",
    caption = "Dashed lines indicate the MIC threshold of 0.1."
  ) +
  theme_bw()
```

![](c05-antibiotics-assignment_files/figure-gfm/q1.3-1.png)<!-- -->

**Observations:**

- This visualization allows me to compare the response of individual
  bacteria to penicillin and streptomycin simultaneously.

- The horizontal and vertical reference lines divide the graph into
  regions based on whether each antibiotic meets the MIC threshold.

- Bacteria with MIC values at or below 0.1 on both axes meet the
  threshold for both antibiotics, while bacteria in the upper right
  region exceed the threshold for both antibiotics.

- Bacteria in the other two regions meet the threshold for one
  antibiotic but not the other.

- Something interesting about this visualization is that bacteria that
  respond similarly to one antibiotic do not necessarily respond
  similarly to the other antibiotic.

- Labeling the individual bacteria makes this visualization useful for
  comparing bacteria from particular genera and identifying bacteria
  with similar antibiotic susceptibility patterns.

#### Visual 4 (Some variables)

In this visual you may show a *subset* of the variables (`penicillin`,
`streptomycin`, `neomycin`, `gram`), but you must still show *all 16
bacteria*.

Note that your visual must be *qualitatively different* from *all* of
your other visuals.

``` r
df_antibiotics %>%
  mutate(
    log_mic_ratio = log10(neomycin / MIC_THRESHOLD)
  ) %>%
  ggplot(
    aes(
      x = reorder(name, log_mic_ratio),
      y = log_mic_ratio,
      fill = gram
    )
  ) +
  geom_col() +
  geom_hline(
    yintercept = 0,
    linetype = "dashed",
    color = "gray40"
  ) +
  geom_point(
    size = 2,
    color = "gray20"
  ) +
  coord_flip() +
  labs(
    x = "Bacteria",
    y = "Log10 of neomycin MIC relative to 0.1",
    fill = "Gram stain",
    title = "Neomycin effectiveness across bacteria",
    caption = "Points mark bar ends. Values at or below zero meet the MIC threshold."
  ) +
  theme_bw()
```

![](c05-antibiotics-assignment_files/figure-gfm/q1.4-1.png)<!-- -->

**Observations:**

- I wanted this visualization to focus specifically on neomycin and make
  it easier to compare its effectiveness across all 16 bacteria.

- Instead of using a logarithmic axis for the original MIC values, I
  calculated the logarithm of each MIC value divided by the threshold of
  0.1.

- This means that the dashed reference line at zero corresponds to an
  MIC of exactly 0.1.

- Negative values indicate MIC values below 0.1, while positive values
  indicate MIC values above 0.1. A value of zero also meets the
  threshold.

- I ordered the bacteria based on their MIC values to make the
  differences easier to compare.

- I also added points at the ends of the bars. This makes bacteria with
  an MIC of exactly 0.1 visible even though their transformed bars have
  a length of zero.

- For example, Escherichia coli, Proteus vulgaris, and Streptococcus
  fecalis all have a neomycin MIC of exactly 0.1. Without the points,
  these measurements would be more difficult to identify.

- Although this visualization only focuses on one antibiotic, it
  provides a more direct comparison of neomycin effectiveness relative
  to the threshold than the other visualizations.

#### Visual 5 (Some variables)

In this visual you may show a *subset* of the variables (`penicillin`,
`streptomycin`, `neomycin`, `gram`), but you must still show *all 16
bacteria*.

Note that your visual must be *qualitatively different* from *all* of
your other visuals.

``` r
df_long %>%
  ggplot(
    aes(
      x = antibiotic,
      y = mic,
      fill = gram
    )
  ) +
  geom_hline(
    yintercept = MIC_THRESHOLD,
    linetype = "dashed",
    color = "gray40"
  ) +
  geom_boxplot(
    outlier.shape = 16,
    outlier.size = 2
  ) +
  scale_y_log10() +
  labs(
    x = "Antibiotic",
    y = "Minimum inhibitory concentration (MIC)",
    fill = "Gram stain",
    title = "Distribution of antibiotic effectiveness",
    caption = "Dashed line indicates the MIC threshold of 0.1."
  ) +
  theme_bw() +
  theme(
    axis.text.x = element_text(
      angle = 45,
      hjust = 1
    )
  )
```

![](c05-antibiotics-assignment_files/figure-gfm/q1.5-1.png)<!-- -->

**Observations:**

- This visualization focuses on the distribution of MIC values rather
  than the individual names of the bacteria.

- In my original version, I included all individual measurements using
  jittered points. However, these points overlapped with the boxplots
  and made the overall distributions more difficult to interpret.

- Removing the jittered points makes it easier to compare the medians,
  interquartile ranges, and outliers across the different antibiotics
  and Gram stain categories.

- All 16 bacteria still contribute to the distributions, but only
  observations identified as outliers by the boxplots are displayed as
  individual points.

- The logarithmic scale allows me to compare MIC values that span
  several orders of magnitude. The boxplot summaries and outlier
  identification are based on this transformed scale.

- The dashed horizontal line helps me understand where each distribution
  falls relative to the MIC threshold.

- One limitation of this visualization is that I cannot identify
  individual bacteria from the boxplots alone. It is more useful for
  understanding differences between groups than differences between
  specific bacteria.

### **q2** Assess your visuals

There are **two questions** below; use your five visuals to help answer
both Guiding Questions. Note that you must also identify which of your
five visuals were most helpful in answering the questions.

*Hint 1*: It’s possible that *none* of your visuals is effective in
answering the questions below. You may need to revise one or more of
your visuals to answer the questions below!

*Hint 2*: It’s **highly unlikely** that the same visual is the most
effective at helping answer both guiding questions. **Use this as an
opportunity to think about why this is.**

#### Guiding Question 1

> How do the three antibiotics vary in their effectiveness against
> bacteria of different genera and Gram stain?

**Supporting analysis:**

I wanted to better understand the patterns I noticed in the
visualizations, so I calculated the median MIC for each antibiotic and
Gram stain category.

I also calculated how many bacteria in each category had MIC values at
or below the threshold of 0.1.

``` r
df_gram_summary <-
  df_long %>%
  group_by(gram, antibiotic) %>%
  summarize(
    n = n(),
    median_mic = median(mic),
    minimum_mic = min(mic),
    maximum_mic = max(mic),
    n_meeting_threshold = sum(mic <= MIC_THRESHOLD),
    proportion_meeting_threshold =
      mean(mic <= MIC_THRESHOLD),
    .groups = "drop"
  )

df_gram_summary %>%
  mutate(
    percentage_meeting_threshold =
      round(100 * proportion_meeting_threshold, 1)
  ) %>%
  select(
    gram,
    antibiotic,
    n,
    median_mic,
    minimum_mic,
    maximum_mic,
    n_meeting_threshold,
    percentage_meeting_threshold
  ) %>%
  knitr::kable()
```

| gram | antibiotic | n | median_mic | minimum_mic | maximum_mic | n_meeting_threshold | percentage_meeting_threshold |
|:---|:---|---:|---:|---:|---:|---:|---:|
| negative | neomycin | 9 | 0.100 | 0.008 | 2 | 5 | 55.6 |
| negative | penicillin | 9 | 100.000 | 1.000 | 870 | 0 | 0.0 |
| negative | streptomycin | 9 | 1.000 | 0.100 | 5 | 1 | 11.1 |
| positive | neomycin | 7 | 0.100 | 0.001 | 40 | 4 | 57.1 |
| positive | penicillin | 7 | 0.005 | 0.001 | 1 | 6 | 85.7 |
| positive | streptomycin | 7 | 1.000 | 0.010 | 14 | 3 | 42.9 |

I also grouped the bacteria by their genera to explore whether bacteria
belonging to the same genus respond similarly to the antibiotics.

The genus names in this analysis are based on the historical bacteria
names provided in the dataset.

``` r
df_long %>%
  group_by(genus, antibiotic) %>%
  summarize(
    n = n(),
    median_mic = median(mic),
    minimum_mic = min(mic),
    maximum_mic = max(mic),
    n_meeting_threshold = sum(mic <= MIC_THRESHOLD),
    .groups = "drop"
  ) %>%
  knitr::kable()
```

| genus | antibiotic | n | median_mic | minimum_mic | maximum_mic | n_meeting_threshold |
|:---|:---|---:|---:|---:|---:|---:|
| Aerobacter | neomycin | 1 | 1.6000 | 1.600 | 1.600 | 0 |
| Aerobacter | penicillin | 1 | 870.0000 | 870.000 | 870.000 | 0 |
| Aerobacter | streptomycin | 1 | 1.0000 | 1.000 | 1.000 | 0 |
| Bacillus | neomycin | 1 | 0.0070 | 0.007 | 0.007 | 1 |
| Bacillus | penicillin | 1 | 0.0010 | 0.001 | 0.001 | 1 |
| Bacillus | streptomycin | 1 | 0.0100 | 0.010 | 0.010 | 1 |
| Brucella | neomycin | 1 | 0.0200 | 0.020 | 0.020 | 1 |
| Brucella | penicillin | 1 | 1.0000 | 1.000 | 1.000 | 0 |
| Brucella | streptomycin | 1 | 2.0000 | 2.000 | 2.000 | 0 |
| Diplococcus | neomycin | 1 | 10.0000 | 10.000 | 10.000 | 0 |
| Diplococcus | penicillin | 1 | 0.0050 | 0.005 | 0.005 | 1 |
| Diplococcus | streptomycin | 1 | 11.0000 | 11.000 | 11.000 | 0 |
| Escherichia | neomycin | 1 | 0.1000 | 0.100 | 0.100 | 1 |
| Escherichia | penicillin | 1 | 100.0000 | 100.000 | 100.000 | 0 |
| Escherichia | streptomycin | 1 | 0.4000 | 0.400 | 0.400 | 0 |
| Klebsiella | neomycin | 1 | 1.0000 | 1.000 | 1.000 | 0 |
| Klebsiella | penicillin | 1 | 850.0000 | 850.000 | 850.000 | 0 |
| Klebsiella | streptomycin | 1 | 1.2000 | 1.200 | 1.200 | 0 |
| Mycobacterium | neomycin | 1 | 2.0000 | 2.000 | 2.000 | 0 |
| Mycobacterium | penicillin | 1 | 800.0000 | 800.000 | 800.000 | 0 |
| Mycobacterium | streptomycin | 1 | 5.0000 | 5.000 | 5.000 | 0 |
| Proteus | neomycin | 1 | 0.1000 | 0.100 | 0.100 | 1 |
| Proteus | penicillin | 1 | 3.0000 | 3.000 | 3.000 | 0 |
| Proteus | streptomycin | 1 | 0.1000 | 0.100 | 0.100 | 1 |
| Pseudomonas | neomycin | 1 | 0.4000 | 0.400 | 0.400 | 0 |
| Pseudomonas | penicillin | 1 | 850.0000 | 850.000 | 850.000 | 0 |
| Pseudomonas | streptomycin | 1 | 2.0000 | 2.000 | 2.000 | 0 |
| Salmonella | neomycin | 2 | 0.0490 | 0.008 | 0.090 | 2 |
| Salmonella | penicillin | 2 | 5.5000 | 1.000 | 10.000 | 0 |
| Salmonella | streptomycin | 2 | 0.6000 | 0.400 | 0.800 | 0 |
| Staphylococcus | neomycin | 2 | 0.0010 | 0.001 | 0.001 | 2 |
| Staphylococcus | penicillin | 2 | 0.0185 | 0.007 | 0.030 | 2 |
| Staphylococcus | streptomycin | 2 | 0.0650 | 0.030 | 0.100 | 2 |
| Streptococcus | neomycin | 3 | 10.0000 | 0.100 | 40.000 | 1 |
| Streptococcus | penicillin | 3 | 0.0050 | 0.001 | 1.000 | 2 |
| Streptococcus | streptomycin | 3 | 10.0000 | 1.000 | 14.000 | 0 |

**Observations:**

**What is your response to the question above?**

- The three antibiotics vary considerably in their effectiveness
  depending on the bacteria being studied.

- Penicillin generally has lower MIC values for Gram-positive bacteria
  than for Gram-negative bacteria.

- The median MIC for penicillin is 0.005 among Gram-positive bacteria
  and 100 among Gram-negative bacteria. This is a considerable
  difference between the two groups.

- Looking at the threshold of 0.1, I noticed that 6 out of 7
  Gram-positive bacteria met the threshold for penicillin, compared with
  none of the 9 Gram-negative bacteria.

- This means that approximately 85.7% of the Gram-positive bacteria in
  this dataset met the penicillin threshold, compared with 0% of the
  Gram-negative bacteria.

- Streptomycin shows a different pattern. Approximately 42.9% of
  Gram-positive bacteria met the threshold, compared with 11.1% of
  Gram-negative bacteria. However, both groups had the same median MIC
  of 1.

- Neomycin shows a much smaller difference between the Gram stain
  categories. Approximately 57.1% of Gram-positive bacteria and 55.6% of
  Gram-negative bacteria met the threshold.

- Both Gram stain groups also have the same median neomycin MIC of 0.1.
  This suggests that the relationship between Gram stain and
  susceptibility depends on which antibiotic we are looking at.

- Streptomycin and neomycin can also have lower MIC values for bacteria
  that have relatively high penicillin MIC values.

- For example, Proteus vulgaris has a penicillin MIC of 3, but its
  streptomycin and neomycin MIC values are both 0.1. Therefore, it meets
  the threshold for the latter two antibiotics but not for penicillin.

- Looking at the median MIC values helps me compare the typical response
  within each group. However, the median alone does not tell me how many
  bacteria actually meet the threshold of 0.1.

- This is why I also calculated the proportion of bacteria within each
  group whose MIC values are at or below the threshold.

- Looking at the different genera, I noticed that both Salmonella
  entries meet the threshold for neomycin but not for penicillin or
  streptomycin.

- Both Staphylococcus entries meet the threshold for all three
  antibiotics.

- The Streptococcus entries show more variation. Two of the three
  bacteria meet the threshold for penicillin, none meet the threshold
  for streptomycin, and one meets the threshold for neomycin.

- This suggests that bacteria belonging to the same genus do not
  necessarily have identical susceptibility patterns across all
  antibiotics.

- Overall, genus and Gram stain are useful characteristics for
  identifying patterns, but neither characteristic alone is sufficient
  to determine the effectiveness of an antibiotic for every bacterium.

- I would also be careful about generalizing these results to all
  bacteria within each genus or Gram stain category because the dataset
  contains only 16 bacteria.

- Some genera are represented by only one bacterium. Therefore, their
  median MIC values describe that particular bacterium rather than
  providing a reliable estimate for the entire genus.

- To better understand whether these patterns apply more broadly, I
  would want MIC measurements from multiple bacterial species and
  strains within each genus, collected under comparable experimental
  conditions.

- Meeting the threshold used in this assignment also does not establish
  that an antibiotic would be clinically appropriate for treating a
  particular infection. Other factors would need to be considered.

**Which of your visuals above (1 through 5) is most effective at helping
to answer this question?**

- Visual 1.

**Why?**

- I think Visual 1 is the most useful for answering this question
  because it allows me to compare all three antibiotics side by side
  while still identifying the individual bacteria and their Gram stains.

- Using the same MIC scale across the three panels makes it easier to
  compare the effectiveness of different antibiotics for the same
  bacterium.

- The reference line at 0.1 also allows me to identify which
  measurements meet the threshold without having to estimate it from the
  axis.

- Visual 5 is useful for understanding the overall distributions across
  Gram stain categories, but it does not allow me to identify the
  individual bacteria or their genera.

- Visual 2 is more useful when I want to look up an exact MIC value.
  However, I find it easier to recognize broader patterns and
  differences in magnitude using Visual 1.

#### Guiding Question 2

In 1974 *Diplococcus pneumoniae* was renamed *Streptococcus pneumoniae*,
and in 1984 *Streptococcus fecalis* was renamed *Enterococcus fecalis*
\[2\].

> Why was *Diplococcus pneumoniae* renamed *Streptococcus pneumoniae*?

**Supporting analysis:**

I wanted to compare the MIC values of *Diplococcus pneumoniae* with the
bacteria that are labeled as belonging to the genus *Streptococcus* in
this dataset.

The dataset spells *Diplococcus pneumoniae* as `Diplococcus pneumonia`,
so I filtered based on the genus names to make sure that this bacterium
was included in the comparison.

``` r
df_antibiotics %>%
  filter(
    str_detect(
      name,
      regex(
        "^Diplococcus|^Streptococcus",
        ignore_case = TRUE
      )
    )
  ) %>%
  select(
    name,
    gram,
    penicillin,
    streptomycin,
    neomycin
  ) %>%
  knitr::kable()
```

| name                      | gram     | penicillin | streptomycin | neomycin |
|:--------------------------|:---------|-----------:|-------------:|---------:|
| Diplococcus pneumonia     | positive |      0.005 |           11 |     10.0 |
| Streptococcus fecalis     | positive |      1.000 |            1 |      0.1 |
| Streptococcus hemolyticus | positive |      0.001 |           14 |     10.0 |
| Streptococcus viridans    | positive |      0.005 |           10 |     40.0 |

I also wanted to see which of the antibiotics meet the MIC threshold for
each of these bacteria.

``` r
df_long %>%
  filter(
    str_detect(
      name,
      regex(
        "^Diplococcus|^Streptococcus",
        ignore_case = TRUE
      )
    )
  ) %>%
  select(
    name,
    antibiotic,
    mic,
    meets_threshold
  ) %>%
  knitr::kable()
```

| name                      | antibiotic   |    mic | meets_threshold |
|:--------------------------|:-------------|-------:|:----------------|
| Diplococcus pneumonia     | penicillin   |  0.005 | At or below 0.1 |
| Diplococcus pneumonia     | streptomycin | 11.000 | Above 0.1       |
| Diplococcus pneumonia     | neomycin     | 10.000 | Above 0.1       |
| Streptococcus fecalis     | penicillin   |  1.000 | Above 0.1       |
| Streptococcus fecalis     | streptomycin |  1.000 | Above 0.1       |
| Streptococcus fecalis     | neomycin     |  0.100 | At or below 0.1 |
| Streptococcus hemolyticus | penicillin   |  0.001 | At or below 0.1 |
| Streptococcus hemolyticus | streptomycin | 14.000 | Above 0.1       |
| Streptococcus hemolyticus | neomycin     | 10.000 | Above 0.1       |
| Streptococcus viridans    | penicillin   |  0.005 | At or below 0.1 |
| Streptococcus viridans    | streptomycin | 10.000 | Above 0.1       |
| Streptococcus viridans    | neomycin     | 40.000 | Above 0.1       |

**Observations:**

**What is your response to the question above?**

- Looking at the visualizations, *Diplococcus pneumoniae* appears to
  have similar MIC values to some of the bacteria labeled as
  *Streptococcus*, particularly for penicillin and streptomycin.

- Looking at the actual values, *Diplococcus pneumoniae* and
  *Streptococcus viridans* have identical penicillin MIC values of
  0.005.

- They also have very similar streptomycin MIC values of 11 and 10,
  respectively.

- *Diplococcus pneumoniae* also has the same neomycin MIC value of 10 as
  *Streptococcus hemolyticus*.

- These three bacteria all meet the threshold of 0.1 for penicillin but
  exceed the threshold for both streptomycin and neomycin.

- These bacteria also share the characteristic of being Gram-positive.

- In comparison, *Streptococcus fecalis* shows a different
  susceptibility pattern. It has a penicillin MIC of 1, a streptomycin
  MIC of 1, and a neomycin MIC of 0.1.

- This means that *Streptococcus fecalis* only meets the threshold for
  neomycin, while the other three bacteria only meet the threshold for
  penicillin.

- I found this particularly interesting given that *Streptococcus
  fecalis* was also subsequently reclassified into another genus, as
  mentioned in the question.

- However, I would be careful about interpreting these differences as
  evidence that antibiotic susceptibility was responsible for either
  historical name change.

- The similarities in their antibiotic susceptibility patterns are
  interesting because they suggest that *Diplococcus pneumoniae* shares
  some characteristics with bacteria in the genus *Streptococcus*.

- However, these similarities are not consistent across every bacterium
  and every antibiotic. The numerical comparison makes it possible to
  identify both similarities and differences.

- Antibiotic susceptibility is only one characteristic of a bacterium.
  Unrelated bacteria can have similar MIC values, while closely related
  bacteria can have different MIC values.

- The data therefore provide some evidence of similar biological
  characteristics, but they do not establish the evolutionary
  relationships between the bacteria or explain the historical decision
  to rename the species.

- To determine why the bacterium was actually renamed, I would want to
  look at the original taxonomic publications describing the
  reclassification.

- I would also want information about similarities in their cellular
  structure, biochemical characteristics, and genetic relationships.

**Which of your visuals above (1 through 5) is most effective at helping
to answer this question?**

- Visual 3.

**Why?**

- Visual 3 allows me to compare the bacteria based on both their
  penicillin and streptomycin MIC values simultaneously.

- Since the individual bacteria are labeled, I can identify *Diplococcus
  pneumoniae* and compare its position with bacteria belonging to the
  genus *Streptococcus*.

- Bacteria that appear close together have similar MIC values for the
  two antibiotics represented in this visualization, particularly when
  considering their relative differences on the logarithmic axes.

- The Gram stain color also helps me identify another biological
  characteristic that these bacteria share.

- The horizontal and vertical threshold lines make it possible to
  compare whether the bacteria meet the same antibiotic susceptibility
  thresholds.

- One limitation is that this visualization only includes two
  antibiotics. Similarity in this plot does not necessarily mean that
  the bacteria have similar MIC values for neomycin.

- Therefore, I used the supporting table and Visual 1 to consider the
  response to the third antibiotic as well.

- Unlike Guiding Question 1, which is more focused on broad patterns
  across antibiotics and bacterial groups, this question requires
  comparing specific bacteria based on multiple characteristics.

- I found the scatter plot more useful for this purpose because it makes
  similarities between individual bacteria easier to recognize.

# Overall Reflection

This challenge helped me understand that the effectiveness of a
visualization depends on the question I am trying to answer.

The faceted dot plot was useful for comparing the three antibiotics
across all bacteria. The numerical tile visualization was more useful
for looking up exact values and identifying which combinations met the
MIC threshold.

The scatter plot helped me identify similarities between individual
bacteria, while the bar chart allowed me to focus on the effectiveness
of one antibiotic relative to the threshold. The boxplots helped me
compare the overall distributions across different Gram stain
categories.

Adding the MIC threshold to all five visualizations also made me realize
that showing the data alone is not always sufficient. Providing a
meaningful reference value can make a visualization much more useful for
answering a particular question.

I also found that using numerical summaries alongside the visualizations
helped me understand the patterns more clearly. For example, comparing
the percentages of bacteria that met the threshold showed that Gram
stain was much more strongly associated with penicillin susceptibility
than with neomycin susceptibility in this dataset.

Finally, I found that different visualizations can suggest patterns that
are worth investigating, but those patterns do not necessarily provide
enough evidence to establish a biological or causal explanation.

# References

<!-- -------------------------------------------------- -->

\[1\] Neomycin in skin infections: A new topical antibiotic with wide
antibacterial range and rarely sensitizing. Scope. 1951;3(5):4-7.

\[2\] Wainer and Lysen, “That’s Funny…” *American Scientist* (2009)
[link](https://www.americanscientist.org/article/thats-funny)
