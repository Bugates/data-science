Regression Case Study: PSAAP II
================
Navya Tiwari

- [Resubmission Updates](#resubmission-updates)
- [Purpose](#purpose)
- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
- [Orientation: Exploring Simulation
  Results](#orientation-exploring-simulation-results)
  - [**q1** Perform your “initial checks” to get a sense of the
    data.](#q1-perform-your-initial-checks-to-get-a-sense-of-the-data)
  - [**q2** Visualize `T_norm` against `x`. Note that there are multiple
    simulations at different values of the Input variables: Each
    simulation result is identified by a different value of
    `idx`.](#q2-visualize-t_norm-against-x-note-that-there-are-multiple-simulations-at-different-values-of-the-input-variables-each-simulation-result-is-identified-by-a-different-value-of-idx)
  - [Modeling](#modeling)
    - [**q3** The following code chunk fits a few different models.
      Compute a measure of model accuracy for each model on
      `df_validate`, and compare their
      performance.](#q3-the-following-code-chunk-fits-a-few-different-models-compute-a-measure-of-model-accuracy-for-each-model-on-df_validate-and-compare-their-performance)
    - [**q4** Interpret this model](#q4-interpret-this-model)
  - [Contrasting CI and PI](#contrasting-ci-and-pi)
    - [**q5** Construct a predicted versus actual plot with the model
      from q4 and add prediction intervals. Compare the results against
      the simple `fit_simple`
      model.](#q5-construct-a-predicted-versus-actual-plot-with-the-model-from-q4-and-add-prediction-intervals-compare-the-results-against-the-simple-fit_simple-model)
- [Case Study: Predicting Performance
  Ranges](#case-study-predicting-performance-ranges)
  - [**q6** You are consulting with a team that is designing a prototype
    heat transfer device. They are asking you to help determine a
    dependable range of values for `T_norm` they can design around for
    this single
    prototype.](#q6-you-are-consulting-with-a-team-that-is-designing-a-prototype-heat-transfer-device-they-are-asking-you-to-help-determine-a-dependable-range-of-values-for-t_norm-they-can-design-around-for-this-single-prototype)
  - [Evaluating the engineering
    model](#evaluating-the-engineering-model)
  - [Checking the prediction interval
    coverage](#checking-the-prediction-interval-coverage)
  - [Evaluating coverage across individual
    simulations](#evaluating-coverage-across-individual-simulations)
  - [Examining model residuals](#examining-model-residuals)
  - [Checking the proposed design against the training
    data](#checking-the-proposed-design-against-the-training-data)
  - [Predicting performance for the proposed
    prototype](#predicting-performance-for-the-proposed-prototype)
  - [Additional analysis: Comparing different prediction interval
    levels](#additional-analysis-comparing-different-prediction-interval-levels)
- [Overall Reflection](#overall-reflection)
- [References](#references)

# Resubmission Updates

**Grader Comment:** The submitted link pointed to the raw RMarkdown file
rather than the knitted Markdown report.

**Update made:** I will submit the knitted Markdown report along with
its supporting figure files rather than only submitting the RMarkdown
source.

**Grader Comment:** q2 was incomplete.

**Update made:** I visualized normalized temperature rise against
channel location for individual simulations and calculated numerical
summaries to support my observations.

**Grader Comment:** q3 was incomplete.

**Update made:** I compared the three regression models using the
validation dataset. I calculated RMSE, MAE, and validation R-squared and
explained the limitations of using output variables and simulation
identifiers as predictors.

**Grader Comment:** q4 was incomplete.

**Update made:** I examined regression coefficients, statistical
significance, confidence intervals, and predictor standard deviations. I
also compared the effects of channel location and fluid inlet
temperature after accounting for their different scales.

**Grader Comment:** q5 was incomplete.

**Update made:** I compared prediction accuracy, prediction interval
widths, and empirical coverage for the simple and multiple regression
models.

**Grader Comment:** q6 was incomplete.

**Update made:** I developed a regression model using the variables
controlled by the design team, evaluated the prediction intervals on the
validation dataset, and calculated an 80% prediction interval for the
proposed prototype.

**Further updates:** I clarified negative validation R-squared and the
risk of overfitting with 20 training simulations, and added validation
coverage at the requested outlet location.

# Purpose

Confidence and prediction intervals are useful for studying “pure
sampling” of some distribution. However, we can combine CI and PI with
regression analysis to equip our modeling efforts with powerful notions
of uncertainty. In this challenge, you will use fluid simulation data in
a regression analysis with uncertainty quantification (CI and PI) to
support engineering design.

<!-- include-rubric -->

# Grading Rubric

Unlike exercises, **challenges will be graded**. The following rubrics
define how you will be graded, both on an individual and team basis.

## Individual

| Category | Needs Improvement | Satisfactory |
|----|----|----|
| Effort | Some task **q**’s left unattempted | All task **q**’s attempted |
| Observed | Did not document observations, or observations incorrect | Documented correct observations based on analysis |
| Supported | Some observations not clearly supported by analysis | All observations clearly supported by analysis (table, graph, etc.) |
| Assessed | Observations include claims not supported by the data, or reflect a level of certainty not warranted by the data | Observations are appropriately qualified by the quality and relevance of the data and inconclusiveness of the support |
| Specified | Uses the phrase “more data are necessary” without clarification | Any statement that “more data are necessary” specifies which specific data are needed to answer what specific question |
| Code Styled | Violations of the [style guide](https://style.tidyverse.org/) hinder readability | Code sufficiently close to the style guide |

## Submission

Make sure to commit both the challenge report (`report.md` file) and
supporting files (`report_files/` folder) when you are done! Then submit
a link to Canvas. **Your Challenge submission is not complete without
all files uploaded to GitHub.**

``` r
library(tidyverse)
library(modelr)
library(broom)

options(scipen = 999)

knitr::opts_chunk$set(
  echo = TRUE,
  fig.width = 9,
  fig.height = 6
)

# helper function to compute uncertainty bounds

add_uncertainties <- function(data, model, prefix = "pred", ...) {
  df_fit <-
    stats::predict(model, newdata = data, ...) %>%
    as_tibble() %>%
    rename_with(~ str_c(prefix, "_", .))

  bind_cols(data, df_fit)
}

# calculate model accuracy on new observations

model_accuracy <- function(data, model, model_name) {
  predictions <- predict(model, newdata = data)

  actual <- data$T_norm

  residuals <- actual - predictions

  tibble(
    model = model_name,
    RMSE = sqrt(mean(residuals^2)),
    MAE = mean(abs(residuals)),
    R_squared =
      1 - sum(residuals^2) /
      sum((actual - mean(actual))^2)
  )
}

# calculate prediction interval coverage and width

interval_accuracy <- function(data, model, model_name, level = 0.95) {
  data %>%
    add_uncertainties(
      model,
      interval = "prediction",
      prefix = "pi",
      level = level
    ) %>%
    mutate(
      covered = T_norm >= pi_lwr & T_norm <= pi_upr,
      width = pi_upr - pi_lwr
    ) %>%
    summarize(
      model = model_name,
      nominal_coverage = level,
      observations = n(),
      covered_observations = sum(covered),
      empirical_coverage = mean(covered),
      mean_PI_width = mean(width),
      median_PI_width = median(width)
    )
}
```

# Orientation: Exploring Simulation Results

*Background*: The data you will study in this exercise come from a
computational fluid dynamics (CFD) [simulation
campaign](https://www.sciencedirect.com/science/article/abs/pii/S0301932219308651?via%3Dihub)
that studied the interaction of turbulent flow and radiative heat
transfer to fluid-suspended particles \[1\]. These simulations were
carried out to help study a novel design of [solar
receiver](https://en.wikipedia.org/wiki/Concentrated_solar_power),
though they are more aimed at fundamental physics than detailed device
design.

The following code downloads and unpacks the data if the dataset is not
already available in the local data folder.

``` r
url_zip <- "https://ndownloader.figshare.com/files/24111269"

filename_zip <- "./data/psaap.zip"

filename_psaap <- "./data/psaap.csv"

dir.create("./data", showWarnings = FALSE)

if (!file.exists(filename_psaap)) {
  if (!file.exists(filename_zip)) {
    curl::curl_download(
      url_zip,
      destfile = filename_zip
    )
  }

  unzip(filename_zip, exdir = "./data")
}

df_psaap <-
  read_csv(
    filename_psaap,
    show_col_types = FALSE
  )
```

<figure>
<img src="./images/psaap-setup.png"
alt="PSAAP II irradiated core flow" />
<figcaption aria-hidden="true">PSAAP II irradiated core
flow</figcaption>
</figure>

Figure 1. An example simulation, frozen at a specific point in time. An
initial simulation is run to generate a turbulent flow with particles,
and that swirling flow is released into a rectangular domain with bulk
downstream flow.

Concentrated solar radiation transmits through the optically transparent
fluid but deposits heat into the particles. The particles then convect
heat into the fluid, which heats up the flow.

The false-color image shows the fluid temperature. There are hot spots
where hot particles have deposited heat into the fluid. The dataset
`df_psaap` gives measurements of normalized temperature rise averaged
across planes at various locations along the radiated section.

### **q1** Perform your “initial checks” to get a sense of the data.

``` r
glimpse(df_psaap)
```

    ## Rows: 140
    ## Columns: 22
    ## $ x      <dbl> 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.2…
    ## $ idx    <dbl> 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, …
    ## $ L      <dbl> 0.1898058, 0.1511218, 0.1693629, 0.1348453, 0.2009348, 0.159982…
    ## $ W      <dbl> 0.03421154, 0.04636061, 0.03982547, 0.03252195, 0.04407102, 0.0…
    ## $ U_0    <dbl> 1.859988, 2.232010, 2.037526, 2.445058, 1.697920, 1.964563, 2.3…
    ## $ N_p    <dbl> 1600067, 2215857, 1707729, 2076161, 1945272, 1822635, 2364952, …
    ## $ k_f    <dbl> 0.08322124, 0.11122740, 0.08674231, 0.12083851, 0.09041236, 0.0…
    ## $ T_f    <dbl> 300.1695, 243.2194, 289.8267, 357.6900, 251.8989, 279.8404, 260…
    ## $ rho_f  <dbl> 1.1627025, 1.1319406, 1.1019925, 1.2267571, 1.4408823, 0.963726…
    ## $ mu_f   <dbl> 0.00001519285, 0.00001840742, 0.00002177345, 0.00002230214, 0.0…
    ## $ lam_f  <dbl> 0.03158350, 0.02590530, 0.03487354, 0.03700987, 0.03557159, 0.0…
    ## $ C_fp   <dbl> 1062.3567, 1113.6519, 951.6687, 997.6194, 936.8270, 1223.7923, …
    ## $ rho_p  <dbl> 8415.812, 10648.082, 10805.811, 10965.876, 7819.270, 7372.629, …
    ## $ d_p    <dbl> 0.000010737636, 0.000011005493, 0.000012448398, 0.000009729835,…
    ## $ C_pv   <dbl> 467.6986, 382.8730, 528.5409, 462.5276, 413.8601, 505.5510, 552…
    ## $ h      <dbl> 6279.242, 4666.593, 6147.515, 4920.612, 6018.550, 5356.113, 529…
    ## $ I_0    <dbl> 7876978, 6551358, 6121350, 6363488, 8512473, 7011572, 8268366, …
    ## $ eps_p  <dbl> 0.4426710, 0.3247988, 0.4027115, 0.3890929, 0.4388801, 0.336167…
    ## $ avg_q  <dbl> 689522.7, 684218.2, 619206.2, 1070186.0, 577245.1, 648248.9, 70…
    ## $ avg_T  <dbl> 485.0239, 291.3887, 401.6959, 447.3889, 392.5981, 401.3814, 360…
    ## $ rms_T  <dbl> 7.613507, 4.185764, 5.612525, 4.475737, 6.945722, 7.579457, 4.1…
    ## $ T_norm <dbl> 0.6158335, 0.1980487, 0.3859864, 0.2507726, 0.5585543, 0.434322…

``` r
summary(df_psaap)
```

    ##        x               idx           L                W          
    ##  Min.   :0.2500   Min.   : 1   Min.   :0.1292   Min.   :0.03198  
    ##  1st Qu.:0.4375   1st Qu.: 9   1st Qu.:0.1448   1st Qu.:0.03539  
    ##  Median :0.6250   Median :18   Median :0.1623   Median :0.03983  
    ##  Mean   :0.6250   Mean   :18   Mean   :0.1631   Mean   :0.04022  
    ##  3rd Qu.:0.8125   3rd Qu.:27   3rd Qu.:0.1819   3rd Qu.:0.04482  
    ##  Max.   :1.0000   Max.   :35   Max.   :0.2009   Max.   :0.04960  
    ##       U_0             N_p               k_f               T_f       
    ##  Min.   :1.667   Min.   :1527347   Min.   :0.07954   Min.   :241.9  
    ##  1st Qu.:1.846   1st Qu.:1707729   1st Qu.:0.08674   1st Qu.:262.3  
    ##  Median :2.075   Median :1909414   Median :0.09822   Median :291.4  
    ##  Mean   :2.094   Mean   :1929614   Mean   :0.09964   Mean   :298.3  
    ##  3rd Qu.:2.340   3rd Qu.:2154872   3rd Qu.:0.11123   3rd Qu.:331.7  
    ##  Max.   :2.583   Max.   :2387055   Max.   :0.12360   Max.   :370.5  
    ##      rho_f             mu_f                lam_f              C_fp       
    ##  Min.   :0.9637   Min.   :0.00001519   Min.   :0.02393   Min.   : 813.2  
    ##  1st Qu.:1.0728   1st Qu.:0.00001672   1st Qu.:0.02642   1st Qu.: 922.2  
    ##  Median :1.1943   Median :0.00001893   Median :0.02976   Median :1013.4  
    ##  Mean   :1.2059   Mean   :0.00001902   Mean   :0.03033   Mean   :1025.0  
    ##  3rd Qu.:1.3358   3rd Qu.:0.00002126   3rd Qu.:0.03352   3rd Qu.:1131.3  
    ##  Max.   :1.4871   Max.   :0.00002340   Max.   :0.03762   Max.   :1262.9  
    ##      rho_p            d_p                   C_pv             h       
    ##  Min.   : 7159   Min.   :0.000008497   Min.   :362.2   Min.   :4569  
    ##  1st Qu.: 8053   1st Qu.:0.000009493   1st Qu.:413.9   1st Qu.:5134  
    ##  Median : 9058   Median :0.000010606   Median :462.5   Median :5830  
    ##  Mean   : 9144   Mean   :0.000010679   Mean   :464.8   Mean   :5820  
    ##  3rd Qu.:10339   3rd Qu.:0.000011850   3rd Qu.:516.9   3rd Qu.:6414  
    ##  Max.   :11128   Max.   :0.000013077   Max.   :565.0   Max.   :7056  
    ##       I_0              eps_p            avg_q             avg_T      
    ##  Min.   :5664363   Min.   :0.3193   Min.   : 335025   Min.   :291.4  
    ##  1st Qu.:6363488   1st Qu.:0.3540   1st Qu.: 619232   1st Qu.:423.0  
    ##  Median :6943899   Median :0.3958   Median : 689560   Median :491.3  
    ##  Mean   :7095833   Mean   :0.4018   Mean   : 777490   Mean   :513.0  
    ##  3rd Qu.:7953745   3rd Qu.:0.4427   3rd Qu.: 978892   3rd Qu.:582.3  
    ##  Max.   :8849196   Max.   :0.4950   Max.   :1498542   Max.   :938.2  
    ##      rms_T           T_norm      
    ##  Min.   :3.387   Min.   :0.1215  
    ##  1st Qu.:4.937   1st Qu.:0.3889  
    ##  Median :5.698   Median :0.6328  
    ##  Mean   :5.961   Mean   :0.7360  
    ##  3rd Qu.:6.948   3rd Qu.:0.9795  
    ##  Max.   :9.254   Max.   :2.2840

``` r
colSums(is.na(df_psaap))
```

    ##      x    idx      L      W    U_0    N_p    k_f    T_f  rho_f   mu_f  lam_f 
    ##      0      0      0      0      0      0      0      0      0      0      0 
    ##   C_fp  rho_p    d_p   C_pv      h    I_0  eps_p  avg_q  avg_T  rms_T T_norm 
    ##      0      0      0      0      0      0      0      0      0      0      0

``` r
sort(unique(df_psaap$idx))
```

    ##  [1]  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25
    ## [26] 26 27 28 29 30 31 32 33 34 35

``` r
df_initial_summary <-
  df_psaap %>%
  summarize(
    observations = n(),
    simulations = n_distinct(idx),
    variables = ncol(df_psaap),
    missing_values = sum(is.na(df_psaap)),
    min_x = min(x),
    max_x = max(x),
    min_T_norm = min(T_norm),
    max_T_norm = max(T_norm),
    mean_T_norm = mean(T_norm),
    sd_T_norm = sd(T_norm)
  )

df_initial_summary %>%
  knitr::kable(digits = 5)
```

| observations | simulations | variables | missing_values | min_x | max_x | min_T_norm | max_T_norm | mean_T_norm | sd_T_norm |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 140 | 35 | 22 | 0 | 0.25 | 1 | 0.12151 | 2.28403 | 0.73601 | 0.44301 |

``` r
df_simulation_counts <-
  df_psaap %>%
  count(idx, name = "observations")

df_simulation_counts %>%
  knitr::kable()
```

| idx | observations |
|----:|-------------:|
|   1 |            4 |
|   2 |            4 |
|   3 |            4 |
|   4 |            4 |
|   5 |            4 |
|   6 |            4 |
|   7 |            4 |
|   8 |            4 |
|   9 |            4 |
|  10 |            4 |
|  11 |            4 |
|  12 |            4 |
|  13 |            4 |
|  14 |            4 |
|  15 |            4 |
|  16 |            4 |
|  17 |            4 |
|  18 |            4 |
|  19 |            4 |
|  20 |            4 |
|  21 |            4 |
|  22 |            4 |
|  23 |            4 |
|  24 |            4 |
|  25 |            4 |
|  26 |            4 |
|  27 |            4 |
|  28 |            4 |
|  29 |            4 |
|  30 |            4 |
|  31 |            4 |
|  32 |            4 |
|  33 |            4 |
|  34 |            4 |
|  35 |            4 |

``` r
df_simulation_counts %>%
  summarize(
    minimum_observations = min(observations),
    maximum_observations = max(observations),
    mean_observations = mean(observations)
  ) %>%
  knitr::kable()
```

| minimum_observations | maximum_observations | mean_observations |
|---------------------:|---------------------:|------------------:|
|                    4 |                    4 |                 4 |

``` r
df_temperature_check <-
  df_psaap %>%
  mutate(
    calculated_T_norm = (avg_T - T_f) / T_f,
    absolute_difference =
      abs(T_norm - calculated_T_norm)
  ) %>%
  summarize(
    mean_absolute_difference =
      mean(absolute_difference),
    maximum_absolute_difference =
      max(absolute_difference)
  )

df_temperature_check %>%
  knitr::kable(digits = 8)
```

| mean_absolute_difference | maximum_absolute_difference |
|-------------------------:|----------------------------:|
|                        0 |                           0 |

**Observations:**

- The dataset contains 140 observations collected from 35 different
  simulations.

- Each simulation is identified by `idx` and contains temperature
  measurements taken at different locations along the channel.

- The dataset contains 22 variables, including inputs describing the
  fluid, particles, geometry, and flow conditions.

- Channel location ranges from 0.25 to 1.

- The normalized temperature rise ranges from approximately 0.12151 to
  2.28403.

- The mean normalized temperature rise is approximately 0.73601.

- There are 0 missing values in the dataset.

- I also checked how closely the provided normalized temperature rise
  agrees with the value calculated using the average fluid temperature
  and fluid inlet temperature.

- The maximum absolute difference is 6.661e-16. This check helps us
  understand the numerical relationship between these variables.

- We are mainly interested in `T_norm` because it tells us how much the
  fluid temperature has changed relative to its initial temperature.

- Although the dataset contains many observations, measurements from the
  same simulation are related to each other. We therefore need to
  distinguish between individual measurements and independent simulation
  runs when evaluating our models.

The important variables in this dataset are:

| Variable | Category | Meaning                           |
|----------|----------|-----------------------------------|
| `x`      | Spatial  | Channel location                  |
| `idx`    | Metadata | Simulation run                    |
| `L`      | Input    | Channel length                    |
| `W`      | Input    | Channel width                     |
| `U_0`    | Input    | Bulk velocity                     |
| `N_p`    | Input    | Number of particles               |
| `k_f`    | Input    | Turbulence level                  |
| `T_f`    | Input    | Fluid inlet temperature           |
| `rho_f`  | Input    | Fluid density                     |
| `mu_f`   | Input    | Fluid viscosity                   |
| `lam_f`  | Input    | Fluid conductivity                |
| `C_fp`   | Input    | Fluid isobaric heat capacity      |
| `rho_p`  | Input    | Particle density                  |
| `d_p`    | Input    | Particle diameter                 |
| `C_pv`   | Input    | Particle isochoric heat capacity  |
| `h`      | Input    | Convection coefficient            |
| `I_0`    | Input    | Radiation intensity               |
| `eps_p`  | Input    | Radiation absorption coefficient  |
| `avg_q`  | Output   | Plane-averaged heat flux          |
| `avg_T`  | Output   | Plane-averaged fluid temperature  |
| `rms_T`  | Output   | Plane-rms fluid temperature       |
| `T_norm` | Output   | Normalized fluid temperature rise |

The primary output of interest is

$$
T_{norm} = \frac{avg\_T - T_f}{T_f}.
$$

This is the normalized, dimensionless temperature rise of the fluid due
to heat transfer. These measurements are taken at locations `x` along a
column of fluid for different experimental settings.

### **q2** Visualize `T_norm` against `x`. Note that there are multiple simulations at different values of the Input variables: Each simulation result is identified by a different value of `idx`.

``` r
df_psaap %>%
  ggplot(
    mapping = aes(
      x = x,
      y = T_norm,
      group = idx,
      color = factor(idx)
    )
  ) +
  geom_line(linewidth = 0.8) +
  geom_point(size = 1.2) +
  labs(
    title = "Normalized Temperature Rise Along the Channel",
    x = "Channel location",
    y = "Normalized temperature rise",
    color = "Simulation"
  ) +
  theme_minimal() +
  theme(legend.position = "none")
```

![](c11-psaap-assignment_files/figure-gfm/q2-task-1.png)<!-- -->

Each line represents a different simulation. Connecting observations
within the same simulation allows us to see how temperature changes as
the fluid travels through the channel without connecting unrelated
measurements.

I also created a faceted visualization to make it easier to examine the
individual simulation trends.

``` r
df_psaap %>%
  ggplot(
    mapping = aes(
      x = x,
      y = T_norm
    )
  ) +
  geom_line(
    color = "steelblue",
    linewidth = 0.8
  ) +
  geom_point(size = 1) +
  facet_wrap(~ idx, ncol = 6) +
  labs(
    title = "Temperature Profiles for Individual Simulations",
    x = "Channel location",
    y = "Normalized temperature rise"
  ) +
  theme_minimal()
```

![](c11-psaap-assignment_files/figure-gfm/q2-faceted-1.png)<!-- -->

To support my observations about the direction and magnitude of the
temperature changes, I calculated a linear regression slope separately
for each simulation that has more than one distinct channel location.

``` r
df_simulation_slopes <-
  df_psaap %>%
  group_by(idx) %>%
  summarize(
    slope = if (n_distinct(x) > 1) {
      coef(lm(T_norm ~ x))[["x"]]
    } else {
      NA_real_
    },
    correlation = if (n_distinct(x) > 1 && sd(T_norm) > 0) {
      cor(x, T_norm)
    } else {
      NA_real_
    },
    inlet_T_norm = T_norm[which.min(x)],
    outlet_T_norm = T_norm[which.max(x)],
    temperature_change =
      outlet_T_norm - inlet_T_norm,
    .groups = "drop"
  )

df_simulation_slopes %>%
  knitr::kable(digits = 5)
```

| idx |   slope | correlation | inlet_T_norm | outlet_T_norm | temperature_change |
|----:|--------:|------------:|-------------:|--------------:|-------------------:|
|   1 | 1.51441 |     0.99666 |      0.61583 |       1.75529 |            1.13945 |
|   2 | 0.66652 |     0.99856 |      0.19805 |       0.69864 |            0.50059 |
|   3 | 1.11146 |     0.99734 |      0.38599 |       1.22172 |            0.83573 |
|   4 | 0.81822 |     0.99813 |      0.25077 |       0.86555 |            0.61478 |
|   5 | 1.40412 |     0.99698 |      0.55855 |       1.61472 |            1.05617 |
|   6 | 1.19458 |     0.99723 |      0.43432 |       1.33265 |            0.89833 |
|   7 | 1.07716 |     0.99762 |      0.38281 |       1.19255 |            0.80974 |
|   8 | 0.58691 |     0.99879 |      0.17087 |       0.61157 |            0.44070 |
|   9 | 0.59551 |     0.99880 |      0.17710 |       0.62426 |            0.44716 |
|  10 | 1.38827 |     0.99687 |      0.54466 |       1.58899 |            1.04433 |
|  11 | 0.47677 |     0.99916 |      0.14084 |       0.49871 |            0.35787 |
|  12 | 0.45358 |     0.99919 |      0.12497 |       0.46542 |            0.34045 |
|  13 | 1.02155 |     0.99775 |      0.36007 |       1.12791 |            0.76784 |
|  14 | 0.76491 |     0.99824 |      0.23383 |       0.80849 |            0.57465 |
|  15 | 1.91313 |     0.99587 |      0.84355 |       2.28403 |            1.44048 |
|  16 | 1.32952 |     0.99689 |      0.50222 |       1.50234 |            1.00013 |
|  17 | 0.56158 |     0.99887 |      0.16267 |       0.58431 |            0.42164 |
|  18 | 0.81781 |     0.99820 |      0.27063 |       0.88506 |            0.61444 |
|  19 | 1.76255 |     0.99593 |      0.72560 |       2.05261 |            1.32701 |
|  20 | 0.90790 |     0.99783 |      0.29654 |       0.97889 |            0.68235 |
|  21 | 0.98911 |     0.99782 |      0.34487 |       1.08829 |            0.74341 |
|  22 | 0.96038 |     0.99783 |      0.32468 |       1.04648 |            0.72180 |
|  23 | 1.12776 |     0.99749 |      0.41557 |       1.26346 |            0.84788 |
|  24 | 0.43963 |     0.99923 |      0.12151 |       0.45149 |            0.32997 |
|  25 | 1.35642 |     0.99707 |      0.52606 |       1.54626 |            1.02019 |
|  26 | 0.62748 |     0.99875 |      0.19252 |       0.66371 |            0.47119 |
|  27 | 0.81805 |     0.99819 |      0.26218 |       0.87680 |            0.61462 |
|  28 | 1.11611 |     0.99730 |      0.39159 |       1.23085 |            0.83926 |
|  29 | 0.48997 |     0.99912 |      0.14445 |       0.51225 |            0.36779 |
|  30 | 0.62322 |     0.99876 |      0.19446 |       0.66244 |            0.46798 |
|  31 | 1.36812 |     0.99684 |      0.52777 |       1.55697 |            1.02920 |
|  32 | 0.84486 |     0.99810 |      0.27687 |       0.91169 |            0.63482 |
|  33 | 1.43792 |     0.99653 |      0.54807 |       1.63007 |            1.08200 |
|  34 | 0.75912 |     0.99830 |      0.23049 |       0.80077 |            0.57028 |
|  35 | 0.96805 |     0.99772 |      0.32275 |       1.05039 |            0.72764 |

``` r
df_slope_summary <-
  df_simulation_slopes %>%
  summarize(
    simulations = n(),
    estimable_slopes = sum(is.finite(slope)),
    positive_slopes = sum(slope > 0, na.rm = TRUE),
    negative_slopes = sum(slope < 0, na.rm = TRUE),
    median_slope = median(slope, na.rm = TRUE),
    minimum_slope = min(slope, na.rm = TRUE),
    maximum_slope = max(slope, na.rm = TRUE),
    positive_temperature_changes =
      sum(temperature_change > 0, na.rm = TRUE)
  )

df_slope_summary %>%
  knitr::kable(digits = 5)
```

| simulations | estimable_slopes | positive_slopes | negative_slopes | median_slope | minimum_slope | maximum_slope | positive_temperature_changes |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 35 | 35 | 35 | 0 | 0.96038 | 0.43963 | 1.91313 | 35 |

``` r
df_simulation_slopes %>%
  filter(is.finite(slope)) %>%
  ggplot(
    mapping = aes(
      x = reorder(factor(idx), slope),
      y = slope
    )
  ) +
  geom_col(fill = "steelblue") +
  geom_hline(
    yintercept = 0,
    linetype = "dashed"
  ) +
  coord_flip() +
  labs(
    title = "Temperature Rise Slopes Across Simulations",
    x = "Simulation",
    y = "Regression slope"
  ) +
  theme_minimal()
```

![](c11-psaap-assignment_files/figure-gfm/q2-slope-plot-1.png)<!-- -->

**Observations:**

- The visualizations show how the relationship between channel location
  and normalized temperature rise differs across simulations.

- Of the 35 simulations with estimable regression slopes, 35 have
  positive slopes.

- The median regression slope across these simulations is approximately
  0.96038.

- The slopes range from 0.43963 to 1.91313.

- This variation shows that the rate at which the fluid heats up is not
  identical for every simulation.

- A positive slope is physically reasonable because the fluid and
  suspended particles have been exposed to the heating process for
  longer as they move downstream.

- However, channel location alone cannot explain all the variation in
  temperature rise because the simulations also differ in their physical
  input variables.

- The faceted visualization helps separate the individual simulation
  profiles, while the slope comparison makes it easier to quantify
  differences between them.

- These observations suggest that channel location is a reasonable
  starting predictor but that including other physical variables may
  improve our predictions.

## Modeling

The following chunk will split the data into training and validation
sets.

``` r
# the simulations are already randomized by idx

df_train <-
  df_psaap %>%
  filter(idx %in% 1:20)

df_validate <-
  df_psaap %>%
  filter(idx %in% 21:36)
```

I retained the original training and validation split specified in the
assignment.

``` r
df_excluded <-
  df_psaap %>%
  filter(!idx %in% 1:36)

df_split_summary <-
  tibble(
    dataset = c(
      "Training",
      "Validation",
      "Outside specified split"
    ),
    observations = c(
      nrow(df_train),
      nrow(df_validate),
      nrow(df_excluded)
    ),
    simulations = c(
      n_distinct(df_train$idx),
      n_distinct(df_validate$idx),
      n_distinct(df_excluded$idx)
    )
  )

df_split_summary %>%
  knitr::kable()
```

| dataset                 | observations | simulations |
|:------------------------|-------------:|------------:|
| Training                |           80 |          20 |
| Validation              |           60 |          15 |
| Outside specified split |            0 |           0 |

``` r
df_excluded %>%
  count(idx) %>%
  knitr::kable()
```

| idx |   n |
|----:|----:|

``` r
intersect(
  unique(df_train$idx),
  unique(df_validate$idx)
)
```

    ## numeric(0)

The training dataset contains 20 simulations, and the validation dataset
contains 15 simulations.

There are 0 observations outside the specified split. These observations
are not used to train or evaluate the regression models.

Splitting the dataset by simulation identifier rather than randomly
splitting individual rows prevents observations from the same simulation
from appearing in both the training and validation datasets.

One of the key decisions we must make in modeling is choosing predictors
from our observations to include in the model. Ideally, we should have
some intuition for why these predictors are reasonable to include.

For instance, location along the flow `x` tends to affect the
temperature rise `T_norm`. This is because fluid downstream has been
exposed to the heating process for longer and is likely to be at a
higher temperature.

Reasoning about our variables can help us avoid including inappropriate
predictors in our models.

### **q3** The following code chunk fits a few different models. Compute a measure of model accuracy for each model on `df_validate`, and compare their performance.

``` r
fit_baseline <-
  df_train %>%
  lm(formula = T_norm ~ x)

fit_cheat <-
  df_train %>%
  lm(formula = T_norm ~ avg_T)

fit_nonphysical <-
  df_train %>%
  lm(formula = T_norm ~ idx)
```

I used root mean squared error, mean absolute error, and validation
R-squared to compare the three models.

RMSE is calculated as

$$
RMSE = \sqrt{
\frac{1}{n}
\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
}.
$$

MAE is calculated as

$$
MAE =
\frac{1}{n}
\sum_{i=1}^{n}|y_i-\hat{y}_i|.
$$

Both metrics measure prediction error. Smaller values indicate more
accurate predictions, while RMSE gives greater weight to large errors.

``` r
df_q3_accuracy <-
  bind_rows(
    model_accuracy(
      df_validate,
      fit_baseline,
      "Baseline: x"
    ),
    model_accuracy(
      df_validate,
      fit_cheat,
      "Cheating: avg_T"
    ),
    model_accuracy(
      df_validate,
      fit_nonphysical,
      "Nonphysical: idx"
    )
  ) %>%
  arrange(RMSE)

df_q3_accuracy %>%
  knitr::kable(digits = 6)
```

| model            |     RMSE |      MAE | R_squared |
|:-----------------|---------:|---------:|----------:|
| Cheating: avg_T  | 0.231771 | 0.192072 |  0.617778 |
| Baseline: x      | 0.284478 | 0.230284 |  0.424170 |
| Nonphysical: idx | 0.398813 | 0.342680 | -0.131712 |

``` r
df_q3_accuracy %>%
  ggplot(
    mapping = aes(
      x = reorder(model, RMSE),
      y = RMSE
    )
  ) +
  geom_col(fill = "steelblue") +
  coord_flip() +
  labs(
    title = "Validation Error Across Regression Models",
    x = "Regression model",
    y = "Root mean squared error"
  ) +
  theme_minimal()
```

![](c11-psaap-assignment_files/figure-gfm/q3-rmse-plot-1.png)<!-- -->

``` r
df_q3_predictions <-
  bind_rows(
    df_validate %>%
      mutate(
        predicted = predict(
          fit_baseline,
          newdata = df_validate
        ),
        model = "Baseline: x"
      ),
    df_validate %>%
      mutate(
        predicted = predict(
          fit_cheat,
          newdata = df_validate
        ),
        model = "Cheating: avg_T"
      ),
    df_validate %>%
      mutate(
        predicted = predict(
          fit_nonphysical,
          newdata = df_validate
        ),
        model = "Nonphysical: idx"
      )
  )

df_q3_predictions %>%
  ggplot(
    mapping = aes(
      x = T_norm,
      y = predicted
    )
  ) +
  geom_abline(
    slope = 1,
    intercept = 0,
    color = "gray50",
    linetype = "dashed"
  ) +
  geom_point(
    alpha = 0.5,
    color = "steelblue"
  ) +
  facet_wrap(~ model) +
  coord_equal() +
  labs(
    title = "Predicted versus Actual Temperature Rise",
    x = "Actual T_norm",
    y = "Predicted T_norm"
  ) +
  theme_minimal()
```

![](c11-psaap-assignment_files/figure-gfm/q3-predictions-1.png)<!-- -->

``` r
tibble(
  predictor = c("x", "avg_T", "idx"),
  correlation_with_T_norm = c(
    cor(df_train$x, df_train$T_norm),
    cor(df_train$avg_T, df_train$T_norm),
    cor(df_train$idx, df_train$T_norm)
  )
) %>%
  knitr::kable(digits = 5)
```

| predictor | correlation_with_T_norm |
|:----------|------------------------:|
| x         |                 0.59023 |
| avg_T     |                 0.88127 |
| idx       |                 0.03608 |

**Observations:**

- Which model is most accurate? Which is least accurate?

  - Based on the validation RMSE, the most accurate model is Cheating:
    avg_T, with an RMSE of 0.231771.

  - The least accurate model is Nonphysical: idx, with an RMSE of
    0.398813.

  - The `idx` model has a negative validation R-squared (-0.1317). Under
    the definition used here, it has greater squared prediction error
    than predicting the mean of the validation responses for every
    observation. That mean is a descriptive benchmark, not a model that
    could be used prospectively.

  - The predicted versus actual plots show how closely the predictions
    follow the diagonal line representing perfect predictions.

  - However, prediction accuracy alone is not enough to determine which
    model is appropriate for an engineering application.

- What Category of variable is `avg_T`? Why is it such an effective
  predictor?

  - `avg_T` is an output variable representing the plane-averaged fluid
    temperature.

  - It is directly involved in calculating normalized temperature rise
    using `(avg_T - T_f) / T_f`.

  - Therefore, it contains information about the quantity that we are
    trying to predict.

  - This direct mathematical relationship explains why it can be an
    effective predictor, although differences in `T_f` prevent it from
    necessarily predicting `T_norm` perfectly on its own.

- Would we have access to `avg_T` if we were trying to predict a new
  value of `T_norm`? Is `avg_T` a valid predictor?

  - We would generally not have access to the average fluid temperature
    before running a new simulation or measuring the output of the
    physical device.

  - Using `avg_T` to predict `T_norm` in advance would introduce target
    leakage because the predictor contains information about the output.

  - If we already knew both `avg_T` and `T_f`, we could directly
    calculate `T_norm` without needing a regression model.

  - Therefore, I would not use `avg_T` as a predictor for prospective
    engineering design.

- What Category of variable is `idx`? Does it have any physical meaning?

  - `idx` is a metadata variable that identifies the simulation run.

  - It does not represent a physical property of the fluid or the
    device.

  - A relationship between `idx` and temperature rise could result from
    the particular ordering of the simulations rather than a meaningful
    physical mechanism.

  - The validation simulation identifiers are also outside the range of
    the training simulation identifiers, so this model is extrapolating
    along an arbitrary numerical index.

  - I would not use `idx` as an engineering predictor because changing
    the simulation number does not physically change the temperature.

### **q4** Interpret this model

Interpret the following model by answering the questions below.

*Note*: The `-` syntax in R formulas allows us to exclude columns from
fitting. So `T_norm ~ . - x` would fit on all columns except `x`.

``` r
fit_q4 <-
  df_train %>%
  lm(
    formula =
      T_norm ~ . - idx - avg_q - avg_T - rms_T
  )

summary(fit_q4)
```

    ## 
    ## Call:
    ## lm(formula = T_norm ~ . - idx - avg_q - avg_T - rms_T, data = .)
    ## 
    ## Residuals:
    ##      Min       1Q   Median       3Q      Max 
    ## -0.31956 -0.06139  0.00496  0.05931  0.35718 
    ## 
    ## Coefficients:
    ##                       Estimate         Std. Error t value             Pr(>|t|)
    ## (Intercept)     -0.00303289725      1.65586482410  -0.002             0.998544
    ## x                1.01832339454      0.05607400807  18.160 < 0.0000000000000002
    ## L                3.96121759239      0.93618655070   4.231          0.000078062
    ## W              -37.14630956929      6.39362692046  -5.810          0.000000233
    ## U_0             -0.32573177213      0.11355951492  -2.868             0.005633
    ## N_p              0.00000027226      0.00000013822   1.970             0.053334
    ## k_f              2.54701248124      2.12845142837   1.197             0.235999
    ## T_f             -0.00037914363      0.00117279361  -0.323             0.747569
    ## rho_f           -0.56161811346      0.32095783531  -1.750             0.085097
    ## mu_f         -8253.63498758873  14679.72650562693  -0.562             0.575975
    ## lam_f           -4.67892005819     11.13270633697  -0.420             0.675730
    ## C_fp            -0.00065919822      0.00032044601  -2.057             0.043887
    ## rho_p            0.00000563968      0.00001836977   0.307             0.759865
    ## d_p         123636.10747539978  44925.76901615250   2.752             0.007757
    ## C_pv            -0.00072427342      0.00037245015  -1.945             0.056361
    ## h                0.00000140659      0.00004870738   0.029             0.977054
    ## I_0              0.00000015999      0.00000004286   3.733             0.000413
    ## eps_p            1.10687686463      1.10061092333   1.006             0.318472
    ##                
    ## (Intercept)    
    ## x           ***
    ## L           ***
    ## W           ***
    ## U_0         ** 
    ## N_p         .  
    ## k_f            
    ## T_f            
    ## rho_f       .  
    ## mu_f           
    ## lam_f          
    ## C_fp        *  
    ## rho_p          
    ## d_p         ** 
    ## C_pv        .  
    ## h              
    ## I_0         ***
    ## eps_p          
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 0.1402 on 62 degrees of freedom
    ## Multiple R-squared:  0.9345, Adjusted R-squared:  0.9165 
    ## F-statistic: 52.04 on 17 and 62 DF,  p-value: < 0.00000000000000022

``` r
df_q4_coefficients <-
  tidy(
    fit_q4,
    conf.int = TRUE,
    conf.level = 0.95
  ) %>%
  mutate(
    statistically_significant =
      !is.na(p.value) & p.value < 0.05
  )

df_q4_coefficients %>%
  knitr::kable(digits = 7)
```

| term | estimate | std.error | statistic | p.value | conf.low | conf.high | statistically_significant |
|:---|---:|---:|---:|---:|---:|---:|:---|
| (Intercept) | -0.0030329 | 1.6558648 | -0.0018316 | 0.9985445 | -3.3130595 | 3.3069937 | FALSE |
| x | 1.0183234 | 0.0560740 | 18.1603461 | 0.0000000 | 0.9062330 | 1.1304137 | TRUE |
| L | 3.9612176 | 0.9361866 | 4.2312268 | 0.0000781 | 2.0898073 | 5.8326278 | TRUE |
| W | -37.1463096 | 6.3936269 | -5.8098963 | 0.0000002 | -49.9269877 | -24.3656315 | TRUE |
| U_0 | -0.3257318 | 0.1135595 | -2.8683794 | 0.0056326 | -0.5527340 | -0.0987295 | TRUE |
| N_p | 0.0000003 | 0.0000001 | 1.9697909 | 0.0533338 | 0.0000000 | 0.0000005 | FALSE |
| k_f | 2.5470125 | 2.1284514 | 1.1966505 | 0.2359987 | -1.7077013 | 6.8017263 | FALSE |
| T_f | -0.0003791 | 0.0011728 | -0.3232825 | 0.7475692 | -0.0027235 | 0.0019652 | FALSE |
| rho_f | -0.5616181 | 0.3209578 | -1.7498190 | 0.0850974 | -1.2032037 | 0.0799675 | FALSE |
| mu_f | -8253.6349876 | 14679.7265056 | -0.5622472 | 0.5759748 | -37597.9901502 | 21090.7201750 | FALSE |
| lam_f | -4.6789201 | 11.1327063 | -0.4202859 | 0.6757297 | -26.9328829 | 17.5750428 | FALSE |
| C_fp | -0.0006592 | 0.0003204 | -2.0571272 | 0.0438869 | -0.0012998 | -0.0000186 | TRUE |
| rho_p | 0.0000056 | 0.0000184 | 0.3070089 | 0.7598654 | -0.0000311 | 0.0000424 | FALSE |
| d_p | 123636.1074754 | 44925.7690162 | 2.7520087 | 0.0077573 | 33830.7748313 | 213441.4401195 | TRUE |
| C_pv | -0.0007243 | 0.0003725 | -1.9446185 | 0.0563607 | -0.0014688 | 0.0000202 | FALSE |
| h | 0.0000014 | 0.0000487 | 0.0288785 | 0.9770543 | -0.0000960 | 0.0000988 | FALSE |
| I_0 | 0.0000002 | 0.0000000 | 3.7330567 | 0.0004132 | 0.0000001 | 0.0000002 | TRUE |
| eps_p | 1.1068769 | 1.1006109 | 1.0056931 | 0.3184722 | -1.0932130 | 3.3069668 | FALSE |

``` r
glance(fit_q4) %>%
  select(
    r.squared,
    adj.r.squared,
    sigma,
    statistic,
    p.value,
    df,
    df.residual,
    nobs
  ) %>%
  knitr::kable(digits = 6)
```

| r.squared | adj.r.squared |    sigma | statistic | p.value |  df | df.residual | nobs |
|----------:|--------------:|---------:|----------:|--------:|----:|------------:|-----:|
|  0.934507 |       0.91655 | 0.140185 |  52.03954 |       0 |  17 |          62 |   80 |

``` r
tibble(
  estimated_rank = fit_q4$rank,
  model_matrix_columns =
    ncol(model.matrix(fit_q4))
) %>%
  knitr::kable()
```

| estimated_rank | model_matrix_columns |
|---------------:|---------------------:|
|             18 |                   18 |

``` r
alias(fit_q4)
```

    ## Model :
    ## T_norm ~ (x + idx + L + W + U_0 + N_p + k_f + T_f + rho_f + mu_f + 
    ##     lam_f + C_fp + rho_p + d_p + C_pv + h + I_0 + eps_p + avg_q + 
    ##     avg_T + rms_T) - idx - avg_q - avg_T - rms_T

I used a significance threshold of 0.05 to examine which regression
coefficients are statistically significant under the assumptions of the
fitted linear model.

``` r
df_q4_significance <-
  df_q4_coefficients %>%
  filter(term != "(Intercept)") %>%
  arrange(p.value)

df_significant <-
  df_q4_significance %>%
  filter(statistically_significant)

df_not_significant <-
  df_q4_significance %>%
  filter(
    !statistically_significant,
    !is.na(p.value)
  )

df_not_estimable <-
  tibble(
    term = names(coef(fit_q4)),
    estimate = unname(coef(fit_q4))
  ) %>%
  filter(is.na(estimate))

df_q4_significance %>%
  select(
    term,
    estimate,
    p.value,
    statistically_significant
  ) %>%
  knitr::kable(digits = 8)
```

| term  |        estimate |    p.value | statistically_significant |
|:------|----------------:|-----------:|:--------------------------|
| x     |      1.01832339 | 0.00000000 | TRUE                      |
| W     |    -37.14630957 | 0.00000023 | TRUE                      |
| L     |      3.96121759 | 0.00007806 | TRUE                      |
| I_0   |      0.00000016 | 0.00041323 | TRUE                      |
| U_0   |     -0.32573177 | 0.00563262 | TRUE                      |
| d_p   | 123636.10747540 | 0.00775728 | TRUE                      |
| C_fp  |     -0.00065920 | 0.04388686 | TRUE                      |
| N_p   |      0.00000027 | 0.05333377 | FALSE                     |
| C_pv  |     -0.00072427 | 0.05636066 | FALSE                     |
| rho_f |     -0.56161811 | 0.08509737 | FALSE                     |
| k_f   |      2.54701248 | 0.23599870 | FALSE                     |
| eps_p |      1.10687686 | 0.31847218 | FALSE                     |
| mu_f  |  -8253.63498759 | 0.57597484 | FALSE                     |
| lam_f |     -4.67892006 | 0.67572966 | FALSE                     |
| T_f   |     -0.00037914 | 0.74756919 | FALSE                     |
| rho_p |      0.00000564 | 0.75986543 | FALSE                     |
| h     |      0.00000141 | 0.97705427 | FALSE                     |

``` r
df_not_estimable %>%
  knitr::kable()
```

| term | estimate |
|:-----|---------:|

I also compared the standard deviations of the predictors because the
magnitude of a regression coefficient depends on the units and numerical
scale of its predictor.

``` r
predictor_names <- attr(
  terms(fit_q4),
  "term.labels"
)

df_predictor_sd <-
  df_psaap %>%
  select(all_of(predictor_names)) %>%
  summarize(across(everything(), sd)) %>%
  pivot_longer(
    cols = everything(),
    names_to = "term",
    values_to = "predictor_sd"
  )

df_q4_scaled <-
  df_predictor_sd %>%
  left_join(
    df_q4_coefficients %>%
      filter(term != "(Intercept)"),
    by = "term"
  ) %>%
  mutate(
    one_SD_effect =
      estimate * predictor_sd,
    absolute_SD_effect =
      abs(one_SD_effect)
  ) %>%
  arrange(desc(absolute_SD_effect))

df_q4_scaled %>%
  select(
    term,
    estimate,
    predictor_sd,
    one_SD_effect,
    p.value
  ) %>%
  knitr::kable(digits = 8)
```

| term  |        estimate |    predictor_sd | one_SD_effect |    p.value |
|:------|----------------:|----------------:|--------------:|-----------:|
| x     |      1.01832339 |      0.28051212 |    0.28565206 | 0.00000000 |
| W     |    -37.14630957 |      0.00536627 |   -0.19933702 | 0.00000023 |
| d_p   | 123636.10747540 |      0.00000135 |    0.16647968 | 0.00775728 |
| I_0   |      0.00000016 | 921874.36032509 |    0.14749241 | 0.00041323 |
| U_0   |     -0.32573177 |      0.27604437 |   -0.08991642 | 0.00563262 |
| rho_f |     -0.56161811 |      0.15690250 |   -0.08811928 | 0.08509737 |
| C_fp  |     -0.00065920 |    129.43228646 |   -0.08532153 | 0.04388686 |
| L     |      3.96121759 |      0.02106525 |    0.08344403 | 0.00007806 |
| N_p   |      0.00000027 | 254685.22399150 |    0.06934050 | 0.05333377 |
| eps_p |      1.10687686 |      0.05253764 |    0.05815270 | 0.31847218 |
| C_pv  |     -0.00072427 |     58.16660034 |   -0.04212852 | 0.05636066 |
| k_f   |      2.54701248 |      0.01321022 |    0.03364660 | 0.23599870 |
| mu_f  |  -8253.63498759 |      0.00000247 |   -0.02039566 | 0.57597484 |
| lam_f |     -4.67892006 |      0.00404263 |   -0.01891515 | 0.67572966 |
| T_f   |     -0.00037914 |     38.94203510 |   -0.01476462 | 0.74756919 |
| rho_p |      0.00000564 |   1235.33726140 |    0.00696691 | 0.75986543 |
| h     |      0.00000141 |    730.17963325 |    0.00102707 | 0.97705427 |

``` r
df_q4_scaled %>%
  filter(is.finite(one_SD_effect)) %>%
  ggplot(
    mapping = aes(
      x = reorder(term, one_SD_effect),
      y = one_SD_effect,
      fill = statistically_significant
    )
  ) +
  geom_col() +
  geom_hline(
    yintercept = 0,
    linetype = "dashed"
  ) +
  coord_flip() +
  scale_fill_manual(
    values = c(
      "TRUE" = "steelblue",
      "FALSE" = "gray70"
    ),
    labels = c(
      "TRUE" = "p < 0.05",
      "FALSE" = "p >= 0.05"
    )
  ) +
  labs(
    title = "Predicted Effect of a One Standard Deviation Increase",
    x = "Predictor",
    y = "Predicted change in T_norm",
    fill = "Model significance"
  ) +
  theme_minimal()
```

![](c11-psaap-assignment_files/figure-gfm/q4-scaled-plot-1.png)<!-- -->

``` r
df_x_Tf <-
  df_q4_scaled %>%
  filter(term %in% c("x", "T_f"))

df_x_Tf %>%
  select(
    term,
    estimate,
    predictor_sd,
    one_SD_effect,
    p.value
  ) %>%
  knitr::kable(digits = 8)
```

| term |    estimate | predictor_sd | one_SD_effect |   p.value |
|:-----|------------:|-------------:|--------------:|----------:|
| x    |  1.01832339 |    0.2805121 |    0.28565206 | 0.0000000 |
| T_f  | -0.00037914 |   38.9420351 |   -0.01476462 | 0.7475692 |

``` r
x_coefficient <- unname(coef(fit_q4)["x"])

Tf_coefficient <- unname(coef(fit_q4)["T_f"])

x_effect <- x_coefficient * sd(df_psaap$x)

Tf_effect <- Tf_coefficient * sd(df_psaap$T_f)
```

**Observations:**

- Which columns are excluded in the model formula above? What categories
  do these belong to? Why are these important quantities to leave out of
  the model?

  - The excluded columns are `idx`, `avg_q`, `avg_T`, and `rms_T`.

  - `idx` is a metadata variable, while the other three variables are
    simulation outputs.

  - The simulation identifier does not provide a physically meaningful
    input to the model.

  - The output variables would generally only become available after the
    simulation was performed or the device was tested.

  - In particular, `avg_T` is directly involved in calculating `T_norm`,
    so including it could introduce target leakage.

  - Removing these variables allows us to develop a model based on
    channel location and physical inputs rather than information that
    would not necessarily be available when making a new prediction.

- Which inputs are statistically significant, according to the model?

  - Using a threshold of 0.05, the statistically significant predictors
    are x, W, L, I_0, U_0, d_p, C_fp.

  - The predictors with estimable p-values that do not meet this
    threshold are N_p, C_pv, rho_f, k_f, eps_p, mu_f, lam_f, T_f, rho_p,
    h.

  - The predictors whose individual coefficients are not estimable are
    none.

  - A statistically significant coefficient indicates evidence of a
    nonzero linear association after accounting for the other predictors
    in the model, assuming the model assumptions are appropriate.

  - The measurements within each simulation are related, so the
    conventional regression p-values may not fully account for
    dependence between observations.

  - The model uses 17 predictors but only 20 distinct training
    simulations, each with four measurement locations. The 80 rows are
    not 80 independent simulation runs. This makes overfitting and
    unstable estimates of the simulation-level effects a concern, even
    though the model fits the training data well. The held-out
    simulations provide a more informative accuracy check.

  - I would therefore treat these results as exploratory rather than
    definitive evidence of physical importance.

- What is the regression coefficient for `x`? What about the regression
  coefficient for `T_f`?

  - The regression coefficient for `x` is 1.018323.

  - The regression coefficient for `T_f` is -0.0003791436.

  - An estimable coefficient describes the predicted change in
    normalized temperature rise associated with a one-unit increase in
    that variable while holding the other model predictors constant.

- What is the standard deviation of `x` in `df_psaap`? What about the
  standard deviation of `T_f`?

  - The standard deviation of `x` is approximately 0.280512.

  - The standard deviation of `T_f` is approximately 38.942035.

  - The two variables are measured on different numerical scales, so a
    one-unit change in channel location is not directly comparable to a
    one-unit change in fluid inlet temperature.

- How do these standard deviations relate to the regression coefficients
  for `x` and `T_f`?

  - Multiplying each coefficient by its predictor’s standard deviation
    gives the predicted change in `T_norm` associated with a one
    standard deviation increase in that predictor, holding the other
    predictors constant.

  - For `x`, the predicted change is approximately 0.285652.

  - For `T_f`, the predicted change is approximately -0.0147646.

  - Based on this comparison, channel location has the larger absolute
    predicted effect for a one standard deviation increase.

  - Comparing the coefficients in this way is more informative than
    comparing their raw numerical magnitudes because it accounts for
    differences in predictor scales.

  - However, it does not establish causal importance because the
    predictors may be correlated and the model is an approximation.

- Note that literally all of the inputs above have some effect on the
  output `T_norm`; so they are all significant in that sense. What does
  this tell us about the limitations of statistical significance for
  interpreting regression coefficients?

  - Statistical significance is not the same as physical significance.

  - A variable may have a meaningful effect on the physical system even
    if its regression coefficient is not statistically significant.

  - This could happen because the variable does not vary enough in the
    simulations, because the effect is nonlinear, or because its effect
    is difficult to distinguish from the effects of other predictors.

  - Statistical significance also depends on sample size, uncertainty,
    and the assumptions of the model.

  - A statistically significant variable may have a relatively small
    practical effect.

  - I would therefore consider the estimated effect sizes, uncertainty,
    physical understanding of the system, and validation performance
    rather than selecting predictors based only on their p-values.

  - To investigate physical importance more directly, I would want
    additional simulations in which individual inputs are varied
    systematically while other inputs are held fixed.

## Contrasting CI and PI

Let’s revisit the ideas of confidence intervals and prediction
intervals.

We fit a simple model to these data that only considers channel location
and ignores all other inputs. We also use the helper function
`add_uncertainties()` to add approximate confidence and prediction
intervals to the linear model.

``` r
fit_simple <-
  df_train %>%
  lm(
    data = .,
    formula = T_norm ~ x
  )

df_intervals <-
  df_train %>%
  add_uncertainties(
    fit_simple,
    interval = "confidence",
    prefix = "ci"
  ) %>%
  add_uncertainties(
    fit_simple,
    interval = "prediction",
    prefix = "pi"
  )
```

The following figure visualizes the regression confidence intervals and
prediction intervals against the quantities they are attempting to
capture.

``` r
df_intervals %>%
  select(
    T_norm,
    x,
    matches("ci|pi")
  ) %>%
  pivot_longer(
    names_to = c("method", ".value"),
    names_sep = "_",
    cols = matches("ci|pi")
  ) %>%
  ggplot(
    mapping = aes(
      x = x,
      y = fit
    )
  ) +
  geom_errorbar(
    aes(
      ymin = lwr,
      ymax = upr,
      color = method
    ),
    width = 0.05,
    linewidth = 0.7
  ) +
  geom_smooth(
    data = df_psaap %>%
      mutate(method = "ci"),
    mapping = aes(
      x = x,
      y = T_norm
    ),
    method = "lm", formula = y ~ x, se = FALSE,
    linetype = 2,
    color = "black"
  ) +
  geom_point(
    data = df_validate %>%
      mutate(method = "pi"),
    mapping = aes(
      x = x,
      y = T_norm
    ),
    size = 0.5
  ) +
  facet_grid(~ method) +
  theme_minimal() +
  labs(
    x = "Channel Location (-)",
    y = "Normalized Temperature Rise (-)"
  )
```

![](c11-psaap-assignment_files/figure-gfm/data-simple-model-vis-1.png)<!-- -->

Under the `ci` facet, we have the regression confidence intervals and
the mean trend computed with all the data. Under the `pi` facet, we have
the regression prediction intervals and the validation observations.

The mean trend from all the data is included as a descriptive reference
rather than an independent validation result.

``` r
df_simple_widths <-
  df_intervals %>%
  summarize(
    mean_CI_width = mean(ci_upr - ci_lwr),
    mean_PI_width = mean(pi_upr - pi_lwr)
  )

df_simple_widths %>%
  knitr::kable(digits = 6)
```

| mean_CI_width | mean_PI_width |
|--------------:|--------------:|
|      0.242958 |      1.589195 |

**Observations:**

- The mean confidence interval width is 0.242958.

- The mean prediction interval width is 1.589195.

- Prediction intervals account for both uncertainty in the estimated
  mean and variation among individual observations.

- Confidence intervals only describe uncertainty associated with the
  estimated mean response.

- This explains why prediction intervals are wider than confidence
  intervals.

**Punchline:**

- Confidence intervals are meant to capture the mean trend.
- Prediction intervals are meant to capture new observations.

Both CI and PI are a quantification of the uncertainty in our model, but
the two intervals are designed to answer different questions.

Since CI and PI quantify uncertainty, they may narrow when the model
becomes more accurate. However, narrower intervals are only useful if
they still provide appropriate coverage of the quantity being predicted.

### **q5** Construct a predicted versus actual plot with the model from q4 and add prediction intervals. Compare the results against the simple `fit_simple` model.

I used the validation data for both models so that the accuracy and
uncertainty comparisons are based on simulations that were not used
during training.

``` r
df_q5_predictions <-
  bind_rows(
    df_validate %>%
      add_uncertainties(
        fit_simple,
        interval = "prediction",
        prefix = "pi",
        level = 0.95
      ) %>%
      select(
        idx,
        x,
        T_norm,
        pi_lwr,
        pi_fit,
        pi_upr
      ) %>%
      mutate(model = "x only"),
    df_validate %>%
      add_uncertainties(
        fit_q4,
        interval = "prediction",
        prefix = "pi",
        level = 0.95
      ) %>%
      select(
        idx,
        x,
        T_norm,
        pi_lwr,
        pi_fit,
        pi_upr
      ) %>%
      mutate(model = "q4")
  )

df_q5_predictions %>%
  ggplot(
    mapping = aes(
      x = T_norm,
      y = pi_fit
    )
  ) +
  geom_abline(
    slope = 1,
    intercept = 0,
    color = "gray50",
    linetype = "dashed"
  ) +
  geom_errorbar(
    aes(
      ymin = pi_lwr,
      ymax = pi_upr
    ),
    width = 0,
    alpha = 0.25,
    color = "steelblue"
  ) +
  geom_point(size = 1.5) +
  facet_grid(~ model) +
  theme_minimal() +
  labs(
    title = "Predicted versus Actual with 95% Prediction Intervals",
    x = "Actual T_norm",
    y = "Predicted T_norm"
  )
```

![](c11-psaap-assignment_files/figure-gfm/q5-task-1.png)<!-- -->

The diagonal dashed line represents perfect predictions. Points closer
to this line have smaller prediction errors.

The vertical lines represent the prediction interval for each
observation.

``` r
df_q5_accuracy <-
  bind_rows(
    model_accuracy(
      df_validate,
      fit_simple,
      "x only"
    ),
    model_accuracy(
      df_validate,
      fit_q4,
      "q4"
    )
  ) %>%
  arrange(RMSE)

df_q5_accuracy %>%
  knitr::kable(digits = 6)
```

| model  |     RMSE |      MAE | R_squared |
|:-------|---------:|---------:|----------:|
| q4     | 0.173487 | 0.138752 |  0.785844 |
| x only | 0.284478 | 0.230284 |  0.424170 |

``` r
df_q5_intervals <-
  bind_rows(
    interval_accuracy(
      df_validate,
      fit_simple,
      "x only"
    ),
    interval_accuracy(
      df_validate,
      fit_q4,
      "q4"
    )
  ) %>%
  arrange(mean_PI_width)

df_q5_intervals %>%
  knitr::kable(digits = 6)
```

| model | nominal_coverage | observations | covered_observations | empirical_coverage | mean_PI_width | median_PI_width |
|:---|---:|---:|---:|---:|---:|---:|
| q4 | 0.95 | 60 | 59 | 0.983333 | 0.914444 | 0.904885 |
| x only | 0.95 | 60 | 60 | 1.000000 | 1.589195 | 1.589195 |

``` r
df_predictor_count <-
  tibble(
    model = c("x only", "q4"),
    predictors = c(
      length(attr(terms(fit_simple), "term.labels")),
      length(attr(terms(fit_q4), "term.labels"))
    )
  )

df_predictor_count %>%
  knitr::kable()
```

| model  | predictors |
|:-------|-----------:|
| x only |          1 |
| q4     |         17 |

``` r
df_q5_accuracy %>%
  ggplot(
    mapping = aes(
      x = model,
      y = RMSE
    )
  ) +
  geom_col(fill = "steelblue") +
  labs(
    title = "Validation Accuracy of the Two Models",
    x = "Model",
    y = "Validation RMSE"
  ) +
  theme_minimal()
```

![](c11-psaap-assignment_files/figure-gfm/q5-summary-plot-1.png)<!-- -->

``` r
df_q5_predictions %>%
  mutate(
    interval_width = pi_upr - pi_lwr
  ) %>%
  ggplot(
    mapping = aes(
      x = model,
      y = interval_width
    )
  ) +
  geom_boxplot(fill = "lightblue") +
  labs(
    title = "Prediction Interval Widths",
    x = "Model",
    y = "95% prediction interval width"
  ) +
  theme_minimal()
```

![](c11-psaap-assignment_files/figure-gfm/q5-interval-width-plot-1.png)<!-- -->

``` r
df_q5_intervals %>%
  ggplot(
    mapping = aes(
      x = model,
      y = empirical_coverage
    )
  ) +
  geom_col(fill = "steelblue") +
  geom_hline(
    yintercept = 0.95,
    color = "darkorange",
    linetype = "dashed",
    linewidth = 1
  ) +
  scale_y_continuous(
    labels = scales::label_percent(),
    limits = c(0, 1)
  ) +
  labs(
    title = "Observed Coverage of 95% Prediction Intervals",
    x = "Model",
    y = "Fraction of validation observations covered"
  ) +
  theme_minimal()
```

![](c11-psaap-assignment_files/figure-gfm/q5-coverage-plot-1.png)<!-- -->

``` r
simple_RMSE <-
  df_q5_accuracy %>%
  filter(model == "x only") %>%
  pull(RMSE)

q4_RMSE <-
  df_q5_accuracy %>%
  filter(model == "q4") %>%
  pull(RMSE)

simple_PI_width <-
  df_q5_intervals %>%
  filter(model == "x only") %>%
  pull(mean_PI_width)

q4_PI_width <-
  df_q5_intervals %>%
  filter(model == "q4") %>%
  pull(mean_PI_width)

rmse_reduction <-
  100 * (simple_RMSE - q4_RMSE) / simple_RMSE

width_reduction <-
  100 * (simple_PI_width - q4_PI_width) /
  simple_PI_width

tibble(
  RMSE_reduction_percent = rmse_reduction,
  PI_width_reduction_percent = width_reduction
) %>%
  knitr::kable(digits = 2)
```

| RMSE_reduction_percent | PI_width_reduction_percent |
|-----------------------:|---------------------------:|
|                  39.02 |                      42.46 |

**Observations:**

- Which model tends to be more accurate? How can you tell from this
  predicted versus actual plot?

  - The model with the lower validation RMSE is q4.

  - The simple model has a validation RMSE of 0.284478, while the q4
    model has a validation RMSE of 0.173487.

  - The q4 model reduces validation RMSE by approximately 39.02 percent
    compared with the simple model.

  - In the predicted versus actual plot, a more accurate model should
    have predictions that are closer to the diagonal line.

  - The numerical accuracy measurements support the comparison without
    relying only on the visual appearance of the graphs.

- Which model tends to be more confident in its predictions? Put
  differently, which model has narrower prediction intervals?

  - The model with the narrower average prediction interval is q4.

  - The mean prediction interval width of the simple model is 1.589195.

  - The corresponding value for the q4 model is 0.914444.

  - The q4 model reduces the average prediction interval width by
    approximately 42.46 percent.

  - The simple model covers 100.0% of validation observations.

  - The q4 model covers 98.3% of validation observations.

  - Narrower prediction intervals indicate less estimated uncertainty,
    but they do not necessarily indicate that the model is better
    calibrated.

  - Comparing the empirical coverage with the intended 95% coverage is
    important because a model can produce narrow intervals while failing
    to capture enough new observations.

- How many predictors does the `fit_simple` model need in order to make
  a prediction? What about your model `fit_q4`?

  - The simple model uses 1 predictor, which is channel location `x`.

  - The q4 model formula uses 17 predictors.

  - The q4 model incorporates more information about the physical
    conditions of the simulations.

  - However, using more predictors also means that we need access to
    more input measurements before making a new prediction.

  - This introduces a practical tradeoff between the accuracy of the
    model and the amount of information required to use it.

Based on these results, we might be tempted to include every reasonable
variable in the model. For some cases, that might be the best choice.

However, some variables may be outside our control. Other variables may
be too difficult or expensive to measure.

We can explicitly model uncontrolled inputs as random variables and
propagate their uncertainty into our predictions. Alternatively, we can
leave them out of the regression model and allow the error term to
represent the variation that is not explained by our selected
predictors.

We will pursue the second strategy in the following case study.

# Case Study: Predicting Performance Ranges

### **q6** You are consulting with a team that is designing a prototype heat transfer device. They are asking you to help determine a dependable range of values for `T_norm` they can design around for this single prototype.

The realized value of `T_norm` must not be too high as it may damage the
downstream equipment, but it must also be high enough to extract an
acceptable amount of heat.

In order to maximize the conditions under which this device can operate
successfully, the design team has chosen to fix the variables listed in
the table below and consider the other variables to fluctuate according
to the values observed in `df_psaap`.

| Variable | Value  |
|----------|--------|
| `x`      | 1.0    |
| `L`      | 0.2    |
| `W`      | 0.04   |
| `U_0`    | 1.0    |
| Other    | Varies |

Our task is to use a regression analysis to deliver a dependable range
of values for `T_norm`, given the proposed design, at a level of 0.8.

``` r
df_design <-
  tibble(
    x = 1,
    L = 0.2,
    W = 0.04,
    U_0 = 1.0
  )

pr_level <- 0.8

fit_q6 <-
  df_train %>%
  lm(
    formula = T_norm ~ x + L + W + U_0
  )

summary(fit_q6)
```

    ## 
    ## Call:
    ## lm(formula = T_norm ~ x + L + W + U_0, data = .)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -0.5895 -0.1273 -0.0059  0.1092  0.9189 
    ## 
    ## Coefficients:
    ##             Estimate Std. Error t value          Pr(>|t|)    
    ## (Intercept)   2.0830     0.4547   4.581 0.000018038291623 ***
    ## x             1.0183     0.1157   8.800 0.000000000000357 ***
    ## L             4.0634     1.5269   2.661           0.00952 ** 
    ## W           -37.8207     6.0943  -6.206 0.000000027403266 ***
    ## U_0          -0.5245     0.1174  -4.468 0.000027437005794 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 0.2893 on 75 degrees of freedom
    ## Multiple R-squared:  0.6626, Adjusted R-squared:  0.6446 
    ## F-statistic: 36.83 on 4 and 75 DF,  p-value: < 0.00000000000000022

I selected only the four predictors that the design team has chosen to
control.

The other physical inputs are intentionally excluded from the regression
formula because the design team expects them to fluctuate.

Their effects are therefore represented indirectly through the residual
variation in the model.

``` r
tidy(
  fit_q6,
  conf.int = TRUE
) %>%
  knitr::kable(digits = 7)
```

| term        |    estimate | std.error | statistic |   p.value |    conf.low |   conf.high |
|:------------|------------:|----------:|----------:|----------:|------------:|------------:|
| (Intercept) |   2.0829719 | 0.4546543 |  4.581441 | 0.0000180 |   1.1772540 |   2.9886898 |
| x           |   1.0183234 | 0.1157141 |  8.800342 | 0.0000000 |   0.7878092 |   1.2488376 |
| L           |   4.0633578 | 1.5268666 |  2.661240 | 0.0095185 |   1.0216836 |   7.1050321 |
| W           | -37.8207080 | 6.0942832 | -6.205932 | 0.0000000 | -49.9611427 | -25.6802733 |
| U_0         |  -0.5245006 | 0.1173795 | -4.468418 | 0.0000274 |  -0.7583326 |  -0.2906687 |

## Evaluating the engineering model

Before using the model for the proposed device, I evaluated its accuracy
on the validation dataset.

``` r
df_q6_accuracy <-
  model_accuracy(
    df_validate,
    fit_q6,
    "Engineering design model"
  )

df_q6_accuracy %>%
  knitr::kable(digits = 6)
```

| model                    |     RMSE |      MAE | R_squared |
|:-------------------------|---------:|---------:|----------:|
| Engineering design model | 0.222098 | 0.173051 |  0.649017 |

``` r
df_all_accuracy <-
  bind_rows(
    model_accuracy(
      df_validate,
      fit_simple,
      "Channel location only"
    ),
    model_accuracy(
      df_validate,
      fit_q4,
      "All physical predictors"
    ),
    model_accuracy(
      df_validate,
      fit_q6,
      "Controlled predictors"
    )
  ) %>%
  arrange(RMSE)

df_all_accuracy %>%
  knitr::kable(digits = 6)
```

| model                   |     RMSE |      MAE | R_squared |
|:------------------------|---------:|---------:|----------:|
| All physical predictors | 0.173487 | 0.138752 |  0.785844 |
| Controlled predictors   | 0.222098 | 0.173051 |  0.649017 |
| Channel location only   | 0.284478 | 0.230284 |  0.424170 |

``` r
df_all_accuracy %>%
  ggplot(
    mapping = aes(
      x = reorder(model, RMSE),
      y = RMSE
    )
  ) +
  geom_col(fill = "steelblue") +
  coord_flip() +
  labs(
    title = "Validation Accuracy of Engineering Models",
    x = "Model",
    y = "Root mean squared error"
  ) +
  theme_minimal()
```

![](c11-psaap-assignment_files/figure-gfm/q6-model-comparison-plot-1.png)<!-- -->

## Checking the prediction interval coverage

I calculated an individual 80% prediction interval for each observation
in the validation dataset using its corresponding input values.

``` r
df_q6_validate <-
  df_validate %>%
  add_uncertainties(
    fit_q6,
    interval = "prediction",
    prefix = "pi",
    level = pr_level
  ) %>%
  mutate(
    covered =
      T_norm >= pi_lwr & T_norm <= pi_upr,
    below_interval = T_norm < pi_lwr,
    above_interval = T_norm > pi_upr,
    interval_width = pi_upr - pi_lwr,
    residual = T_norm - pi_fit
  )

df_q6_validate %>%
  select(
    idx,
    x,
    T_norm,
    pi_fit,
    pi_lwr,
    pi_upr,
    covered
  ) %>%
  head(15) %>%
  knitr::kable(digits = 6)
```

| idx |    x |   T_norm |    pi_fit |    pi_lwr |   pi_upr | covered |
|----:|-----:|---------:|----------:|----------:|---------:|:--------|
|  21 | 0.25 | 0.344873 |  0.617086 |  0.229295 | 1.004878 | TRUE    |
|  22 | 0.25 | 0.324680 |  0.535248 |  0.149775 | 0.920721 | TRUE    |
|  23 | 0.25 | 0.415574 |  0.272257 | -0.111421 | 0.655935 | TRUE    |
|  24 | 0.25 | 0.121514 |  0.147150 | -0.240383 | 0.534683 | TRUE    |
|  25 | 0.25 | 0.526063 |  0.785290 |  0.398542 | 1.172038 | TRUE    |
|  26 | 0.25 | 0.192516 |  0.081562 | -0.309444 | 0.472568 | TRUE    |
|  27 | 0.25 | 0.262183 |  0.223305 | -0.158251 | 0.604861 | TRUE    |
|  28 | 0.25 | 0.391590 |  0.493088 |  0.103689 | 0.882487 | TRUE    |
|  29 | 0.25 | 0.144454 |  0.073514 | -0.319912 | 0.466940 | TRUE    |
|  30 | 0.25 | 0.194455 |  0.553060 |  0.166916 | 0.939203 | TRUE    |
|  31 | 0.25 | 0.527769 |  0.768756 |  0.383415 | 1.154096 | TRUE    |
|  32 | 0.25 | 0.276868 | -0.019850 | -0.406681 | 0.366981 | TRUE    |
|  33 | 0.25 | 0.548072 |  0.534715 |  0.150641 | 0.918789 | TRUE    |
|  34 | 0.25 | 0.230490 |  0.226030 | -0.162755 | 0.614815 | TRUE    |
|  35 | 0.25 | 0.322748 |  0.221694 | -0.168957 | 0.612346 | TRUE    |

``` r
df_q6_coverage <-
  df_q6_validate %>%
  summarize(
    observations = n(),
    covered_observations = sum(covered),
    below_interval = sum(below_interval),
    above_interval = sum(above_interval),
    empirical_coverage = mean(covered),
    nominal_coverage = pr_level,
    coverage_difference =
      empirical_coverage - nominal_coverage,
    mean_interval_width =
      mean(interval_width)
  )

df_q6_coverage %>%
  knitr::kable(digits = 6)
```

| observations | covered_observations | below_interval | above_interval | empirical_coverage | nominal_coverage | coverage_difference | mean_interval_width |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 60 | 56 | 4 | 0 | 0.933333 | 0.8 | 0.133333 | 0.770828 |

``` r
df_q6_coverage %>%
  select(
    nominal_coverage,
    empirical_coverage
  ) %>%
  pivot_longer(
    cols = everything(),
    names_to = "coverage_type",
    values_to = "coverage"
  ) %>%
  mutate(
    coverage_type = recode(
      coverage_type,
      nominal_coverage = "Target coverage",
      empirical_coverage = "Observed coverage"
    )
  ) %>%
  ggplot(
    mapping = aes(
      x = coverage_type,
      y = coverage
    )
  ) +
  geom_col(fill = "steelblue") +
  geom_text(
    aes(
      label = scales::percent(
        coverage,
        accuracy = 0.1
      )
    ),
    vjust = -0.5
  ) +
  scale_y_continuous(
    labels = scales::label_percent(),
    limits = c(0, 1.08)
  ) +
  labs(
    title = "Expected versus Observed Prediction Interval Coverage",
    x = NULL,
    y = "Coverage"
  ) +
  theme_minimal()
```

![](c11-psaap-assignment_files/figure-gfm/q6-coverage-plot-1.png)<!-- -->

``` r
df_q6_validate %>%
  ggplot(
    mapping = aes(
      x = T_norm,
      y = pi_fit
    )
  ) +
  geom_abline(
    slope = 1,
    intercept = 0,
    linetype = "dashed",
    color = "gray50"
  ) +
  geom_errorbar(
    aes(
      ymin = pi_lwr,
      ymax = pi_upr
    ),
    width = 0,
    alpha = 0.25,
    color = "gray50"
  ) +
  geom_point(
    aes(color = covered),
    size = 2
  ) +
  scale_color_manual(
    values = c(
      "TRUE" = "steelblue",
      "FALSE" = "darkorange"
    ),
    labels = c(
      "TRUE" = "Inside interval",
      "FALSE" = "Outside interval"
    )
  ) +
  labs(
    title = "Engineering Model Predictions and 80% Prediction Intervals",
    x = "Actual T_norm",
    y = "Predicted T_norm",
    color = "Coverage"
  ) +
  theme_minimal()
```

![](c11-psaap-assignment_files/figure-gfm/q6-predicted-actual-1.png)<!-- -->

``` r
df_outlet_coverage <- df_q6_validate %>%
  filter(near(x, 1)) %>%
  summarize(simulations = n_distinct(idx), observations = n(),
            covered_observations = sum(covered),
            empirical_coverage = mean(covered),
            RMSE = sqrt(mean(residual^2)))

knitr::kable(df_outlet_coverage, digits = 5)
```

| simulations | observations | covered_observations | empirical_coverage |    RMSE |
|------------:|-------------:|---------------------:|-------------------:|--------:|
|          15 |           15 |                   13 |            0.86667 | 0.27934 |

At the outlet (`x = 1`), the model covers 13 of 15 observations (86.7%).
This is the most directly relevant channel location for the proposed
device, but there are only 15 validation simulations at that location.
The validation velocities are still within the original simulation
regime rather than at the proposed velocity of 1.0, so this check does
not validate the extrapolated interval.

## Evaluating coverage across individual simulations

An overall coverage estimate may hide differences between individual
simulations.

Since observations from the same simulation are related, I also examined
how consistently the model performs across the validation simulations.

``` r
df_q6_simulation_coverage <-
  df_q6_validate %>%
  group_by(idx) %>%
  summarize(
    observations = n(),
    covered_observations = sum(covered),
    coverage = mean(covered),
    RMSE = sqrt(mean(residual^2)),
    .groups = "drop"
  )

df_q6_simulation_coverage %>%
  knitr::kable(digits = 5)
```

| idx | observations | covered_observations | coverage |    RMSE |
|----:|-------------:|---------------------:|---------:|--------:|
|  21 |            4 |                    4 |     1.00 | 0.26493 |
|  22 |            4 |                    4 |     1.00 | 0.21525 |
|  23 |            4 |                    4 |     1.00 | 0.21106 |
|  24 |            4 |                    3 |     0.75 | 0.28756 |
|  25 |            4 |                    4 |     1.00 | 0.14212 |
|  26 |            4 |                    4 |     1.00 | 0.11277 |
|  27 |            4 |                    4 |     1.00 | 0.06169 |
|  28 |            4 |                    4 |     1.00 | 0.05429 |
|  29 |            4 |                    4 |     1.00 | 0.19119 |
|  30 |            4 |                    1 |     0.25 | 0.51000 |
|  31 |            4 |                    4 |     1.00 | 0.12873 |
|  32 |            4 |                    4 |     1.00 | 0.25192 |
|  33 |            4 |                    4 |     1.00 | 0.23923 |
|  34 |            4 |                    4 |     1.00 | 0.10858 |
|  35 |            4 |                    4 |     1.00 | 0.10381 |

``` r
df_q6_simulation_coverage %>%
  ggplot(
    mapping = aes(
      x = factor(idx),
      y = coverage
    )
  ) +
  geom_col(fill = "steelblue") +
  geom_hline(
    yintercept = pr_level,
    color = "darkorange",
    linetype = "dashed",
    linewidth = 1
  ) +
  scale_y_continuous(
    labels = scales::label_percent(),
    limits = c(0, 1)
  ) +
  labs(
    title = "Prediction Interval Coverage by Validation Simulation",
    x = "Simulation",
    y = "Observed coverage"
  ) +
  theme_minimal()
```

![](c11-psaap-assignment_files/figure-gfm/q6-simulation-coverage-plot-1.png)<!-- -->

``` r
df_q6_simulation_summary <-
  df_q6_simulation_coverage %>%
  summarize(
    validation_simulations = n(),
    mean_simulation_coverage = mean(coverage),
    minimum_simulation_coverage = min(coverage),
    maximum_simulation_coverage = max(coverage),
    simulations_at_target =
      sum(coverage >= pr_level)
  )

df_q6_simulation_summary %>%
  knitr::kable(digits = 4)
```

| validation_simulations | mean_simulation_coverage | minimum_simulation_coverage | maximum_simulation_coverage | simulations_at_target |
|---:|---:|---:|---:|---:|
| 15 | 0.9333 | 0.25 | 1 | 13 |

## Examining model residuals

I examined the validation residuals to see whether there were patterns
that the model was not capturing.

``` r
df_q6_validate %>%
  ggplot(
    mapping = aes(
      x = pi_fit,
      y = residual
    )
  ) +
  geom_hline(
    yintercept = 0,
    linetype = "dashed",
    color = "gray50"
  ) +
  geom_point(
    alpha = 0.6,
    color = "steelblue"
  ) +
  geom_smooth(
    method = "loess",
    formula = y ~ x,
    se = FALSE,
    color = "darkorange"
  ) +
  labs(
    title = "Validation Residuals of the Engineering Model",
    x = "Predicted T_norm",
    y = "Actual minus predicted T_norm"
  ) +
  theme_minimal()
```

![](c11-psaap-assignment_files/figure-gfm/q6-residual-plot-1.png)<!-- -->

``` r
df_q6_residual_summary <-
  df_q6_validate %>%
  summarize(
    mean_residual = mean(residual),
    median_residual = median(residual),
    residual_sd = sd(residual),
    mean_absolute_residual =
      mean(abs(residual))
  )

df_q6_residual_summary %>%
  knitr::kable(digits = 6)
```

| mean_residual | median_residual | residual_sd | mean_absolute_residual |
|--------------:|----------------:|------------:|-----------------------:|
|     -0.061526 |       -0.034325 |    0.215207 |               0.173051 |

A positive residual means that the model underestimated the actual
normalized temperature rise. A negative residual means that the model
overestimated it.

The mean validation residual is -0.061526.

This provides a measure of overall prediction bias on the validation
observations.

## Checking the proposed design against the training data

Before making a recommendation, I wanted to check whether the proposed
design is within the observed ranges of the training predictors.

``` r
design_variables <- names(df_design)

df_design_ranges <-
  map_dfr(
    design_variables,
    function(variable) {
      observed <- df_train[[variable]]
      proposed <- df_design[[variable]]

      tibble(
        variable = variable,
        training_minimum = min(observed),
        training_maximum = max(observed),
        proposed_value = proposed,
        within_training_range =
          proposed >= min(observed) &
          proposed <= max(observed)
      )
    }
  )

df_design_ranges %>%
  knitr::kable(digits = 6)
```

| variable | training_minimum | training_maximum | proposed_value | within_training_range |
|:---|---:|---:|---:|:---|
| x | 0.250000 | 1.000000 | 1.00 | TRUE |
| L | 0.131058 | 0.200935 | 0.20 | TRUE |
| W | 0.031978 | 0.048769 | 0.04 | TRUE |
| U_0 | 1.667242 | 2.582527 | 1.00 | FALSE |

I also checked whether the exact combination of proposed predictor
values was present in the training dataset.

``` r
df_matching_designs <-
  df_train %>%
  filter(
    near(x, df_design$x),
    near(L, df_design$L),
    near(W, df_design$W),
    near(U_0, df_design$U_0)
  )

tibble(
  matching_observations =
    nrow(df_matching_designs),
  matching_simulations =
    n_distinct(df_matching_designs$idx)
) %>%
  knitr::kable()
```

| matching_observations | matching_simulations |
|----------------------:|---------------------:|
|                     0 |                    0 |

Even if each proposed predictor falls within its individual training
range, the exact combination of predictor values may not have been
observed before.

I therefore also examined the closest training observations after
scaling each predictor by its training standard deviation.

``` r
design_sd <-
  df_train %>%
  select(all_of(design_variables)) %>%
  summarize(across(everything(), sd)) %>%
  unlist()

design_sd[design_sd == 0] <- 1

training_design_matrix <-
  df_train %>%
  select(all_of(design_variables)) %>%
  as.matrix()

design_vector <-
  unlist(df_design[design_variables])

scaled_differences <-
  sweep(
    training_design_matrix,
    2,
    design_vector,
    FUN = "-"
  )

scaled_differences <-
  sweep(
    scaled_differences,
    2,
    design_sd,
    FUN = "/"
  )

df_nearest_designs <-
  df_train %>%
  mutate(
    scaled_distance =
      sqrt(rowSums(scaled_differences^2))
  ) %>%
  arrange(scaled_distance) %>%
  select(
    idx,
    all_of(design_variables),
    T_norm,
    scaled_distance
  ) %>%
  slice_head(n = 5)

df_nearest_designs %>%
  knitr::kable(digits = 6)
```

| idx |    x |        L |        W |      U_0 |   T_norm | scaled_distance |
|----:|-----:|---------:|---------:|---------:|---------:|----------------:|
|   5 | 1.00 | 0.200935 | 0.044071 | 1.697920 | 1.614722 |        2.624828 |
|  15 | 1.00 | 0.174257 | 0.037225 | 1.667242 | 2.284028 |        2.734808 |
|   5 | 0.75 | 0.200935 | 0.044071 | 1.697920 | 1.318306 |        2.771231 |
|  15 | 0.75 | 0.174257 | 0.037225 | 1.667242 | 1.891123 |        2.875617 |
|   5 | 0.50 | 0.200935 | 0.044071 | 1.697920 | 0.976498 |        3.170130 |

This check helps identify whether the proposed configuration is similar
to any of the training observations. It does not guarantee that the
model will be accurate at that configuration.

## Predicting performance for the proposed prototype

I calculated both a confidence interval and a prediction interval at the
proposed design so that I could compare their widths and meanings.

``` r
df_design_prediction <-
  df_design %>%
  add_uncertainties(
    fit_q6,
    interval = "confidence",
    prefix = "ci",
    level = pr_level
  ) %>%
  add_uncertainties(
    fit_q6,
    interval = "prediction",
    prefix = "pi",
    level = pr_level
  )

df_design_prediction %>%
  knitr::kable(digits = 6)
```

|   x |   L |    W | U_0 |   ci_fit |   ci_lwr |   ci_upr |   pi_fit |  pi_lwr |   pi_upr |
|----:|----:|-----:|----:|---------:|---------:|---------:|---------:|--------:|---------:|
|   1 | 0.2 | 0.04 |   1 | 1.876638 | 1.686049 | 2.067227 | 1.876638 | 1.45685 | 2.296426 |

``` r
df_design_intervals <-
  tibble(
    interval_type = c(
      "Confidence interval",
      "Prediction interval"
    ),
    estimate = c(
      df_design_prediction$ci_fit,
      df_design_prediction$pi_fit
    ),
    lower = c(
      df_design_prediction$ci_lwr,
      df_design_prediction$pi_lwr
    ),
    upper = c(
      df_design_prediction$ci_upr,
      df_design_prediction$pi_upr
    )
  ) %>%
  mutate(
    width = upper - lower
  )

df_design_intervals %>%
  knitr::kable(digits = 6)
```

| interval_type       | estimate |    lower |    upper |    width |
|:--------------------|---------:|---------:|---------:|---------:|
| Confidence interval | 1.876638 | 1.686049 | 2.067227 | 0.381178 |
| Prediction interval | 1.876638 | 1.456850 | 2.296426 | 0.839575 |

``` r
df_design_intervals %>%
  ggplot(
    mapping = aes(
      x = interval_type,
      y = estimate
    )
  ) +
  geom_errorbar(
    aes(
      ymin = lower,
      ymax = upper
    ),
    width = 0.15,
    linewidth = 1,
    color = "steelblue"
  ) +
  geom_point(size = 3) +
  coord_flip() +
  labs(
    title = "Uncertainty in the Proposed Prototype",
    x = NULL,
    y = "Normalized temperature rise"
  ) +
  theme_minimal()
```

![](c11-psaap-assignment_files/figure-gfm/q6-design-interval-plot-1.png)<!-- -->

``` r
df_recommendation <-
  tibble(
    prediction_level = pr_level,
    predicted_T_norm =
      df_design_prediction$pi_fit,
    recommended_lower_bound =
      df_design_prediction$pi_lwr,
    recommended_upper_bound =
      df_design_prediction$pi_upr,
    validation_coverage =
      df_q6_coverage$empirical_coverage
  )

df_recommendation %>%
  knitr::kable(digits = 6)
```

| prediction_level | predicted_T_norm | recommended_lower_bound | recommended_upper_bound | validation_coverage |
|---:|---:|---:|---:|---:|
| 0.8 | 1.876638 | 1.45685 | 2.296426 | 0.933333 |

**Recommendation:**

- How much do you trust your model? Why?

  - I would treat this model as a preliminary engineering prediction
    rather than a guaranteed description of the physical device.

  - The model has a validation RMSE of 0.222098 and a validation
    R-squared of 0.649.

  - The validation results are useful because the model is evaluated on
    simulation runs that were not used during training.

  - The model only uses variables that the design team has chosen to
    control, which makes it more practical for predicting the proposed
    prototype.

  - However, leaving the remaining variables out of the model means that
    their effects contribute to the unexplained variation.

  - Of the four proposed predictor values, 3 are within their respective
    training ranges.

  - There are 0 training observations with the exact proposed
    combination of predictor values.

  - The proposed bulk velocity of 1 is below the observed training range
    of 1.667 to 2.583. This means that the model is extrapolating beyond
    the training data.

  - Although the nominal 80% prediction intervals cover 93.3% of the
    validation observations, this does not establish that the interval
    will achieve 80% coverage at the proposed design. The validation
    data do not directly test performance at the requested bulk
    velocity.

  - I would run additional simulations at the proposed bulk velocity of
    1.0 while varying the remaining uncontrolled inputs before relying
    on this interval for engineering decisions.

  - The simulation dataset also may not fully represent the variability
    that will occur in a real physical prototype.

- What kind of interval, confidence or prediction, would you use for
  this task, and why?

  - I would use a prediction interval.

  - The design team wants a range for the temperature rise that may
    occur in an individual prototype rather than only a range for the
    average temperature rise across many prototypes.

  - A confidence interval describes uncertainty in the estimated mean
    response.

  - A prediction interval additionally accounts for the variation
    expected in an individual new observation.

  - The prediction interval is therefore more appropriate for the
    engineering task, where individual operating conditions may affect
    whether the device produces too much or too little heat.

- What fraction of validation cases lie within the intervals you
  predict? How does this compare with `pr_level`?

  - Out of 60 validation observations, 56 fall within their
    corresponding prediction intervals.

  - This gives an empirical coverage of 93.3%.

  - The intended coverage is 80%.

  - The observed coverage is approximately 13.33 percentage points above
    or equal to the intended coverage.

  - There are 4 validation observations below their predicted lower
    bounds.

  - There are 0 validation observations above their predicted upper
    bounds.

  - This is particularly relevant for the engineering application
    because errors above and below the predicted range can have
    different consequences.

  - Coverage across the individual validation simulations ranges from
    25.0% to 100.0%.

  - A total of 13 out of 15 validation simulations meet or exceed the
    requested coverage.

  - This shows why we should not interpret the overall coverage as a
    guarantee that the interval will perform equally well for every
    simulation.

- What interval for `T_norm` would you recommend the design team to plan
  around?

  - The predicted normalized temperature rise for the proposed design is
    approximately 1.876638.

  - The nominal 80% prediction interval extends from 1.45685 to
    2.296426.

  - I would present this interval to the design team as the model-based
    preliminary estimate of the expected operating range.

  - The overall validation coverage meets or exceeds the requested
    coverage for the held-out observations. However, the proposed
    velocity is outside the training range, so the interval should only
    be treated as a preliminary extrapolation rather than a validated
    operating range for the prototype.

  - An 80% prediction interval still allows for observations outside the
    interval, even when the model is appropriately calibrated.

  - Because excessive temperature could damage the downstream equipment,
    I would not recommend treating the upper prediction bound as a
    guaranteed safe maximum.

- Are there any other recommendations you would provide?

  - I would recommend running additional simulations at the exact
    proposed values of `x`, `L`, `W`, and `U_0` while varying the
    remaining inputs across realistic operating conditions.

  - This would allow us to directly evaluate the distribution of
    temperature rise for the specific proposed design rather than
    relying entirely on predictions across other configurations.

  - I would also want to know the minimum temperature rise required for
    acceptable heat extraction and the maximum temperature rise that the
    downstream equipment can safely tolerate.

  - With these thresholds, we could evaluate how frequently the proposed
    device is expected to operate outside its acceptable range.

  - Because exceeding the upper temperature threshold could damage
    equipment, the consequences of underestimating and overestimating
    temperature rise should be considered separately.

  - I would recommend comparing higher-coverage prediction intervals,
    such as 95% and 99%, before making safety-related decisions.

  - Finally, I would validate the predictions using measurements from a
    physical prototype because a regression model trained on simulation
    data does not account for every source of uncertainty in a real
    device.

## Additional analysis: Comparing different prediction interval levels

Since the engineering problem involves potential equipment damage, I
wanted to examine how the recommended range changes when we request
higher prediction interval coverage.

``` r
df_alternative_levels <-
  map_dfr(
    c(0.8, 0.9, 0.95, 0.99),
    function(level) {
      design_interval <-
        df_design %>%
        add_uncertainties(
          fit_q6,
          interval = "prediction",
          prefix = "pi",
          level = level
        )

      validation_interval <-
        df_validate %>%
        add_uncertainties(
          fit_q6,
          interval = "prediction",
          prefix = "pi",
          level = level
        )

      tibble(
        nominal_coverage = level,
        empirical_coverage = mean(
          validation_interval$T_norm >=
            validation_interval$pi_lwr &
          validation_interval$T_norm <=
            validation_interval$pi_upr
        ),
        lower_bound = design_interval$pi_lwr,
        upper_bound = design_interval$pi_upr,
        interval_width =
          design_interval$pi_upr -
          design_interval$pi_lwr
      )
    }
  )

df_alternative_levels %>%
  knitr::kable(digits = 6)
```

| nominal_coverage | empirical_coverage | lower_bound | upper_bound | interval_width |
|-----------------:|-------------------:|------------:|------------:|---------------:|
|             0.80 |           0.933333 |    1.456850 |    2.296426 |       0.839575 |
|             0.90 |           0.966667 |    1.335913 |    2.417362 |       1.081449 |
|             0.95 |           0.983333 |    1.229849 |    2.523427 |       1.293578 |
|             0.99 |           1.000000 |    1.018523 |    2.734752 |       1.716229 |

``` r
df_alternative_levels %>%
  ggplot(
    mapping = aes(
      x = nominal_coverage,
      y = empirical_coverage
    )
  ) +
  geom_abline(
    slope = 1,
    intercept = 0,
    linetype = "dashed",
    color = "gray50"
  ) +
  geom_line(
    color = "steelblue",
    linewidth = 0.8
  ) +
  geom_point(
    color = "steelblue",
    size = 3
  ) +
  scale_x_continuous(
    labels = scales::label_percent(),
    breaks = c(0.8, 0.9, 0.95, 0.99)
  ) +
  scale_y_continuous(
    labels = scales::label_percent()
  ) +
  labs(
    title = "Nominal versus Empirical Prediction Interval Coverage",
    x = "Requested prediction interval coverage",
    y = "Observed validation coverage"
  ) +
  theme_minimal()
```

![](c11-psaap-assignment_files/figure-gfm/q6-alternative-levels-plot-1.png)<!-- -->

**Observations:**

- Increasing the requested prediction interval coverage increases the
  width of the predicted range for the prototype.

- The 80% prediction interval has a width of approximately 0.839575.

- The 95% prediction interval has a width of approximately 1.293578.

- The wider prediction interval is intended to capture a greater
  proportion of future observations, but it may also make the acceptable
  design requirements more difficult to satisfy.

- Increasing the nominal coverage does not automatically guarantee that
  the model achieves that coverage on new data.

- The calibration plot compares the intended coverage with the actual
  coverage across the validation observations.

- For a safety-related engineering application, I would also want
  independent simulations or experiments that specifically investigate
  extreme operating conditions.

# Overall Reflection

This challenge helped me understand that building a useful regression
model involves more than finding predictors that produce accurate
results.

The comparison between the initial regression models showed why it is
important to think about whether a predictor has a meaningful physical
relationship with the output and whether that predictor will actually be
available when making a new prediction.

I also learned that comparing regression coefficients without
considering the scales of the variables can lead to misleading
interpretations. Multiplying the coefficients by the standard deviations
of the predictors provided a more meaningful comparison of their
estimated effects.

The confidence interval and prediction interval analysis helped me
understand the difference between estimating a mean trend and predicting
an individual new observation.

For the engineering case study, it was important to select variables
that the design team could actually control. Although including more
predictors may improve accuracy, a model that requires unavailable
inputs would not be practical for the proposed device.

Finally, evaluating prediction interval coverage on unseen simulations
helped me understand that the amount of uncertainty reported by a model
should also be validated. A narrow interval is not necessarily useful if
it fails to capture the expected proportion of observations.

Overall, this challenge showed me how regression analysis and
uncertainty quantification can be used together to support engineering
decisions while recognizing the limitations of the available data.

# References

- \[1\] Jofre, del Rosario, and Iaccarino. “Data-driven dimensional
  analysis of heat transfer in irradiated particle-laden turbulent flow”
  (2020). *International Journal of Multiphase Flow*.
  <https://doi.org/10.1016/j.ijmultiphaseflow.2019.103198>
