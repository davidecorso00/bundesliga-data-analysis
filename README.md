# ⚽ Bundesliga Dataset — Historical Data Analysis

An exploratory data analysis of **46 years of Bundesliga matches** (1963–2009), featuring interactive visualizations built with Python, Pandas, and Plotly.

> 📚 Data Analysis — University Project (2024/2025)  
> Author: **Davide Corso**

---

## Dataset

The dataset contains **14,000+ matches** from the German football championship, with the following structure:

| Field | Description |
|-------|-------------|
| `HomeTeam` | Home team name |
| `AwayTeam` | Away team name |
| `HomeGoals` | Goals scored by home team |
| `AwayGoals` | Goals scored by away team |
| `Round` | Matchday number |
| `Year` | Season year |
| `Date` | Match date (ISO format) |

## Analyses

The notebook explores several dimensions of the data:

- **Average points by league position** — how many points does each rank typically earn?
- **Goals scored vs points correlation** — scatter plots showing the relationship between offensive output and standings
- **Goals conceded vs points correlation** — how defense impacts final position
- **Average goals per match by team** — top scorers across all seasons, split by home and away
- **Goals per match over time** — how scoring trends evolved from 1963 to 2009
- **Bundesliga winners by year** — animated bar chart race of title accumulation
- **Exact result heatmap** — most common scorelines across all matches

## Tech Stack

- **Python 3** — data processing
- **Pandas** — data manipulation and aggregation
- **Plotly Express** — interactive charts and visualizations
- **Matplotlib / Seaborn** — static plots (heatmap, scatter)
- **Jupyter Notebook** — analysis environment

## Getting Started

```bash
pip install pandas plotly matplotlib seaborn jupyter
jupyter notebook bundesliga.ipynb
```

## Project Structure

```
├── bundesliga.ipynb        # Main analysis notebook
├── docs/
│   └── presentation.pdf    # Project presentation slides
```

> **Note:** The dataset CSV is not included in this repo. It can be found on [Kaggle](https://www.kaggle.com/) by searching "Bundesliga dataset".

## License

All rights reserved. This project is shared for portfolio and educational purposes only.
