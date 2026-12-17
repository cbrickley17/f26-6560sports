# Kings contract value

**The question:** Which Sacramento Kings contracts gave the team the most and least for its money in 2018-19?

**My recommendation:** Buddy Hield was the best contract, producing about $17.8 million more than he was paid. Harrison Barnes was the worst, at about $20.9 million less.

![Surplus value of each Kings contract, from Buddy Hield at the top to Harrison Barnes at the bottom](outputs/main_chart.png)

## The evidence

Surplus value is what a player's production was worth, minus his salary.

| | Player | VORP | Salary | Surplus value |
|---|---|---|---|---|
| **Best** | Buddy Hield | 2.7 | $3.8M | +$17.8M |
| | De'Aaron Fox | 2.3 | $5.5M | +$12.9M |
| | Willie Cauley-Stein | 1.8 | $4.7M | +$9.7M |
| **Worst** | Harrison Barnes | 0.4 | $24.1M | -$20.9M |
| | Iman Shumpert | 0.0 | $11.0M | -$11.0M |
| | Kosta Koufos | -0.2 | $8.7M | -$8.7M |

## How I did it

1. Matched player names between a salary list and Basketball-Reference's advanced stats.
2. Kept one full-season row for each traded player, so nobody was counted twice.
3. Valued each point of VORP (value over replacement player) at $8 million, then subtracted salary. Negative VORP counts as zero.

I chose VORP because it compares players with a replacement-level player and accounts for playing time.

## How much the $8 million matters

The $8 million price is an assumption. At any price from $3 million to $12 million, the three best and three worst contracts stay the same, but the dollar amounts change.

## Limitations

- Injuries, limited playing time and a poor tactical fit can all lower VORP.
- Traded players are judged on their full season and full salary, including games for other teams. Harrison Barnes and Iman Shumpert are both affected.
- Alec Burks also played for the Kings but is left out because the salary list does not include him.
- The three best contracts all belong to players on rookie deals, which have capped pay. Part of their surplus comes from league rules.

## AI use

I used Google Gemini to spot-check code and to help write the name matching and the chart. I used Claude to clean up the code, add the price check, and draft and edit this README from my original memo.

My code builds on a starter notebook provided by my course professor.

## Run it yourself

The data is not included. Create a `data` folder here with two files:

| File | Columns needed | Source |
|---|---|---|
| `data/salaries.csv` | `player_name`, `salary_usd` | 2018-19 Kings salaries, provided for the course and not shared here |
| `data/advanced_stats.csv` | `Player`, `Tm`, `VORP` | [Basketball-Reference, 2018-19 advanced stats](https://www.basketball-reference.com/leagues/NBA_2019_advanced.html): every row for each player who appeared for Sacramento, including the combined row for traded players |

Then run this from the same folder:

```
pip install -r ../requirements.txt
jupyter notebook kings_contract_value.ipynb
```

| File | What it is |
|---|---|
| `kings_contract_value.ipynb` | The full analysis |
| `outputs/` | The surplus value chart |
