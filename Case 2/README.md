# Aston Villa season forecast

**The question:** How many points should Aston Villa's ownership expect next season, and where is the club likely to finish?

**My recommendation:** Expect a top-10 finish, and put more money into developing and scouting attacking players. Scoring more goals is the club's route to a higher finish.

![Distribution of Aston Villa's simulated season points, centered near 59](outputs/main_chart.png)

## The evidence 

I simulated the season 1,000 times, using results from the 2020-21 Premier League season.

| Measure | Result |
|---|---|
| Average points | 58.7 |
| Middle half of simulated seasons | 54 to 64 points |
| Average finish | About 8th |
| Chance of a top-four finish | 10.3% |

Aston Villa finished in 10th place or better in at least 75% of the simulated seasons.

**Actual vs. expected:** In 2020-21, the club earned 55 points. Its goals scored and conceded suggested about 67, so it finished roughly 12 points below expectation. That was not among the five largest gaps in either direction in the 2011-12 to 2020-21 data.

## How I did it

1. Used the Pythagorean method to estimate how many points each club should have earned from its goals scored and conceded.
2. Rated each club's attack and defense against the league average.
3. Used those ratings in a Poisson model to estimate the chance of a win, draw or loss in all 380 matches.
4. Simulated the full season 1,000 times (Monte Carlo) and recorded Aston Villa's points and finish.

## Limitations

- The model does not include home advantage.
- It does not know which players are on the roster or how the team changes its system for different opponents.
- The forecast uses the 2020-21 clubs and ratings, so it does not account for promoted and relegated clubs or transfers.
- The Pythagorean method here uses a standard exponent of 2 and does not adjust for draws. It tends to expect too many points from strong teams.
- The simulation has no fixed random seed, so results change slightly with each run.

## AI use

I used Gemini to draft the code and Claude to draft the README.md file. I edited where necessary. 

## Run it yourself

The data is not included. The notebook needs a file named `epl_pathway.csv`, provided for the course, with one row per club per season and these columns: `season_label`, `team_name`, `matches_played`, `wins`, `draws`, `losses`, `goals_for`, `goals_against`, `points`, `points_per_match`.

1. Open `Sports_Analytics_Case2.ipynb` in Google Colab.
2. Save the data file to your Google Drive and update the file path in the second cell.
3. Click **Runtime**, then **Run all**.

| File | What it is |
|---|---|
| `Sports_Analytics_Case2.ipynb` | The full analysis |
| `outputs/` | The chart of simulated season points |

