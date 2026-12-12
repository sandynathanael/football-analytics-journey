## 5 Dec 2026 - Regression 101, Lesson 6 (part 1)
## 12 Dec 2026 - Regression 101, Lesson 6 (part 2)

**What I did**
- Printed the mean and std of the 2000 bootstrap coefficients for net_conv.
- Leave-Como-out: refit the model on the other 19 teams and predicted Como's points (out-of-sample).

**Scoreboard (pre-registered vs result)**
| Check | My prediction | Result | Confidence | Verdict |
|---|---|---|---|---|
| Bootstrap std | about the same as formula, 0.440 to 0.444 | 0.398 | 1% | miss |
| Bootstrap mean | 3.8, band 3.77 to 3.83 | 3.717 | 1% | miss |
| Leave-Como-out prediction | below 77.91, band 71 to 73 | 79.3 | 50% | miss (wrong direction) |

**What I found**
- Bootstrap std 0.398 is about 10% below the formula's 0.442. The bootstrap divides by n=20, while the formula divides by n-3=17, which explains most of it. The interval was a bit lopsided (longer tail below), which pulled the mean just under 3.733.
- Q-Q plot with `line="s"`: the furthest dot sits about 1.5 pts from the line, so the bell-shape assumption holds up fine for 20 teams.
- Leave-Como-out: a model that never saw Como expects 79.3 pts (vs 77.9 from the full model). Como's actual 71 is 8.3 below it. Check: -6.91 / (1 - 0.16) is about -8.2, which matches.
- Removing a point below the line lets the line spring up, so my "below" prediction had the direction backwards.
- Two benchmarks, same 71 pts: +5.1 above Monte Carlo's 65.9 (average finishing), -8.3 below leave-Como-out's 79.3 (Como's own finishing). The 13.4 gap is mostly the finishing credit (about 12.6).

**What I got wrong (honest bit)**
- I reasoned about the average level of the remaining 19 teams, but a regression predicts from the line, not from the group average.
- I gave 50% confidence to a guess. My 1% ratings were better calibrated.
- My earlier 8.6-pt falsification rule couldn't lose.

**Next**
- Verdict in my own words: 3 sentences (two benchmarks with numbers; why the finishing credit may not repeat, using split-half r=0.44; "associated with", not "caused").
- Then the hard exam with essays.