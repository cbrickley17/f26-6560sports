# Fourth-down decision chart

**The question:** Should an NFL team replace an old fourth-down chart with one based on win probability?

**My recommendation:** Replace the old chart with one that compares how each option affects the chance of winning. Coaches should still override it in the situations listed below.

![New fourth-down chart: go, punt or field goal by distance and field position](outputs/main_chart.png)

## The evidence

The two charts disagree on 5,582 of 16,284 fourth downs (34%) from the 2022 to 2025 seasons.

Most of the disagreement (4,744 plays) comes from situations where the old chart says to kick a field goal and the new one says to go for it.

## How I did it

1. Divided the field into 6 zones and distance into 4 groups, then measured how often teams convert in each one.
2. Estimated the win probability of going for it, punting and kicking.
3. Picked the option with the highest win probability in each situation and compared it with the old chart.

## When to override the chart

- **Trailing late:** Down by two or more possessions with less than 5 minutes left, go for it even if the chart says to punt or kick.
- **Leading late:** Up by two or more possessions, keep possession and run the clock.
- **Severe weather:** Field goals and punts become less reliable.

## Limitations

- Win probability depends only on field position. It does not use the score or the clock.
- A made field goal adds a fixed 5 points of win probability, which is an assumption. It likely undervalues field goals. For example, the chart says to go for it with 6 to 10 yards needed from the 11 to 20 yard line, where teams convert only 16% of the time.
- Some situations are rare. Those with fewer than 30 attempts are marked with an asterisk.
- The old chart is illustrative and does not come from a real team.

## AI use

I used Google Gemini to draft the sensitivity check and Claude to cross-check my code. 

## Run it yourself

From this folder:

```
pip install -r ../requirements.txt
python get_data.py
jupyter notebook fourth_down_chart.ipynb
```

| File | What it is |
|---|---|
| `get_data.py` | Downloads [nflverse play-by-play](https://github.com/nflverse/nflverse-data) (CC BY 4.0), about 90 MB |
| `fourth_down_chart.ipynb` | The full analysis |
| `outputs/` | The decision chart |

