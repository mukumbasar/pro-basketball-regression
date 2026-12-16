# Pro-Basketball Regression: Does the Three-Point Revolution Still Reign Supreme?

A linear regression assessment modelling game point differential from three-point attempts and shooting percentages of matchups, following an exploratory data analysis of the three-point landscape in the 2025–2026 NBA season.

**[View the Jupyter Notebook here: (`pro_basketball_regression.ipynb`)](./pro_basketball_regression.ipynb)**

## Datasets & Tech Stack
* **Data:** Two datasets (`2025-26-team-game-results` & `2025-26-player-season-totals`) which are sourced from [BoxScore Lab](https://boxscorelab.com/downloads/) (official NBA Stats data that is licensed under CC BY 4.0)
* **Tools:** Python; pandas, numpy, scikit-learn, matplotlib, seaborn

## Feel free to run it yourself and iterate on it:
```bash
git clone [https://github.com/mukumbasar/pro-basketball-regression](https://github.com/mukumbasar/pro-basketball-regression)
cd pro-basketball-regression
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
