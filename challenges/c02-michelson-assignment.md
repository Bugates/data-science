Michelson Speed-of-light Measurements
================
(Navya Tiwari)

- [Resubmission Updates](#resubmission-updates)
- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
    - [**q1** Re-create the following table (from Michelson (1880),
      pg. 139) using `df_michelson` and `dplyr`. Note that your values
      *will not* match those of Michelson *exactly*; why might this
      be?](#q1-re-create-the-following-table-from-michelson-1880-pg-139-using-df_michelson-and-dplyr-note-that-your-values-will-not-match-those-of-michelson-exactly-why-might-this-be)
    - [**q2** Create a new variable `VelocityVacuum` with the $+92$ km/s
      adjustment to `Velocity`. Assign this new dataframe to
      `df_q2`.](#q2-create-a-new-variable-velocityvacuum-with-the-92-kms-adjustment-to-velocity-assign-this-new-dataframe-to-df_q2)
    - [**q3** Compare Michelson’s speed of light estimate against the
      modern speed of light value. Is Michelson’s estimate of the error
      (his uncertainty) greater or less than the true
      error?](#q3-compare-michelsons-speed-of-light-estimate-against-the-modern-speed-of-light-value-is-michelsons-estimate-of-the-error-his-uncertainty-greater-or-less-than-the-true-error)
    - [**q4** Inspect the following plot with the `Real` Michelson data
      and `Simulated` data from a probability model. Document the
      similarities and differences between the data under *observe*
      below.](#q4-inspect-the-following-plot-with-the-real-michelson-data-and-simulated-data-from-a-probability-model-document-the-similarities-and-differences-between-the-data-under-observe-below)
    - [**q5** You have access to a few other variables. Construct at
      least three visualizations of `VelocityVacuum` against these other
      factors. Are there other patterns in the data that might help
      explain the difference between Michelson’s estimate and
      `LIGHTSPEED_VACUUM`?](#q5-you-have-access-to-a-few-other-variables-construct-at-least-three-visualizations-of-velocityvacuum-against-these-other-factors-are-there-other-patterns-in-the-data-that-might-help-explain-the-difference-between-michelsons-estimate-and-lightspeed_vacuum)
  - [Bibliography](#bibliography)

# Resubmission Updates

**Grader Comment:** In q4, the observations about the real and simulated
data may have been switched. Please also clarify what is meant by
clustering using more specific statistical terminology, such as range or
standard deviation.

**Update made:** I revisited the comparison between the real and
simulated data and added numerical summaries of their means, ranges, and
standard deviations. I also calculated the standard deviation of the
daily means and the average standard deviation of measurements within
individual days. This helped me distinguish between variation within
days and variation across days rather than relying only on my visual
interpretation of the plots.

**Grader Comment:** In q5, the relationship between temperature and
measured velocity is noisy and appears to be very weak. Please qualify
your observations and consider whether the observed relationship would
be reproducible.

**Update made:** I revised my observations to acknowledge the
considerable variation in velocity across temperatures. I also added a
fitted trend line and calculated the correlation between temperature and
measured velocity to support my interpretation. I clarified that the
relationship observed in this dataset may not be reproduced in another
set of measurements and that it does not establish a causal relationship
between temperature and measurement error.

**Grader Comment:** In q5, explicitly answer whether the patterns
observed in the visualizations help explain the difference between
Michelson’s estimate and the modern speed of light.

**Update made:** I added a conclusion that directly answers this
question using all three visualizations. I discussed temperature, image
distinctness, and date as possible factors associated with the
measurements, while explaining why the available evidence is not
sufficient to establish the cause of Michelson’s measurement error. I
also added numerical comparisons against the modern speed of light to
support my conclusion.

**Additional updates:** I replaced vague descriptions of variation with
more specific statistical terminology and clarified the limitations of
the analysis. I retained the distinction between error and uncertainty
in q3.

**Further updates:** I added 1,000 normal simulations using the observed
date structure to compare variation in daily means.

*Purpose*: When studying physical problems, there is an important
distinction between *error* and *uncertainty*. The primary purpose of
this challenge is to dip our toes into these factors by analyzing a real
dataset.

*Reading*: [Experimental Determination of the Velocity of
Light](https://play.google.com/books/reader?id=343nAAAAMAAJ&hl=en&pg=GBS.PA115)
(Optional)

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
library(googlesheets4)

url <- "https://docs.google.com/spreadsheets/d/1av_SXn4j0-4Rk0mQFik3LLr-uf0YdA06i3ugE6n-Zdo/edit?usp=sharing"

LIGHTSPEED_VACUUM <- 299792.458
LIGHTSPEED_MICHELSON <- 299944.00
LIGHTSPEED_PM <- 51
```

*Background*: In 1879 Albert Michelson led an experimental campaign to
measure the speed of light. His approach was a development upon the
method of Foucault\[3\], and resulted in a new estimate of
$v_0 = 299944 \pm 51$ kilometers per second (in a vacuum). This is very
close to the modern *exact* value of 2.9979246^{5}. In this challenge,
you will analyze Michelson’s original data, and explore some of the
factors associated with his experiment.

I’ve already copied Michelson’s data from his 1880 publication; the code
chunk below will load these data from a public googlesheet.

*Aside*: The speed of light is *exact* (there is **zero error** in the
value `LIGHTSPEED_VACUUM`) because the meter is actually
[*defined*](https://en.wikipedia.org/wiki/Metre#Speed_of_light_definition)
in terms of the speed of light!

``` r
gs4_deauth()
ss <- gs4_get(url)

df_michelson <-
  read_sheet(ss) %>%
  select(Date, Distinctness, Temp, Velocity) %>%
  mutate(Distinctness = as_factor(Distinctness))
```

    ## ✔ Reading from "michelson1879".

    ## ✔ Range 'Sheet1'.

``` r
df_michelson %>%
  glimpse()
```

    ## Rows: 100
    ## Columns: 4
    ## $ Date         <dttm> 1879-06-05, 1879-06-07, 1879-06-07, 1879-06-07, 1879-06-…
    ## $ Distinctness <fct> 3, 2, 2, 2, 2, 2, 3, 3, 3, 3, 2, 2, 2, 2, 2, 1, 3, 3, 2, …
    ## $ Temp         <dbl> 76, 72, 72, 72, 72, 72, 83, 83, 83, 83, 83, 90, 90, 71, 7…
    ## $ Velocity     <dbl> 299850, 299740, 299900, 300070, 299930, 299850, 299950, 2…

*Data dictionary*:

- `Date`: Date of measurement
- `Distinctness`: Distinctness of measured images: 3 = good, 2 = fair, 1
  = poor
- `Temp`: Ambient temperature (Fahrenheit)
- `Velocity`: Measured speed of light (km / s)

### **q1** Re-create the following table (from Michelson (1880), pg. 139) using `df_michelson` and `dplyr`. Note that your values *will not* match those of Michelson *exactly*; why might this be?

| Distinctness | n   | MeanVelocity |
|--------------|-----|--------------|
| 3            | 46  | 299860       |
| 2            | 39  | 299860       |
| 1            | 15  | 299810       |

``` r
df_q1 <-
  df_michelson %>%
  group_by(Distinctness) %>%
  summarize(
    n = n(),
    MeanVelocity = mean(Velocity),
    .groups = "drop"
  )

df_q1 %>%
  arrange(desc(as.character(Distinctness))) %>%
  knitr::kable()
```

| Distinctness |   n | MeanVelocity |
|:-------------|----:|-------------:|
| 3            |  46 |     299861.7 |
| 2            |  39 |     299858.5 |
| 1            |  15 |     299808.0 |

**Observations**:

- At first, I mostly noticed that the distinctness 1 group had a lower
  mean velocity, so I thought poorer image quality might just lead to
  lower measurements. But when I looked more closely, I realized that
  distinctness 2 and 3 are almost identical in their mean velocities,
  even though one is supposed to be fair and the other good.

- This makes me think that the relationship is probably not as simple as
  better distinctness leading to a higher or more accurate measurement.
  It seems more like the distinctness 1 measurements are the ones that
  stand out, while the other two groups behave pretty similarly in terms
  of their mean velocities.

- I also noticed that there are only 15 measurements in the distinctness
  1 group, compared with 39 and 46 in the other groups. I would
  therefore be careful about making a strong conclusion from that group
  alone.

**Why might your table differ from Michelson’s?**

- My table is probably a little different because I kept the calculated
  means with decimals, while Michelson seems to have rounded his
  reported values. For example, a mean of 299861.7 km/s would become
  approximately 299860 km/s if rounded to the nearest 10 km/s.

- Rounding is a possible explanation for the small differences, although
  differences in the original calculation procedure or transcription of
  the measurements could also contribute.

The `Velocity` values in the dataset are the speed of light *in air*;
Michelson introduced a couple of adjustments to estimate the speed of
light in a vacuum. In total, he added $+92$ km/s to his mean estimate
for `VelocityVacuum` (from Michelson (1880), pg. 141). While the
following isn’t fully rigorous ($+92$ km/s is based on the mean
temperature), we’ll simply apply this correction to all the observations
in the dataset.

### **q2** Create a new variable `VelocityVacuum` with the $+92$ km/s adjustment to `Velocity`. Assign this new dataframe to `df_q2`.

``` r
df_q2 <-
  df_michelson %>%
  mutate(
    VelocityVacuum = Velocity + 92
  )

df_q2
```

    ## # A tibble: 100 × 5
    ##    Date                Distinctness  Temp Velocity VelocityVacuum
    ##    <dttm>              <fct>        <dbl>    <dbl>          <dbl>
    ##  1 1879-06-05 00:00:00 3               76   299850         299942
    ##  2 1879-06-07 00:00:00 2               72   299740         299832
    ##  3 1879-06-07 00:00:00 2               72   299900         299992
    ##  4 1879-06-07 00:00:00 2               72   300070         300162
    ##  5 1879-06-07 00:00:00 2               72   299930         300022
    ##  6 1879-06-07 00:00:00 2               72   299850         299942
    ##  7 1879-06-09 00:00:00 3               83   299950         300042
    ##  8 1879-06-09 00:00:00 3               83   299980         300072
    ##  9 1879-06-09 00:00:00 3               83   299980         300072
    ## 10 1879-06-09 00:00:00 3               83   299880         299972
    ## # ℹ 90 more rows

**Observations**:

- I noticed that after adding the 92 km/s correction, every measurement
  shifts upward by the same amount. This does not change the pattern
  between the measurements. It just changes them from estimates for
  light traveling in air to approximate estimates for light traveling in
  a vacuum.

- Adding a constant also does not change the range or standard deviation
  of the measurements. It only changes their location.

As part of his study, Michelson assessed the various potential sources
of error, and provided his best-guess for the error in his
speed-of-light estimate. These values are provided in
`LIGHTSPEED_MICHELSON`—his nominal estimate—and
`LIGHTSPEED_PM`—plus/minus bounds on his estimate. Put differently,
Michelson believed the true value of the speed-of-light probably lay
between `LIGHTSPEED_MICHELSON - LIGHTSPEED_PM` and
`LIGHTSPEED_MICHELSON + LIGHTSPEED_PM`.

Let’s introduce some terminology:\[2\]

- **Error** is the difference between a true value and an estimate of
  that value; for instance `LIGHTSPEED_VACUUM - LIGHTSPEED_MICHELSON`.
- **Uncertainty** is an analyst’s *assessment* of the error.

Since a “true” value is often not known in practice, one generally does
not know the error. The best they can do is quantify their degree of
uncertainty. We will learn some means of quantifying uncertainty in this
class, but for many real problems uncertainty includes some amount of
human judgment.\[2\]

### **q3** Compare Michelson’s speed of light estimate against the modern speed of light value. Is Michelson’s estimate of the error (his uncertainty) greater or less than the true error?

``` r
df_q3 <-
  tibble(
    Error = abs(LIGHTSPEED_VACUUM - LIGHTSPEED_MICHELSON),
    Uncertainty = LIGHTSPEED_PM
  ) %>%
  mutate(
    Ratio = Error / Uncertainty
  )

df_q3
```

    ## # A tibble: 1 × 3
    ##   Error Uncertainty Ratio
    ##   <dbl>       <dbl> <dbl>
    ## 1  152.          51  2.97

**Observations**:

- At first, 51 km/s sounded like a fairly large uncertainty to me,
  especially compared with how precise the speed of light measurement
  seems.

- But once I compared it to the actual difference from the modern value,
  I found that the magnitude of the true error is about 151.5 km/s.

- Michelson’s stated uncertainty was actually much smaller than the
  magnitude of the error that occurred.

**Make a quantitative comparison between Michelson’s uncertainty and his
error.**

- The magnitude of the actual error is approximately 2.97 times
  Michelson’s stated uncertainty.

- His estimate was 299944 km/s, which is higher than the modern value of
  299792.458 km/s.

- His uncertainty suggested that the true value would probably be
  between 299893 and 299995 km/s, but the modern value is outside that
  range.

- This makes me think that there may have been sources of error in the
  experiment that his uncertainty estimate did not fully account for.

- However, the modern value falling outside this range does not tell us
  exactly which sources of error were responsible for the difference.

The following plot shows all of Michelson’s data as a [control
chart](https://en.wikipedia.org/wiki/Control_chart); this sort of plot
is common in manufacturing, where it is used to help determine if a
manufacturing process is under [statistical
control](https://en.wikipedia.org/wiki/Statistical_process_control).
Each dot is one of Michelson’s measurements, and the grey line connects
the mean taken for each day. The same plot also shows simulated data
using a probability model. We’ll get into statistics later in the
course; for now, let’s focus on understanding what real and simulated
data tend to look like.

### **q4** Inspect the following plot with the `Real` Michelson data and `Simulated` data from a probability model. Document the similarities and differences between the data under *observe* below.

``` r
v_mean <-
  df_q2 %>%
  summarize(m = mean(VelocityVacuum)) %>%
  pull(m)

v_sd <-
  df_q2 %>%
  summarize(s = sd(VelocityVacuum)) %>%
  pull(s)

set.seed(101)

df_q4 <-
  df_q2 %>%
  mutate(
    Simulated = rnorm(n(), mean = v_mean, sd = v_sd)
  ) %>%
  rename(Real = VelocityVacuum) %>%
  pivot_longer(
    cols = c(Simulated, Real),
    names_to = "source",
    values_to = "velocity"
  )

df_q4_daily <-
  df_q4 %>%
  group_by(Date, source) %>%
  summarize(
    velocity_mean = mean(velocity),
    daily_sd = sd(velocity),
    daily_range = max(velocity) - min(velocity),
    n = n(),
    .groups = "drop"
  )

df_q4 %>%
  ggplot(aes(Date, velocity)) +
  geom_hline(
    yintercept = LIGHTSPEED_MICHELSON,
    linetype = "dotted"
  ) +
  geom_hline(
    yintercept = LIGHTSPEED_MICHELSON - LIGHTSPEED_PM,
    linetype = "dashed"
  ) +
  geom_hline(
    yintercept = LIGHTSPEED_MICHELSON + LIGHTSPEED_PM,
    linetype = "dashed"
  ) +
  geom_line(
    data = df_q4_daily,
    mapping = aes(y = velocity_mean, group = 1),
    color = "grey50"
  ) +
  geom_point(size = 0.8) +
  facet_grid(source ~ .) +
  theme_minimal() +
  labs(
    x = "Date of Measurement (1879)",
    y = "Velocity in Vacuum (km/s)"
  )
```

![](c02-michelson-assignment_files/figure-gfm/q4-cf-real-simulated-1.png)<!-- -->

**Supporting analysis:**

I initially found it difficult to distinguish the differences in
variation between the two datasets just by looking at the plots. I
decided to calculate the mean, standard deviation, and range for each
dataset.

``` r
df_q4_summary <-
  df_q4 %>%
  group_by(source) %>%
  summarize(
    n = n(),
    mean_velocity = mean(velocity),
    sd_velocity = sd(velocity),
    minimum_velocity = min(velocity),
    maximum_velocity = max(velocity),
    velocity_range = max(velocity) - min(velocity),
    .groups = "drop"
  )

df_q4_summary %>%
  knitr::kable(digits = 2)
```

| source | n | mean_velocity | sd_velocity | minimum_velocity | maximum_velocity | velocity_range |
|:---|---:|---:|---:|---:|---:|---:|
| Real | 100 | 299944.4 | 79.01 | 299712.0 | 300162.0 | 450.00 |
| Simulated | 100 | 299941.5 | 73.80 | 299761.2 | 300090.7 | 329.59 |

**Similarities:**

- The two datasets have a similar center and are expected to have
  similar overall variation because the simulated measurements were
  generated using the mean and standard deviation of the real
  measurements.

- The mean of the real measurements is 2.999444^{5} km/s, while the mean
  of the simulated measurements is 2.9994146^{5} km/s.

- The standard deviation of the real measurements is 79.01 km/s,
  compared with 73.8 km/s for the simulated measurements.

- The range of the real measurements is 450 km/s, while the range of the
  simulated measurements is 329.59 km/s.

- Although the simulated data were generated using the mean and standard
  deviation of the real data, the resulting sample does not necessarily
  have exactly the same mean, standard deviation, or range because it
  consists of randomly generated measurements.

- Both visualizations show that individual measurements vary rather than
  falling on one fixed value.

**Differences:**

I wanted to make my comparison of the measurements across dates more
specific. Rather than just describing the measurements as clustered, I
calculated two different measures of variation.

The first is the standard deviation of the daily means, which describes
how much the average measured velocity changes across dates. The second
is the average standard deviation of individual measurements within days
that have more than one measurement.

``` r
df_q4_daily_summary <-
  df_q4_daily %>%
  group_by(source) %>%
  summarize(
    sd_daily_means = sd(velocity_mean),
    range_daily_means =
      max(velocity_mean) - min(velocity_mean),
    mean_within_day_sd =
      mean(daily_sd, na.rm = TRUE),
    mean_within_day_range =
      mean(daily_range[n > 1]),
    .groups = "drop"
  )

df_q4_daily_summary %>%
  knitr::kable(digits = 2)
```

| source | sd_daily_means | range_daily_means | mean_within_day_sd | mean_within_day_range |
|:---|---:|---:|---:|---:|
| Real | 58.58 | 218.00 | 55.97 | 138.24 |
| Simulated | 42.76 | 167.04 | 68.81 | 166.92 |

**Observations:**

- The standard deviation of the daily means is 58.58 km/s for the real
  measurements and 42.76 km/s for the simulated measurements.

- Based on this comparison, the daily means of the real measurements
  vary more across dates in this particular comparison.

- The average standard deviation within individual days is 55.97 km/s
  for the real measurements and 68.81 km/s for the simulated
  measurements.

- This means that the real measurements are, on average, more tightly
  grouped within individual days according to this measure.

- I initially treated clustering as a general visual characteristic.
  However, I now realize that measurements can have a similar overall
  standard deviation while showing different amounts of variation within
  individual days and across dates.

- The simulated measurements are generated independently from a normal
  distribution with a fixed mean and standard deviation. The simulation
  does not explicitly account for changes in temperature, image quality,
  or other experimental conditions across dates.

- Any differences between the real and simulated measurements could
  suggest that this simple probability model does not capture every
  characteristic of the experimental measurements.

- However, this is only one set of simulated measurements. A different
  random seed could produce a different amount of variation within and
  across dates. I cannot establish from this comparison alone that the
  real measurements contain systematic day-to-day effects.

- To investigate this further, I would want to generate multiple
  simulated datasets and compare the variation in their daily means with
  the variation observed in the real measurements.

I extended the comparison to 1,000 independent normal simulations,
preserving the actual dates and number of observations per date. This
lets me see whether the apparent day-to-day variation in the real data
is unusual under the simple probability model.

``` r
set.seed(202)

real_daily_sd <- df_q4_daily_summary %>%
  filter(source == "Real") %>%
  pull(sd_daily_means)

df_repeated_sim <- tibble(
  simulation = seq_len(1000),
  sd_daily_means = replicate(1000, {
    df_q2 %>%
      mutate(simulated = rnorm(n(), mean = v_mean, sd = v_sd)) %>%
      group_by(Date) %>%
      summarize(daily_mean = mean(simulated), .groups = "drop") %>%
      summarize(daily_sd = sd(daily_mean)) %>%
      pull(daily_sd)
  })
)

df_sim_comparison <- df_repeated_sim %>%
  summarize(real_sd = real_daily_sd,
            simulated_median = median(sd_daily_means),
            lower = quantile(sd_daily_means, 0.025),
            upper = quantile(sd_daily_means, 0.975),
            fraction_at_least_real = mean(sd_daily_means >= real_daily_sd))

knitr::kable(df_sim_comparison, digits = 3)
```

| real_sd | simulated_median |  lower |  upper | fraction_at_least_real |
|--------:|-----------------:|-------:|-------:|-----------------------:|
|  58.578 |           39.479 | 25.046 | 58.297 |                   0.02 |

``` r
df_repeated_sim %>%
  ggplot(mapping = aes(x = sd_daily_means)) +
  geom_histogram(bins = 30, fill = "steelblue", color = "white") +
  geom_vline(xintercept = real_daily_sd, color = "darkorange", linewidth = 1) +
  labs(x = "SD of daily means (km/s)", y = "Number of simulations",
       caption = "Orange line: observed SD of the real daily means") +
  theme_minimal()
```

![](c02-michelson-assignment_files/figure-gfm/q4-repeated-simulations-1.png)<!-- -->

**Observations from the repeated simulations:**

- The real SD of daily means is 58.58 km/s. The middle 95% of the
  simulated SDs ranges from 25.05 to 58.3 km/s.
- 2.0% of the simulations produced a daily-mean SD at least as large as
  the observed one. The observed variation is above the central
  simulated range, suggesting that the independent normal model may miss
  day-to-day structure.
- This comparison is descriptive and conditional on the fitted mean and
  standard deviation. It is not proof of a specific source of
  measurement error, and it does not establish that temperature or any
  other condition caused the differences.

### **q5** You have access to a few other variables. Construct at least three visualizations of `VelocityVacuum` against these other factors. Are there other patterns in the data that might help explain the difference between Michelson’s estimate and `LIGHTSPEED_VACUUM`?

#### Visualization of temperature

``` r
df_q2 %>%
  ggplot(aes(Temp, VelocityVacuum)) +
  geom_hline(
    yintercept = LIGHTSPEED_VACUUM,
    linetype = "dashed"
  ) +
  geom_point() +
  geom_smooth(
    method = "lm",
    formula = y ~ x,
    se = TRUE,
    color = "steelblue"
  ) +
  theme_minimal() +
  labs(
    x = "Temperature (F)",
    y = "Velocity in Vacuum (km/s)",
    title = "Velocity vs. Temperature"
  )
```

![](c02-michelson-assignment_files/figure-gfm/q5-temperature-1.png)<!-- -->

I also calculated the correlation between temperature and velocity to
get a better sense of the strength of the relationship.

``` r
df_temp_summary <-
  df_q2 %>%
  summarize(
    n = sum(complete.cases(Temp, VelocityVacuum)),
    correlation = cor(
      Temp,
      VelocityVacuum,
      use = "complete.obs"
    ),
    r_squared = correlation^2
  )

df_temp_summary %>%
  knitr::kable(digits = 3)
```

|   n | correlation | r_squared |
|----:|------------:|----------:|
| 100 |       0.265 |      0.07 |

**Observations**:

- At first, I did not see a very obvious relationship because the
  measurements are spread out across almost every temperature.

- There appears to be some relationship between temperature and measured
  velocity, but the individual measurements vary considerably around the
  fitted trend line.

- The correlation between temperature and measured velocity is 0.265.
  This gives me a numerical way to describe the direction and strength
  of the relationship rather than relying entirely on the appearance of
  the scatter plot.

- The squared correlation is approximately 7 percent. In a simple linear
  regression with temperature as the only predictor, this is the
  percentage of variation in measured velocity explained by the fitted
  model.

- There is still a considerable amount of variation in the measurements
  that is not explained by temperature.

- I would be careful about concluding that the same relationship would
  appear in another set of measurements. The observed trend could change
  if the experiment were repeated under similar conditions.

- I also think this is interesting because the 92 km/s correction was
  applied equally to every measurement even though the measurements were
  taken at different temperatures.

- This makes me wonder whether using one correction for all of the
  measurements could leave some temperature-related error behind.
  However, the plot alone does not establish whether this is what
  actually happened.

- To investigate this possibility, I would want information about how
  the speed of light correction depends on temperature, along with other
  relevant atmospheric conditions such as pressure and humidity during
  each measurement.

#### Visualization of distinctness

``` r
df_q2 %>%
  ggplot(aes(Distinctness, VelocityVacuum)) +
  geom_hline(
    yintercept = LIGHTSPEED_VACUUM,
    linetype = "dashed"
  ) +
  geom_boxplot() +
  theme_minimal() +
  labs(
    x = "Distinctness",
    y = "Velocity in Vacuum (km/s)",
    title = "Velocity vs. Image Distinctness"
  )
```

![](c02-michelson-assignment_files/figure-gfm/q5-distinctness-1.png)<!-- -->

I wanted to compare not only the mean measured velocity for each
distinctness category, but also how far each group mean was from the
modern speed of light.

``` r
df_distinctness_summary <-
  df_q2 %>%
  group_by(Distinctness) %>%
  summarize(
    n = n(),
    mean_velocity = mean(VelocityVacuum),
    median_velocity = median(VelocityVacuum),
    sd_velocity = sd(VelocityVacuum),
    mean_signed_difference =
      mean_velocity - LIGHTSPEED_VACUUM,
    .groups = "drop"
  )

df_distinctness_summary %>%
  arrange(as.character(Distinctness)) %>%
  knitr::kable(digits = 2)
```

| Distinctness | n | mean_velocity | median_velocity | sd_velocity | mean_signed_difference |
|:---|---:|---:|---:|---:|---:|
| 1 | 15 | 299900.0 | 299922 | 76.18 | 107.54 |
| 2 | 39 | 299950.5 | 299942 | 79.32 | 158.00 |
| 3 | 46 | 299953.7 | 299957 | 76.40 | 161.28 |

**Observations:**

- I expected there to be a steady pattern where better distinctness
  would give higher or more accurate measurements. However, the
  visualization does not show such a simple relationship.

- Distinctness 2 and 3 have relatively similar mean velocities, while
  distinctness 1 has a lower mean velocity.

- This matches what I observed in q1 because adding the same 92 km/s
  correction to every measurement does not change the differences
  between the group means.

- There is also considerable overlap between the distributions of the
  three groups. The distinctness categories do not form three completely
  separate ranges of measured velocities.

- Something interesting is that the mean measured velocity for
  distinctness 1 is lower even though this category represents poorer
  image quality. A higher measured velocity does not necessarily mean a
  more accurate measurement.

- Comparing the group means against the modern speed of light helps show
  whether any of these groups are closer to the true value.

- However, distinctness alone does not appear sufficient to explain the
  discrepancy between Michelson’s estimate and the modern value.

- The groups also have different numbers of observations, particularly
  the distinctness 1 group, which contains only 15 measurements. I would
  therefore be cautious about treating differences between the groups as
  evidence of a consistent effect of image quality.

- To better understand the relationship, I would want repeated
  measurements at different levels of image distinctness while keeping
  other experimental conditions as similar as possible.

#### Visualization of date

``` r
df_date_summary <-
  df_q2 %>%
  group_by(Date) %>%
  summarize(
    n = n(),
    mean_velocity = mean(VelocityVacuum),
    sd_velocity = sd(VelocityVacuum),
    mean_signed_difference =
      mean_velocity - LIGHTSPEED_VACUUM,
    .groups = "drop"
  )

df_q2 %>%
  ggplot(aes(Date, VelocityVacuum)) +
  geom_hline(
    yintercept = LIGHTSPEED_VACUUM,
    linetype = "dashed"
  ) +
  geom_line(
    data = df_date_summary,
    mapping = aes(y = mean_velocity, group = 1),
    color = "grey50"
  ) +
  geom_point(size = 0.8) +
  theme_minimal() +
  labs(
    x = "Date of Measurement (1879)",
    y = "Velocity in Vacuum (km/s)",
    title = "Velocity vs. Date"
  )
```

![](c02-michelson-assignment_files/figure-gfm/q5-date-1.png)<!-- -->

``` r
df_date_summary %>%
  knitr::kable(digits = 2)
```

| Date       |   n | mean_velocity | sd_velocity | mean_signed_difference |
|:-----------|----:|--------------:|------------:|-----------------------:|
| 1879-06-05 |   1 |      299942.0 |          NA |                 149.54 |
| 1879-06-07 |   5 |      299990.0 |      120.29 |                 197.54 |
| 1879-06-09 |   5 |      300050.0 |       47.12 |                 257.54 |
| 1879-06-10 |   2 |      300047.0 |       35.36 |                 254.54 |
| 1879-06-12 |   3 |      299832.0 |       81.85 |                  39.54 |
| 1879-06-13 |  10 |      300032.0 |       59.63 |                 239.54 |
| 1879-06-14 |  10 |      299941.0 |       35.42 |                 148.54 |
| 1879-06-17 |   8 |      299923.2 |       48.83 |                 130.79 |
| 1879-06-18 |   6 |      299898.7 |      141.37 |                 106.21 |
| 1879-06-20 |  10 |      299948.0 |       23.66 |                 155.54 |
| 1879-06-21 |  10 |      299883.0 |       44.83 |                  90.54 |
| 1879-06-23 |   5 |      299984.0 |       23.87 |                 191.54 |
| 1879-06-24 |   5 |      299900.0 |       57.18 |                 107.54 |
| 1879-06-26 |   2 |      299957.0 |       35.36 |                 164.54 |
| 1879-06-27 |   6 |      299885.3 |       20.66 |                  92.88 |
| 1879-06-30 |   4 |      299944.5 |       23.63 |                 152.04 |
| 1879-07-01 |   4 |      299917.0 |       83.47 |                 124.54 |
| 1879-07-02 |   4 |      299949.5 |       68.98 |                 157.04 |

``` r
df_date_variation <-
  df_date_summary %>%
  summarize(
    number_of_days = n(),
    minimum_daily_mean = min(mean_velocity),
    maximum_daily_mean = max(mean_velocity),
    range_daily_means =
      max(mean_velocity) - min(mean_velocity),
    sd_daily_means = sd(mean_velocity),
    days_above_true_value =
      sum(mean_velocity > LIGHTSPEED_VACUUM)
  )

df_date_variation %>%
  knitr::kable(digits = 2)
```

| number_of_days | minimum_daily_mean | maximum_daily_mean | range_daily_means | sd_daily_means | days_above_true_value |
|---:|---:|---:|---:|---:|---:|
| 18 | 299832 | 300050 | 218 | 58.58 | 18 |

**Observations:**

- I was initially looking for a simple trend where the measured velocity
  either increased or decreased over time.

- However, the more noticeable feature is the variation in the average
  measured velocity across dates.

- The lowest daily mean is 2.99832^{5} km/s, while the highest daily
  mean is 3.0005^{5} km/s.

- This gives a range of 218 km/s across the daily means.

- Comparing the daily means with the modern speed of light also allows
  me to investigate whether the measurements tend to be consistently
  above the true value.

- Out of 18 measurement dates, 18 have a mean measured velocity greater
  than the modern value.

- The variation between dates makes me wonder whether some aspect of the
  experimental conditions was changing over time.

- However, variation across dates can also occur due to random
  measurement variability. The presence of variation does not establish
  that there was a systematic change in the experiment.

- I cannot determine from this visualization alone whether temperature,
  image distinctness, instrument calibration, or another factor was
  responsible for these differences.

- To investigate this further, I would want information about changes to
  the experimental setup, instrument calibration, and environmental
  conditions on each measurement date.

#### Overall comparison with the modern speed of light

I also wanted to look at the measurements as a whole to better
understand the difference between the experimental measurements and the
modern speed of light.

``` r
df_overall_summary <-
  df_q2 %>%
  summarize(
    n = n(),
    mean_velocity = mean(VelocityVacuum),
    sd_velocity = sd(VelocityVacuum),
    mean_signed_difference =
      mean_velocity - LIGHTSPEED_VACUUM,
    proportion_above_true =
      mean(VelocityVacuum > LIGHTSPEED_VACUUM)
  )

df_overall_summary %>%
  knitr::kable(digits = 3)
```

|   n | mean_velocity | sd_velocity | mean_signed_difference | proportion_above_true |
|----:|--------------:|------------:|-----------------------:|----------------------:|
| 100 |      299944.4 |      79.011 |                151.942 |                  0.98 |

**Observations:**

- The mean of the adjusted measurements is 2.999444^{5} km/s.

- The signed difference between this mean and the modern speed of light
  is 151.94 km/s.

- Approximately 98 percent of the adjusted measurements are greater than
  the modern speed of light.

- This comparison is useful because it helps distinguish variation
  around the experimental mean from the difference between that mean and
  the true value.

- The mean calculated from these uniformly adjusted observations is not
  necessarily identical to Michelson’s published estimate because the
  original calculation may have involved additional processing or
  adjustments.

#### Do these patterns help explain the difference between Michelson’s estimate and LIGHTSPEED_VACUUM?

**No, not conclusively.** Although the three visualizations suggest some
possible factors associated with the measured velocities, I do not think
they provide enough evidence to determine why Michelson’s estimate
differs from the modern speed of light.

The temperature visualization suggests a possible relationship between
temperature and measured velocity. However, there is considerable
variation around the fitted line, and the observed relationship may not
be reproduced if the experiment were repeated. I cannot conclude that
temperature explains the difference of approximately 151.5 km/s.

The distinctness visualization shows that the mean measured velocity is
different for the poorer image quality category, while the fair and good
categories have relatively similar means. However, there is considerable
overlap between the groups, and better image quality does not
necessarily result in measurements closer to the true value.

The date visualization shows that the daily mean velocities vary across
measurement dates. This could be related to changes in experimental
conditions, but the visualization does not identify which conditions
changed or whether those changes caused the measurement error.

Together, these observations suggest that temperature, image
distinctness, and experimental conditions across dates are worth
investigating as possible contributors to the error. However, explaining
variation among the individual measurements is not the same as
explaining why the overall estimate differs from the true value.

For example, even the simulated data in q4 were generated around the
mean of the real measurements rather than the modern speed of light.
Similarities between the real and simulated data therefore do not
establish that the experimental measurements are accurate.

To determine whether any of these factors actually explain Michelson’s
error, I would want detailed records of the instrument calibration,
atmospheric pressure, humidity, and the corrections applied during the
original experiment. I would also want repeated measurements under
controlled experimental conditions to investigate the contribution of
each factor separately.

Overall, this challenge helped me understand that a set of measurements
can have relatively consistent values without necessarily being close to
the true value. It also helped me understand why identifying a potential
relationship in a dataset is different from establishing the cause of an
experimental error.

## Bibliography

- \[1\] Michelson, [Experimental Determination of the Velocity of
  Light](https://play.google.com/books/reader?id=343nAAAAMAAJ&hl=en&pg=GBS.PA115)
  1880) 
- \[2\] Henrion and Fischhoff, [Assessing Uncertainty in Physical
  Constants](https://www.cmu.edu/epp/people/faculty/research/Fischoff-Henrion-Assessing%20uncertainty%20in%20physical%20constants.pdf)
  1986) 
- \[3\] BYU video about a [Fizeau-Foucault
  apparatus](https://www.youtube.com/watch?v=Ik5ORaaeaME), similar to
  what Michelson used.
