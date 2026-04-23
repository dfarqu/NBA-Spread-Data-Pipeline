# Capstone Template

This is a template repository for setting up your capstone project: it includes a simple folder structure and placeholder files for the most important assets you will be creating.

## Usage

1. Start a new GitHub repo using this template.
2. Update your `LICENSE` file with date and owner.
3. Update your `README.md` file to reflect the project - see a sample structure below and please refer to Synapse on what needs to be included here. 
4. Set up and activate your conda environment:
    - Create a new `conda` environment for your capstone project.
    - Activate the environment and export:
        ```bash
        conda env export > conda.yml
        ```
    - Make sure re-export every time after you update the environment.
    - You can reset your conda environment by running:
        ```bash
        conda env create -f conda.yml
        conda activate <your-env-name>
        ```
5. Add your own notebooks in `./notebooks/` and remove placeholders.
6. Add your own data in `./data/` and remove placeholder. Note: `.gitignore` will ignore the data folder when you push to github, save a copy of your raw and processed data, pickled models in a Google Drive folder and add the link in the `data_links.md` file.
7. Add your project documents, figures, reports, presentation pdf's in the `./docs` and remove placeholders.
8. Add your references (tutorials, papers, books etc.) in `./references`. 
9. Add your own scripts in `./src/` and remove unnecessary folders.

Feel free to rename the folder and customize the project structure to best fit your work - this template is just the starting point.

------------------------------------------------------------------------------

## Buckets and Bets: Predicting NBA Outcomes with Python
=========================


### Executive Summary

... Define the problem
This project addresses the challenge of predicting the point spread in NBA basketball games using historical game and betting data. While sportsbooks aim to set efficient betting lines, they sometimes are influenced by public sentiment or incomplete data. This project seeks to explore whether data-driven modeling can improve on or match the accuracy of Vegas spreads.

Key problems include:

Accurately predicting NBA game point differentials

Detecting spread inefficiencies in betting markets

Quantifying the predictive power of historical team performance data

Using statistical learning methods to beat or match Vegas spread benchmarks

### Proposed Data Science Solution
We aim to develop and compare various models to predict NBA game point spreads and identify possible value against the Vegas line:

Models to be used:

Linear Regression

Logistic Regression

Random Forest Regressor

These models will:

Predict the point differential between home and away teams

Compare predictions with the Vegas spread to find market inefficiencies

Evaluate how well machine learning can forecast NBA outcomes


### Impact 
The potential impact of this project includes:

Empowering bettors with data-informed predictions

Enhancing sportsbook decision-making through modeling insights

Highlighting games where predicted vs. Vegas spread discrepancies suggest possible betting value

Contributing to research on sports betting market efficiency


### Demo

![alt text](image.png)


### Methodology

... High-level diagrams of entire process:
...     various data processing steps
...     various modelling directions
...     various prototyping directions


### Data Description
The dataset consists of NBA game data and betting odds from 2007 to 2023, including:

Game results (home/away teams, scores, dates)

Vegas spread and over/under totals

Moneylines and team identities

Game context (home/visitor, matchup)

Team Stats (FG%, REB, AST, ...)


Variable	              Description	                            Type
date	                Date of the game	                        Date
team	                Name of the NBA team	                    String
opponent	            Opposing team name	                        String
home/visitor	        Indicates if the team was home or away	    String
score	                Final score of the team	                    Integer
opponentScore	        Final score of the opponent	                Integer
spread	                Vegas closing spread for the game	        Float
moneyLine	            Moneyline for the team	                    Float
opponentMoneyLine	    Moneyline for the opponent	                Float
total	                Vegas over/under line	                    Float
secondHalfTotal	        Over/under line for the second half	        Float


season               : int64
home_team            : object
home/visitor         : object
away_team            : object
home_score           : int64
away_score           : int64
vegas_spread         : float64
actual_spread        : int64
Rk                   : float64
G                    : float64
MP                   : float64
FG                   : float64
FGA                  : float64
FG%                  : float64
3P                   : float64
3PA                  : float64
3P%                  : float64
2P                   : float64
2PA                  : float64
2P%                  : float64
FT                   : float64
FTA                  : float64
FT%                  : float64
ORB                  : float64
DRB                  : float64
TRB                  : float64
AST                  : float64
STL                  : float64
BLK                  : float64
TOV                  : float64
PF                   : float64
PTS                  : float64
Rk_away              : float64
G_away               : float64
MP_away              : float64
FG_away              : float64
FGA_away             : float64
FG%_away             : float64
3P_away              : float64
3PA_away             : float64
3P%_away             : float64
2P_away              : float64
2PA_away             : float64
2P%_away             : float64
FT_away              : float64
FTA_away             : float64
FT%_away             : float64
ORB_away             : float64
DRB_away             : float64
TRB_away             : float64
AST_away             : float64
STL_away             : float64
BLK_away             : float64
TOV_away             : float64
PF_away              : float64
PTS_away             : float64
#### Repository 

* `data` 
   https://www.kaggle.com/datasets/dontefarquharson/nba-team-stats-with-vegas-odds

* `model`
    - `joblib` dump of final model(s)

* `notebooks`
    - contains all final notebooks involved in the project

* `docs`
    - contains final report, presentations which summarize the project

* `references`
    - contains papers / tutorials used in the project

* `src`
    - Contains the project source code (refactored from the notebooks)

* `.gitignore`
    - Part of Git, includes files and folders to be ignored by Git version control

* `conda.yml`
    - Conda environment specification

* `README.md`
    - Project landing page (this page)

* `LICENSE`
    - Project license

#### Dataset

... Google Drive links to datasets and pickled models
https://www.kaggle.com/datasets/christophertreasure/nba-odds-data?select=oddsData.csv
https://www.basketball-reference.com/leagues/NBA_2023.html

### Credits & References

... Include any personal learning
