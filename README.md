# NBA Team Performance Analysis

**Author:** Matthew Baxman  
**Course:** DATA 385 - Data Science  
**Institution:** California State University, Chico  
**Semester:** Fall 2026

## Project Overview

This project investigates which traditional basketball statistics are associated with winning NBA games using data from the 2022-23, 2023-24, and 2024-25 regular seasons.

The final project differs slightly from the original proposal in that data was downloaded through the hoopR R package rather than scraped directly from NBA.com, and the results are presented through a Quarto website rather than a traditional slide presentation.

## Research Question

How are shooting efficiency, rebounds, assists, turnovers, and home-court advantage associated with an NBA team's likelihood of winning?

## Dataset

The data was obtained using the hoopR package in R, which provides access to NBA team box scores sourced from ESPN.

The final cleaned dataset contains:

- 7,380 team-game observations
- 3,690 individual NBA games
- 30 NBA franchises
- 14 variables
- Three regular seasons

All-Star games and NBA Cup championship games were excluded.

## Methodology

- Data collection and cleaning
- Exploratory data analysis
- Descriptive statistics and visualizations
- Logistic regression
- Chronological training and testing split
- Confusion matrix and ROC analysis

## Key Findings

| Evaluation Metric | Result |
|---|---:|
| Model Accuracy | 78.82% |
| Baseline Accuracy | 50.00% |
| Sensitivity | 74.88% |
| Specificity | 82.76% |
| ROC AUC | 0.8711 |

Shooting efficiency, rebounding, fewer turnovers, and home-court advantage were positively associated with winning.

The model uses completed-game statistics and should not be interpreted as a pregame prediction model.

## Project Deliverables

- [Project Website](https://mtbaxman.github.io/proj02-nba-team-performance/)
- [Research Report PDF](docs/report.pdf)
- [Research Report Source](report.qmd)
- [Data Management PDF](docs/data_management.pdf)
- [Data Management Source](data_management.qmd)

## Reproducibility

The project was developed using R and Quarto.

Required R packages include tidyverse, hoopR, gtsummary, broom, gt, and pROC.

Raw and cleaned datasets are stored locally in the data directory and excluded from version control.

The data collection and preparation process is documented in data_management.qmd.

To reproduce the analysis:

1. Install the required R packages.
2. Download the NBA team box score data using hoopR.
3. Run data_management.qmd to generate the cleaned dataset.
4. Render report.qmd to reproduce the analysis.
5. Render the Quarto website.

## Data Source and Reuse Permissions

The data used in this project were downloaded through the open-source R package hoopR, which is licensed under the MIT license. The NBA team box score data are provided by SportsDataverse and originally sourced from ESPN. SportsDataverse publishes its data under the Creative Commons Attribution 4.0 (CC BY 4.0) license, although this does not necessarily extend to all rights held by the original data providers.

This project was conducted for educational purposes. The raw and cleaned datasets are excluded from the public GitHub repository, which instead contains the analysis, visualizations, statistical findings, and reproducible R code.

Source documentation:

- [hoopR Documentation](https://hoopr.sportsdataverse.org/)
- [SportsDataverse NBA Data and Licensing](https://github.com/sportsdataverse/hoopR-nba-data)
- [CC BY 4.0 License](https://creativecommons.org/licenses/by/4.0/)

## AI Disclosure

ChatGPT was used to assist with project organization, troubleshooting, and interpretation. Numerical results were generated using R.

---

## Original Project Proposal

# Project 02 Proposal: NBA Team Performance Analysis

**Team members:** Matthew Baxman

## 1. Problem statement

NBA teams, coaches, and analysts want to understand which aspects of team performance are most closely associated with winning basketball 
games. Identifying these factors can help teams make better decisions about offensive strategies, defensive strategies, and overall team 
performance.

This project will analyze NBA team statistics across multiple seasons to investigate which statistical factors are associated with winning. 
I expect teams with stronger shooting percentages, more assists, and more rebounds to have better winning records, while teams with more 
turnovers may have worse records.

## 2. Research question

Is an NBA team's game outcome (win or loss) associated with its field goal percentage, three-point percentage, rebounds, assists, 
turnovers, and home-court advantage?

## 3. Data acquisition

I plan to collect NBA team game statistics from the NBA's official statistics resources. I will use historical regular-season game data 
across multiple seasons to create a dataset with more than 200 team-game observations.

### a. Confirm viability

The primary data source will be NBA.com Stats:

https://www.nba.com/stats/teams/traditional

Before scraping, I will review the website's terms of service, robots.txt file, and data access policies to determine whether automated 
data collection is permitted. I plan to collect at least 200 observations and include both categorical and quantitative variables.

### b. Variables of interest

TEAM: Categorical. The NBA team participating in the game.

SEASON: Categorical. The NBA season in which the game occurred.

GAME_DATE: Date. The date the game was played.

GAME_OUTCOME: Categorical. Whether the team won or lost the game.

POINTS: Quantitative. Total points scored by the team.

FG_PCT: Quantitative. Team field goal shooting percentage.

FG3_PCT: Quantitative. Team three-point shooting percentage.

REB: Quantitative. Total rebounds recorded by the team.

AST: Quantitative. Total assists recorded by the team.

TOV: Quantitative. Total turnovers committed by the team.

HOME_AWAY: Categorical. Whether the team played at home or away.

## 4. Data example

https://www.nba.com/stats/teams/traditional

![NBA Team Statistics](img/nba-team-stats.png)

## 5. EDA

I plan to use the following techniques:

read_csv() to import the data into R.

glimpse() and summary() to examine the dataset and understand the variables.

is.na() to identify missing values.

distinct() to check for duplicate observations.

filter() to select regular-season games.

mutate() to create or modify variables when necessary.

group_by() and summarise() to calculate team performance summaries.

ggplot() to create histograms, scatterplots, and bar charts.

Boxplots to compare statistics between winning and losing teams.

Correlation analysis to examine relationships between numerical variables. These techniques will help identify patterns in team performance 
and determine which statistics may be associated with winning.

## 6. Modeling

I plan to use logistic regression because the response variable has two possible outcomes: win or loss.

Response variable: GAME_OUTCOME (win or loss).

Predictor variables: FG_PCT, FG3_PCT, REB, AST, TOV, and HOME_AWAY.

The model will estimate how team statistics and home-court advantage are associated with the probability of winning a game. I will evaluate 
the model using a confusion matrix, accuracy, and other appropriate classification measures.

## 7. Communicate

I plan to communicate my results through a short slide presentation. The presentation will include data visualizations, descriptive 
statistics, logistic regression results, and recommendations about which team performance factors are most strongly associated with winning 
NBA games.

## 8. LLM disclaimer

I plan to use ChatGPT to help brainstorm research questions, understand R functions, troubleshoot coding errors, and organize my project. I 
will review and verify AI-generated suggestions and code before using them. I will not upload private or sensitive information to AI tools.

