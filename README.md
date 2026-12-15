# Além da Tabela — Brazilian Série A Player Rating System

**A statistical player-rating model for Brazil's Série A, and the pipeline that turns it into weekly content.**

After every round, the system rates each player who took the field, ranks them by position, and generates publish-ready carousels and Reels for the Instagram page [@alemdatabela_](https://www.instagram.com/alemdatabela_/). The rating answers one question: *how much did this player's actions change his team's chances of getting a result?*

Built by [Lucas Chagas](https://www.linkedin.com/in/lucas-chagas-analytics/) (Statistics, University of Illinois Chicago).

---

## What it does

- **Collects** Série A, Copa do Brasil, Libertadores and Sul-Americana data from API-Football (2020–2026), with a request cache and automatic re-downloads while the API is still revising recent matches.
- **Identifies each player's real role** (10 positions, including left/right) from lineup grids, formation structure and a rolling statistical profile.
- **Values on-ball actions** with regression models trained on expected goals (xG), validated on a held-out season.
- **Credits decisive events** (goals, assists, cards, penalties, own goals) by how much they moved the team's expected points, using an in-game win-probability model.
- **Produces a 0–100 grade per player per match**, plus round, month and season rankings, "team of the round" selections and FIFA-style season overalls.
- **Checks its own numbers** against official standings and a second data source before anything is published.
- **Renders content** automatically: carousels (HTML → PNG with Playwright), vertical videos and captions, triggered by plain-language requests such as `ranking dos pontas rodada 38`.

## How the rating works

```mermaid
flowchart LR
    A[API-Football<br/>matches, lineups,<br/>events, player stats] --> B[Data cleaning<br/>& audits]
    B --> C[Position model<br/>grid + GMM +<br/>logistic classifier]
    B --> D[Team strength<br/>Elo rating]
    D --> E[Action values<br/>regression on xG]
    D --> F[Win-probability<br/>model]
    C --> G[Performance index<br/>per 90 min, by position]
    E --> G
    F --> H[Influence<br/>expected points added]
    G --> I[Match grade 0–100]
    H --> I
    I --> J[Rankings, selections,<br/>season overalls]
    J --> K[Carousels, Reels,<br/>captions]
```

| Stage | Method | How it is checked |
|---|---|---|
| Team strength | Elo rating across league and cup competitions; K-factor, home advantage, starting rating for newly appearing (e.g. promoted) teams and between-season regression chosen by grid search | Log loss on a held-out season (2025) |
| Player position | Lineup-grid parsing, formation templates, Gaussian mixture models for central and wide roles, logistic regression classifier with a 0.70 confidence threshold | Held-out accuracy; known-team sanity tests; manual overrides |
| Action values | Attack: OLS of team xG on action differentials with game-state controls. Defense: OLS of opponent xG with team-season fixed effects | Trained 2023–2024, tested 2025; 300 bootstrap resamples by match |
| Influence | Logistic win/draw/loss model on score margin × time, Elo difference and players on the pitch → expected points before and after each event | Log loss by minute and a calibration table on 2025 |
| Final grade | Performance index + capped influence multiplier; defenders scored on individual defense, team defense and ball progression; goalkeepers on goals prevented | Minimum-minutes rule chosen by grade stability |

Full details: [docs/methodology.md](docs/methodology.md).

## Content built on the model

- **Round rankings** for 10 positions and a 4-3-3 team of the round, month and season.
- **Jogômetro**: a 0–100 "was this match worth watching" score built from swings in win probability, lead changes, xG, late drama and surprises, each component ranked against every match since 2023.
- **Most anticipated matches**: team quality, balance, expected goals and stakes, with the rest of the season simulated 10,000 times to measure how much each result changes title, Libertadores and relegation odds.
- **Season reports** for all 20 clubs and themed analyses (finishing vs. xG, discipline, the impact of the foreign-player limit).

## Data quality

Before any post is generated, the pipeline compares its database with the official table (points, wins, goals for and against for all 20 clubs), confirms 380 matches and 38 per team, reconciles goal events with final scores and player goals with team goals, and reports xG coverage. A failed check blocks publication. Separate audits cross-check player statistics against SofaScore and against the match event log.

## Repository structure

```
serie-a-player-ratings/
├── notebooks/
│   └── alem_da_tabela.ipynb   # full pipeline (Google Colab), code comments in Portuguese
├── docs/
│   └── methodology.md         # how each model works and is validated
├── data/
│   └── README.md              # what local data the notebook expects (not versioned)
├── requirements.txt
└── LICENSE
```

## Running it

1. Open `notebooks/alem_da_tabela.ipynb` in Google Colab.
2. Add an [API-Football](https://www.api-football.com/) key to **Colab Secrets** as `API_FOOTBALL_KEY`. The key is never written in the code.
3. The notebook mounts Google Drive and creates `Sistema_Rankings_Brasileirao/{api,dados,saidas}` for the cache, local data and outputs.
4. In the control panel (cell 0), switch on only the outputs you want, then **Run all**. With everything off, a run only updates the data and runs the quality checks.
5. For one-off outputs, write a request in block 8.2, for example `tudo da rodada 38` or `relatório da temporada`.

Playwright needs a browser for rendering: `pip install playwright && playwright install chromium`.

## Data and licensing

Code is released under the MIT License. **No match data is included.** API-Football and SofaScore data belong to their providers: download it with your own API access, or provide it locally as described in [data/README.md](data/README.md). Club crests and player photos are fetched at render time and are not redistributed.

## Roadmap

- Split the notebook into a tested Python package (`collect`, `positions`, `ratings`, `content`).
- English translation of code comments and documentation.
- Interactive Streamlit dashboard for scouts: filter by position, age and minutes, compare players, find similar profiles.
- Port the model to MLS.

## Author

**Lucas Chagas**, Statistics at the University of Illinois Chicago (minor in Sports Management, May 2027).
[LinkedIn](https://www.linkedin.com/in/lucas-chagas-analytics/) · [Instagram](https://www.instagram.com/alemdatabela_/)
