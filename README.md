# ⚽ World Cup Poisson Model & Tournament Simulation

This project builds a **Poisson-based model** to predict FIFA World Cup match outcomes, estimate team strength, and simulate entire tournaments using historical results.

It includes:

- Web scraping of historical World Cup match data
- Data cleaning and standardized team name handling
- Poisson model for goals scored & conceded
- Expected points and power rankings
- Group-stage & knockout-style tournament simulation (Monte Carlo)

---

## 🧱 Project Structure

```bash
worldcup-poisson-model/
│
├── src/
│   └── scrape_worldcup_data.py        # Scrapes match data from Wikipedia into raw CSVs
│
├── notebooks/
│   ├── 01_data_preprocessing_and_team_strength.ipynb
│   └── 02_poisson_model_and_simulation.ipynb
│
├── data/
│   ├── raw/
│   │   ├── fifa_worldcup_historical_data.csv   # All historical WC matches (scraped)
│   │   └── fifa-worldcup_fixture.csv           # Fixture data (e.g., upcoming tournament)
│   │
│   └── processed/
│       ├── clean_fifa_worldcup_matches.csv     # Cleaned historical results
│       └── clean_fifa_worldcup_fixture.csv     # Cleaned fixtures with standardized teams
│
├── .gitignore
├── README.md
└── requirements.txt

📊 Data Pipeline
1. Scraping (src/scrape_worldcup_data.py)

The scraping script:

Defines a list of World Cup years (e.g., 1930–2022)

Fetches each tournament page from Wikipedia

Extracts each match from HTML elements tagged as footballbox

Saves:

fifa_worldcup_historical_data.csv — consolidated historical match results

fifa-worldcup_fixture.csv — fixture data for a target year (e.g., 2026)

This builds the raw dataset the rest of the pipeline uses.

2. Preprocessing & Team Strength

Notebook: 01_data_preprocessing_and_team_strength.ipynb

This notebook:

Loads raw data from data/raw/

Cleans & standardizes team names (e.g., mapping aliases / historical names)

Builds a table of team strengths based on:

goals scored

goals conceded

possibly home/away adjustments

Produces cleaned datasets:

clean_fifa_worldcup_matches.csv

clean_fifa_worldcup_fixture.csv

The output is a consistent, modern set of teams ready for modeling.

3. Poisson Model, Ranking & Simulation

Notebook: 02_poisson_model_and_simulation.ipynb

This notebook uses the cleaned data and team strength metrics to:

Model Scoring with Poisson

For a given matchup (Team A vs Team B), estimate:

λ_A: expected goals for Team A

λ_B: expected goals for Team B

Use the Poisson distribution to compute probabilities of:

home win / away win / draw

expected points for each team

Expected Points Table & Power Ranking

Compute expected points each team would earn against others

Build a power ranking table:

Team

Expected points

Derived ranking order

All-vs-All League Table

Simulate/compute results for a league where every team plays every other

Produce a standings table with:

matches played, wins, draws, losses

goals for/against

points

Group and Knockout Simulation (Monte Carlo)

Form groups (e.g., 8 groups of 4 for a 32-team World Cup format)

Simulate:

group stage

knockout rounds: round of 16, quarters, semis, final

Repeat the entire tournament many times (e.g., 5000 runs)

Estimate title odds and typical performance for each team

Get started
1. Clone the repository
git clone https://github.com/<your-username>/worldcup-poisson-model.git
cd worldcup-poisson-model

2. Create & activate a virtual environment
python -m venv .venv
source .venv/bin/activate   # macOS/Linux
# or
.venv\Scripts\activate      # Windows

3. Install dependencies
pip install -r requirements.txt

4. Re-scrape data

If you want to regenerate the raw CSV files:

python src/scrape_worldcup_data.py


This will recreate:

data/raw/fifa_worldcup_historical_data.csv

data/raw/fifa-worldcup_fixture.csv

5. Run the notebooks

Start Jupyter or VS Code and open the notebooks under notebooks/:

Run 01_data_preprocessing_and_team_strength.ipynb first

Then run 02_poisson_model_and_simulation.ipynb