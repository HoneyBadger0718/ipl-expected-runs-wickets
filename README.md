# IPL Expected Runs and Expected Wickets 🏏

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HoneyBadger0718/ipl-expected-runs-wickets/blob/main/IPL_xR_xW_Step_by_Step.ipynb)

I play cricket for my college, and after building an expected goals (xG) model for football, I wanted to try the same idea in cricket. In football you ask, "How good was that chance?" In cricket the question becomes: given the match situation, how many runs should this ball produce, and how likely is it to take a wicket?

So I built two models for every legal ball of IPL 2023, 2024 and 2025. That's 48,511 balls from 210 matches, using Cricsheet's free ball-by-ball data.

- **xW (expected wickets):** the chance a ball takes a wicket
- **xR (expected runs):** the runs an average batter would score off that ball, in that situation

Then I did what you do with xG: compare what players actually did with what was expected. Runs minus xR shows who scores faster than the situation allows, and wickets minus xW shows which bowlers beat it.

<p>
  <img src="images/batters.png" width="48%" alt="Batters: actual vs expected strike rate">
  <img src="images/finishers.png" width="48%" alt="Best finishers in the death overs">
</p>

## How I built it

I turned every match into one row per ball, with the situation just before it was bowled: the over, wickets down, how long the batter had been in, the run rate and, in a chase, the required rate.

For wickets I used logistic regression, the same method as my xG model. I only counted wickets the bowler gets credit for, so run-outs are left out. For runs I used a multinomial model that gives a probability for a dot ball, 1, 2, 3, 4 or 6. xR is the runs weighted by those probabilities.

In Part 2 I took it further: how IPL scoring has changed since 2008, whether knowing pace or spin makes the models better, who's best in each phase of an innings, who dominates pace or spin, and batter-vs-bowler matchups.

## Did it actually work?

I didn't want to test the models on matches they had already learned from. So I trained them on 2023–24 (32,702 balls) and tested them on all of 2025 (15,809 balls), as if I'd built them before the season started. I compared each one with a simple baseline that gives every ball the same chance.

| Model (tested on 2025) | xW log loss ↓ | xW AUC ↑ | Expected wickets (actual 787) | xR log loss ↓ | Expected runs (actual 24,279) |
|---|---|---|---|---|---|
| Baseline: same for every ball | 0.1979 | 0.500 | 792 | 1.3866 | n/a |
| Match situation | 0.1953 | 0.587 | 793 | 1.3558 | 23,436 |
| **+ bowler type (final)** | **0.1953** | **0.589** | **795** | **1.3529** | **23,426** |

The wicket model got the 2025 total almost spot on: 795 expected against 787 actual. The runs model came out 3.6% low. At first that looked like a mistake, but batting simply got more aggressive in 2025, and a model trained on earlier seasons can't know that.

So for the player ratings, I added the season to the model and gave every ball an expected value through 5-fold cross-validation grouped by match, so no match is ever in both training and testing. After that, expected and actual totals matched in every season:

| Season | Runs | Expected runs | Wickets | Expected wickets |
|---|---|---|---|---|
| 2023 | 23,437 | 23,431 | 826 | 827 |
| 2024 | 24,252 | 24,221 | 813 | 814 |
| 2025 | 24,279 | 24,268 | 787 | 782 |

I also checked calibration. Across ten probability bands, the predicted wicket rates sit close to the actual ones, and expected runs follow the real shape of an innings over by over.

<img src="images/calibration.png" width="90%" alt="xW calibration and xR vs actual by over">

**The honest part:** cricket is much harder to predict ball by ball than football is shot by shot. My wicket model's AUC is 0.59, against 0.78 for my xG model. The free data says nothing about line, length, pace or spin, and those decide most balls. Adding bowler type only helped a little, which tells me ball-tracking data is what's really missing.

## What I found (IPL 2023–25)

- **Suryakumar Yadav** scored 232 runs more than expected, the most of anyone. Pooran (+228), Abhishek Sharma (+194) and Klaasen (+192) were close behind.
- **Kohli** was the interesting one. He scored 162 runs fewer than expected, but he was out only 35 times when 66 dismissals were expected. Anchors trade speed for safety, and the numbers show both sides of that.
- **Bumrah** is on another level. He conceded 319 runs fewer than expected, with an economy of 6.2 when 9.7 was expected, and 122 of those runs were saved in the death overs alone.
- **The best finishers** in overs 16–20 were Stubbs, Stoinis, Russell, Rinku Singh, Tim David and Dhoni.
- **Pace vs spin:** Axar Patel, Pooran, Abhishek and Klaasen are far better against spin, while Rahane, Abishek Porel and Faf du Plessis do much better against pace.

<p>
  <img src="images/scoring_trend.png" width="48%" alt="IPL scoring 2008–2026">
  <img src="images/pace_vs_spin.png" width="48%" alt="Against pace vs against spin">
</p>

## About the data

- The ball-by-ball data comes from [Cricsheet](https://cricsheet.org). If Cricsheet can't be reached, the notebook uses a copy of the same files from [ritesh-ojha/IPL-DATASET](https://github.com/ritesh-ojha/IPL-DATASET).
- Bowling styles come from the IPL 2024 squad list. I added the missing bowlers by hand, so bowler type is known for 99.4% of balls.
- I left out wides, no-balls, super overs, no-result games and rain-shortened games, because the situation in those isn't a normal 20-over game.

## Try it yourself

Click **Open in Colab** at the top and run the cells in order. It downloads the data by itself and runs in under a minute.

```bash
pip install -r requirements.txt
jupyter notebook IPL_xR_xW_Step_by_Step.ipynb
```

## What I'd do next

- Get ball-tracking data (line, length, pace and spin). That's the biggest gap.
- Add batting hand, to see how spin turning into or away from the bat changes things.
- Model venue and season together, since some grounds changed a lot between seasons.
- Combine xR and xW into a win-probability model.

---

If you work in cricket analytics and have feedback, I'd love to hear it.

**Sai Sarvesh**, 2nd-year B.Tech Mechanical Engineering, VIT Chennai · [LinkedIn](https://www.linkedin.com/in/sai-sarvesh-33a444385)
