# MLB hitter value

**The question:** How much offense did Luis Arraez, José Ramírez and Kyle Schwarber create in 2023, and how should a contract negotiator rank them?

**My recommendation:** Treat Arraez as an elite hitter, and Ramírez and Schwarber as above-average hitters. These tiers cover hitting only, so defense and baserunning need to be judged separately.

![Runs above average for Arraez, Ramírez and Schwarber, for the full season and per 600 plate appearances](outputs/main_chart.png)

## The evidence

| Player | Plate appearances | Runs above average | Per 600 plate appearances | Tier |
|---|---|---|---|---|
| Luis Arraez | 617 | 30.0 | 29.2 | Elite |
| José Ramírez | 691 | 24.0 | 20.9 | Above-average |
| Kyle Schwarber | 720 | 22.0 | 18.3 | Above-average |

**Where reputation and value differ:** Schwarber hit only .197, but his 47 home runs and 126 walks still made him an above-average hitter. Arraez hit .354 and created his value mostly through singles, with few walks or home runs.

## How I did it

1. Gave each batting event a run value, such as +0.47 for a single and -0.26 for an out. This approach is called linear weights.
2. Multiplied each player's 2023 totals by those values and added them up.
3. Converted the totals to a rate per 600 plate appearances, so players with different playing time can be compared.
4. Assigned a tier: Elite is 25 or more, Above-average is 10 to 25, Average is -5 to 10, Below-average is -15 to -5, and Fringe is below -15.

The main weights are based on *The Book: Playing the Percentages in Baseball* (Tango, Lichtman and Dolphin, 2007).

## How I checked it

- **Baseline:** Across all 656 hitters, the league average comes out within 2 runs of zero, so each total can be read as runs above average.
- **Different weights:** A second set of weights gives the same order and the same tiers.

## A correction

My first version subtracted a league scoring rate from weights that were already measured against average. That counted the average twice and put all three players in the lowest tier. This version fixes that.

## Limitations

- The model covers hitting only. It does not include defense, baserunning, position or ballpark.
- It uses one season, so it describes 2023 and does not predict future performance.
- The tier cutoffs are a judgment call.

## AI use

Claude found and corrected the baseline error, wrote the download script, reorganized the notebook, and drafted this README from my original memo.

## Run it yourself

From this folder:

```
pip install -r ../requirements.txt
python get_data.py
jupyter notebook sports_analytics_case3.ipynb
```

| File | What it is |
|---|---|
| `get_data.py` | Builds 2023 batting lines from the [Lahman Baseball Database](https://github.com/cdalzell/Lahman) |
| `sports_analytics_case3.ipynb` | The full analysis |
| `outputs/` | The run value chart |
