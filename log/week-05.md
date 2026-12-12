## 5 Dec 2026 - Regression 101, Lesson 6 (part 1)

**What I did**
- Added two assumption checks for my points model: a residuals-vs-fitted plot and a Q-Q plot.
- Ran a bootstrap (2000 resamples of the 20 teams, with replacement) on the finishing coefficient (net_conv).

**What I found**
- Residuals vs fitted: no obvious curve or funnel by eye. Biggest miss is about +7.9; Como's -6.9 is the biggest negative miss.
- My first Q-Q plot looked "very bad", but that was a scale mistake: `line="45"` assumes standard units, and my residuals are in points. With `line="s"` the dots follow the line much better. With only 20 teams this is an eyeball judgement, not proof.
- Bootstrap 95% interval for net_conv: [2.83, 4.49], width 1.66. The formula interval is 2.80-4.67, width 1.87. The bootstrap is about 11% narrower and a bit lopsided (0.90 below the 3.73 estimate, 0.76 above).

**What I got wrong (honest bit)**
- My bootstrap prediction was "about the same", but the result came from running the code, so it was not properly pre-registered.
- My falsification rules were weak: "touches 0" could never really fail, and 8.6 pts for the Q-Q check was too loose to test anything.
- Next time: send a number-based rule that can actually lose, before running.

**Next**
- Bootstrap std and mean vs the formula's 0.442 and 3.733 (predict first).
- Bootstrap Como's slices, then leave-Como-out, then the sustainability verdict (bring in finishing r=0.44).