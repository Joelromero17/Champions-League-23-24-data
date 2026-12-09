# 2023–24 UEFA Champions League Dataset

## Overview
This repository contains team-level performance data from the 2023–24 UEFA Champions League season (`ChampionsLeague.xlsx`). The dataset includes all **32 squads** that competed in the group stage and knockout rounds, with **20 variables** covering match results, goals, expected goals (xG), attendance, top scorers, and goalkeepers.

## How the Data Was Gathered
The dataset was compiled from 2023–24 UEFA Champions League season statistics and organized in Excel (`23-24 Season` sheet) for analysis in R (Posit Cloud). Each row represents one club's full tournament run during the 2023–24 season, with no missing values.

## Data Dictionary (Columns)
| Column | Type | Description |
| :--- | :--- | :--- |
| `S.N` | Integer | Serial number / overall rank (1 to 32) |
| `Rk` | Categorical | Stage reached in the tournament (`F` = Final, `SF` = Semifinals, `QF` = Quarterfinals, `R16` = Round of 16, `GR` = Group Stage) |
| `Squad` | Text | Name of the football club |
| `MP` | Integer | Matches played |
| `W` | Integer | Wins |
| `D` | Integer | Draws |
| `L` | Integer | Losses |
| `GF` | Integer | Goals for (scored) |
| `GA` | Integer | Goals against (conceded) |
| `GD` | Integer | Goal difference (`GF - GA`) |
| `Pts` | Integer | Total points earned |
| `xG` | Numeric | Expected goals |
| `xGA` | Numeric | Expected goals allowed |
| `xGD` | Numeric | Expected goal difference (`xG - xGA`) |
| `xGD/90` | Numeric | Expected goal difference per 90 minutes |
| `Last 5` | Text | Results of the team's last 5 matches (`W`, `D`, `L`) |
| `Attendance` | Integer | Average home match attendance |
| `Top Team Scorer` | Text | Leading goal scorer(s) for the squad and goal count |
| `Goalkeeper` | Text | Primary goalkeeper for the squad |
| `Country` | Categorical | Country code of the club (e.g., `es`, `eng`, `de`, `it`, `fr`) |

## Files Included
* `ChampionsLeague.xlsx`: Dataset with 32 rows and 20 columns (`23-24 Season` sheet).
* `README.md`: Documentation describing the dataset and its variables.
