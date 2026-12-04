By **Fareen Alam**

## Introduction

This project uses a dataset of **major power outages in the continental U.S. from January 2000 to July 2016**, collected by Purdue University's LASCI lab. Each row is one outage, along with information about where and when it happened, what caused it, how long it lasted, and the climate, economic, and population characteristics of the affected state.

**Central question: What causes the longest power outages, and can we predict an outage's cause from information available when it starts?**

This matters because the cause of an outage shapes how utilities should prepare and respond: storms call for crews and backup power, while attacks call for security. Knowing which causes lead to the longest blackouts helps prioritize where to invest.

The dataset has **1,534 rows**. The columns most relevant to this project are:

| Column | Description |
|---|---|
| `YEAR`, `MONTH` | Year and month the outage started |
| `U.S._STATE` | State where the outage happened |
| `NERC.REGION` | North American Electric Reliability Corporation region involved |
| `CLIMATE.REGION` | U.S. climate region (as defined by the National Centers for Environmental Information) |
| `CLIMATE.CATEGORY` | Whether the climate that season was cold, normal, or warm (based on the El Niño/La Niña index) |
| `ANOMALY.LEVEL` | Oceanic El Niño/La Niña index for the season |
| `OUTAGE.START`, `OUTAGE.RESTORATION` | When the outage began and when power was restored |
| `CAUSE.CATEGORY` | Category of event that caused the outage |
| `OUTAGE.DURATION` | Length of the outage in minutes |
| `CUSTOMERS.AFFECTED` | Number of customers who lost power |
| `POPULATION` | Population of the state |
| `POPPCT_URBAN` | Percent of the state's population living in urban areas |
| `PC.REALGSP.STATE` | Per-capita real gross state product (a measure of the state's economy) |

## Data Cleaning and Exploratory Data Analysis

### Data cleaning

**Cleaning steps:**

1. The Excel file starts with several rows of notes, so I skipped the first 5 rows to reach the real column names. The row right under the names holds units, not data, so I dropped it, along with the empty `variables` column.
2. Because of that units row, pandas first read the numeric columns as text. `infer_objects()` converts them back to numbers.
3. The start and restoration times were each split into a date column and a time column. I combined each pair into a single timestamp (`OUTAGE.START` and `OUTAGE.RESTORATION`) and dropped the four original columns. Keeping one timestamp makes it easy to pull out things like the hour an outage started, which I use later in the final model.

A few outages (9) have no start time, so their `OUTAGE.START` is missing. I left those as missing instead of guessing.

Here are the first few rows of the cleaned data (selected columns):

|   YEAR | U.S._STATE   | CLIMATE.REGION     | CAUSE.CATEGORY     | OUTAGE.START        |   OUTAGE.DURATION |   CUSTOMERS.AFFECTED |
|-------:|:-------------|:-------------------|:-------------------|:--------------------|------------------:|---------------------:|
|   2011 | Minnesota    | East North Central | severe weather     | 2011-07-01 17:00:00 |              3060 |                70000 |
|   2014 | Minnesota    | East North Central | intentional attack | 2014-05-11 18:38:00 |                 1 |                  nan |
|   2010 | Minnesota    | East North Central | severe weather     | 2010-10-26 20:00:00 |              3000 |                70000 |
|   2012 | Minnesota    | East North Central | severe weather     | 2012-06-19 04:30:00 |              2550 |                68200 |
|   2015 | Minnesota    | East North Central | severe weather     | 2015-07-18 02:00:00 |              1740 |               250000 |

### Univariate analysis

<iframe src="assets/cause-counts.html" width="100%" height="500" frameborder="0"></iframe>

<iframe src="assets/duration-hist.html" width="100%" height="500" frameborder="0"></iframe>

Severe weather is by far the most common cause, making up about half of all major outages, followed by intentional attacks. Every other cause is much rarer, which means the classes are very imbalanced. That matters later when choosing an evaluation metric.

Outage durations are extremely right-skewed: most outages end within a day or two, but a few last for weeks. Because of that skew, the median is a better summary of a "typical" outage than the mean.

### Bivariate analysis

<iframe src="assets/duration-by-cause.html" width="100%" height="500" frameborder="0"></iframe>

Using a log scale, the box plot shows large differences in duration between causes. Severe-weather and fuel-supply-emergency outages last much longer than the others, while intentional attacks and islanding are usually resolved quickly. This motivates the hypothesis test below.

### Interesting aggregates

**Share of each climate region's outages by cause** (three most common causes):

| CLIMATE.REGION     |   severe weather |   intentional attack |   system operability disruption |
|:-------------------|-----------------:|---------------------:|--------------------------------:|
| Central            |             0.68 |                 0.19 |                            0.06 |
| East North Central |             0.75 |                 0.14 |                            0.02 |
| Northeast          |             0.5  |                 0.39 |                            0.04 |
| Northwest          |             0.22 |                 0.67 |                            0.03 |
| South              |             0.49 |                 0.12 |                            0.12 |
| Southeast          |             0.77 |                 0.06 |                            0.1  |
| Southwest          |             0.11 |                 0.7  |                            0.1  |
| West               |             0.32 |                 0.14 |                            0.19 |
| West North Central |             0.24 |                 0.24 |                            0    |

**Median outage duration by cause:**

| CAUSE.CATEGORY                |   count |   median_hours |
|:------------------------------|--------:|---------------:|
| fuel supply emergency         |      38 |           66   |
| severe weather                |     744 |           41   |
| public appeal                 |      69 |            7.6 |
| equipment failure             |      55 |            3.7 |
| system operability disruption |     123 |            3.6 |
| islanding                     |      44 |            1.3 |
| intentional attack            |     403 |            0.9 |

The first table shows that the mix of causes depends heavily on region. In the Southeast and East North Central regions, about three quarters of outages come from severe weather, while in the Southwest and Northwest most outages are intentional attacks. This suggests that location features should help predict an outage's cause.

The second table shows the median duration of each cause in hours. A typical severe-weather outage lasts about 41 hours, while a typical intentional attack lasts under an hour.

## Assessment of Missingness

### NMAR analysis

I believe `CUSTOMERS.AFFECTED` is likely **NMAR** (not missing at random). The missingness probably depends on the missing value itself: when an outage affects relatively few customers, a utility has less reason (or no requirement) to count and report how many people lost power, so small values are more likely to be left blank. Large outages that affect hundreds of thousands of people are usually well documented.

To make this missingness MAR instead, I would want data on each utility's reporting requirements, or on how the outage was reported (for example, whether it came from a mandatory federal report or a voluntary one). If reporting rules explain which values are missing, the missingness would depend on an observed column rather than on the missing value itself.

### Missingness dependency

I tested whether the missingness of `CUSTOMERS.AFFECTED` depends on two other columns, using permutation tests with total variation distance (TVD) as the test statistic and a 0.05 significance level.

**`CAUSE.CATEGORY`**
- Null: The distribution of `CAUSE.CATEGORY` is the same whether or not `CUSTOMERS.AFFECTED` is missing.
- Alternative: The distribution of `CAUSE.CATEGORY` is different when `CUSTOMERS.AFFECTED` is missing.
- Result: observed TVD ≈ 0.56, p-value < 0.001. We reject the null, so the missingness of `CUSTOMERS.AFFECTED` **does depend on** the outage cause. The bar chart shows why: about half of the outages with a missing customer count are intentional attacks, which tend to be small, compared with about a quarter of all outages.

**`CLIMATE.CATEGORY`**
- Null: The distribution of `CLIMATE.CATEGORY` is the same whether or not `CUSTOMERS.AFFECTED` is missing.
- Alternative: The distribution of `CLIMATE.CATEGORY` is different when `CUSTOMERS.AFFECTED` is missing.
- Result: observed TVD ≈ 0.035, p-value ≈ 0.34. We fail to reject the null, so there's no evidence that the missingness of `CUSTOMERS.AFFECTED` depends on whether the season was cold, normal, or warm.



<iframe src="assets/missingness-cause.html" width="100%" height="500" frameborder="0"></iframe>

<iframe src="assets/missingness-climate-null.html" width="100%" height="500" frameborder="0"></iframe>

## Hypothesis Testing

**Question:** Do severe-weather outages last longer than outages from other causes?

- **Null hypothesis:** Outage durations for severe-weather outages and for all other causes come from the same distribution; any difference in average duration is due to chance.
- **Alternative hypothesis:** Severe-weather outages last longer on average than outages from other causes.
- **Test statistic:** Difference in mean outage duration (severe weather − other causes). I used a signed difference rather than an absolute one because the alternative states a direction ("longer"). Large positive values favor the alternative.
- **Significance level:** 0.05.
- **Method:** Permutation test. Under the null, the "severe weather" label has nothing to do with duration, so I shuffle the labels 1,000 times and recompute the statistic each time. I dropped the 58 outages with no recorded duration.

<iframe src="assets/hypothesis-null.html" width="100%" height="500" frameborder="0"></iframe>

The observed difference is about 2,538 minutes (roughly 42 hours), and none of the 1,000 shuffled differences was that large, so the p-value is below 0.001. At the 0.05 significance level, **we reject the null hypothesis**. The data suggest that severe-weather outages tend to last longer than outages from other causes. Because this is an observational dataset, it doesn't prove that severe weather *causes* longer outages; for example, severe weather may also hit larger or more remote areas.

## Framing a Prediction Problem

**Prediction problem:** Predict the cause of a major power outage (`CAUSE.CATEGORY`).

- **Type:** This is a **multiclass classification** problem, since the response is one of 7 categories (severe weather, intentional attack, system operability disruption, public appeal, equipment failure, islanding, and fuel supply emergency).
- **Why this response variable:** When an outage starts, utilities often don't immediately know why it happened, but the cause determines how they should respond (repair crews, security, fuel logistics). A model that suggests a likely cause early could help them respond faster.
- **Evaluation metric:** **Macro F1 score.** The classes are very imbalanced: about half of outages are severe weather. Accuracy would reward a model that mostly guesses "severe weather," even if it never identifies the rarer causes. Macro F1 computes F1 for each cause separately and averages them equally, so the model only scores well if it does reasonably on every cause, including the rare ones.
- **Time of prediction:** I only use information known when an outage *starts*: where it happened (state, NERC region, climate region), when it started (year, month, hour), the season's climate conditions, and the state's population and economic characteristics. I do **not** use `OUTAGE.DURATION`, `OUTAGE.RESTORATION`, `CUSTOMERS.AFFECTED`, or `DEMAND.LOSS.MW`, because those are only known once the outage is over or partly over.

## Baseline Model

**Baseline model:** A decision tree classifier (max depth 5) predicting `CAUSE.CATEGORY`.

**Features (2):**
- `NERC.REGION`: nominal, one-hot encoded
- `CLIMATE.CATEGORY`: nominal, one-hot encoded

There are no quantitative or ordinal features in the baseline. All steps (encoding and model training) are in one scikit-learn `Pipeline`, trained on 75% of the data and evaluated on the held-out 25%.

**Performance:** macro F1 ≈ 0.17 and accuracy ≈ 0.57 on the test set. I don't consider this model good. The accuracy looks reasonable only because the model mostly predicts the two most common causes; the low macro F1 shows it almost never identifies the rarer causes correctly.

## Final Model

**Features added for the final model:**

- **Season (engineered from `MONTH`):** Weather-related outages follow the seasons, for example winter storms, summer heat waves that strain the grid, and fall hurricanes. Grouping months into seasons captures that pattern more directly than treating each month separately. One-hot encoded.
- **Time of day (engineered from the hour of `OUTAGE.START`):** Different causes tend to happen at different times. Demand-related problems cluster in the afternoon when electricity use peaks: about two thirds of public appeals and half of system operability disruptions start in the afternoon, while severe-weather outages are spread more evenly across the day and night. I binned hours into night, morning, afternoon, and evening, then one-hot encoded them.
- **`CLIMATE.REGION`:** The aggregate table in the EDA section showed that the mix of causes varies a lot by region (mostly attacks in the Southwest, mostly weather in the Southeast). One-hot encoded.
- **Standardized numeric features:** `ANOMALY.LEVEL` (how unusual the season's climate was), `POPULATION`, `POPPCT_URBAN`, `PC.REALGSP.STATE`, and `YEAR`. Population, urbanization, and the state's economy relate to how much infrastructure there is to fail or attack, and `YEAR` captures changes in reporting over time (almost no intentional attacks were recorded before 2011, then over 100 that year). Missing values are filled with the median, then scaled with `StandardScaler`.

**Model and hyperparameters:** I switched to a random forest, which averages many decision trees and is usually less prone to overfitting than a single tree. Before tuning, I chose these hyperparameters:
- `max_depth`: controls how complex each tree can get; too deep overfits, too shallow underfits.
- `n_estimators`: the number of trees; more trees give more stable predictions.
- `class_weight`: `'balanced'` gives rare causes more weight during training, which should help macro F1 given the class imbalance.

I used `GridSearchCV` with 5-fold cross-validation on the training set, scored by macro F1, and evaluated the best model on the same test set as the baseline.

**Results:** The best hyperparameters were `max_depth = 10`, `n_estimators = 200`, and `class_weight = 'balanced'`. The final model's macro F1 on the test set is about **0.44**, up from **0.17** for the baseline. Accuracy also improved, from about 0.57 to 0.67.

Most of the improvement comes from the rarer causes. The bar chart shows that the baseline scored an F1 of 0 on five of the seven causes (equipment failure, fuel supply emergency, islanding, public appeal, and system operability disruption), meaning it never correctly predicted them. The final model gets every cause above 0, with the biggest gain on public appeals (0 → about 0.67), which the time-of-day feature helps pick out. Balanced class weights also push the model to predict rare causes instead of defaulting to the common ones.

<iframe src="assets/model-comparison.html" width="100%" height="500" frameborder="0"></iframe>

## Fairness Analysis

**Question:** Does the final model perform worse for outages in less urban states than in more urban states?

- **Group X:** Outages in states where the percent of urban population (`POPPCT_URBAN`) is above the dataset's median ("more urban").
- **Group Y:** Outages in states at or below that median ("less urban").
- **Evaluation metric:** Macro precision. For each cause, precision asks: when the model predicts that cause, how often is it right? Macro precision averages this equally across causes.
- **Null hypothesis:** The model is fair. Its macro precision for more urban and less urban states is roughly the same, and any difference is due to random chance.
- **Alternative hypothesis:** The model is unfair. Its macro precision differs between more urban and less urban states.
- **Test statistic:** Absolute difference in macro precision between the two groups.
- **Significance level:** 0.05.

I used the test-set predictions from the final model and shuffled the group labels 1,000 times.

<iframe src="assets/fairness-null.html" width="100%" height="500" frameborder="0"></iframe>

The model's macro precision was about 0.44 for more urban states and 0.35 for less urban states. The observed gap is about 0.09, but the p-value is about 0.30, which is above 0.05. **We fail to reject the null hypothesis.** A gap this size could easily happen by chance with test groups of about 190 outages each, so there's no strong evidence that the model performs differently for more and less urban states. This doesn't prove the model is perfectly fair, only that this test didn't detect a difference.
