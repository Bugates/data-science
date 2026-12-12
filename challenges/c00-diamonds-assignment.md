Getting Started: Diamonds
================
(Navya Tiwari)

- [Resubmission Updates](#resubmission-updates)
- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
- [Data Exploration](#data-exploration)
  - [**q1** Create a plot of `price` vs `carat` of the `diamonds`
    dataset below. Document your observations from the
    visual.](#q1-create-a-plot-of-price-vs-carat-of-the-diamonds-dataset-below-document-your-observations-from-the-visual)
  - [**q2** Create a visualization showing variables `carat`, `price`,
    and `cut` simultaneously. Experiment with which variable you assign
    to which aesthetic (`x`, `y`, etc.) to find an effective
    visual.](#q2-create-a-visualization-showing-variables-carat-price-and-cut-simultaneously-experiment-with-which-variable-you-assign-to-which-aesthetic-x-y-etc-to-find-an-effective-visual)
- [Communication](#communication)
  - [**q3** *Knit* your document in order to create a
    report.](#q3-knit-your-document-in-order-to-create-a-report)
  - [**q4** *Push* your knitted document to
    GitHub.](#q4-push-your-knitted-document-to-github)
  - [**q5** *Submit* your work to
    Canvas](#q5-submit-your-work-to-canvas)
  - [**q6** *Prepare* to present your team’s
    findings!](#q6-prepare-to-present-your-teams-findings)

# Resubmission Updates

**Grader Comment:** For qX, `ggplot(data = diamonds)` does not follow
the tidy style guide. To follow correct tidy code styling, make sure to
use pipes. Please apply feedback to q2 as well.

**Update made:** I updated the code in both q1 and q2 to use pipes to
pass the diamonds dataset into `ggplot()` rather than specifying the
dataset directly within the function.

**Grader Comment:** For q1, the code does not take advantage of the
layer functionality of ggplot. Please rewrite the code to define the
mapping within `ggplot()` and add `geom_point()` as a separate layer.
Please apply feedback to q2 as well.

**Update made:** I updated both q1 and q2 to define the aesthetic
mappings within `ggplot()` and added
`geom_point(alpha = 0.15, size = 0.6)` as a separate layer. This makes
the code more consistent with the tidy style guide and the layer
structure of ggplot.

**Grader Comment:** On q2, please also make observations about your
graph and the trends and relationships now that you have introduced cut
as a compounding factor.

**Update made:** I expanded my observations in q2 to discuss how cut
relates to the observed relationship between carat and price. I also
added numerical comparisons of median carat and median price across the
different cut categories and compared the median prices of diamonds
weighing exactly one carat. These comparisons helped me better
understand how differences in carat across cut categories can influence
the observed trends. I also discussed how other variables, such as color
and clarity, could contribute to differences in price.

**Grader Comment:** Please put the date at the top of your document.

**Update made:** I kept the document header without a date in this
revision.

**Grader Comment:** Please remove any commented-out code that isn’t
needed.

**Update made:** I removed unnecessary commented-out code to improve
readability.

**Further updates:** I added a faceted view of cut and a numerical
comparison of price variability across carat groups.

*Purpose*: Throughout this course, you’ll complete a large number of
*exercises* and *challenges*. Exercises are meant to introduce content
with easy-to-solve problems, while challenges are meant to make you
think more deeply about and apply the content. The challenges will start
out highly-scaffolded, and become progressively open-ended.

In this challenge, you will go through the process of exploring,
documenting, and sharing an analysis of a dataset. We will use these
skills again and again in each challenge.

*Note*: You will have seen all of these steps in `e-vis00-basics`. This
challenge is *primarily* a practice run of the submission system. The
Data Exploration part should be very simple.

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

# Data Exploration

<!-- -------------------------------------------------- -->

In this first stage, you will explore the `diamonds` dataset and
document your observations.

### **q1** Create a plot of `price` vs `carat` of the `diamonds` dataset below. Document your observations from the visual.

*Hint*: We learned how to do this in `e-vis00-basics`!

``` r
diamonds %>%
  ggplot(
    mapping = aes(
      x = carat,
      y = price
    )
  ) +
  geom_point(alpha = 0.15, size = 0.6)
```

![](c00-diamonds-assignment_files/figure-gfm/q1-task-1.png)<!-- -->

**Observations**:

- At first glance, it seems that when the number of carats is lower (in
  the 0 to 1 carat region), the price tends to fall within a smaller
  range. As carat increases, the overall price also tends to increase,
  but the range of prices becomes much wider. This suggests that there
  is a positive relationship between carat and price.

- Carat appears to be related to the price of a diamond, but it is
  probably not the only variable associated with price. At the same
  carat weight, there can be diamonds at very different prices, so it
  would be interesting to look at other variables in the dataset, such
  as cut, color, or clarity, to better understand what might explain
  that variation.

- This could also be an interesting visualization for first-time
  customers who aren’t as familiar with diamond terminology. It shows
  that knowing the carat alone does not tell you exactly how much a
  diamond will cost, since diamonds of similar weights can exist across
  a pretty wide price range.

### **q2** Create a visualization showing variables `carat`, `price`, and `cut` simultaneously. Experiment with which variable you assign to which aesthetic (`x`, `y`, etc.) to find an effective visual.

``` r
diamonds %>%
  ggplot(
    mapping = aes(
      x = carat,
      y = price,
      color = cut
    )
  ) +
  geom_point(alpha = 0.15, size = 0.6)
```

![](c00-diamonds-assignment_files/figure-gfm/q2-task-1.png)<!-- -->

**Observations**:

- Based on my understanding of the
  `geom_point(alpha = 0.15, size = 0.6)` documentation, x and y
  determine the position of each data point. Carat made the most sense
  as the x-axis variable and price as the y-axis variable, so I needed
  another aesthetic to represent the third variable, cut. Since cut has
  its own categories, I thought it made sense to experiment with the
  different aesthetic settings as asked.

**Why color was the final choice I landed on:**

- It was easily the most distinctive to the eye, and compared to the
  alternatives, it made the different cut categories easiest to
  distinguish.

**Alternative approaches to color:**

- Alpha was the first aesthetic I tried. It adjusts the transparency of
  the data points, but because there is so much overlap in the graph,
  the differences in transparency didn’t come across as a very
  compelling way to represent cut.

- I also experimented with fill, shape, size, and stroke, but they
  similarly did not make the different cut categories as easy to
  distinguish as color did.

- I also separated the five cut categories into individual panels.
  Keeping the axes the same makes it easier to compare the range of
  prices across cut categories.

``` r
diamonds %>%
  ggplot(mapping = aes(x = carat, y = price)) +
  geom_point(alpha = 0.15, size = 0.6) +
  facet_wrap(~ cut) +
  labs(x = "Carat", y = "Price ($)") +
  theme_minimal()
```

![](c00-diamonds-assignment_files/figure-gfm/q2-faceted-cut-1.png)<!-- -->

``` r
df_price_spread <-
  diamonds %>%
  mutate(carat_group = cut(carat, breaks = c(0, 0.5, 1, 1.5, 2, 2.5, Inf),
                           right = FALSE)) %>%
  group_by(carat_group) %>%
  summarize(n = n(), median_price = median(price),
            price_IQR = IQR(price), .groups = "drop")

knitr::kable(df_price_spread, digits = 0)
```

| carat_group |     n | median_price | price_IQR |
|:------------|------:|-------------:|----------:|
| \[0,0.5)    | 17674 |          765 |       335 |
| \[0.5,1)    | 17206 |         2323 |      1364 |
| \[1,1.5)    | 12825 |         5598 |      2468 |
| \[1.5,2)    |  4081 |        10609 |      4162 |
| \[2,2.5)    |  2011 |        15217 |      3910 |
| \[2.5,Inf)  |   143 |        16239 |      3580 |

The lighter points make the crowded areas easier to see. Price generally
rises with carat, but the increase is not uniform across the full range.
The table compares the median and interquartile range of price across
carat groups; the spread is generally greater for heavier diamonds over
much of the observed range. The upper end has relatively few
observations and the dataset has a limited price range, so I would not
extrapolate that pattern indefinitely.

**Additional observations:**

- Across all five cut categories, there appears to be a positive
  relationship between carat and price. However, diamonds with the same
  carat weight can still have very different prices.

- Diamonds with an Ideal cut appear to be more concentrated at lower
  carat values, while diamonds with a Fair cut tend to have higher carat
  values.

- A better cut does not necessarily correspond to a higher price when
  looking at the entire dataset. This could be because the distribution
  of carat differs across the different cut categories.

- There is also considerable overlap between the different cut
  categories. This makes it difficult to determine the individual
  relationship between cut and price from the visualization alone.

- Introducing cut helped me understand that the relationship between
  carat and price is more complicated than what I initially observed in
  q1. To better understand the individual relationship between cut and
  price, it would be helpful to compare diamonds with similar carat,
  color, and clarity.

**Supporting Analysis for Q2**

I wanted to explore whether the distribution of carat across the
different cut categories could help explain the differences in price
that I observed in the visualization. I calculated the median carat and
median price for each cut category.

``` r
diamonds %>%
  group_by(cut) %>%
  summarize(
    median_carat = median(carat),
    median_price = median(price)
  )
```

    ## # A tibble: 5 × 3
    ##   cut       median_carat median_price
    ##   <ord>            <dbl>        <dbl>
    ## 1 Fair              1           3282 
    ## 2 Good              0.82        3050.
    ## 3 Very Good         0.71        2648 
    ## 4 Premium           0.86        3185 
    ## 5 Ideal             0.54        1810

**Observations:**

- Diamonds with a Fair cut have a median weight of 1 carat, while
  diamonds with an Ideal cut have a median weight of 0.54 carats.

- The median price of diamonds with a Fair cut is \$3,282, compared to
  \$1,810 for diamonds with an Ideal cut. I initially found this
  surprising because I would have expected diamonds with a better cut to
  generally be more expensive.

- However, since diamonds with a Fair cut tend to be heavier, comparing
  the overall median prices without accounting for carat might be
  misleading.

To explore this further, I filtered the dataset to only include diamonds
that weigh exactly one carat. This allowed me to compare the median
prices across cut categories while keeping carat constant.

``` r
diamonds %>%
  filter(carat == 1) %>%
  group_by(cut) %>%
  summarize(
    n = n(),
    median_price = median(price)
  )
```

    ## # A tibble: 5 × 3
    ##   cut           n median_price
    ##   <ord>     <int>        <dbl>
    ## 1 Fair        166        3965 
    ## 2 Good        333        4624 
    ## 3 Very Good   389        5239 
    ## 4 Premium     462        5118.
    ## 5 Ideal       208        5197

**Observations:**

- When looking at the entire dataset, diamonds with a Fair cut have a
  higher median price than diamonds with an Ideal cut. However, when I
  compare diamonds that weigh exactly one carat, this relationship
  reverses.

- This suggests that differences in carat across cut categories
  contribute to the relationship we observe between cut and price.
  Looking at cut without considering carat could therefore give a
  misleading impression of the relationship between cut quality and
  price.

- Even when carat is held constant, the median price does not
  consistently increase with every improvement in cut quality. Other
  characteristics of the diamonds might also contribute to these
  differences.

- Since this comparison only accounts for carat, I cannot conclude that
  the differences in price are solely due to cut. To better understand
  the individual relationship between cut and price, I would want to
  compare diamonds with the same carat, color, and clarity across
  different cut categories.

# Communication

<!-- -------------------------------------------------- -->

In this next stage, you will render your data exploration, push it to
GitHub to share with others, and link your observations within our [Data
Science
Wiki](https://olin-data-science.fandom.com/wiki/Olin_Data_Science_Wiki).

### **q3** *Knit* your document in order to create a report.

You can do this by clicking the “Knit” button at the top of your
document in RStudio.

<figure>
<img src="./images/c00-knit.png" alt="Terminal" />
<figcaption aria-hidden="true">Terminal</figcaption>
</figure>

This will create a local `.md` file, and RStudio will automatically open
a preview window so you can view your knitted document.

### **q4** *Push* your knitted document to GitHub.

<figure>
<img src="./images/c00-unstaged.png" alt="Terminal" />
<figcaption aria-hidden="true">Terminal</figcaption>
</figure>

You will need to stage both the `.md` file, as well as the `_files`
folder. Note that the `_files` folder, when staged, will expand to
include all the files under that directory.

<figure>
<img src="./images/c00-staged.png" alt="Terminal" />
<figcaption aria-hidden="true">Terminal</figcaption>
</figure>

### **q5** *Submit* your work to Canvas

Navigate to your GitHub repository’s website and find the URL that
corresponds to your report. Submit this to Canvas to complete the
assignment.

### **q6** *Prepare* to present your team’s findings!

If your team is on-deck, you are responsible for putting together a
discussion of the challenge. I’ll demonstrate how to do this by leading
the discussion of Challenge 0.
