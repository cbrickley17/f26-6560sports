
# Season simulation

**The question:** With about half the season left, where is Manchester United likely to finish in the 2018-19 Premier League?

**My answer:** Sixth place is the most likely finish, at about 69%. The chance of a top-four finish is only about 3%, and the club was not relegated in any of the 50,000 simulated seasons.

![Manchester United's simulated finishing positions, with sixth place the most likely](outputs/main_chart.png)

The model uses only results through January 2, 2019.

## The evidence

| Club | Points so far | Average final points | Top-four chance |
|---|---|---|---|
| Liverpool | 54 | 100.2 | 100% |
| Manchester City | 47 | 90.1 | 99.9% |
| Tottenham Hotspur | 48 | 83.4 | 96.4% |
| Chelsea | 44 | 78.5 | 81.4% |
| Arsenal | 41 | 72.3 | 19.7% |
| **Manchester United** | 38 | 66.4 | 2.6% |

## How I did it

1. Rated each club's attack and defense by comparing its goals scored and conceded with the league average.
2. Used those ratings and home advantage to estimate the expected goals in each of the 171 remaining matches.
3. Gave every match a random score (Poisson distribution), rebuilt the table, and repeated this 50,000 times.

## How much the answer could move

The top-four chance stays low even if the club improves. A 10% better attack raises it to about 5%, and a 10% better defense raises it to about 4%.

Running more simulations makes the estimate steadier. It settles near 2.6% after about 25,000 seasons.

## Limitations

- The model only sees goals. It does not account for what influences scoring during a game.
- Newly promoted clubs may be harder to rate, and I am not sure how much their results affect the simulation.
- Ratings stay fixed for the rest of the season, so injuries, transfers and changes in form are not included.

## AI use

I used Google Gemini to help build the code and add the comparison with rival clubs. 

My code builds on a starter notebook provided by my course professor.

## Run it yourself

From this folder:

```
pip install -r ../requirements.txt
python get_data.py
jupyter notebook season_simulation.ipynb
```

| File | What it is |
|---|---|
| `get_data.py` | Downloads match results from [footballcsv](https://github.com/footballcsv/england) (CC0 1.0) |
| `season_simulation.ipynb` | The full analysis |
| `outputs/` | The finishing position chart |
