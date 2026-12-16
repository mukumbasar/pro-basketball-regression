# Pro-Basketball Regression: Does the Three-Point Revolution Still Reign Supreme?

A linear regression assessment modelling game point differential from team and opponent three-point attempts and shooting percentages, following an exploratory data analysis of the three-point landscape in the 2025–2026 NBA season.

**[View the Jupyter Notebook here: (`pro_basketball_regression.ipynb`)](./pro_basketball_regression.ipynb)**

## Datasets & Tech Stack
* **Data:** Two datasets (`data/2025-26-team-game-results.csv` & `data/2025-26-player-season-totals.csv`) which are sourced from [BoxScore Lab](https://boxscorelab.com/downloads/) (official NBA Stats data that is licensed under CC BY 4.0)
* **Tools:** Python; pandas, numpy, scikit-learn, matplotlib, seaborn

## Feel free to run it yourself and iterate on it:
```bash
git clone [https://github.com/mukumbasar/pro-basketball-regression](https://github.com/mukumbasar/pro-basketball-regression)
cd pro-basketball-regression
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
