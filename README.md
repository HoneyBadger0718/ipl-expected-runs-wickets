# IPL Expected Runs (xR) and Expected Wickets (xW)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HoneyBadger0718/ipl-expected-runs-wickets/blob/main/IPL_xR_xW_Step_by_Step.ipynb)

I built two models for every legal ball of IPL 2023, 2024 and 2025: **48,511 balls from 210 matches**, using Cricsheet's free ball-by-ball data.

- **xW (expected wickets):** how likely is this ball to take a wicket?
- **xR (expected runs):** how many runs would an average batter score off this ball, in this situation?

Then, just like goals minus xG in football, I compare **runs − xR** for batters and **wickets − xW** for bowlers to see who beats the situation they were in.

<p>
  <img src="images/batters.png" width="48%" alt="Batters: actual vs expected strike rate">
  <img src="images/finishers.png" width="48%" alt="Best finishers in the death overs">
</p>

## What I built

**Part 1 (Steps 1–16)**
1. Turn every IPL match into one row per legal ball, with the match situation before it was bowled
2. Features: over, powerplay/death, wickets down, balls the batter has faced, new batter, current run rate, chase and required rate
3. **xW:** logistic regression (wicket or not, counting only wickets the bowler gets credit for). **xR:** multinomial regression for 0, 1, 2, 3, 4 or 6 runs, then xR = Σ runs × probability
4. Train on 2023–24 and test on 2025, as if the model had been built before the season
5. Give every ball an expected value with cross-validation grouped by match, including each season's scoring level
6. Rate batters (runs above expected) and bowlers (runs saved, wickets above expected)

**Part 2 (Steps 17–21):** IPL scoring from 2008 to 2026, bowler type (pace or spin), phase splits, pace vs spin, and batter-vs-bowler matchups.

## How I validated it

**Out-of-season test.** I trained on 2023–24 (32,702 balls) and tested on all of 2025 (15,809 balls), which the models never saw. Each model is compared with a baseline that gives every ball the same probability.

| Model (tested on 2025) | xW log loss ↓ | xW AUC ↑ | Expected wickets (actual 787) | xR log loss ↓ | Expected runs (actual 24,279) |
|---|---|---|---|---|---|
| Baseline: same for every ball | 0.1979 | 0.500 | 792 | 1.3866 | n/a |
| Match situation | 0.1953 | 0.587 | 793 | 1.3558 | 23,436 |
| **+ bowler type (final)** | **0.1953** | **0.589** | **795** | **1.3529** | **23,426** |

- Both models beat the baseline. The wicket total came out almost exactly right.
- Actual runs in 2025 were 3.6% higher than expected, because batting got more aggressive than in 2023–24. A model trained on the past can't know that, so the player ratings below include the season.
- **Calibration:** across ten probability bands, predicted wicket rates sit close to the actual ones, and expected runs follow the real shape of an innings over by over (just below the actual 2025 line, because of the scoring rise).

<img src="images/calibration.png" width="90%" alt="xW calibration and xR vs actual by over">

**For the player ratings,** every ball gets an out-of-sample expected value from 5-fold cross-validation grouped by match, so a match is never in both training and testing. With the season included, expected and actual totals match in every season:

| Season | Runs | Expected runs | Wickets | Expected wickets |
|---|---|---|---|---|
| 2023 | 23,437 | 23,431 | 826 | 827 |
| 2024 | 24,252 | 24,221 | 813 | 814 |
| 2025 | 24,279 | 24,268 | 787 | 782 |

**The honest limit:** cricket is much harder to predict ball by ball than football is shot by shot (AUC 0.59 here against 0.78 for my football xG model). The free data has no line, length, pace or spin, and those decide most balls. Bowler type helps the runs model a little and the wicket model barely, which shows that ball-tracking data is what's worth adding next.

## What the numbers say (IPL 2023–25)

- **Fastest scorers vs expected:** Suryakumar Yadav (+232 runs above expected), Pooran (+228), Abhishek Sharma (+194), Klaasen (+192).
- **Anchors trade speed for safety:** Kohli scored 162 runs fewer than expected but was out 35 times against 66 expected.
- **Bowlers:** Bumrah conceded 319 runs fewer than expected (economy 6.2 against 9.7), including 122 in the death overs alone.
- **Best finishers:** Stubbs, Stoinis, Russell, Rinku Singh, Tim David and Dhoni.
- **Pace vs spin:** Axar Patel, Pooran, Abhishek and Klaasen are far better against spin; Rahane, Abishek Porel and Faf du Plessis do much better against pace.

<p>
  <img src="images/scoring_trend.png" width="48%" alt="IPL scoring 2008–2026">
  <img src="images/pace_vs_spin.png" width="48%" alt="Against pace vs against spin">
</p>

## Data

- Ball-by-ball data from [Cricsheet](https://cricsheet.org). If Cricsheet can't be reached, the notebook uses a copy of the same files from [ritesh-ojha/IPL-DATASET](https://github.com/ritesh-ojha/IPL-DATASET).
- Bowling styles come from the IPL 2024 squad list, with missing bowlers added by hand. Bowler type is known for 99.4% of balls.
- Wides, no-balls, super overs, no-result games and rain-shortened games are left out. Run-outs don't count as the bowler's wickets.

## Run it yourself

Click **Open in Colab** above and run the cells in order. It downloads the data itself and runs in under a minute.

```bash
pip install -r requirements.txt
jupyter notebook IPL_xR_xW_Step_by_Step.ipynb
```

## What's missing and what I'd do next

- Ball-tracking data (line, length, pace, spin) is the biggest gap.
- Add batting hand, to test spin turning into or away from the bat.
- Model venue and season together, since some grounds changed a lot between seasons.
- Combine xR and xW into a win-probability model.

---

Made by **Sai Sarvesh**, 2nd-year B.Tech Mechanical Engineering, VIT Chennai · [LinkedIn](https://www.linkedin.com/in/sai-sarvesh-33a444385)
