## What I did
- Ran a 10,000-season Monte Carlo luck simulation. Como: 71 actual vs 65.9 expected (+5.1), 90% range 53-78.
- Built a team-level table (net shots per match, net conversion, points) as the base for a regression. Checks passed: Como 71, league 1041.

## What I learned
- Monte Carlo = replay the season with random goals to see how much chance alone moves results.
- Multiple regression = one equation, several inputs, each with its own effect while the others are held fixed.
- A coefficient interval that includes 0 means inconclusive, not "useless".
- groupby = split, apply, combine (SQL GROUP BY in pandas). .add joins on the index (row labels), not a column.
- round(2) only changes the display, not the data.

## My questions / what confused me
- Is a match-level Monte Carlo overfitting? Not really: it describes one season in-sample. The caveat is game state, since leading teams shoot less.
- Does simulated league balance match real life? Wins and losses balance by construction, but total points