# Predictive Maintenance Analysis

Analysis of industrial sensor data to understand and predict machine failures.
Work in progress: data understanding, feature engineering and a first modeling
comparison are complete; SQL analysis is planned.

## Data Source
AI4I 2020 Predictive Maintenance Dataset, UCI Machine Learning Repository
(https://doi.org/10.24432/C5HS5C). Licensed under CC BY 4.0.
The dataset is synthetic: it was generated to reflect real predictive maintenance
data encountered in industry, so results do not transfer directly to real machines.

## Progress
- [x] 01 Data understanding and quality checks
- [x] 02 Feature engineering (temperature difference, power, wear x torque)
- [x] 03 Modeling and evaluation (Random Forest compared with a rule-based baseline)
- [ ] SQL analysis

## Key Findings
- Failures are rare (339 of 10,000 records, 3.39%), so accuracy alone would be misleading.
- Three engineered features reproduce the documented failure rules (HDF, PWF, OSF) exactly on this data.
- These rules explain 287 of the 339 failures; most of the rest are tool wear failures, which occur at a random time.
- Some failure-mode records in the file do not match the official description (noted in the notebooks).

## Model Results (test set: 2,000 records, 68 failures)
| Approach | Failures caught | False alarms | Recall | Precision |
|---|---|---|---|---|
| Random Forest, raw features | 42 | 6 | 0.62 | 0.88 |
| Random Forest, with engineered features | 55 | 2 | 0.81 | 0.96 |
| Rules alone | 57 | 0 | 0.84 | 1.00 |

The engineered features improved the model, but in this test the rules alone performed
slightly better, because they are the same rules that generated the data.

## Limitations
- The test set contains only 68 failures and a single random split was used, so small differences should not be over-interpreted.
- The dataset is synthetic, so these results do not show how the approach would perform on real machines.
