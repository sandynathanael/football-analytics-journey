# Week 3 (23-29 Nov 2026)
**Hours:** learn _ · build _ · document _ = _ (plan: 6)
**Done:** Built the Serie A 2025/26 league table in pandas from the results file, with data checks (380 matches, 38 games per team). Como: 71 points, 4th. Added my own conversion metrics: shots per goal and shots faced per goal conceded.
**Learned:** groupby and concat in pandas, what assert does, pwd/ls/cd, what a commit message should say.
**Stuck / open questions:** My conversion metrics seem to track league position. Is that team quality or luck? Planning a split-half test (first 19 vs last 19 matches) to find out.
**Self-test result:** Why one row per team per match? Because each match belongs to two teams, so grouping the original table would count only one side. (Write your own answer if it differs.)
**Next week:** Split-half test, then a shots-vs-goals model.