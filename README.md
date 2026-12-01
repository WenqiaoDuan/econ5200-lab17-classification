# econ5200-lab17-classification
# Classification: Ranking Is Not Calibration

## Objective

I investigated the difference between a classification model's ability to rank observations and its ability to predict accurate probabilities.

## Methodology

- I simulated 8,000 loans using a known default model and fitted a logistic regression and a random forest.
- I compared their performance using AUC and Brier scores.
- I trained another random forest on a balanced sample and compared its predicted default probabilities with the actual default rate.
- I applied Platt scaling using held-out data to improve probability calibration.
- I compared decision costs before and after calibration, assuming that a missed default costs 8 times as much as a false alarm.
- I wrote my own expected calibration error function and created a module that reports discrimination and calibration separately.

## Key Findings

- The logistic regression and random forest achieved AUCs of 0.8389 and 0.8232, respectively. However, the maximum predicted probability of the random forest was only 0.735.
- The balanced random forest achieved an AUC of 0.8249, but its average predicted default rate was 38.8%, compared with the actual rate of 13.3%.
- Platt scaling reduced the Brier score from 0.1710 to 0.0930 without changing the AUC.
- Calibration reduced the decision cost from 791.7 to 508.3 per 1,000 decisions.
- The expected calibration error decreased from 0.2613 to 0.0242 after Platt scaling.

I learned that a model with a good AUC does not necessarily provide accurate probabilities. Both ranking and calibration are important when predicted probabilities are used to make financial decisions.
