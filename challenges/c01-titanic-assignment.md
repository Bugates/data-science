RMS Titanic
================
Navya Tiwari

- [Resubmission Updates](#resubmission-updates)
- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
- [First Look](#first-look)
  - [**q1** Perform a glimpse of `df_titanic`. What variables are in
    this
    dataset?](#q1-perform-a-glimpse-of-df_titanic-what-variables-are-in-this-dataset)
  - [**q2** Skim the Wikipedia article on the RMS Titanic, and look for
    a total count of souls aboard. Compare against the total computed
    below. Are there any differences? Are those differences large or
    small? What might account for those
    differences?](#q2-skim-the-wikipedia-article-on-the-rms-titanic-and-look-for-a-total-count-of-souls-aboard-compare-against-the-total-computed-below-are-there-any-differences-are-those-differences-large-or-small-what-might-account-for-those-differences)
  - [**q3** Create a plot showing the count of persons who *did*
    survive, along with aesthetics for `Class` and `Sex`. Document your
    observations
    below.](#q3-create-a-plot-showing-the-count-of-persons-who-did-survive-along-with-aesthetics-for-class-and-sex-document-your-observations-below)
- [Deeper Look](#deeper-look)
  - [**q4** Replicate your visual from q3, but display `Prop` in place
    of `n`. Document your observations, and note any new/different
    observations you make in comparison with q3. Is there anything
    *fishy* in your
    plot?](#q4-replicate-your-visual-from-q3-but-display-prop-in-place-of-n-document-your-observations-and-note-any-newdifferent-observations-you-make-in-comparison-with-q3-is-there-anything-fishy-in-your-plot)
  - [**q5** Create a plot showing the group-proportion of occupants who
    *did* survive, along with aesthetics for `Class`, `Sex`, *and*
    `Age`. Document your observations
    below.](#q5-create-a-plot-showing-the-group-proportion-of-occupants-who-did-survive-along-with-aesthetics-for-class-sex-and-age-document-your-observations-below)
- [Notes](#notes)

# Resubmission Updates

**Grader Comment:** In q3, the observations about the number of male and
female survivors and the decreasing proportion of male to female
survivors across the different classes are not supported by the
visualization.

**Update made:** I corrected my observations in q3 to accurately
describe the number of male and female survivors across the three
passenger classes and the crew. I also included a table of the survivor
counts to support my observations. I clarified that the number of
survivors alone cannot be used to determine which group was more likely
to survive because the original number of occupants differs across
groups.

**Grader Comment:** The stacked bar chart in q3 makes it difficult to
compare the number of male and female survivors. Try using
`position = "dodge"`.

**Update made:** I updated the visualization in q3 to display the male
and female survivor counts next to each other using
`position = "dodge"`. I also grouped the data by class and sex and
calculated the total number of survivors in each group before plotting.
This makes it easier to directly compare the number of male and female
survivors.

**Grader Comment:** Rewrite the q3 code to define the aesthetic mappings
within `ggplot()` rather than within `geom_col()`.

**Update made:** I moved the aesthetic mappings into `ggplot()` and
added `geom_col()` as a separate layer. I also applied this code styling
to q4 and q5 for consistency.

**Additional updates:** I expanded my explanation of why the proportions
in q4 can exceed 1 and clarified how the visualization in q5 addresses
this issue. I also excluded groups with zero occupants from the
visualizations of survival proportions and expanded my observations
about the relationships between class, sex, age, and survival.

**Further updates:** I retained the original proportion plots and added
a correctly aggregated survival rate and the group sizes for 100%
survival.

*Purpose*: Most datasets have at least a few variables. Part of our task
in analyzing a dataset is to understand trends as they vary across these
different variables. Unless we’re careful and thorough, we can easily
miss these patterns. In this challenge you’ll analyze a dataset with a
small number of categorical variables and try to find differences among
the groups.

*Reading*: (Optional) [Wikipedia
article](https://en.wikipedia.org/wiki/RMS_Titanic) on the RMS Titanic.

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

df_titanic <- as_tibble(Titanic)
```

*Background*: The RMS Titanic sank on its maiden voyage in 1912; about
67% of the people aboard died.

# First Look

<!-- -------------------------------------------------- -->

### **q1** Perform a glimpse of `df_titanic`. What variables are in this dataset?

``` r
df_titanic %>%
  glimpse()
```

    ## Rows: 32
    ## Columns: 5
    ## $ Class    <chr> "1st", "2nd", "3rd", "Crew", "1st", "2nd", "3rd", "Crew", "1s…
    ## $ Sex      <chr> "Male", "Male", "Male", "Male", "Female", "Female", "Female",…
    ## $ Age      <chr> "Child", "Child", "Child", "Child", "Child", "Child", "Child"…
    ## $ Survived <chr> "No", "No", "No", "No", "No", "No", "No", "No", "No", "No", "…
    ## $ n        <dbl> 0, 0, 35, 0, 0, 0, 17, 0, 118, 154, 387, 670, 4, 13, 89, 3, 5…

**Observations**:

- The dataset contains five variables: `Class`, `Sex`, `Age`,
  `Survived`, and `n`.

- `Class` represents whether a person belonged to first class, second
  class, third class, or the crew.

- `Sex` represents whether the person was male or female.

- `Age` separates the occupants into adults and children.

- `Survived` represents whether or not the person survived.

- `n` represents the number of people belonging to each combination of
  these categories.

- Something important to note is that each row does not represent an
  individual person. Instead, each row represents a group of people with
  the same combination of characteristics.

### **q2** Skim the [Wikipedia article](https://en.wikipedia.org/wiki/RMS_Titanic) on the RMS Titanic, and look for a total count of souls aboard. Compare against the total computed below. Are there any differences? Are those differences large or small? What might account for those differences?

``` r
df_titanic %>%
  summarize(total = sum(n))
```

    ## # A tibble: 1 × 1
    ##   total
    ##   <dbl>
    ## 1  2201

**Observations**:

- The dataset has 2,201 people, while the figure I found in the
  Wikipedia article was 2,208 people, so there is a difference of 7
  people.

``` r
df_titanic %>%
  summarize(
    total = sum(n),
    difference = 2208 - total,
    percentage_difference = 100 * difference / 2208
  )
```

    ## # A tibble: 1 × 3
    ##   total difference percentage_difference
    ##   <dbl>      <dbl>                 <dbl>
    ## 1  2201          7                 0.317

- The difference accounts for approximately 0.32% of the reported total
  number of people aboard. Initially, I felt that this was a pretty
  small difference compared to the total number of people.

- However, this question also made me think about how this difference
  might affect the analysis. The class, sex, age, and survival outcomes
  of the seven people could influence the comparisons we make.

- For example, if most of the people responsible for the difference
  belonged to a relatively small group, their inclusion or exclusion
  could have a larger effect on the calculated survival proportion for
  that group than on the overall survival proportion.

- The difference could come from uncertainty in the historical records.
  Passenger lists may have contained people who cancelled at the last
  minute, people traveling under different names, or other
  inconsistencies.

- To better understand the reason for this difference, I would want to
  compare the original passenger and crew records used to construct the
  dataset with the historical sources used for the reported total of
  2,208 people.

### **q3** Create a plot showing the count of persons who *did* survive, along with aesthetics for `Class` and `Sex`. Document your observations below.

*Note*: There are many ways to do this.

``` r
df_survivors <-
  df_titanic %>%
  filter(Survived == "Yes") %>%
  group_by(Class, Sex) %>%
  summarize(
    n = sum(n),
    .groups = "drop"
  )

df_survivors %>%
  ggplot(
    mapping = aes(
      x = Class,
      y = n,
      fill = Sex
    )
  ) +
  geom_col(position = "dodge") +
  labs(
    x = "Class",
    y = "Number of survivors",
    fill = "Sex"
  )
```

![](c01-titanic-assignment_files/figure-gfm/q3-task-1.png)<!-- -->

To make it easier to compare the actual number of male and female
survivors, I also displayed the counts in a table.

``` r
df_survivors %>%
  pivot_wider(
    names_from = Sex,
    values_from = n
  ) %>%
  mutate(
    male_to_female_ratio = Male / Female
  )
```

    ## # A tibble: 4 × 4
    ##   Class Female  Male male_to_female_ratio
    ##   <chr>  <dbl> <dbl>                <dbl>
    ## 1 1st      141    62                0.440
    ## 2 2nd       93    25                0.269
    ## 3 3rd       90    88                0.978
    ## 4 Crew      20   192                9.6

**Observations**:

- In first class, there were 141 female survivors compared to 62 male
  survivors. In second class, there were 93 female survivors compared to
  25 male survivors. In both of these classes, the number of female
  survivors was considerably higher than the number of male survivors.

- In third class, the number of male and female survivors was almost
  equal. There were 88 male survivors and 90 female survivors.

- The crew shows a very different pattern from the passenger classes.
  There were 192 male crew members who survived compared to only 20
  female crew members.

- Something interesting I noticed was that the ratio of male to female
  survivors decreases from first to second class, but then increases in
  third class and increases considerably for the crew. Therefore, there
  is no consistent decreasing trend across all four groups.

- Having the bars next to each other makes these differences much easier
  to see compared to the original stacked bar chart.

- However, this visualization only shows the number of people who
  survived. It does not account for how many male and female occupants
  were originally in each class.

- For example, the large number of surviving male crew members could be
  related to the fact that there were many more male crew members aboard
  in the first place.

- To determine whether a particular group was more likely to survive, I
  would need to calculate the proportion of survivors relative to the
  total number of people in each group.

# Deeper Look

<!-- -------------------------------------------------- -->

Raw counts give us a sense of totals, but they are not as useful for
understanding differences between groups. This is because the
differences we see in counts could be due to either the relative size of
the group OR differences in outcomes for those groups. To make
comparisons between groups, we should also consider *proportions*.\[1\]

The following code computes proportions within each `Class, Sex, Age`
group.

``` r
df_prop <-
  df_titanic %>%
  group_by(Class, Sex, Age) %>%
  mutate(
    Total = sum(n),
    Prop = n / Total
  ) %>%
  ungroup()

df_prop
```

    ## # A tibble: 32 × 7
    ##    Class Sex    Age   Survived     n Total    Prop
    ##    <chr> <chr>  <chr> <chr>    <dbl> <dbl>   <dbl>
    ##  1 1st   Male   Child No           0     5   0    
    ##  2 2nd   Male   Child No           0    11   0    
    ##  3 3rd   Male   Child No          35    48   0.729
    ##  4 Crew  Male   Child No           0     0 NaN    
    ##  5 1st   Female Child No           0     1   0    
    ##  6 2nd   Female Child No           0    13   0    
    ##  7 3rd   Female Child No          17    31   0.548
    ##  8 Crew  Female Child No           0     0 NaN    
    ##  9 1st   Male   Adult No         118   175   0.674
    ## 10 2nd   Male   Adult No         154   168   0.917
    ## # ℹ 22 more rows

### **q4** Replicate your visual from q3, but display `Prop` in place of `n`. Document your observations, and note any new/different observations you make in comparison with q3. Is there anything *fishy* in your plot?

``` r
df_prop %>%
  filter(Survived == "Yes", Total > 0) %>%
  group_by(Class, Sex) %>%
  summarize(
    Prop = sum(Prop),
    .groups = "drop"
  ) %>%
  ggplot(
    mapping = aes(
      x = Class,
      y = Prop,
      fill = Sex
    )
  ) +
  geom_col(position = "dodge") +
  geom_hline(
    yintercept = 1,
    linetype = "dashed"
  ) +
  labs(
    x = "Class",
    y = "Sum of survival proportions",
    fill = "Sex"
  )
```

![](c01-titanic-assignment_files/figure-gfm/q4-task-1.png)<!-- -->

I also retained the stacked version of the visualization to better
understand the issue I noticed in my original analysis.

``` r
df_prop %>%
  filter(Survived == "Yes", Total > 0) %>%
  ggplot(
    mapping = aes(
      x = Class,
      y = Prop,
      fill = Sex
    )
  ) +
  geom_col() +
  geom_hline(
    yintercept = 1,
    linetype = "dashed"
  ) +
  labs(
    x = "Class",
    y = "Sum of survival proportions",
    fill = "Sex"
  )
```

![](c01-titanic-assignment_files/figure-gfm/q4-stacked-1.png)<!-- -->

**Observations**:

- The proportions give a different picture than the raw counts. For
  example, the large number of surviving male crew members in q3 does
  not mean that male crew members had a particularly high survival rate.

- The relative heights of the male and female bars also look different
  compared to q3. However, I noticed that there is a problem with how
  the proportions are being combined in this visualization.

**Is there anything fishy going on in your plot?**

- Some of the bars go above 1, which would suggest a survival proportion
  greater than 100%. This is not possible for an individual group.

- I added a dashed horizontal line at 1 to make it easier to identify
  this issue.

- Looking back at how `df_prop` was created, the proportions were
  calculated separately for each combination of class, sex, and age.

- When I combine the proportions for adults and children, I am adding
  proportions that have different denominators. This means that the
  resulting value does not represent the overall survival proportion for
  that class and sex.

- The stacked visualization makes this issue even more apparent because
  it combines the proportions of male and female occupants as well.

- Simply changing the bars from stacked to dodged does not completely
  solve the issue because the adult and child survival proportions are
  still being combined.

- If I wanted to calculate an overall survival proportion for each class
  and sex, I would need to divide the total number of survivors in that
  group by the total number of occupants in that group.

- Alternatively, I could separate the adults and children so that each
  bar represents the survival proportion for a specific combination of
  class, sex, and age. This is what I explore in q5.

To obtain the actual overall survival proportion, I combined the counts
before dividing. Each passenger contributes to the numerator or
denominator once, regardless of age.

``` r
df_class_sex <-
  df_titanic %>%
  group_by(Class, Sex) %>%
  summarize(total = sum(n), survivors = sum(n[Survived == "Yes"]),
            .groups = "drop") %>%
  mutate(survival_rate = survivors / total)

knitr::kable(df_class_sex, digits = 4)
```

| Class | Sex    | total | survivors | survival_rate |
|:------|:-------|------:|----------:|--------------:|
| 1st   | Female |   145 |       141 |        0.9724 |
| 1st   | Male   |   180 |        62 |        0.3444 |
| 2nd   | Female |   106 |        93 |        0.8774 |
| 2nd   | Male   |   179 |        25 |        0.1397 |
| 3rd   | Female |   196 |        90 |        0.4592 |
| 3rd   | Male   |   510 |        88 |        0.1725 |
| Crew  | Female |    23 |        20 |        0.8696 |
| Crew  | Male   |   862 |       192 |        0.2227 |

``` r
df_class_sex %>%
  ggplot(mapping = aes(x = Class, y = survival_rate, fill = Sex)) +
  geom_col(position = "dodge") +
  scale_y_continuous(labels = scales::label_percent(), limits = c(0, 1)) +
  labs(x = "Class", y = "Overall survival proportion", fill = "Sex") +
  theme_minimal()
```

![](c01-titanic-assignment_files/figure-gfm/q4-correct-proportions-1.png)<!-- -->

This corrected graph shows that the survival proportion is higher for
women in each class and among the crew. The crew is a useful example:
more men survived in absolute numbers, but a much larger fraction of
women survived. Unlike the original q4 graph, all of these proportions
are between zero and one.

### **q5** Create a plot showing the group-proportion of occupants who *did* survive, along with aesthetics for `Class`, `Sex`, *and* `Age`. Document your observations below.

*Hint*: Don’t forget that you can use `facet_grid` to help consider
additional variables!

``` r
df_prop %>%
  filter(Survived == "Yes", Total > 0) %>%
  ggplot(
    mapping = aes(
      x = Class,
      y = Prop,
      fill = Sex
    )
  ) +
  geom_col(position = "dodge") +
  facet_grid(Age ~ .) +
  scale_y_continuous(
    labels = scales::label_percent(),
    limits = c(0, 1)
  ) +
  labs(
    x = "Class",
    y = "Survival proportion",
    fill = "Sex"
  )
```

![](c01-titanic-assignment_files/figure-gfm/q5-task-1.png)<!-- -->

I also wanted to look at the actual survival proportions to better
support the observations I made from the visualization.

``` r
df_prop %>%
  filter(Survived == "Yes", Total > 0) %>%
  select(Class, Sex, Age, n, Total, Prop) %>%
  mutate(
    survival_percentage = round(100 * Prop, 1)
  )
```

    ## # A tibble: 14 × 7
    ##    Class Sex    Age       n Total   Prop survival_percentage
    ##    <chr> <chr>  <chr> <dbl> <dbl>  <dbl>               <dbl>
    ##  1 1st   Male   Child     5     5 1                    100  
    ##  2 2nd   Male   Child    11    11 1                    100  
    ##  3 3rd   Male   Child    13    48 0.271                 27.1
    ##  4 1st   Female Child     1     1 1                    100  
    ##  5 2nd   Female Child    13    13 1                    100  
    ##  6 3rd   Female Child    14    31 0.452                 45.2
    ##  7 1st   Male   Adult    57   175 0.326                 32.6
    ##  8 2nd   Male   Adult    14   168 0.0833                 8.3
    ##  9 3rd   Male   Adult    75   462 0.162                 16.2
    ## 10 Crew  Male   Adult   192   862 0.223                 22.3
    ## 11 1st   Female Adult   140   144 0.972                 97.2
    ## 12 2nd   Female Adult    80    93 0.860                 86  
    ## 13 3rd   Female Adult    76   165 0.461                 46.1
    ## 14 Crew  Female Adult    20    23 0.870                 87

**Observations**:

- Female adults had considerably higher survival proportions than male
  adults across all three passenger classes and the crew.

- Approximately 97% of first-class adult women survived, compared to
  approximately 33% of first-class adult men.

- In second class, approximately 86% of adult women survived compared to
  approximately 8% of adult men.

- Third class adult women had a lower survival proportion than first and
  second-class adult women. Approximately 46% of third-class adult women
  survived.

- Class also appears to be related to survival among adult men. First
  class adult men had a higher survival proportion than both second and
  third-class adult men. However, the survival proportion for
  third-class adult men was higher than that of second-class adult men,
  so the relationship does not consistently follow the order of the
  classes.

- All first and second class children in this dataset survived, while
  third class children had considerably lower survival proportions.

- Approximately 27% of third class male children survived, compared to
  approximately 45% of third class female children.

- The crew is especially interesting because its pattern is very
  different for men and women. Although many more male crew members
  survived in terms of raw counts, approximately 87% of female crew
  members survived compared to approximately 22% of male crew members.

- This comparison helped me understand why looking at proportions rather
  than raw counts is important when comparing groups of different sizes.

**If you saw something fishy in q4 above, use your new plot to explain
the fishiness.**

- The q4 graph looked strange because it combined the adult and child
  survival proportions. Since these proportions were calculated using
  different denominators, adding them together did not produce a
  meaningful overall survival proportion.

- Separating adults and children using `facet_grid()` allows me to
  compare the survival proportions for each age group separately.

- Using dodged bars also prevents the male and female survival
  proportions from being stacked together.

- Each bar now represents the survival proportion of a specific
  combination of class, sex, and age. As a result, none of the survival
  proportions exceed 100%.

- There are no child crew members in this dataset. Therefore, their
  survival proportions are undefined because the total number of
  occupants in these groups is zero. I excluded these empty groups
  rather than treating their survival proportions as zero.

``` r
df_full_survival <-
  df_prop %>%
  filter(Survived == "Yes", Total > 0, near(Prop, 1)) %>%
  select(Class, Sex, Age, survivors = n, total = Total)

knitr::kable(df_full_survival)
```

| Class | Sex    | Age   | survivors | total |
|:------|:-------|:------|----------:|------:|
| 1st   | Male   | Child |         5 |     5 |
| 2nd   | Male   | Child |        11 |    11 |
| 1st   | Female | Child |         1 |     1 |
| 2nd   | Female | Child |        13 |    13 |

The table shows the exact group sizes for the 100% survival groups.
First-class children included 5 boys and 1 girl, while second-class
children included 11 boys and 13 girls. All survived in these recorded
groups, but the small denominators make it important not to generalize
those percentages to other situations.

**Women and children first policy**

- The survival patterns appear consistent with the idea of women and
  children being prioritized during the evacuation. Adult women had
  higher survival proportions than adult men across all four groups.

- However, the differences between first and second class children and
  third class children suggest that age and sex alone do not fully
  explain the differences in survival.

- Class also appears to matter even when comparing people of the same
  sex and age group. For example, first-class adult women had higher
  survival proportions than third-class adult women.

- Something important to consider is that some groups contained
  considerably fewer people than others. For example, the number of
  first-class children was relatively small. A survival proportion of
  100% in this group does not necessarily mean that every child in
  similar circumstances would have survived.

- Although the results appear consistent with the women and children
  first policy, I cannot conclude from this dataset alone that the
  policy caused all of the observed differences in survival.

- Other factors, such as the location of passenger cabins, access to
  lifeboats, and the timing of evacuation, could also have influenced
  survival.

- To better understand why survival differed between the passenger
  classes, I would want information about the location of passenger
  cabins, the routes available to reach the lifeboats, and the timing of
  when different groups were able to begin evacuating.

# Notes

<!-- -------------------------------------------------- -->

\[1\] This is basically the same idea as [Dimensional
Analysis](https://en.wikipedia.org/wiki/Dimensional_analysis); computing
proportions is akin to non-dimensionalizing a quantity.
