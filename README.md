# EuroLeague Analytics

Analysis of 19 EuroLeague seasons (2007–2025), with over 5,000 games and 129,000 player box scores, done in Python and Power BI.

## What the project answers
- **Who will win?** Logistic Regression predicts the winner from the score after three quarters with 85% accuracy.
- **How many points will a player score?** Random Forest reaches R² 0.92 using only stats not tied to scoring (assists, rebounds, steals, turnovers).
- **What types of players are there?** K-Means groups players into four types: bench players, role players, rebounders and scorers.
- **Has scoring changed?** The average total score per game rose from about 149 points (2010–2012) to about 161 (2017–2019).

## Power BI report
`PowerBI.pbix` has three pages: seasons and teams, game analysis and player statistics.

## Tech
Python (pandas) Power BI

## Files
- `OSPIEuroleague.ipynb`: analysis and models
- `PowerBI.pbix`: Power BI report
- `euroleague_header.csv`, `euroleague_box_score.csv`: data
