# Cookie Cats A/B test: where should the first gate be?

An A/B test analysis of 90,189 players of a mobile puzzle game, using SQL (DuckDB) and Python.

## The question

In Cookie Cats, players reach a **gate** at certain levels: they must wait or pay before they can continue. The game tested moving the first gate from level 30 to level 40. Each player was randomly assigned to one of the two versions when they installed the game. Does this change how many players come back?

## The answer

**Keep the gate at level 30.** Moving it to level 40 did not improve retention, and 7-day retention was lower.

| Metric | Gate at 30 | Gate at 40 | Difference (95% CI) | p-value |
|---|---|---|---|---|
| 1-day retention | 44.82% | 44.23% | 0.59 points (-0.06 to 1.24) | 0.074 |
| 7-day retention | 19.02% | 18.20% | **0.82 points (0.31 to 1.33)** | **0.0016** |

![Difference in retention between the two groups, with 95% confidence intervals](retention_difference.png)

For 7-day retention, the confidence interval does not include 0, so the difference is unlikely to be random. For 1-day retention it does, so there is not enough evidence of a difference.

## What I did

1. **Checked the data:** one row per player, no duplicates, no missing values.
2. **Checked the group sizes:** 44,700 vs. 45,489 players. This gap is larger than expected from a 50/50 split (p = 0.0086).
3. **Calculated retention** for each group in SQL.
4. **Tested the difference** with a two-proportion z-test and a 95% confidence interval.

The full analysis is in [ab_test_analysis.ipynb](ab_test_analysis.ipynb).

## Limitations

- **Group sizes:** the dataset says players were assigned at random, but not what split was planned. If the plan was 50/50, the size gap is larger than chance would explain, and some players may be missing from the data. In a real project, I would check this with the team before acting on the result.
- **No revenue data:** a gate can also affect purchases, so retention alone is not the full business picture.
- **The reason is unknown:** the test shows whether retention changed, not why.
- **Two metrics:** I tested two metrics (1-day and 7-day retention). More tests mean more chances of a false positive, so I also checked a stricter limit: 0.05 / 2 = 0.025. The 7-day result (p = 0.0016) still passes.

## Run it yourself

1. Download `cookie_cats.csv` from [Kaggle](https://www.kaggle.com/datasets/yufengsui/mobile-games-ab-testing) and put it in this folder.
2. Install the packages and open the notebook:

   ```bash
   pip install -r requirements.txt
   jupyter lab ab_test_analysis.ipynb
   ```
