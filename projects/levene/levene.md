# A Monte Carlo Study of Levene's Test and Its Variants

![icons for the UNR, Congreso Argentino de Estadistica, Sociedad Argentina de Estadistica](levene.png)

My undergraduate thesis in Statistics (Universidad Nacional de Rosario), later expanded into a poster at the VIII Jornadas de Jóvenes Investigadores and then into a talk at the Congreso Argentino de Estadística 2026, delivered by my advisor. Advisors and co-authors: Mg. Javier Bussi and Lic. Tomás Capretto.

The project uses Monte Carlo simulation to compare many variants of Levene's test, measuring their type I error (false alarms) and power (real differences detected) across many scenarios.

**Main conclusions**
- The Brown-Forsythe test (median + ANOVA) and its exact version (median + permutation ANOVA) controlled type I error in a wide range of scenarios, with the best power among the tests that did. They are a safe default for comparing variances.
- Each group needs at least 8 observations.
- To detect a standard deviation twice as large (one group different, four groups, 80% power), about 20 observations per group are enough for normal data, 28 for t, 40 for exponential and 100 for lognormal.
- Instead of the median, the interquartile mean or Tukey's biweight mean gave similar results in my simulations.
- Kruskal-Wallis is not recommended: its false alarms kept growing on skewed data.
- All variants are fragile to outliers beyond about 2% contamination.

**Downloads:** [Full thesis](Tesina_Villarruel.pdf) · [Poster, Jornadas de Jóvenes Investigadores](poster.pdf) · [Slides, Congreso Argentino de Estadística 2026](SAE2026.pdf)

## Motivation

Most statisticians know Levene's test, a clever way to turn a test of scale into a test of location. For each observation, subtract the mean of its group and take the absolute value, then run an ANOVA on the result:

Z<sub>ij</sub> = | X<sub>ij</sub> − M<sub>j</sub> |, where M<sub>j</sub> is the center of group j.

My research started with a question: why the ANOVA? There are many non-parametric location tests that could do the job. The classic version was motivated by normal data, which leaves non-normal data without justification. Even when the original data is normal, the absolute deviations are skewed, so ANOVA's own assumption fails, especially in small samples where the central limit theorem doesn't help.

More questions followed. Is comparing 2 groups the same as comparing 20? How does the test respond to outliers? What happens when every group has a different variance? Does the type I error settle as samples grow?

## The variants

**Centers (5):** mean, modified mean, interquartile mean, median, Tukey's biweight mean.

**Tests (12):** ANOVA, permutation ANOVA, ANOVA on logs, ANOVA on square roots, ANOVA with Satterthwaite correction, van der Waerden, Kruskal-Wallis, Mood's median test, Gamma GLM, Winsorized ANOVA, plus the Cucconi and Lepage tests, which test location and scale at once.

**Scenarios**
- **Distributions:** normal, t (5 df), exponential and lognormal.
- **Sample size:** 4 to 1000 per group.
- **Number of groups:** 2 to 20.
- **Effect size:** a standard deviation 1.25, 1.5, 2, 2.5, 3, 4 or 5 times that of the other groups.
- **Pattern of differences:** one group different (1, 1, 1, 2), half and half (1, 1, 2, 2), or all different (1, 1.33, 1.67, 2).
- **Outliers:** a normal mixture with standard deviation 1 and extremely heavy tails, with 0% to 5% contamination.

Each scenario was simulated 1,000 times (10,000 in the main study). 

## Results

## Results

**How to read the charts.** Type I error is *controlled* when it falls between 2.5% and 7.5%. Power is *adequate* at 80% or more. Unless noted, the trends below also held for the t and lognormal distributions and for 8 groups. 

### Center measures
*Type I error · n = 20 · 4 groups · tests: ANOVA, permutation ANOVA, Kruskal-Wallis*

![Type I error of each center measure, by distribution](center_measures.png)

Each dot is one test. For symmetric data (normal), every combination of center and test stays near 5%. For asymmetric data (exponential), only the interquartile mean, the median and Tukey's mean control the error. The same held for sample sizes of 10 and 30 and when I added the other 9 tests.

### Tests
*Type I error · n = 20 · 4 groups · center: median*

![Type I error of each test, by distribution](tests.png)

On normal data most tests stay near 5%. On exponential data only ANOVA, permutation ANOVA, Welch ANOVA and ANOVA on square roots control the error. 

While not show in this graph, with 8 or more groups, Welch and square root ANOVA lost type I error control. Based on that and their lack of power I discarded them.

### Sample size
*Type I error · 4 groups · center: median · tests: ANOVA, permutation ANOVA, Kruskal-Wallis*

![Type I error by sample size and test](sample_size.png)

From n = 8 per group, the tests control the error no matter the distribution. At n = 4 they are liberal (about 7.5%) on normal data but non-robust on exponential data.

Also, for exponential data, Kruskal-Wallis error grows with the sample size and levels off near 30% (checked up to n = 1,000).

### Number of groups
*Type I error · n = 20 · center: median · tests: ANOVA, permutation ANOVA, Kruskal-Wallis*

![Type I error by number of groups and test](groups.png)

On normal data the tests become more conservative as groups are added, drifting down to about 2–3% at 20 groups. On exponential data ANOVA and permutation ANOVA stay near 5%, while Kruskal-Wallis climbs to about 30%.

### Effect size
*Power · n = 20 · 4 groups · center: median · tests: ANOVA, permutation ANOVA*

![Power by ratio of standard deviations](effect_size.png)

One group's standard deviation grows while the other three stay at 1. On normal data, 80% power is reached at a ratio of 2, and nearly 100% at 2.5. On exponential data it takes a ratio of about 3 for 80% and 4 for 100%.

### Pattern of the standard deviations
*Power · n = 20 · 4 and 8 groups · center: median · tests: ANOVA, permutation ANOVA*

![Power by pattern of standard deviations](effect_pattern.png)

Three patterns: one group different (2, 1, 1, 1), half and half (2, 2, 1, 1), and all different (1, 1.33, 1.67, 2). Power is highest when the standard deviations sit at the two extremes and no intermediate values appear, and highest of all for half and half. The gap grows with more groups. When every group differs, power is lowest. The trend is the same for normal and exponential data, with normal showing more power.

### Outliers
*Type I error · n = 20 and 30 · 4 groups · center: median · tests: ANOVA, permutation ANOVA*

![Type I error by percentage of contamination](outliers.png)

Three groups are standard normal. The fourth is a mixture of normals with standard deviation 1 but increasingly heavy tails as the contamination grows. Since all groups have the same standard deviation, every rejection is a false alarm.

The tests hold up to about 2% contamination. Beyond that the error climbs, and it climbs faster with larger samples.

**My hypothesis:** these tests don't compare variances, they compare average absolute deviations, and that depends on the shape of the distribution. A heavy-tailed mixture with the same standard deviation has a smaller average absolute deviation, so the tests detect a real difference, and they detect it better with more data. This is consistent with two side experiments: up to 2 outliers are tolerated regardless of size or distribution, and the tests react to groups with different distributions. I plan to explore both directions further.

