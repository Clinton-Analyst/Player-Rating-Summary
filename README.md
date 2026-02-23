# Soccer Player Performance Analytics

A beginner-friendly data science project that demonstrates core Python and pandas concepts through soccer player performance analysis. Built as a learning project covering functions, dataframes, data cleaning, and analytics workflows.



## Project Overview

This project simulates a post-match analytics pipeline for a soccer club. Given a squad's match statistics, the system calculates individual player ratings, assigns performance labels, and ranks the squad — much like a real football analytics department would after a game.



## What This Project Covers

- Writing and structuring Python functions with docstrings
- Applying functions across entire pandas DataFrames
- Data cleaning (handling missing values, dropping invalid rows)
- Sorting and formatting results for analysis
- Building reusable, modular code



## Project Structure

```
soccer-analytics/
│
├── match_analysis.py       # Core functions for rating and reporting
├── main.py                 # Main script that runs the full pipeline
├── data/
│   └── squad_data.csv      # Sample squad match dataset
└── README.md
```



##  How It Works

### 1. The Rating Formula

Each player receives a match rating calculated as follows:

| Event        | Impact  |
|--------------|---------|
| Base Rating  | +6.0    |
| Goal Scored  | +1.5    |
| Assist Made  | +0.8    |
| Yellow Card  | -0.5    |
| Maximum Cap  | 10.0    |

### 2. Performance Labels

| Rating Range | Label            |
|--------------|------------------|
| 9.0 – 10.0   | World Class      |
| 7.0 – 8.9    | Good Performance |
| 5.0 – 6.9    | Average          |
| Below 5.0    | Poor Performance |



##  Getting Started

### Prerequisites

Make sure you have Python and pandas installed:

```bash
pip install pandas
```

### Run the Project

```bash
python main.py
```

---

##  Core Functions

### `calculate_rating(goals, assists, yellow_cards, minutes_played)`
Calculates a player's match rating and performance label. Returns a tuple of `(rating, label)`. Designed to be applied across a DataFrame row by row.

### `match_report(player_name, goals, assists, yellow_cards, minutes_played)`
Prints a formatted match summary for a single player. Includes a guard clause that handles players who did not play.



##  Key Concepts Demonstrated

**Functions & Reusability** — Logic is written once and applied across the entire squad, avoiding repetitive code.

**Guard Clauses** — Players with zero minutes played are flagged as invalid data rather than causing errors.

**DataFrame Operations** — Using `.apply()`, `lambda`, and `.sort_values()` to process and present data cleanly.

**Separation of Concerns** — The `calculate_rating` function returns values for the DataFrame, while `match_report` handles printing for human-readable output. Both serve different purposes.



##  Lessons Learned

- Parameters in function definitions should never have quotes around them
- `return` vs `print` — functions that return values power DataFrames; functions that print serve human output
- `axis=1` in `.apply()` processes data row by row across columns

##  Built With

- Python 3/jupyter notebook
- Pandas



##  Author

Built as part of a personal data science learning journey — starting from project logic and methodology through to hands-on coding with real-world inspired datasets.


## 📄 License

This project is open source and available 