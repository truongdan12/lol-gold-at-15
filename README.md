# Is the Game Decided by Minute 15?
**By:** Minh Truong

*Is the Game Decided by Minute 15?* is a data science project for DSC 80 at UC San Diego. Covering exploratory data analysis, missingness assessment, permutation hypothesis testing, predictive modeling, and fairness analysis, the project investigates how strongly an early resource advantage at the 15-minute mark predicts match outcomes in professional *League of Legends*—and how much of a game remains undecided after the early phase.

<p align="center">
  <img src="assets/Yasuo_0.jpg" alt="Yasuo, a champion from League of Legends" width="700">
  <br>
  <em>Yasuo, a champion from League of Legends.</em>
</p>

## Introduction
### General Introduction
*League of Legends (LOL)* is a free-to-play multiplayer online battle arena (MOBA) video game developed and published by Riot Games. Two teams—Blue and Red—start on opposite corners of a mirrored map and compete to destroy the other team's base. Before a match begins, each team selects five playable characters (champions) in a pre-game draft. Once the match starts, players earn gold and experience (XP) by defeating minions, taking map objectives and eliminating enemy players, then spend that gold on items to grow stronger. Released back in October 2009, after 17 years, it has become one of the most influential and widely played esports in the gaming industry with over 100 million players and 44 official pro and semi-pro leagues worldwide.

Since pro matches average about 31 minutes, minute 15 is roughly the halfway point. It also marks the transition out of the early "laning phase" (smaller, isolated matchups) into coordinated 5-on-5 teamfights and major map objectives. By 15:00, early gaps in gold, experience, kills, and minion farm have already begun to separate the two sides.

The core question driving this analysis is: **how much does a gold lead at 15 minutes actually matter?** Using exploratory data analysis, missingness checks, and permutation hypothesis tests, I measure how reliably an early gold advantage turns into a win—and whether map side or league changes that conversion rate. From there, I build a classification model to predict match winners using only 15-minute game stats and pre-game champion drafts. Knowing how much of a game is already settled at 15:00 helps teams weigh early-game drafting strategies and gives analysts and fans a sharper way to read live matches.
<p align="center">
  <img src="assets/526854556540ac4e3a7b074ddfa030916b31a735-3840x2180.webp" alt="T1_winning world series 2025" width="700">
  <br>
  <em>T1 winning world series 2025.</em>
</p>

### Introduction of Columns
This project uses professional match data from [Oracle's Elixir](https://oracleselixir.com/), covering games played between January 1 and November 19, 2026. Across **44 leagues** and **9,943 games**, the raw dataset contains **119,316 rows** and **165 columns** tracking player performance, team performance, and game statistics. Each match is logged as 12 rows: five individual player entries and one team summary for both the Blue and Red sides. Because this study evaluates team-level outcomes, the analysis uses only the **19,886 team rows**.

In the dataset provided, we encounter various columns that capture essential gameplay statistics and match outcomes from professional League of Legends (LoL) esports matches. But since we only focus on the gold difference between the 2 teams,  here’s a brief introduction to key columns used throughout the analysis:

| Column | Description |
|---|---|
| `gameid` | Unique ID of the game (two team rows share one `gameid`) |
| `league` | League the game was played in (e.g. LCK, LPL, LEC) |
| `side` | `Blue` (bottom-left) or `Red` (top-right) side of the map|
| `result` | `1` if this team won, `0` if it lost |
| `golddiffat15` | This team's total gold minus the opponent's total gold at 15:00 |
| `xpdiffat15`, `csdiffat15` | Experience (leveling) and creep-score (minion kill) difference at 15:00 |
| `killsat15`, `deathsat15` | Enemy players eliminated (`kills`) and teammates eliminated (`deaths`) by 15:00 |
| `gamelength` | Total match duration in seconds |
| `datacompleteness` | `complete` or `partial` (some leagues don't report minute-by-minute stats) |
| `playoffs` | `1` if the game was a playoff game, `0` for regular season |
| `pick1` – `pick5` | The five champions the team drafted |
| `teamid` | Oracle's Elixir ID for the team |

<p align="center">
  <img src="assets/Screenshot 2026-12-04 114916.png" alt="in-game broadcast scoreboard" width="700">
  <br>
  <em>Example of a live pro broadcast scoreboard just past minute 15 (15:53): even though kills are tied 3–3, the Red-side team (BLG) holds a +900 gold lead (28.5K vs. 27.6K).</em>
</p>

## Data Cleaning and Exploratory Data Analysis

To prepare the raw match data (119,316 rows × 165 columns) for team-level analysis, I applied the following cleaning steps:

1. **Filtered to team summary rows (`position == 'team'`).** Each match is logged as 12 rows—five individual players and one team summary for each side. Keeping player rows would count every match six times per team, so I kept only the 19,886 team rows.
2. **Selected relevant columns.** I kept the 26 columns tied to match outcomes, 15-minute game state, early objectives, and pre-game champion drafts, dropping player-only fields (like `playername` and `champion`) that are empty on team rows.
3. **Converted binary indicators to booleans.** `result` (win/loss) and `playoffs` were cast to `bool`. Early-objective indicators (`firstblood`, `firstdragon`, `firstherald`, `firsttower`) contain missing values where a league didn't log them, so they were cast to pandas' nullable `boolean` type to preserve `NaN`s instead of coercing them to `True`/`False`.
4. **Standardized time units.** I used `date` as a timestamp and converted `gamelength` from seconds to minutes (`gamelength_min`) for readability.
5. **Engineered summary features.** I created `ahead_at_15` (whether a team led in gold at 15:00) and `gold_bucket`, which groups `golddiffat15` into seven ranges from `"down 3k+"` to `"up 3k+"`.
6. **Verified the mirrored data structure.** Because one team's gold lead is always its opponent's exact deficit (+1,000 for Blue means −1,000 for Red), I confirmed that `golddiffat15` sums to `0` within every single game.

Rows missing `golddiffat15` (mostly `partial` games from leagues that don't publish minute-by-minute stats) were kept for the missingness analysis below and excluded only when an analysis required 15-minute stats.

| league   | side   | result   |   golddiffat15 | gold_bucket    |   gamelength_min |
|:---------|:-------|:---------|---------------:|:---------------|-----------------:|
| LIT      | Blue   | False    |           1107 | up 0.5k-1.5k   |             29.3 |
| LIT      | Red    | True     |          -1107 | down 0.5k-1.5k |             29.3 |
| LIT      | Blue   | True     |          -1260 | down 0.5k-1.5k |             37.4 |
| LIT      | Red    | False    |           1260 | up 0.5k-1.5k   |             37.4 |
| LIT      | Blue   | False    |           -223 | even (±500)    |             30.5 |

### Univariate Analysis

In League of Legends, teams earn gold by defeating enemies and map objectives, then spend it on stronger equipment. A team's gold difference at 15:00 measures how far ahead or behind they are in resources at the end of the early game.

<iframe
  src="assets/gold-diff-hist.html"
  width="650"
  height="450"
  frameborder="0"
></iframe>

The distribution is bell-shaped, roughly normal and perfectly symmetric around 0, as every team's lead is its opponent's shortage. Most pro games stay relatively close early on—the middle 50% of teams sit between −1,900 and +1,900 gold at minute 15—while extreme tails past ±10,000 gold represent completely one-sided blowouts.

<iframe
  src="assets/game-length-hist.html"
  width="650"
  height="450"
  frameborder="0"
></iframe>

To put minute 15 in context, pro matches last about 31 minutes on average (using one row per game to avoid double-counting), and very few end before minute 20. That means 15:00 is roughly the halfway point—early enough that the game is still very much in progress.

### Bivariate Analysis

<iframe
  src="assets/winrate-by-gold-lead.html"
  width="650"
  height="450"
  frameborder="0"
></iframe>

Win rate climbs steadily with the size of the lead: about 50% when even at 15:00, 64% when up 0.5k–1.5k, and 92% when up 3k+.

<iframe
  src="assets/winrate-by-side.html"
  width="650"
  height="450"
  frameborder="0"
></iframe>
In every range except `"even"`, the Blue-side line sits 2–5 percentage points above the Red-side line. This suggests Blue-side teams may convert early leads slightly more reliably—a pattern I test formally in the Hypothesis Testing section.

### Interesting Aggregates

To check whether early leads matter more in certain regions, I compared win rates by gold bucket across the six major professional leagues (LCK in Korea, LPL in China, LEC in Europe, LCS in North America, LCP in Asia-Pacific, and CBLOL in Brazil):

| gold_bucket    |   CBLOL |   LCK |   LCP |   LCS |   LEC |   LPL |
|:---------------|--------:|------:|------:|------:|------:|------:|
| down 3k+       |   0.077 | 0.099 | 0.085 | 0.1   | 0.106 | 0.108 |
| down 1.5k-3k   |   0.239 | 0.266 | 0.284 | 0.2   | 0.313 | 0.186 |
| down 0.5k-1.5k |   0.356 | 0.344 | 0.398 | 0.359 | 0.38  | 0.362 |
| even (±500)    |   0.5   | 0.5   | 0.5   | 0.5   | 0.5   | 0.5   |
| up 0.5k-1.5k   |   0.644 | 0.658 | 0.607 | 0.641 | 0.62  | 0.638 |
| up 1.5k-3k     |   0.761 | 0.728 | 0.712 | 0.8   | 0.687 | 0.814 |
| up 3k+         |   0.923 | 0.91  | 0.915 | 0.9   | 0.894 | 0.892 |

At the extremes, a 15-minute lead is worth almost the same everywhere: every major league climbs from an 8–11% win rate when down 3k+ to 89–92% when up 3k+. Interestingly, mid-sized leads (`up 1.5k–3k`) show more regional variation—LPL teams convert them 81.4% of the time compared to 68.7% in the LEC—suggesting regional playstyles may affect how cleanly teams close out moderate leads, even though massive leads are decisive worldwide.

<p align="center">
  <img src="assets/images (1).jpg" alt="BLG winning world series 2026" width="700">
  <br>
  <em>BLG, a representee of LPL, winning World Series 2026 .</em>
</p>

## Assessment of Missingness

### NMAR Analysis

I believe the `teamid` column is Not Missing at Random (NMAR). In Oracle's Elixir's database, `teamid` is assigned to formally tracked esports organizations. About 2.8% of team rows are missing a `teamid`, and inspecting their team names reveals they are overwhelmingly amateur, academy, high school, or temporary rosters.

To turn this missingness into Missing at Random (MAR), I would collect an external team registry recording each team's organization status (franchised/registered vs. amateur/ad-hoc), competitive tier, and founding date. Once conditioned on that registry, the missing IDs would be explained by observed team attributes rather than the missing value itself.

### Missingness Dependency

Next, I examined the missingness of `golddiffat15`. It is missing in 174 games (1.7% of all matches). Because both teams in a match are always missing 15-minute stats together (there are 0 games where only one side is missing), I ran all missingness tests on one row per game (the Blue-side row) so that mirrored rows are not treated as independent observations.

For each categorical column tested (`league` and `playoffs`), I ran a permutation test with 1,000 repetitions at a 0.05 significance level:

- **Null hypothesis:** The distribution of the column is the same for games with `golddiffat15` and games missing `golddiffat15`.
- **Alternative hypothesis:** The distribution of the column differs depending on whether `golddiffat15` is missing.
- **Test statistic:** Total Variation Distance (TVD), which measures the overall gap between two categorical distributions (0 means identical; 1 means no overlap).

#### 1. Does missingness depend on `league`? (Yes — MAR)

The observed TVD between the league distributions of games with and without `golddiffat15` is 0.935, with a p-value < 0.001 (0.0000 across 1,000 permutations), so I reject the null hypothesis.

| League | % of games *with* `golddiffat15` | % of games *missing* `golddiffat15` |
|---|---:|---:|
| LPL | 5.5 | 75.9 |
| DCGI | 0.4 | 18.4 |
| WLRQ | 0.0 | 3.4 |
| LEC | 3.9 | 0.6 |
| All other leagues | 90.2 | 1.7 |

<iframe
  src="assets/missingness-league.html"
  width="650"
  height="450"
  frameborder="0"
></iframe>

Almost all missing values come from LPL (China's top professional league) and a couple of smaller tournaments (DCGI, WLRQ) whose matches are flagged as `partial` because those broadcasts do not publish minute-by-minute stat feeds for every match. Thus, `golddiffat15` is MAR given `league`.

#### 2. Does missingness depend on `playoffs`? (No)

The observed TVD is 0.020 with a p-value of 0.57 (0.5680), so I fail to reject the null hypothesis. Playoff matches make up 21.0% of games with `golddiffat15` and 23.0% of games without it—a small gap consistent with random chance.

**Takeaway:** Dropping the 174 games without 15-minute stats removes only 1.7% of the dataset (mostly from LPL and two minor tournaments) and does not bias comparisons between playoff and regular-season matches.

## Hypothesis Testing

In the EDA above, Blue-side teams appeared to convert 15-minute gold leads into wins slightly more often than Red-side teams. To test whether this gap is larger than random chance would produce, I ran a permutation test.

Because each game has two mirrored team rows, I restricted the test to **teams that were ahead in gold at 15:00** (`golddiffat15 > 0`). Each match contributes at most one leading team, ensuring every row represents an independent game (5,160 Blue-side leads and 4,608 Red-side leads).

- **Null hypothesis:** Among teams leading in gold at 15 minutes, Blue-side and Red-side teams win at the same rate. Any observed difference is due to random chance.
- **Alternative hypothesis:** Among teams leading in gold at 15 minutes, Blue-side teams win at a higher rate than Red-side teams.
- **Test statistic:** Win rate of leading Blue-side teams minus win rate of leading Red-side teams. Because the alternative is one-sided, a signed difference is the right choice (large positive values favor the alternative).
- **Significance level:** 0.05, using 5,000 permutations that randomly shuffle the `Blue`/`Red` side labels among leading teams.

### Results

Leading Blue-side teams won **76.7%** of the time, compared to **72.0%** for leading Red-side teams—an observed difference of **0.0464** (4.64 percentage points, computed from unrounded values). Across all 5,000 simulated shuffles, not a single permutation produced a difference that large, giving p < 0.0002 (`p = 0.0` empirically). Because `p < 0.05`, I **reject the null hypothesis**.

<iframe
  src="assets/blue-red-permutation.html"
  width="650"
  height="450"
  frameborder="0"
></iframe>

The data are consistent with Blue-side teams converting early leads into wins more reliably than Red-side teams. However, because this is an observational comparison (teams aren't randomly assigned to sides in a controlled experiment—in many pro leagues, higher-seeded teams get to *choose* their side), this test cannot prove that map side itself causes the higher win rate.

<p align="center">
  <img src="assets/1jgz3oz5yibd1.jpeg" alt="Faker " width="700">
  <br>
  <em>Faker, one of the best player in LOL (GOAT) .</em>
</p>

### Follow Up: Checking for a Confounder (Simpson's Paradox)

One alternative explanation is lead size: what if leading Blue-side teams win more often simply because they build larger leads by minute 15? Checking the averages confirms that this is partially true—leading Blue teams are up by +2,569 gold on average, compared to +2,257 gold for leading Red teams.

In statistics, Simpson's paradox warns that an overall trend between two variables can shrink—or even reverse—once you account for a confounding variable like lead size. To compare like with like, I broke down Blue vs. Red win rates *within* each lead-size bucket (among teams with `golddiffat15 > 0`):

| Lead size at 15:00 | Blue win rate | Red win rate |
|:---|---:|---:|
| Slight lead (`0–500` gold) | 52% | 53% |
| Small lead (`0.5k–1.5k` gold) | 66% | 62% |
| Medium lead (`1.5k–3k` gold) | 78% | 75% |
| Large lead (`3k+` gold) | 94% | 91% |

Controlling for lead size shrinks the overall gap, and the Blue-side advantage disappears when the lead is tiny (0–500 gold). Still, Blue-side teams convert better in 3 of the 4 ranges by roughly 3–4 percentage points, meaning the Blue-side edge is real even when comparing leads of the same size.
## Framing a Prediction Problem

**Can we predict the winner of a pro match using only what we know at minute 15?**

- **Problem type**: Binary classification. The target variable is `result` (`True` for a win, `False` for a loss), which directly extends the project's central question into a predictive test.
- **Evaluation metric**: Accuracy. Because every match has exactly one winner and one loser, the two classes are perfectly balanced (50% wins, 50% losses), and predicting a false win is no more costly than predicting a false loss. Metrics like precision or F1 are more useful when one class is rare or one type of error carries a heavier penalty.
- **Information available at prediction time**: Only pre-game information (`side` and the five champions each team drafted) and the state of the match at 15:00 (`golddiffat15`, `xpdiffat15`, `csdiffat15`, `killsat15`, `deathsat15`). Full-game statistics—such as total kills, towers destroyed, late-game objectives, and match length—are excluded to prevent data leakage, since they are only known after minute 15.
- **Train/test split (by game)**: After dropping the 174 partial games missing 15-minute stats, 9,769 games (19,538 team rows) remain. Because the two rows of a game mirror each other, splitting randomly by row would let the model see one team in training and its opponent in testing. Instead, I split by unique `gameid`, sending 80% of games (15,632 rows) to training and 20% (3,906 rows) to testing, with zero games shared between the two sets.

## Baseline Model

The baseline is a logistic regression model inside a single `sklearn` `Pipeline` using two features:

- `golddiffat15` (1 quantitative feature), passed through unchanged.
- `side` (1 nominal feature), one-hot encoded with `drop='first'` into a single `side_Red` indicator.

With 1 quantitative, 0 ordinal, and 1 nominal feature, the baseline reaches **74.4% accuracy on the test set** (74.5% on the training set, confirming it is not overfitting).

While 74.4% is far better than a 50% coin flip, I do not consider it a strong model yet. A simple rule-of-thumb—*"whichever team is ahead in gold at 15:00 wins"*—scores 75.0% on the exact same test set. The baseline essentially learns "more gold means higher win probability" plus a small penalty for playing on Red side (`coef = -0.139`), which shifts the decision boundary slightly off zero and costs a bit of accuracy on near-even games. It knows nothing about *how* a team built its lead or which characters are in the match.

## Final Model

To give the model a fuller picture of the game at 15:00 without leaking future information, I engineered and added three groups of features:

1. Kill difference at 15 (`killdiffat15 = killsat15 − deathsat15`): A gold lead can come from quietly farming minions or from winning fights. Leading in kills means a team is winning direct combat and forcing enemy players off the map while they wait to respawn—an advantage gold alone doesn't fully capture.
2. Experience and creep-score differences (`xpdiffat15`, `csdiffat15`): Experience determines character levels (stronger abilities and base stats), and creep score tracks minion kills. Both help distinguish a durable resource lead from a temporary gold spike.
3. Champion drafts (`picks` and `opp_picks`): Before a match begins, each team drafts five characters. Some champions are designed to dominate the early game and fall off later, while others start weak and grow much stronger late in the match—meaning a +2,000 gold lead is worth much more to some team compositions than others. Using `CountVectorizer` with a custom `;` tokenizer (to preserve spaces and apostrophes in names like "Miss Fortune" and "K'Sante"), I encoded the team's own five picks and the opponent's five picks as separate sets of binary indicator columns so the model knows which side drafted each champion.

All preprocessing lives inside a single `ColumnTransformer`: the four numeric features are standardized with `StandardScaler`, `side` is one-hot encoded, and `picks` and `opp_picks` are vectorized separately. Standardizing the numeric features is essential for regularized logistic regression: because the regularization penalty shrinks all coefficients equally, features measured in thousands of gold and features measured in single kills need to be on the same scale.

### Model Selection and Tuning

I compared two model families using `GridSearchCV` with 5-fold `GroupKFold` grouped by `gameid` (so both rows of a game always stay in the same fold):

- **Logistic Regression**: Tuned the inverse regularization strength `C` over `{0.01, 0.03, 0.1, 0.3, 1, 3}`. With hundreds of champion columns, weak regularization (large `C`) risks overfitting to rarely played champions. Best cross-validated accuracy: 76.1% at **`C = 0.1`**.
- **Random Forest (100 trees)**: Tuned `max_depth` over `{6, 12, None}` to test whether non-linear interactions (such as gold leads behaving differently for specific drafts) improved predictions. Best cross-validated accuracy: 75.6% at `max_depth = 12`.

Because Logistic Regression (`C = 0.1`) achieved the higher cross-validated accuracy—likely because the core relationship between resource leads and log-odds of winning is close to linear—I selected it as the final model.

### Test Set Performance

Evaluated once on the held-out test set, the final model reaches 75.8% accuracy (up from 74.4% for the baseline, an improvement of +1.4 percentage points). Its training accuracy (76.9%) stays close to its test accuracy, confirming that regularization prevents overfitting to the champion features.

<iframe
  src="assets/final-confusion-matrix.html"
  width="650"
  height="450"
  frameborder="0"
></iframe>

The confusion matrix is nearly perfectly symmetric—1,479 true losses and 1,480 true wins predicted correctly, versus 474 false wins and 473 false losses—reflecting the balanced 50/50 nature of the dataset and showing no bias toward predicting wins or losses.

The modest 1.4-point gain over the baseline is a meaningful finding in itself: even when a model knows the full 15-minute resource state and all ten drafted champions, roughly 1 in 4 pro matches remains unpredictable. An early lead is a huge advantage, but the game is not decided by minute 15.

## Fairness Analysis

Does the final model predict outcomes equally well across different tiers of competition—specifically, in the six major leagues (LCK, LPL, LEC, LCS, LCP, CBLOL—the top-tier professional leagues worldwide) versus all other leagues (regional and lower-tier circuits)?

There is a plausible reason to expect a difference: top-tier leagues feature more evenly matched, experienced rosters, while regional leagues often have wider skill gaps between teams. Because the direction of any gap isn't obvious beforehand, I ran a two-sided permutation test:

- **Group X:** Test-set games from the six major leagues (441 games, or 882 team rows).
- **Group Y:** Test-set games from all other leagues (1,512 games, or 3,024 team rows).
- **Evaluation metric:** Accuracy (the same metric used to select the model; both groups are perfectly balanced at 50% wins and 50% losses).
- **Null hypothesis:** The model is fair. Its accuracy on major-league games and other-league games is roughly the same, and any observed difference is due to random chance.
- **Alternative hypothesis:** The model is unfair. Its accuracy differs between major-league games and other-league games.
- **Test statistic:** Absolute difference in accuracy between the two groups.
- **Significance level:** 0.05, using 5,000 permutations. Because both teams in a match belong to the same league, the permutation test shuffles the `Major`/`Other` labels **across games** rather than individual rows.

### Results

On the test set, the final model achieved 73.5% accuracy on major-league games and 76.4% accuracy on other-league games—an observed gap of 0.0295 (about 3.0 percentage points, computed from unrounded values). Across 5,000 permutations, 20.7% of random shuffles produced a gap at least that large (p-value = 0.21).

<iframe
  src="assets/fairness-permutation.html"
  width="650"
  height="450"
  frameborder="0"
></iframe>

Because `p = 0.21 > 0.05`, I **fail to reject the null hypothesis**: there is no statistically significant evidence that the model performs differently for major leagues versus other leagues. With only 441 major-league games in the test set, a ~3-point gap can easily occur by chance. Even if a small real difference exists, its direction makes intuitive sense: in top-tier leagues, teams are more evenly matched and better at defending or coming back from early deficits, making the game state at minute 15 slightly less decisive.
