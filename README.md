# IPL Matches (2008-2017): Exploratory Data Analysis

An exploratory data analysis of the Indian Premier League `matches.csv` dataset: 636 matches across 10 seasons. Built with Python, pandas, Matplotlib and Seaborn.

## Questions explored
- How many matches were played each season?
- Which teams won the most matches?
- Does winning the toss help? Do teams prefer to bat or field?
- Which venues host the most matches, and which players win the most Player of the Match awards?
- Is it easier to win batting first or chasing?

## Key findings
- **636 matches, 2008-2017.** Seasons 2011-2013 had the most matches (73, 74, 76) because of a longer tournament.
- **Mumbai Indians** have the most wins (about 92), followed by Chennai Super Kings, Kolkata Knight Riders and Royal Challengers Bangalore.
- **The toss gives only a small edge:** toss winners won 51.3% of matches (325 of 633).
- **Fielding first looks better:** toss winners who chose to field won 55.7% of the time vs 45.6% for those who chose to bat. Teams increasingly chose to field, especially in 2016 and 2017.
- **Chasing wins slightly more:** 339 wins by chasing teams vs 287 by teams batting first (7 ties decided by Super Over).
- **CH Gayle** has the most Player of the Match awards (18).

## Charts

![Matches per season](images/matches_per_season.png)
![Wins by team](images/wins_by_team.png)
![Toss decision by season](images/toss_decision_by_season.png)
![Win % by toss decision](images/win_pct_by_toss_decision.png)

## Data cleaning
- Dropped `umpire3` (completely empty).
- Filled missing `winner` with "No Result" (3 no-result matches, excluded from win analysis) and missing `player_of_match` with "No Award".
- Filled 7 missing `city` values with "Dubai" based on the stadium.
- Converted `date` to datetime and checked team names for duplicates (13 distinct teams).

## Project structure
```
.
├── IPL_EDA.ipynb       # full analysis with insights
├── matches.csv         # dataset
├── images/             # saved charts
├── requirements.txt
└── README.md
```

## How to run
```bash
pip install -r requirements.txt
jupyter notebook IPL_EDA.ipynb
```
Keep `matches.csv` in the same folder as the notebook.

## Limitations and next steps
- Data covers only 2008-2017, and not every team played every season, so total wins is not a fair comparison; win percentage would be fairer.
- Findings are descriptive and do not prove that fielding causes more wins.
- **Next:** build a machine learning model to predict match winners.
