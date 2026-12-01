# Denji Energy Advisor: A Household Energy Efficiency Score

> Team project (No Country work simulation, *EnergiAI* hackathon). My role: **data science**. I built the efficiency KPI and the statistical models behind it, from sourcing the data to selecting the final models.

![The app showing a household's efficiency score](output.png)

**Repository:** [TheNaranjero/denj-energy-advisor](https://github.com/TheNaranjero/denj-energy-advisor) (fork of the team repo, with instructions to run the app with Docker)

---

## The problem

A high electricity bill doesn't tell you whether a household is inefficient: a family of five in an extreme climate will use more than a single person in a mild one, and that isn't waste. The useful question is **how much a household consumes compared with what you would expect from a household like it**.

That comparison is the basis of the KPI I designed: the **efficiency score**.

## My contribution

| | Area | What I did |
|---|---|---|
| 🔎 | **Data sourcing** | Identified and selected the household surveys for the **US (RECS 2015)** and **Chile (2018)**. |
| 🧹 | **Exploration and cleaning** | Exploratory analysis and cleaning of both datasets, and harmonization of the Chilean variables with the US questionnaire. |
| ⚖️ | **Model building** | Compared linear regression, random forest and LightGBM with cross-validation, using the surveys' **expansion factors** as weights so each sample represents its population. |
| 📈 | **Expected-consumption model** | Selected a **weighted log-log regression** for each country, for its interpretability and because it integrates into any codebase without extra packages: the model is just a dictionary of coefficients. |
| 🥧 | **Consumption breakdown** | Built logit models that estimate each household's share of consumption across **9 end-use categories**: water heating, air conditioning, space heating, cooking, lighting, laundry, refrigeration, TV and other. |
| 💡 | **Savings potential** | Estimated potential savings from common recommendations and expected savings (for example, setting the AC 2 degrees higher saves about 10% of consumption). |
| 🎯 | **KPI design** | Designed the **efficiency score**, an original KPI (see below). |

The rest of the team built the web application, the API, the team's own classifier (trained on synthetic data), the infrastructure and the interface. My models are integrated into the backend and drive the score and letter grade the user sees.

## Data

| | US | Chile |
|---|---|---|
| Source | Residential Energy Consumption Survey, RECS (U.S. EIA, 2015) | *Usos de energía de los Hogares* (2018) |
| Households | 5,686 (response rate ≈ 51%) | 3,500 (response rate > 90%) |
| Variables | 759 | 550 |

**Why RECS 2015 and not a newer edition?** The 2024 edition doesn't yet have complete electricity data, and the 2020 survey period coincides with the COVID-19 pandemic, which may have distorted usual consumption habits.

**Cleaning decisions (US):**

- Dropped survey-design variables, imputation flags, fuel-cost estimates and anything a user couldn't realistically know about their own home.
- Converted multi-category variables to dummies, treated "not applicable" as zero ("doesn't have it"), and mapped interval variables to numeric values using the interval midpoint.
- Removed constant, near-constant and highly correlated variables.
- Applied a log transform to the response (consumption was right-skewed) and removed 10 extreme low-consumption outliers.

## The US model

**Response variable:** annual household electricity consumption (kWh), log scale.

**Explanatory variables (9, deliberately kept simple):**

- **Household makeup:** number of adults, number of children, number of bedrooms, number of windows.
- **Climate:** heating degree days and cooling degree days.
- **Equipment:** electric space heating, electric water heating, air conditioning.

**Specification:** weighted log-log regression. For the continuous variables, coefficients read as elasticities: the percentage change in consumption for a one-percent change in each factor.

| Factor | Elasticity |
|---|---|
| Bedrooms | ≈ 0.49 |
| Adults | ≈ 0.38 |
| Windows | ≈ 0.30 |
| Children | ≈ 0.12 |
| Cooling degree days | ≈ 0.10 |
| Heating degree days | ≈ 0.007 |

**Result:** R² of about 50% (cross-validated, log scale). Category models for the share of consumption have R² between 15% and 68%.

### Why the US R² is low on purpose

A richer model that includes usage habits reaches about 64%, so the US model could have been more accurate. But the goal was different. The model describes **the consumption expected from a household's structural characteristics**. What remains unexplained, the gap between actual and expected consumption, is precisely the efficiency signal: differences in habits. If the model absorbed the habits, the score would lose the very thing it is meant to measure.

### How I chose it

1. **Algorithm comparison** (weighted, cross-validated, about 160 candidate variables): linear regression came out on top (median R² 0.66), ahead of LightGBM (0.65) and random forest (0.59). The simplest model was also the most accurate, and the only one I could serialize as a dictionary of coefficients.
2. **Variable selection:** Lasso with the penalty chosen to balance accuracy and parsimony, then **stability selection** over 50 bootstrap resamples, keeping variables chosen in at least 80% of them (29 variables).
3. **Interactions:** adding all pairwise interactions made the model *worse* (R² 58% vs 64%), a sign of overfitting or unstable selection, so I discarded them.
4. **Five candidate models compared** (100-fold weighted cross-validation):

| Model | Variables | R² | Median abs. error (log10) |
|---|---|---|---|
| Base (household size and occupants) | 5 | 0.29 | 0.16 |
| **Base + equipment (final model)** | **9** | **0.50** | **0.13** |
| Base + equipment + habits | 17 | 0.62 | 0.11 |
| Main effects (Lasso) | 27 | 0.64 | 0.10 |
| Lasso with interactions | 18 | 0.58 | 0.11 |

A median error of 0.13 in log10 units corresponds to roughly ±30% in kWh.

I chose **Base + equipment** for the score because it compares a home with others of the same size, occupancy, region and technology, while leaving the usage habits out of the model so they show up in the residual. The "habits" model is more accurate, and I kept it as a byproduct.

## The Chilean model

**Same questionnaire, different data.** I kept the same variables as the US model so the app can use one questionnaire for every country. The final Chilean model has 15 terms: the equipment and household variables plus quadratic terms for the climate variables and a few interactions (for example, air conditioning × cooling degree days). It uses total inhabitants instead of the adults/children split. Because of the quadratic and interaction terms, its coefficients are not individually interpretable as elasticities.

**Result:** R² of about 14% (cross-validated). The median error is similar to the US model's.

### Probing the limit of the data

A 14% R² looked like a modeling failure, so I ran three experiments to find out whether it was:

1. **Other algorithms.** Random forest and LightGBM with several hyperparameter sets, cross-validated, topped out around 0.17.
2. **Consumption categories.** I plotted, for each end use, the share of households that have it against its average consumption among those that do. The categories with the biggest impact (heating, air conditioning, pool, water heating) exist in only a few Chilean homes, while the ones present in every home (TV, lights, refrigerators) vary little. The main drivers of consumption are nearly constant across households.
3. **The whole dataset.** A random forest on every available variable (except the bill amount) reached R² 0.15 on test data, and about 0.25 on training data, no matter the hyperparameters.

Conclusion: the best possible model for Chile would reach R² between 0.15 and 0.20. The limit is in the data, not in the model. Unlike the US, where I deliberately left out habit variables, in Chile the low R² isn't a design choice.

Possible causes: homogeneous homes in mild climates, using natural gas (not electricity) for space and water heating, and little spread of air conditioning in 2018 (Santiago being the exception).

## The category models

Both countries have logit models for the share of consumption of each end use. Each model is fitted only on households that use the appliance (a home without an electric water heater has no water-heating share to explain), so their R² reflects those households only. Including the zeros would be expected to raise it considerably. R² ranges from 15% to 68% (US) and from 17% to 82% (Chile).

## The KPIs

Two complementary indicators come out of the models:

- **Consumption profile:** whether the household's *expected* consumption is low, medium or high compared with the national distribution (percentiles of national consumption). It answers "how much should a home like this use?"
- **Efficiency score:** whether the household's *actual* consumption is above or below what is expected for its profile.

The score compares actual consumption with the consumption expected for households with the same characteristics, on the log scale, and uses the normal distribution to turn that gap into a percentile-like scale:

```
z     = (log(actual) − log(predicted)) / sd      # standardized residual, log scale
q     = Φ(z)                                     # cumulative normal distribution
score = 200 · (1 − q) − 100                      # from −100 (much higher than expected) to +100 (much lower than expected)
```

The residuals are approximately normal, which is what justifies using the normal distribution here.

- **`score_eficiencia`:** continuous scale from −100 to +100.
- **`letra_eficiencia`:** 11 bands, from G to A++, each band associated with a percentile of the population.

| Letter | efficiency score |  Percentile  |
| --- | --- | --- |
| A++ | 80 to 100 | Top 10% |
| A+  | 60 to 80 | Top 20 to 11% |  
| A   | 40 to 60 | Top 30 to 21% |  
| B   | 20 to 40 | Top 40 to 31% |  
| C   | -20 to 20 | Middle 40 to 60% |  
| D   | -40 to -20 | Bottom 40 to 31% |   
| E   | -60 to -80 | Bottom 30 to 21% | 
| F   | -80 to -60 | Bottom 20 to 11% | 
| G   | -100 to -80 | Bottom 10% |


A score of 0 means the household consumes exactly what is expected for its profile. Because the score is built from the distribution of residuals, it is a **relative** measure: it ranks a household against comparable ones, not against an absolute efficiency standard.

## How it was integrated into the app

The models are designed for the **US and Chile**, with climate data at the state or province level for the latest available year. The coefficients and residual standard errors are saved as plain dictionaries, so the backend needs no modeling libraries to compute a score.

For other countries the app uses **borrowed models**: the US model for Canada and the Chilean model for Latin America and the Caribbean, with climate data at the country level for the latest available year.

## Limitations and what I would improve

- **The residual mixes habits with everything not in the model.** Appliance age, home insulation and income also end up in the residual. Reading it as "habits" is a reasonable hypothesis, not a measurement.
- **The score is relative.** Since it is based on the residual distribution, about half of households will always score below zero. And even more, a large house with high consumption with the right characteristic will be flagged as efficient while a small house with way lower consumption might be flagged as inefficient as households are compares against averages for their groups.
- **The Chilean score is weaker than the US one.** With an R² of 14%, it mostly reflects a household's position in the overall consumption distribution and less its comparison with similar homes. And because the Chilean consumption figures are survey estimates, not meter readings, the score compares a household with a modeled quantity.
- **Borrowed models are an extrapolation.** Applying Chile's coefficients to other countries in the region assumes a similar consumption structure. The right fix is to calibrate with data from each country.
- **Savings estimates come from common rules of thumb, not from the survey data.** They are useful as orientation, but they are not estimated effects.
- **The score isn't validated against an external ground truth.** A next step would be to compare it against real energy audits or documented savings interventions.

## Issues found when harmonizing the Chilean variables

The variables didn't match exactly between the two datasets. Discrepancies and the solution adopted for each:

| Variable | Problem | Solution |
| --- | --- | --- |
| Inhabitants above and below 18 | The age groups of the two datasets didn't match | The 16-24 group was treated as adults (18-24) during harmonization. The final Chilean model uses total inhabitants instead |
| Bedrooms | Absent in the Chilean dataset | Used the US dataset to build a decision tree that estimates the number of bedrooms from the size of the home |
| Heating degree days (HDD) | Absent in the Chilean dataset | The "thermal zone" variable is closely tied to HDD, since the zones were defined by it in 2000. Using 2018 data from the Chilean Meteorological Service (base 18 °C), I obtained the HDD of the most populated city in each zone and assigned it to the zone. A non-linear effect appeared, so I added a quadratic term |
| Cooling degree days (CDD) | Absent in the Chilean dataset | Same method as HDD |
| Lights on more than 4 hours | Only "lights per room" and "total hours of light per room" are available | Rooms with less than 4 hours of light are discarded; the lights of each room are multiplied by their hours and divided by 4, and the smallest of these numbers is used |
| Water heater size | Absent in the Chilean dataset | Left out of the model |

## Future improvements

Due to time constraints, the US analysis went deeper than Chile's, and the two were done at different stages. A common model with a "country effect" would be a natural next step.

For many countries, dataset for simular energy consumption surveys requiere to be specifically solicitated and approved, posing a natural delay  into obtaining them.

## Stack

Python · pandas · NumPy · statsmodels (weighted least squares) · scikit-learn · LightGBM · Flask · Docker · GitHub Actions

The full analyses are in two notebooks: [US](us-notebook.md) and [Chile](chile-notebook.md).

## Running it

```bash
git clone https://github.com/TheNaranjero/denj-energy-advisor.git
cd denj-energy-advisor
cp .env.example .env
docker compose up --build   # http://localhost:5000
```

The app works without any API key. The score and recommendations are computed deterministically.