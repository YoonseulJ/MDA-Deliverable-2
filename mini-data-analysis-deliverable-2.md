# Mini Data-Analysis: Deliverable 2


Total points available: 61

# Task 0: Setup

Begin by loading your data and the tidyverse package below:

**0.1: Load Packages**

Typically, R Packages are loaded in at the very beginning of the
analysis. If you later want to use other packages, please come back and
add them here:

``` r
library(tidyverse)
library(diversedata)

#--- Add any other packages below this line ---#
library(moderndive)
```

# Task 1: Your Research Questions

### 1.1: Write Research Questions (1 point)

First, write out the two research questions you defined in Milestone 1.
If you’d like to refine them, you can do so here and just write the new
question. This will guide your work through Milestone 2:

<!-------------------------- Start your work below ---------------------------->

Q1 (Primary): Is there a relationship between the size class and
temperature of a fire?

Q2 (Secondary): Does the relationship between the size class and
temperature of a fire change based on the general cause?

<!----------------------------------------------------------------------------->

# Task 2: Summarizing Your Data

### 2.1: Summarize Over Levels of a Categorical Variable **(8 points)**

Use your `tidyverse` knowledge to create one table that calculates mean
of one numeric variable for each of the levels of another categorical
variable (for example, the mean age of each class in the titanic data).

Show the outputted table.

<!-------------------------- Start your work below ---------------------------->

``` r
wildfire |>
    filter(!is.na(temperature)) |>
    group_by(general_cause) |>
    summarize(avg_temp = mean(temperature))
```

    # A tibble: 15 × 2
       general_cause        avg_temp
       <chr>                   <dbl>
     1 Agriculture Industry    16.4 
     2 Forest Industry          9.04
     3 Government              15.6 
     4 Incendiary              14.6 
     5 Lightning               21.9 
     6 Oil & Gas Industry      16.6 
     7 Other Industry          15.7 
     8 Power Line Industry     16.7 
     9 Prescribed Fire         14.1 
    10 Railroad                17.6 
    11 Recreation              15.0 
    12 Resident                15.3 
    13 Restart                 19.2 
    14 Under Investigation     13.6 
    15 Undetermined            16.9 

<!----------------------------------------------------------------------------->

### 2.2: Plot Distributions (8 points)

- **2.2.1** Use `ggplot` to plot the distribution of one of the numeric
  variables in your tidied data set.

- **2.2.2** Use `ggplot` to create a visualization showing the relative
  proportions of each category/level for one of categorical variable in
  your tidied data set.

Clearly label the variable that is being plotted in each plot. Make sure
the output is as clear as possible, provide an English title along with
readable x and y column names

<!-------------------------- Start your work below ---------------------------->

``` r
wildfire |> 
    filter(!is.na(temperature)) |>
    ggplot(aes(x = temperature)) + geom_histogram(bins = 25) +
    labs(
        title = 'Distribution of Fire Temperatures',
        x = 'Temperature') +
    theme(legend.position = 'bottom')
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
wildfire |>
    filter(!is.na(size_class)) |>
    count(size_class) |>
    mutate(prop = n / sum(n)) |>
    ggplot(aes(x = size_class, y = prop)) +
    geom_col() +
    scale_y_continuous(labels = scales::percent) +
    labs(
        title = 'Proportion of Fires by Size Class',
         x = 'Size Class', y = 'Percent of Fires')
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-3-2.png)

<!----------------------------------------------------------------------------->

# Task 3: Exploring Relationships

### 3.1: Visualize Relationships **(12 points)**

Now, for *each* of your research questions, choose one Graphing Task.
Discuss the results (does this help answer your research question, or
point toward more things to further explore?).

Ensure that the output of each operation is printed!

Also make sure that you’re using `dplyr` and `ggplot2` rather than base
R. Outside of this project, you may find that you prefer using base R
functions for certain tasks, and that’s just fine! But part of this
project is for you to practice the tools we learned in class, which is
dplyr and ggplot2.

**Graphing Tasks:**

- G1. Create a graph of your choosing, make one of the axes logarithmic,
  and format the axes labels so that they are easier to read but still
  say what is being measured (log-scaled).

- G2. Make a graph where it makes sense to customize the alpha
  transparency.

- G3. Create a graph that has at least two geom\_\* layers.

- G4. Create 3 histograms, with each histogram having different sized
  bins. Pick the “best” one and explain why it is the best.

- G5: Create a graph where you map the colour of a line/point/plot to
  the level of categorical variable, using a colourblind-friendly
  palette

- G6: Create a plot that involves facets (sub-panels)

All of your plots should follow the guidelines presented in class with
clear axis labels, titles, etc.

<!------------------------- Start your work below ----------------------------->

**Primary Question:**

Task:

``` r
# Plot 1
wildfire |>
    filter(!is.na(temperature), !is.na(size_class)) |>
    ggplot(aes(x = size_class, y = temperature)) +
    geom_boxplot(outlier.shape = NA) +
    geom_jitter(width = 0.2, alpha = 0.2) +
    labs(
        title = 'Fire Temperature by Size Class',
         x = 'Size Class', y = 'Temperature')
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-4-1.png)

Discussion: The boxplot suggests there is a positive relationship
between size class and temperature as every size class has a much higher
concentration of high temperature fires. Additionally, median
temperature rises steadily from size class A to E suggesting larger
fires tend to occur at higher temperatures. Larger class fires almost
never occur in cold conditions, but small class fires happen across
nearly the whole temperature range. Based on the plot, I would like to
check whether the differences in mean temperature between size classes
are statistically meaningful.

**Secondary Question:**

Task:

``` r
# Plot 2
wildfire |>
    filter(!is.na(temperature), !is.na(size_class), !is.na(general_cause)) |>
    ggplot(aes(x = size_class, y = temperature)) +
    geom_boxplot() +
    facet_wrap(~ general_cause) +
    labs(
        title = 'Fire Temperature by Size Class and General Cause',
         x = 'Size Class', y = 'Temperature')
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-5-1.png)

Discussion: The relationship looks different across causes which
suggests cause may have an influence on the relationship between size
class and temperature. Several causes show a clear increasing trend in
median temperature from classes A to E while some are fairly unchanging
across classes and others such as Forest Industry fires seem to occur at
lower temperatures than most other causes.

<!----------------------------------------------------------------------------->

### 3.2: Fit a Model **(3 points)**

Fit a linear model or run a hypothesis test that provides insight on
this variable with respect to the research question. Store the model
object as a variable, and print its output to screen.

<!-------------------------- Start your work below ---------------------------->

``` r
fires_lm <- lm(temperature ~ size_class * general_cause, data = wildfire)
fires_lm
```

    Call:
    lm(formula = temperature ~ size_class * general_cause, data = wildfire)

    Coefficients:
                                     (Intercept)  
                                        15.45324  
                                     size_classB  
                                         1.66560  
                                     size_classC  
                                         3.81397  
                                     size_classD  
                                         2.10231  
                                     size_classE  
                                         2.93009  
                    general_causeForest Industry  
                                        -6.15324  
                         general_causeGovernment  
                                        -1.27172  
                         general_causeIncendiary  
                                        -0.97613  
                          general_causeLightning  
                                         5.55145  
                 general_causeOil & Gas Industry  
                                         0.69801  
                     general_causeOther Industry  
                                         0.89354  
                general_causePower Line Industry  
                                         0.86271  
                    general_causePrescribed Fire  
                                        -2.81324  
                           general_causeRailroad  
                                         1.82214  
                         general_causeRecreation  
                                        -0.43598  
                           general_causeResident  
                                        -0.26542  
                            general_causeRestart  
                                         3.02350  
                general_causeUnder Investigation  
                                        -3.69991  
                       general_causeUndetermined  
                                         1.37866  
        size_classB:general_causeForest Industry  
                                        -3.71828  
        size_classC:general_causeForest Industry  
                                        -0.06134  
        size_classD:general_causeForest Industry  
                                         3.34769  
        size_classE:general_causeForest Industry  
                                        -0.98009  
             size_classB:general_causeGovernment  
                                         1.25680  
             size_classC:general_causeGovernment  
                                         2.55451  
             size_classD:general_causeGovernment  
                                         8.21617  
             size_classE:general_causeGovernment  
                                         3.38839  
             size_classB:general_causeIncendiary  
                                        -1.42059  
             size_classC:general_causeIncendiary  
                                        -4.57627  
             size_classD:general_causeIncendiary  
                                         1.41288  
             size_classE:general_causeIncendiary  
                                         2.14835  
              size_classB:general_causeLightning  
                                        -0.13010  
              size_classC:general_causeLightning  
                                        -1.13366  
              size_classD:general_causeLightning  
                                         0.66363  
              size_classE:general_causeLightning  
                                         0.23996  
     size_classB:general_causeOil & Gas Industry  
                                        -0.93509  
     size_classC:general_causeOil & Gas Industry  
                                        -2.53665  
     size_classD:general_causeOil & Gas Industry  
                                         2.90643  
     size_classE:general_causeOil & Gas Industry  
                                         3.71866  
         size_classB:general_causeOther Industry  
                                        -3.50297  
         size_classC:general_causeOther Industry  
                                       -10.08297  
         size_classD:general_causeOther Industry  
                                        -5.44909  
         size_classE:general_causeOther Industry  
                                         8.72313  
    size_classB:general_causePower Line Industry  
                                        -0.87162  
    size_classC:general_causePower Line Industry  
                                        -2.16718  
    size_classD:general_causePower Line Industry  
                                         1.48729  
    size_classE:general_causePower Line Industry  
                                         0.16572  
        size_classB:general_causePrescribed Fire  
                                         0.02774  
        size_classC:general_causePrescribed Fire  
                                        -6.45397  
        size_classD:general_causePrescribed Fire  
                                         8.25769  
        size_classE:general_causePrescribed Fire  
                                         6.42991  
               size_classB:general_causeRailroad  
                                        -1.68812  
               size_classC:general_causeRailroad  
                                         0.66065  
               size_classD:general_causeRailroad  
                                         2.12230  
               size_classE:general_causeRailroad  
                                              NA  
             size_classB:general_causeRecreation  
                                        -2.24980  
             size_classC:general_causeRecreation  
                                        -3.82137  
             size_classD:general_causeRecreation  
                                        -0.04815  
             size_classE:general_causeRecreation  
                                         1.18598  
               size_classB:general_causeResident  
                                        -1.22041  
               size_classC:general_causeResident  
                                        -4.03162  
               size_classD:general_causeResident  
                                        -2.32461  
               size_classE:general_causeResident  
                                        -0.78458  
                size_classB:general_causeRestart  
                                        -0.31293  
                size_classC:general_causeRestart  
                                        -0.62405  
                size_classD:general_causeRestart  
                                         4.92094  
                size_classE:general_causeRestart  
                                              NA  
    size_classB:general_causeUnder Investigation  
                                        -1.35577  
    size_classC:general_causeUnder Investigation  
                                        -8.06730  
    size_classD:general_causeUnder Investigation  
                                         2.47769  
    size_classE:general_causeUnder Investigation  
                                        10.61658  
           size_classB:general_causeUndetermined  
                                        -1.92593  
           size_classC:general_causeUndetermined  
                                        -3.66684  
           size_classD:general_causeUndetermined  
                                         1.89912  
           size_classE:general_causeUndetermined  
                                         4.11801  

<!----------------------------------------------------------------------------->

### 3.3: Investigate Your Model (3 points)

Produce something relevant from your fitted model: either predictions on
Y, or a single value like a regression coefficient or a p-value.

- Be sure to indicate in writing what you chose to produce.
- Your code should either output a tibble (in which case you should
  indicate the column that contains the thing you’re looking for), or
  the thing you’re looking for itself.
- Obtain your results using the `moderndive` package we have used in
  class.

<!-------------------------- Start your work below ---------------------------->

``` r
get_regression_table(fires_lm)
```

    # A tibble: 75 × 7
       term                   estimate std_error statistic p_value lower_ci upper_ci
       <chr>                     <dbl>     <dbl>     <dbl>   <dbl>    <dbl>    <dbl>
     1 intercept                15.5       0.36     43.0     0       14.7     16.2  
     2 size_class-B              1.67      0.6       2.77    0.006    0.489    2.84 
     3 size_class-C              3.81      0.956     3.99    0        1.94     5.69 
     4 size_class-D              2.10      2.33      0.901   0.368   -2.47     6.68 
     5 size_class-E              2.93      2.85      1.03    0.303   -2.65     8.51 
     6 general_cause-Forest …   -6.15      0.515   -11.9     0       -7.16    -5.14 
     7 general_cause-Governm…   -1.27      0.806    -1.58    0.115   -2.85     0.308
     8 general_cause-Incendi…   -0.976     0.409    -2.38    0.017   -1.78    -0.174
     9 general_cause-Lightni…    5.55      0.373    14.9     0        4.82     6.28 
    10 general_cause-Oil & G…    0.698     0.548     1.27    0.203   -0.377    1.77 
    # ℹ 65 more rows

<!----------------------------------------------------------------------------->

I produced the regression table, looking at the estimate column where
each size_class B-E gives the difference in mean temperature compared
with size class A.

# Task 4: Reading and writing data

Get set up for this exercise by making a folder called `output` in the
top level of your project folder / repository. You’ll be saving things
there.

### 4.1 Output Using `here()` (3 points)

Take a summary table that you made from Task 2.1, and write it as a csv
file in your `output` folder. Use the `here::here()` function.

- **Robustness criteria**: You should be able to move your Mini Project
  repository / project folder to some other location on your computer,
  or move this very `.qmd` file to another location within your project
  repository / folder, and your code should still work.
- **Reproducibility criteria**: You should be able to delete the csv
  file, and remake it simply by rendering this `.qmd` file.

<!-------------------------- Start your work below ---------------------------->

``` r
dir.create(here::here("output"), showWarnings = FALSE)

summ_temps <- wildfire |>
    filter(!is.na(temperature)) |>
    group_by(general_cause) |>
    summarize(avg_temp = mean(temperature))

write_csv(summ_temps, here::here('output', 'fire_relations.csv'))
```

<!----------------------------------------------------------------------------->

### 4.2 Input Using `here()` (3 points)

Write your model object from Task 3.2 to an R binary file (an RDS), and
load it again. Be sure to save the binary file in your `output` folder.
Use the functions `saveRDS()` and `readRDS()`.

- The same robustness and reproducibility criteria as in 4.1 apply here.

<!-------------------------- Start your work below ---------------------------->

``` r
saveRDS(fires_lm, here::here('output', "fires_lm.rds"))
fire_model_loaded <- readRDS(here::here('output', 'fires_lm.rds'))
fire_model_loaded
```

    Call:
    lm(formula = temperature ~ size_class * general_cause, data = wildfire)

    Coefficients:
                                     (Intercept)  
                                        15.45324  
                                     size_classB  
                                         1.66560  
                                     size_classC  
                                         3.81397  
                                     size_classD  
                                         2.10231  
                                     size_classE  
                                         2.93009  
                    general_causeForest Industry  
                                        -6.15324  
                         general_causeGovernment  
                                        -1.27172  
                         general_causeIncendiary  
                                        -0.97613  
                          general_causeLightning  
                                         5.55145  
                 general_causeOil & Gas Industry  
                                         0.69801  
                     general_causeOther Industry  
                                         0.89354  
                general_causePower Line Industry  
                                         0.86271  
                    general_causePrescribed Fire  
                                        -2.81324  
                           general_causeRailroad  
                                         1.82214  
                         general_causeRecreation  
                                        -0.43598  
                           general_causeResident  
                                        -0.26542  
                            general_causeRestart  
                                         3.02350  
                general_causeUnder Investigation  
                                        -3.69991  
                       general_causeUndetermined  
                                         1.37866  
        size_classB:general_causeForest Industry  
                                        -3.71828  
        size_classC:general_causeForest Industry  
                                        -0.06134  
        size_classD:general_causeForest Industry  
                                         3.34769  
        size_classE:general_causeForest Industry  
                                        -0.98009  
             size_classB:general_causeGovernment  
                                         1.25680  
             size_classC:general_causeGovernment  
                                         2.55451  
             size_classD:general_causeGovernment  
                                         8.21617  
             size_classE:general_causeGovernment  
                                         3.38839  
             size_classB:general_causeIncendiary  
                                        -1.42059  
             size_classC:general_causeIncendiary  
                                        -4.57627  
             size_classD:general_causeIncendiary  
                                         1.41288  
             size_classE:general_causeIncendiary  
                                         2.14835  
              size_classB:general_causeLightning  
                                        -0.13010  
              size_classC:general_causeLightning  
                                        -1.13366  
              size_classD:general_causeLightning  
                                         0.66363  
              size_classE:general_causeLightning  
                                         0.23996  
     size_classB:general_causeOil & Gas Industry  
                                        -0.93509  
     size_classC:general_causeOil & Gas Industry  
                                        -2.53665  
     size_classD:general_causeOil & Gas Industry  
                                         2.90643  
     size_classE:general_causeOil & Gas Industry  
                                         3.71866  
         size_classB:general_causeOther Industry  
                                        -3.50297  
         size_classC:general_causeOther Industry  
                                       -10.08297  
         size_classD:general_causeOther Industry  
                                        -5.44909  
         size_classE:general_causeOther Industry  
                                         8.72313  
    size_classB:general_causePower Line Industry  
                                        -0.87162  
    size_classC:general_causePower Line Industry  
                                        -2.16718  
    size_classD:general_causePower Line Industry  
                                         1.48729  
    size_classE:general_causePower Line Industry  
                                         0.16572  
        size_classB:general_causePrescribed Fire  
                                         0.02774  
        size_classC:general_causePrescribed Fire  
                                        -6.45397  
        size_classD:general_causePrescribed Fire  
                                         8.25769  
        size_classE:general_causePrescribed Fire  
                                         6.42991  
               size_classB:general_causeRailroad  
                                        -1.68812  
               size_classC:general_causeRailroad  
                                         0.66065  
               size_classD:general_causeRailroad  
                                         2.12230  
               size_classE:general_causeRailroad  
                                              NA  
             size_classB:general_causeRecreation  
                                        -2.24980  
             size_classC:general_causeRecreation  
                                        -3.82137  
             size_classD:general_causeRecreation  
                                        -0.04815  
             size_classE:general_causeRecreation  
                                         1.18598  
               size_classB:general_causeResident  
                                        -1.22041  
               size_classC:general_causeResident  
                                        -4.03162  
               size_classD:general_causeResident  
                                        -2.32461  
               size_classE:general_causeResident  
                                        -0.78458  
                size_classB:general_causeRestart  
                                        -0.31293  
                size_classC:general_causeRestart  
                                        -0.62405  
                size_classD:general_causeRestart  
                                         4.92094  
                size_classE:general_causeRestart  
                                              NA  
    size_classB:general_causeUnder Investigation  
                                        -1.35577  
    size_classC:general_causeUnder Investigation  
                                        -8.06730  
    size_classD:general_causeUnder Investigation  
                                         2.47769  
    size_classE:general_causeUnder Investigation  
                                        10.61658  
           size_classB:general_causeUndetermined  
                                        -1.92593  
           size_classC:general_causeUndetermined  
                                        -3.66684  
           size_classD:general_causeUndetermined  
                                         1.89912  
           size_classE:general_causeUndetermined  
                                         4.11801  

<!----------------------------------------------------------------------------->

# Task 5: Tidy Your Submission Overall

Check over your document and GitHub repository for the following:

### 5.1: Coherence **(2 points)**

The document should read sensibly from top to bottom, with no major
continuity errors. An example of a major continuity error is having a
data set listed for Task 3 that is not part of one of the data sets
listed in Task 1.

### 5.2: Error-free code **(2 points)**

For full marks, all code in the document should run without error and be
completely reproducible.

### 5.3 README **(6 points)**

There should be a file named `README.md` at the top level of your
repository. Its contents should automatically appear when you visit the
repository on GitHub.

Minimum contents of the README file:

- In a sentence or two, explains what this repository is, so that
  future-you or someone else stumbling on your repository can be
  oriented to the repository.
- List the files/folders contained in the repository
- In a sentence or two, briefly explains how to engage with the
  repository. You can assume the person reading knows the material from
  CSI 2300. Basically, if a visitor to your repository wants to explore
  your project, what should they know? How can they reproduce your
  report?

### 5.4 Generative AI Disclosure **(3 points)**

In this course, Generative AI can be used in the following ways:

- to clarify concepts discussed in class

- as an “advanced search engine” (i.e., searching error codes)

- debugging code that students wrote and attempted to debug on their own

Generative AI **CANNOT** be used to generate text or code (including
comments) from scratch.

Any use of Generative AI must be disclosed.

**To disclose your use, please copy and paste the following template
into the README of your GitHub Repository and fill out the relevant
details** \[in square brackets\]. BE SPECIFIC. Saying you used it to
debug your code is not enough. Explicitly describe where you got stuck

Here is an example of a specific, explicit debug:

> “I had the error `attempt to apply non-function` after running my
> code. I used Claude to help me identify that this error was due to me
> attempting to multiply two numbers together without the use of a `*`,
> i.e. `(2)(3)` instead of `2*3`.”

``` markdown

## Generative AI Statement 

Generative AI (through [LIST MODELS USED, i.e. ChatGPT, CoPilot)] was used to 
help me complete  this assignment in the following ways. 

1. [Describe here]

2. [Describe here]

...

I affirm that Generative AI was not used to generate text, code, or comments for 
my assessments. 
```

If you did not use Generative AI, please include the following in your
README:

``` markdown

## Generative AI Statement 

Generative AI was not used in any way throughout this assignment.
```

Assessments suspected of having AI-generated text and/or code, or
assignments where the Generative AI use was not disclosed, will be
flagged and temporarily assigned a grade of zero. Students will be
required to meet with the instructor to receive a grade.

### 5.5 Output **(4 points)**

All output on GitHub is readable, recent and relevant:

- All `.qmd` files have been rendered to their output `.md` files.
- All rendered `.md` files are viewable without errors on Github.
  Examples of errors: Missing plots, “Sorry about that, but we can’t
  show files that are this big right now” messages, error messages from
  broken R code
- All of these output files are up-to-date – that is, they haven’t
  fallen behind after the source (`.qmd`) files have been updated.
- There should be no relic output files. For example, if you were
  rendering a `.qmd` to `.html`, but then changed the output to be only
  a markdown file, then the `.html` file is a relic and should be
  deleted.

# Step 4: Submission

### 4.1: Tag a Release **(1 point)**

To submit this milestone, tag a release on GitHub and submit the link to
Canvas.
