# IPL Capstone Project

## Overview
This project analyzes IPL match-level data from the 2022 Indian Premier League season. It explores match outcomes, team performance, toss decisions, player awards, top scorers, bowling figures, and venue statistics using a Jupyter notebook.

## Files
- `Ipl_capstone.ipynb` - Main analysis notebook containing data loading, exploration, visualization, and key insights.
- `IPL.csv` - Dataset used for the analysis.

## Dataset Columns
The notebook works with the following important columns:
- `date`
- `venue`
- `stage`
- `team1`
- `team2`
- `toss_winner`
- `toss_decision`
- `first_ings_score`
- `second_ings_score`
- `match_winner`
- `won_by`
- `margin`
- `player_of_the_match`
- `top_scorer`
- `highscore`
- `best_bowling`
- `best_bowling_figure`

## Analysis Steps
The notebook includes:
- Dataset loading and basic info checks
- Missing value inspection
- Team match win counts
- Toss decision trends
- Toss winner vs match winner analysis
- Win type distribution (`Runs` vs `Wickets`)
- Top players by `Player of the Match` awards
- Top scorers and highest individual scores
- Best bowling figures
- Venue match frequency analysis
- Custom insights such as highest margin win and best bowling performance

## How to Run
1. Open `Ipl_capstone.ipynb` in Jupyter Notebook or JupyterLab.
2. Ensure `IPL.csv` is in the same folder as the notebook.
3. Run the notebook cells sequentially.

## Requirements
- Python 3
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`

## Notes
The analysis is conducted on the IPL 2022 dataset and focuses on extracting key cricket insights from match outcomes and player statistics.
