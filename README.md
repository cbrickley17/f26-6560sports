# f26-6560sports
Showcasing DATA6560 Coursework Fall 2026

## Individual
Caroline Brickley

## Portfolio Description
Summary of work completed in the Fall 2026 Semester of DATA6560.

## Selected Showcase Items

| Project | The question | What I found | Methods |
|---|---|---|---|
| [Kings contract value](01_kings_contract_value) | Which contracts gave the team the most and least for its money? | Buddy Hield returned about $17.8M more than his salary; Harrison Barnes returned about $20.9M less | Surplus value, data matching, sensitivity check |
| [Fourth-down chart](02_fourth_down_chart) | Should a team replace its old fourth-down chart? | The old and new charts disagree on 34% of fourth downs, mostly on when to kick a field goal | Win probability, break-even analysis |
| [Season simulation](03_season_simulation) | Where is Manchester United likely to finish? | Sixth is the most likely finish (about 69%); a top-four finish is only about 3% likely | Monte Carlo simulation, Poisson model, sensitivity check |


## How to run a project

Tested with Python 3.13. The fourth-down and season simulation projects download their own data. For example:

```
pip install -r requirements.txt
cd 03_season_simulation
python get_data.py
jupyter notebook season_simulation.ipynb
```
The Kings project needs two data files, which its README describes.

## Data

No data files are stored here.

| Project | Source | License |
|---|---|---|
| Kings contract value | [Basketball-Reference](https://www.basketball-reference.com/leagues/NBA_2019_advanced.html) and a salary list provided for the course | See the [Sports Reference data use policy](https://www.sports-reference.com/data_use.html) |
| Fourth-down chart | [nflverse play-by-play](https://github.com/nflverse/nflverse-data) | CC BY 4.0 |
| Season simulation | [footballcsv](https://github.com/footballcsv/england) | CC0 1.0 |

## About this work

These projects began as graduate coursework. They are illustrative case studies, not work done for a real team.

I used Google Gemini and Claude for help with code, and Claude to draft and edit the READMEs. Each project's README lists what they did.
I checked all work and made an effort to type the code myself, using the outputs from Claude and Gemini as a guide. 
