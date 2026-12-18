<div align="center">

# IPL Data Detective Challenge

**2008–2024 · From raw deliveries to meaningful cricket insights**

![Python](https://img.shields.io/badge/Python-Data%20Analysis-3776AB?style=flat-square&logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-Data%20Manipulation-150458?style=flat-square&logo=pandas&logoColor=white) ![Databricks](https://img.shields.io/badge/Databricks-Notebook-FF3621?style=flat-square&logo=databricks&logoColor=white)

**Tanmay Navhade** · PGCP-BDA · C-DAC Mumbai

[Notebook](notebooks/IPL_Analysis.ipynb) · [HTML report](reports/IPL_Analytics_Report.html) · [PDF report](reports/IPL_Analytics_Report.pdf)

</div>

## Overview

The Data Detective Challenge is a hands-on analytical exercise using historical IPL match and ball-by-ball data from 2008 to 2024. The objective is to turn raw CSV records into defensible findings using simple Python and Pandas methods, with Databricks as the notebook environment.

| Match records | Delivery records | Toss-win conversion | Analyses |
|:---:|:---:|:---:|:---:|
| **1,095** | **260,920** | **50.83%** | **6** |

### Dataset & workflow

| File | Rows × columns | Grain | Key columns |
|---|---:|---|---|
| `matches.csv` | 1,095 × 20 | Match | `id`, `winner`, `toss_winner`, `toss_decision`, `match_type`, `venue` |
| `deliveries.csv` | 260,920 × 17 | Recorded delivery | `match_id`, `batter`, `bowler`, `batsman_runs`, `is_wicket`, `dismissal_kind` |

`matches.id` is related to `deliveries.match_id` (one match to many delivery rows).

```mermaid
flowchart LR
    A[CSV files] --> B[Databricks Volume]
    B --> C[Pandas DataFrames]
    C --> D[Inspect and clean]
    D --> E[Filter and aggregate]
    E --> F[Charts and insights]
```

Databricks provides a common workspace for Python, SQL and PySpark. The data is small enough for Pandas, so distributed processing is not required. **Pandas is implemented**; SQL and PySpark are planned alternative implementations. NumPy was imported, but the saved calculations use Pandas.

## Analysis & results

The graphics below show actual saved notebook results. They include lightweight SVG animation where supported, with static labels and bars as a fallback; they are not connected to live IPL data.

### 01 · Which five teams have won the most matches overall?

**Mumbai Indians lead the win tally.** A six-win lead over Chennai Super Kings separates the two highest-ranked recorded team names.

<img src="assets/teams.svg" alt="Which five teams have won the most matches overall?" width="100%" />

**Approach.** Select the winner column from the match-level data. Each recorded winner represents a match victory. Pandas value_counts() counts and sorts team labels by frequency, then head() returns the first five; reset_index() makes a two-column result.

| Team | Wins |
|---|---:|
| Mumbai Indians | 144 |
| Chennai Super Kings | 138 |
| Kolkata Knight Riders | 131 |
| Royal Challengers Bangalore | 116 |
| Rajasthan Royals | 112 |

<details>
<summary>View notebook code</summary>

```python
winner =matches['winner']
most_won=winner.value_counts().reset_index(name="Total_counts").head()
print(most_won)
```

</details>

> **Note:** Counts use team names exactly as recorded. Renamed franchises are not consolidated, so this is a ranking of recorded labels rather than normalized franchise histories.

### 02 · What percentage of toss winners also won the match?

**The toss alone is almost a coin flip.** 554 of 1,090 eligible matches had the same toss winner and match winner; only 18 more than the opposite outcome.

<img src="assets/toss.svg" alt="What percentage of toss winners also won the match?" width="100%" />

**Approach.** Select toss_winner and winner together, check missing values, then remove incomplete rows. Compare the two columns to create a Boolean Series. True acts as 1 and False as 0, so its mean multiplied by 100 gives the percentage.

| Outcome | Count |
|---|---:|
| Toss winner won | 554 |
| Toss winner did not win | 536 |
| Eligible matches | 1,090 |
| Conversion rate | 50.83% |

<details>
<summary>View notebook code</summary>

```python
toss_wins = matches[["toss_winner","winner"]]
miss_count = toss_wins.isna().sum()
toss_wins = toss_wins.dropna()

miss_count

result = toss_wins.toss_winner == toss_wins.winner
print(result)

prct = result.mean()*100
prct
```

</details>

> **Note:** Five records with missing match winners were excluded; no toss winners were missing. The 50.83% is calculated on 1,090 eligible matches and does not establish causation.

### 03 · Who are the top three wicket-takers in the dataset?

**Yuzvendra Chahal tops the wicket list.** Chahal leads Piyush Chawla by 13 bowler-credited wickets in the supplied records.

<img src="assets/bowling.svg" alt="Who are the top three wicket-takers in the dataset?" width="100%" />

**Approach.** Inspect dismissal_kind and keep records with is_wicket = 1 and one of the six bowler-credited dismissal types. This prevents run-outs and other non-bowler dismissals from inflating the rankings. Count rows by bowler and take the top three.

| Bowler | Wickets |
|---|---:|
| YS Chahal | 205 |
| PP Chawla | 192 |
| DJ Bravo | 183 |

<details>
<summary>View notebook code</summary>

```python
top = delivery[["bowler","is_wicket","dismissal_kind"]]
unq = pd.unique(top["dismissal_kind"])
unq

dismissal_types = [
    "bowled",
    "caught",
    "lbw",
    "stumped",
    "caught and bowled",
    "hit wicket"
]

valid_wickets = top[
    (top["is_wicket"] == 1) &
    (top["dismissal_kind"].isin(dismissal_types))
]

top_bowlers = (
    valid_wickets["bowler"]
    .value_counts()
    .head(3)
    .reset_index(name="total_wickets")
)

print(top_bowlers)
```

</details>

> **Note:** The filter permits bowled, caught, lbw, stumped, caught and bowled, and hit wicket. Run out, retired hurt, retired out and obstructing the field are excluded.

### 04 · Which three batters scored the most runs in IPL finals?

**Suresh Raina leads scoring in finals.** Raina finishes 13 runs ahead of Shane Watson; Rohit Sharma is third with 183 recorded runs.

<img src="assets/finals.svg" alt="Which three batters scored the most runs in IPL finals?" width="100%" />

**Approach.** Filter matches to match_type = Final, collect their IDs, then use isin() to select deliveries with matching match_id values. Group by batter, sum batsman_runs, sort descending and take three. The key relationship connects the two datasets without an explicit merge.

| Batter | Runs |
|---|---:|
| SK Raina | 249 |
| SR Watson | 236 |
| RG Sharma | 183 |

<details>
<summary>View notebook code</summary>

```python
finals = matches[matches["match_type"] == "Final"]

final_ids = finals["id"]

final_deliveries = delivery[delivery["match_id"].isin(final_ids)]

runs = final_deliveries.groupby("batter")["batsman_runs"].sum()

top_batters = runs.sort_values(ascending=False).head(3)

print(top_batters)
```

</details>

> **Note:** Only matches labeled Final are included, not other playoff rounds. batsman_runs is used instead of total_runs so extras are excluded.

### 05 · Does choosing to field after winning the toss have a higher observed win rate than choosing to bat?

**Choosing to field shows a higher win rate.** Toss winners who chose to field won 53.86% of eligible matches, compared with 45.38% when they chose to bat.

<img src="assets/decision.svg" alt="Does choosing to field after winning the toss have a higher observed win rate than choosing to bat?" width="100%" />

**Approach.** Keep toss_winner, winner and toss_decision; remove missing records and create a won_match Boolean column. Group by toss_decision and calculate the mean of won_match for each group, multiplied by 100.

| Toss decision | Win rate |
|---|---:|
| Field first | 53.86% |
| Bat first | 45.38% |

<details>
<summary>View notebook code</summary>

```python
data = matches[["toss_winner", "winner", "toss_decision"]]

data = data.dropna().copy()

data["won_match"] = data["toss_winner"] == data["winner"]

insight = data.groupby("toss_decision")["won_match"].mean() * 100

print(insight.round(2))

insight.plot(kind="bar", title="Win Percentage by Toss Decision")
```

</details>

> **Note:** Difference is 8.48 percentage points using the displayed rounded rates. This is descriptive, not evidence that fielding first causes victory; teams, venues, seasons and conditions may confound the comparison.

### 06 · Which venues hosted the most IPL matches?

**Eden Gardens is the busiest recorded venue.** Eden Gardens hosts four more matches than Wankhede Stadium in the recorded venue labels.

<img src="assets/venues.svg" alt="Which venues hosted the most IPL matches?" width="100%" />

**Approach.** Use the venue column from matches, count occurrences with value_counts(), and take the top five. The notebook then uses a simple Pandas bar chart to visualize the frequencies.

| Recorded venue | Matches |
|---|---:|
| Eden Gardens | 77 |
| Wankhede Stadium | 73 |
| M Chinnaswamy Stadium | 65 |
| Feroz Shah Kotla | 60 |
| Rajiv Gandhi International Stadium, Uppal | 49 |

<details>
<summary>View notebook code</summary>

```python
venues = matches["venue"].value_counts().head(5)

print(venues)

venues.plot(kind="bar")
```

</details>

> **Note:** Venue strings are not standardized. Alternate spellings or renamed stadiums may split counts for the same physical location.

## Run the project

1. Obtain the challenge dataset (`matches.csv`, `deliveries.csv`) from the supplied IPL dataset archive. The archive is not redistributed in this repository pack.
2. Import `notebooks/IPL_Analysis.ipynb` into your Databricks workspace or open it in Jupyter.
3. Install Pandas and NumPy if running locally (`pip install pandas numpy matplotlib`).
4. Update the CSV paths to your local files or Databricks Volume. Run the notebook cells in order.
5. Open the HTML report in a browser for a self-contained version of the results, or refer to the PDF.

```text
.
├── README.md
├── assets/                  # Embedded animated SVG result charts
├── notebooks/
│   └── IPL_Analysis.ipynb    # Original notebook with saved outputs
└── reports/
    ├── IPL_Analytics_Report.html
    └── IPL_Analytics_Report.pdf
```

## Takeaways & next steps

- `value_counts()` answers frequency-based questions; `groupby()` and `sum()` answer numeric aggregation questions.
- Cleaning related columns together preserves match-level alignment.
- Domain rules matter: only bowler-credited dismissals should count as bowler wickets.
- Related datasets can answer cross-file questions through shared match IDs.
- The results use unnormalized team/venue labels and the supplied historic data only.
- Planned: replicate the analysis in SQL and PySpark and compare outputs against Pandas; normalize renamed teams and venues for franchise-level comparisons.

## Source and author

**Source:** User-provided Data Detective Challenge, Round 1; IPL data for 2008–2024; saved Databricks notebook and HTML export. Numeric results are drawn from the notebook outputs, not independently recomputed in this report.

**Tanmay Navhade** · Post Graduate Certificate Program in Big Data Analytics · C-DAC Mumbai
