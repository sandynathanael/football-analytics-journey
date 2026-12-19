## 17 Dec 2026 - Lesson 7: leave-one-out cross-validation (LOOCV)

**What I did:** Tested how the model does on teams it has not seen. Hide one team, predict it from the other 19, repeat for all 20.

**Result:** On average the LOOCV model predicts about 4.6 pts off from the actual points (could be + or -). That is the typical miss for a new Serie A team. The like-for-like in-sample miss is 3.96, so the honest number is about 16% worse.

**My prediction:** 5.06 (band 4.3 to 6.14, 95% confident). Result 4.59 landed inside the band; my point guess was 0.47 high.

**Shortcut:** hidden miss = residual / (1 - leverage). It matches the leave-Como-out refit (-8.25 vs -8.3), so no need to refit 20 times.

**Como:** second biggest miss (-8.25), behind Napoli (+8.77). Below expectation, but not unique.

**Lesson learnt:** LOOCV, its history, and how leverage and cook play parts here
LOOCV hides one team, predicts it from the other 19, and repeats for all 20, so the typical miss on a team the model hasn’t seen is 4.59 points. That’s about 16% worse than the like-for-like in-sample figure (3.96), not the 7% I would get by comparing 4.59 with 4.3 raw, because the two use different divisors (20 vs 17). My own guess of 5.06 landed inside my band, but 4.3 is not a floor.
## Part 2: does dropping a predictor survive LOOCV?
I compared the typical out-of-sample miss (LOOCV, divisor 20) for three models. Both predictors: 4.59. Conversion only: 9.06. Shots only: 10.07. Dropping either predictor roughly doubles the miss on a team the model hasn't seen, so both earn their place, and conversion is slightly the more valuable of the two (losing it hurts more).
My prediction for shots only was 11.5 (band 10-13), and the real 10.07 fell inside the band but 1.4 high. I over-nudged for "hidden misses run bigger", but a simpler model has less room to flatter itself in-sample, so the gap shrinks.
Caveats: only 20 teams, no error bars on the misses, and no "predict the league average" baseline row yet.

## Lesson 7 hard exam (19 Dec 2026)
**Result:** about 54% (Fundamentals 56%, Method reasoning 58%, Applied and code 58%, Essays 42%). That's a bit under the 60-75% target, which is fair for a hard exam. I gave no confidence ratings, so I can't yet say whether my gut is calibrated.

**Strengths:** the shortcut (residual / (1 - leverage)), spotting that deleting Napoli would be a fake improvement, and seeing that shots-only barely beats a no-predictor baseline.

**Gaps:** turning ideas into formulas (RMS with the right divisor and the square root), keeping method, model and estimate separate (LOOCV is a test, not a model), and backing a claim with numbers from my own results.

**Retest next session (Shaky):** the two RMS formulas and their divisors (17 vs 20); parameters = rows gives leverage 1, so the shortcut is 0/0; LOOCV detects overfitting but does not fix it; predictive R-squared = 1 - (miss / baseline miss)^2; explaining a result to a non-technical director.

**Lesson learnt:** an in-sample number is flattered because the line has already seen that team. Only a hidden-team miss is honest, and comparing the two is how overfitting becomes visible.
