## 17 Dec 2026 - Lesson 7: leave-one-out cross-validation (LOOCV)

**What I did:** Tested how the model does on teams it has not seen. Hide one team, predict it from the other 19, repeat for all 20.

**Result:** On average the LOOCV model predicts about 4.6 pts off from the actual points (could be + or -). That is the typical miss for a new Serie A team. The like-for-like in-sample miss is 3.96, so the honest number is about 16% worse.

**My prediction:** 5.06 (band 4.3 to 6.14, 95% confident). Result 4.59 landed inside the band; my point guess was 0.47 high.

**Shortcut:** hidden miss = residual / (1 - leverage). It matches the leave-Como-out refit (-8.25 vs -8.3), so no need to refit 20 times.

**Como:** second biggest miss (-8.25), behind Napoli (+8.77). Below expectation, but not unique.

**Lesson learnt:** LOOCV, its history, and how leverage and cook play parts here