Estimating Pi With a Shotgun
================
Navya Tiwari

- [Resubmission Updates](#resubmission-updates)
- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
- [Monte Carlo](#monte-carlo)
  - [Theory](#theory)
  - [Implementation](#implementation)
    - [**q1** Generate a uniform random sample on the unit
      square](#q1-generate-a-uniform-random-sample-on-the-unit-square)
    - [**q2** Write a helper function](#q2-write-a-helper-function)
    - [**q3** Estimate $\pi$](#q3-estimate-pi)
  - [Quantifying Uncertainty](#quantifying-uncertainty)
    - [**q4** Simulation-based
      inference](#q4-simulation-based-inference)
    - [**q5** Bootstrap percentile confidence
      interval](#q5-bootstrap-percentile-confidence-interval)
    - [**q6** CLT confidence interval](#q6-clt-confidence-interval)
- [References](#references)

# Resubmission Updates

**Grader Comment:** In q4, make one or two observations about the
bootstrap distribution before discussing the confidence interval,
including where the estimates tend to concentrate.

**Update made:** I added observations about the center and spread of the
bootstrap distribution before calculating its percentile interval. I
calculated the bootstrap mean, median, standard deviation, and
percentage of estimates within 0.02 of my original estimate. I also
added reference lines for my original estimate and the true value of pi
so that their positions can be compared.

**Additional updates:** I kept my explanation in q6 about using a larger
random sample to reduce uncertainty. I also made the confidence interval
comparisons and coverage answers depend directly on the calculated
results, clarified that the bootstrap distribution is centered near the
sample estimate rather than necessarily the true value, and added a
boundary test for `stat()`.

**Further updates:** I replaced the deprecated line-width aesthetic in
the introductory plot without changing the random seeds, bootstrap, or
confidence intervals.

*Purpose*: Random sampling is extremely powerful. To build more
intuition for how we can use random sampling to solve problems, we’ll
tackle what—at first blush—doesn’t seem appropriate for a random
approach: estimating fundamental deterministic constants. In this
challenge you’ll work through an example of turning a deterministic
problem into a random sampling problem, and practice quantifying
uncertainty in your estimate.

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
| Code Styled | Violations of the [style guide](https://style.tidyverse.org/) hinder readability | Code sufficiently close to the style guide |

## Submission

<!-- ------------------------- -->

Make sure to commit both the challenge report (`report.md` file) and
supporting files (`report_files/` folder) when you are done! Then submit
a link to Canvas. **Your Challenge submission is not complete without
all files uploaded to GitHub.**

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
```

*Background*: In 2014, some crazy Quebecois physicists estimated $\pi$
with a pump-action shotgun\[1,2\]. Their technique was based on the
*Monte Carlo method*, a general strategy for turning deterministic
problems into random sampling.

# Monte Carlo

<!-- -------------------------------------------------- -->

The [Monte Carlo
method](https://en.wikipedia.org/wiki/Monte_Carlo_method) is the use of
randomness to produce approximate answers to deterministic problems. Its
power lies in its simplicity: So long as we can take our deterministic
problem and express it in terms of random variables, we can use simple
random sampling to produce an approximate answer. Monte Carlo has an
[incredible
number](https://en.wikipedia.org/wiki/Monte_Carlo_method#Applications)
of applications; for instance Ken Perlin won an [Academy
Award](https://en.wikipedia.org/wiki/Perlin_noise) for developing a
particular flavor of Monte Carlo for generating artificial textures.

I remember when I first learned about Monte Carlo, I thought the whole
idea was pretty strange: If I have a deterministic problem, why wouldn’t
I just “do the math” and get the right answer? It turns out “doing the
math” is often hard—and in some cases an analytic solution is simply not
possible. Problems that are easy to do by hand can quickly become
intractable if you make a slight change to the problem formulation.
Monte Carlo is a *general* approach; so long as you can model your
problem in terms of random variables, you can apply the Monte Carlo
method. See Ref. \[3\] for many more details on using Monte Carlo.

In this challenge, we’ll tackle a deterministic problem (computing
$\pi$) with the Monte Carlo method.

## Theory

<!-- ------------------------- -->

The idea behind estimating $\pi$ via Monte Carlo is to set up a
probability estimation problem whose solution is related to $\pi$.
Consider the following sets: a square with side length $1$ ($S_t$), and
a quarter-circle ($S_c$).

``` r
## NOTE: No need to edit; this visual helps explain the pi estimation scheme
tibble(x = seq(0, 1, length.out = 100)) %>%
  mutate(y = sqrt(1 - x^2)) %>%
  ggplot(aes(x, y)) +
  annotate(
    "rect",
    xmin = 0, ymin = 0, xmax = 1, ymax = 1,
    fill = "grey40",
    linewidth = 1
  ) +
  geom_ribbon(aes(ymin = 0, ymax = y), fill = "coral") +
  geom_line() +
  annotate(
    "label",
    x = 0.5, y = 0.5, label = "Sc",
    size = 8
  ) +
  annotate(
    "label",
    x = 0.8, y = 0.8, label = "St",
    size = 8
  ) +
  scale_x_continuous(breaks = c(0, 1/2, 1)) +
  scale_y_continuous(breaks = c(0, 1/2, 1)) +
  theme_minimal() +
  coord_fixed()
```

![](c07-monte-carlo-assignment_files/figure-gfm/vis-areas-1.png)<!-- -->

The area of the set $S_c$ is $\pi/4$, while the area of $S_t$ is $1$.
Thus the probability that a *uniform* random variable over the square
lands inside $S_c$ is the ratio of the areas, that is

$$\mathbb{P}_{X}[X \in S_c] = (\pi / 4) / 1 = \frac{\pi}{4}.$$

This expression is our ticket to estimating $\pi$ with a source of
randomness: If we estimate the probability above and multiply by $4$,
we’ll be estimating $\pi$.

We can estimate probabilities by taking an average; in our case
$\mathbb{P}_{X}[X \in S_c] = \mathbb{E}[I_{X \in S_c}]$, where
$I_{X \in S_c}$ is the *indicator function*. The indicator function
takes $I = 1$ when $X \in S_c$, and $I = 0$ otherwise.

To ensure we are estimating $\pi$ (and not $\pi/4$), we’ll need to
re-arrange our equation a bit,

$$\pi = \mathbb{E}[4 I_{X \in S_c}],$$

where $\mathbb{E}[Y]$ is syntax for taking the average of $Y$.

## Implementation

<!-- ------------------------- -->

Remember in `e-stat02-probability` we learned how to estimate
probabilities as the limit of frequencies. Use your knowledge from that
exercise to generate Monte Carlo data.

### **q1** Generate a uniform random sample on the unit square

Pick a sample size $n$ and generate $n$ points *uniform randomly* in the
square $x \in [0, 1]$ and $y \in [0, 1]$.

``` r
set.seed(123)

n <- 10000

df_q1 <- tibble(
  x = runif(n, min = 0, max = 1),
  y = runif(n, min = 0, max = 1)
)
```

Use the following to check that you’ve used the correct variable names.
(NB. This does not check correctness.)

``` r
## NOTE: Do not edit this code
# Correct sample size
assertthat::assert_that(
  dim(df_q1) %>%
    .[[1]] == n,
  msg = "The sample size should be `n`"
)
```

    ## [1] TRUE

``` r
# Correct column names
assertthat::assert_that(
  setequal(names(df_q1), c("x", "y")),
  msg = "df_q1 must include the columns `x` and `y`"
)
```

    ## [1] TRUE

``` r
print("Good")
```

    ## [1] "Good"

### **q2** Write a helper function

Write a helper function `stat(x, y)` whose average (of the data from
`q1`), will be $\pi$. Implement a test for correctness of your
implementation, based on the equation

$$\pi = \mathbb{E}[4 \times I_{X \in S_c}].$$

*Hint*: The average of `stat()` needs to converge to $\pi$. You can’t
adjust `stat()` after taking an average, otherwise your answers will be
*wrong*.

Answer the questions below.

``` r
stat <- function(x, y) {
  if_else(x^2 + y^2 <= 1, 4, 0)
}
```

Implement your own assert statements. They should pass using your
implementation of `stat()`, *but* they should also be *correct*.

``` r
# Check a point inside the circle
assertthat::assert_that(
  tibble(x = 0.3, y = 0.4) %>%
    mutate(stat = stat(x, y)) %>%
    pull(stat) %>%
    .[[1]] == 4,
  msg = "Incorrect value when a point is inside the circle"
)
```

    ## [1] TRUE

``` r
# Check a point outside the circle
assertthat::assert_that(
  tibble(x = 0.9, y = 0.9) %>%
    mutate(stat = stat(x, y)) %>%
    pull(stat) %>%
    .[[1]] == 0,
  msg = "Incorrect value when a point is outside the circle"
)
```

    ## [1] TRUE

``` r
# Check a point on the boundary
assertthat::assert_that(
  stat(1, 0) == 4,
  msg = "A point on the boundary should count as inside"
)
```

    ## [1] TRUE

``` r
print("Your assertions passed!")
```

    ## [1] "Your assertions passed!"

**Observations**

- You chose a correct value of `stat(x, y)` when `x, y` is *outside* the
  circle. Why did you choose this value?

  - I chose 0 because we only want to count points that fall inside the
    circle. If a point falls outside, it should not add anything to our
    estimate. Giving it a value of 0 means that it contributes nothing
    to the numerator, but it still counts in the total number of sampled
    points.

- You chose a correct value of `stat(x, y)` when `x, y` is *inside* the
  circle. Why did you choose this value?

  - I chose 4 because we are working with a quarter circle, which has an
    area of pi divided by 4. The proportion of points that land inside
    should be close to pi divided by 4, so multiplying that proportion
    by 4 gives us an estimate of pi. By assigning 4 to each point inside
    the circle, we can just take the average to get our estimate.

### **q3** Estimate $\pi$

Using your data in `df_q1`, estimate $\pi$.

``` r
df_q3 <-
  df_q1 %>%
  summarize(
    pi_est = mean(stat(x, y))
  )

df_q3
```

    ## # A tibble: 1 × 1
    ##   pi_est
    ##    <dbl>
    ## 1   3.18

Use the following to check that you’ve used the correct variable names.
(NB. This does not check correctness.)

``` r
## NOTE: Do not edit this code
# Correct sample size
assertthat::assert_that(
  dim(df_q3) %>%
    .[[1]] == 1,
  msg = "This result should have just one row"
)
```

    ## [1] TRUE

``` r
# Correct column names
assertthat::assert_that(
  setequal(names(df_q3), c("pi_est")),
  msg = "df_q3 must include the column `pi_est`"
)
```

    ## [1] TRUE

``` r
print("Good")
```

    ## [1] "Good"

**Observations:**

My Monte Carlo estimate is 3.18. This differs from the true value by
0.0384. The difference is expected to vary across random samples.

## Quantifying Uncertainty

<!-- -------------------------------------------------- -->

You now have an estimate of $\pi$, but how trustworthy is that estimate?
In `e-stat06-clt` we discussed *confidence intervals* as a means to
quantify the uncertainty in an estimate. Now you’ll apply that knowledge
to assess your $\pi$ estimate.

### **q4** Simulation-based inference

Complete the code below to perform a bootstrap resample of your $\pi$
estimate. Answer the questions below.

``` r
set.seed(456)

df_q4 <-
  df_q1 %>%
  bootstraps(times = 1000) %>%
  mutate(
    pi_est = map_dbl(
      splits,
      function(split_df) {
        analysis(split_df) %>%
          summarize(
            pi_est = mean(stat(x, y))
          ) %>%
          pull(pi_est)
      }
    )
  )

df_q4 %>%
  ggplot(aes(x = pi_est)) +
  geom_histogram(
    bins = 30,
    fill = "steelblue",
    color = "white"
  ) +
  geom_vline(
    data = tibble(reference = df_q3$pi_est),
    aes(
      xintercept = reference,
      color = "Original estimate"
    ),
    linetype = "dashed",
    linewidth = 0.8
  ) +
  geom_vline(
    data = tibble(reference = pi),
    aes(
      xintercept = reference,
      color = "True value of pi"
    ),
    linetype = "dotted",
    linewidth = 0.8
  ) +
  scale_color_manual(
    values = c(
      "Original estimate" = "gray20",
      "True value of pi" = "firebrick"
    )
  ) +
  labs(
    x = "Bootstrap estimate of pi",
    y = "Number of bootstrap samples",
    color = NULL,
    title = "Bootstrap distribution of pi estimates"
  ) +
  theme_minimal() +
  theme(legend.position = "bottom")
```

![](c07-monte-carlo-assignment_files/figure-gfm/q4-task-1.png)<!-- -->

**Observations about the bootstrap distribution:**

Before calculating a confidence interval, I wanted to understand where
the bootstrap estimates were concentrated and how much they varied.

``` r
df_boot_summary <-
  df_q4 %>%
  summarize(
    n_bootstrap = n(),
    mean_estimate = mean(pi_est),
    median_estimate = median(pi_est),
    sd_estimate = sd(pi_est),
    minimum_estimate = min(pi_est),
    maximum_estimate = max(pi_est),
    percentage_near_original =
      100 * mean(abs(pi_est - df_q3$pi_est) <= 0.02)
  )

df_boot_summary %>%
  knitr::kable(digits = 4)
```

| n_bootstrap | mean_estimate | median_estimate | sd_estimate | minimum_estimate | maximum_estimate | percentage_near_original |
|---:|---:|---:|---:|---:|---:|---:|
| 1000 | 3.1801 | 3.18 | 0.0164 | 3.1276 | 3.2232 | 75.8 |

- The bootstrap estimates are centered near 3.18, with a mean of 3.1801.
  My original estimate from q3 was 3.18. These values help explain where
  the estimates tend to concentrate in the histogram.

- The standard deviation of the bootstrap estimates is 0.0164.
  Approximately 75.8% of the estimates are within 0.02 of my original
  estimate. This gives me a more specific way to describe how closely
  the estimates are grouped.

- The estimates vary from 3.1276 to 3.2232 across the 1,000 bootstrap
  samples.

- Something important I noticed is that the bootstrap distribution is
  centered near the estimate from my original sample, not necessarily
  near the true value of pi. This makes sense because the bootstrap
  repeatedly resamples the same original data rather than generating
  completely new points.

**What is a range of plausible values, based on the sampling
distribution you’ve generated?**

``` r
df_range <-
  df_q4 %>%
  summarize(
    lower = quantile(pi_est, 0.025),
    upper = quantile(pi_est, 0.975)
  )

df_range
```

    ## # A tibble: 1 × 2
    ##   lower upper
    ##   <dbl> <dbl>
    ## 1  3.15  3.21

The central 95% of the bootstrap distribution is approximately between
3.1472 and 3.212. I used the 2.5th and 97.5th percentiles instead of the
minimum and maximum because the extreme bootstrap estimates can vary
considerably from one simulation to another.

### **q5** Bootstrap percentile confidence interval

Compute a bootstrap confidence interval for $\pi$ at the 95% confidence
level (`alpha = 0.05`).

*Hint*: You learned how to do this in `e-stat05-inference` and
`e-stat06-clt`.

``` r
alpha <- 0.05

df_q5 <-
  df_q4 %>%
  summarize(
    pi_lo = quantile(pi_est, alpha / 2),
    pi_up = quantile(pi_est, 1 - alpha / 2)
  )

df_q5
```

    ## # A tibble: 1 × 2
    ##   pi_lo pi_up
    ##   <dbl> <dbl>
    ## 1  3.15  3.21

**Observations:**

The bootstrap percentile confidence interval is \[3.1472, 3.212\]. This
is an estimate of the uncertainty in my Monte Carlo estimate.

### **q6** CLT confidence interval

Compute a CLT-based confidence interval for $\pi$ at the 95% confidence
level (`alpha = 0.05`). Answer the questions below, comparing with your
answer to `q5`.

*Hint 1*: You learned how to do this in `e-stat05-inference` and
`e-stat06-clt`.

*Hint 2*: You have computed the same thing (a 95% confidence interval)
in both q5 and q6. If they disagree strongly, that suggests that you’ve
done something *wrong* in one of the tasks….

``` r
df_q6 <-
  df_q1 %>%
  mutate(value = stat(x, y)) %>%
  summarize(
    pi_est = mean(value),
    se = sd(value) / sqrt(n()),
    pi_lo = pi_est - qnorm(1 - alpha / 2) * se,
    pi_up = pi_est + qnorm(1 - alpha / 2) * se
  )

df_q6
```

    ## # A tibble: 1 × 4
    ##   pi_est     se pi_lo pi_up
    ##    <dbl>  <dbl> <dbl> <dbl>
    ## 1   3.18 0.0161  3.15  3.21

``` r
df_ci_comparison <-
  bind_rows(
    Bootstrap = df_q5 %>% select(pi_lo, pi_up),
    CLT = df_q6 %>% select(pi_lo, pi_up),
    .id = "method"
  ) %>%
  mutate(
    width = pi_up - pi_lo,
    contains_pi = pi_lo <= pi & pi <= pi_up
  )

df_ci_comparison %>%
  knitr::kable(digits = 5)
```

| method    |   pi_lo |   pi_up |  width | contains_pi |
|:----------|--------:|--------:|-------:|:------------|
| Bootstrap | 3.14720 | 3.21200 | 0.0648 | FALSE       |
| CLT       | 3.14835 | 3.21165 | 0.0633 | FALSE       |

**Observations**:

- Does your intervals include the true value of $\pi$?

  - Bootstrap CI: No.

  - CLT CI: No.

  The true value of pi is approximately 3.14159. A 95% confidence
  interval is not guaranteed to contain the true value for every random
  sample. The 95% confidence level describes the approximate coverage of
  the procedure across repeated independent samples, not the probability
  that pi changes or falls inside this particular interval.

- How closely do your bootstrap CI and CLT CI agree?

  - The bootstrap interval is from 3.1472 to 3.212, while the CLT
    interval is from 3.14835 to 3.21165.

  - The lower endpoints differ by 0.00115, and the upper endpoints
    differ by 3.5^{-4}.

  - I expect these methods to produce similar intervals because they
    both estimate uncertainty using the same original sample. The
    bootstrap uses resampling, while the CLT method uses a normal
    approximation to the sampling distribution of the mean.

- Comment on the width of your CI(s). Would your estimate of $\pi$ be
  good enough for roughly estimating an area (e.g., to buy enough paint
  for an art project)? Would your estimate of $\pi$ be good enough for
  precisely calculating a trajectory (e.g., sending a rocket into
  orbit)?

  - The bootstrap interval has a width of 0.0648 and the CLT interval
    has a width of 0.0633.

  - My point estimate differs from the true value by approximately
    1.22%.

  - For something like estimating how much paint to buy, I think this
    would probably be accurate enough for a rough estimate, especially
    if I were already planning to buy a little extra. The acceptable
    error would depend on the size of the project.

  - I would not use this estimate for a calculation requiring very high
    precision, such as calculating a rocket’s trajectory. Small errors
    can matter in such calculations, and a more precise value of pi is
    readily available.

- What would be a *valid* way to make your CI more narrow?

  - We could generate more independent uniform random points instead of
    using only 10,000. The standard error is proportional to the inverse
    square root of the sample size, so a larger sample should reduce the
    uncertainty in our estimate.

  - For example, increasing the sample size from 10,000 to 40,000 would
    be expected to approximately halve the standard error and the width
    of the confidence interval at the same confidence level.

  - This would also reduce the typical estimation error across repeated
    samples, although it does not guarantee that every larger sample
    will produce an estimate closer to the true value.

  - Increasing only the number of bootstrap resamples would make the
    estimated bootstrap percentiles more stable, but it would not add
    new information to the original sample or necessarily make the
    confidence interval narrower.

# References

<!-- -------------------------------------------------- -->

\[1\] Dumoulin and Thouin, “A Ballistic Monte Carlo Approximation of Pi”
(2014) ArXiv, [link](https://arxiv.org/abs/1404.1499)

\[2\] “How Mathematicians Used A Pump-Action Shotgun to Estimate Pi”,
[link](https://medium.com/the-physics-arxiv-blog/how-mathematicians-used-a-pump-action-shotgun-to-estimate-pi-c1eb776193ef)

\[3\] Art Owen “Monte Carlo”,
[link](https://statweb.stanford.edu/~owen/mc/)
