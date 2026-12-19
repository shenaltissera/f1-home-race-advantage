# Is there a home advantage in Formula 1?

Commentators say the home crowd is worth a few tenths. I tested that on every championship season from 1950 to 2026, by comparing each driver with themselves: same team, same season, home race against the rest.

**Home drivers really did qualify better, by about one place before 1990. Since then the advantage has faded to about 0.2 places, which can't be told apart from zero.**

![Home advantage by era](images/home_advantage_by_era.png)

## Why it matters

The simple average gives the wrong answer. Among all starters, home drivers look about one place *worse* in qualifying, because slow local one-off entries used to fill the grid. Comparing each driver with themselves reverses the sign. The same trap appears whenever the people who get a "treatment" differ from those who don't, such as customers who opt in to an offer.

## Results

Places gained at home, from 23,400 race starts and 1,392 home starts by 279 drivers:

| Outcome | Places gained at home | 95% interval |
|---|---|---|
| Qualifying, 1950-2026 | **+0.55** | 0.31 to 0.80 |
| Race finish, 1950-2026 | +0.13 | -0.27 to 0.52 |
| Qualifying, 1950-89 | **+0.98** | 0.62 to 1.35 |
| Qualifying, 1990-2026 | +0.19 | -0.11 to 0.50 |
| Race finish, 1950-89 | +0.68 | 0.07 to 1.29 |
| Race finish, 1990-2026 | -0.33 | -0.80 to 0.13 |

- **It passes a placebo test.** I gave drivers fake home countries 2,000 times. None matched the real qualifying gain.
- **It holds up in eight versions of the analysis**, including teammate-only comparisons and adding back drivers who failed to qualify.
- **"Home heroes" are hard to tell apart from luck.** A driver's home gain in odd years doesn't predict their gain in even years for qualifying (rank correlation -0.02), and only weakly for races (+0.16, p = 0.08).

![Placebo test](images/placebo_test.png)

## Approach

1. **Fixed-effects regression** with driver-team-season and race effects, and standard errors clustered by driver. It's written in NumPy and SciPy, and checked by planting a known effect and recovering it.
2. **Placebo (randomisation) test** using fake home countries.
3. **Robustness checks** on ranking, sample and comparison group.
4. **Trend and era analysis**, marked as exploratory.
5. **Empirical Bayes shrinkage** and an odd/even-year repeatability check for individual drivers.

## Limitations

- "Home" means nationality, which isn't always where a driver learned to race.
- The data can't separate crowd support from track familiarity, so it doesn't say *why* the effect faded.
- Race results are noisy. An overall race effect below about half a place would probably be missed.
- The era split wasn't registered in advance, though a continuous trend agrees with it (p = 0.001 for qualifying).

## Data

[F1DB](https://github.com/f1db/f1db) v2026.23.0, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The notebook downloads it (about 16 MB) on first run.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

It runs in under a minute on a laptop.
