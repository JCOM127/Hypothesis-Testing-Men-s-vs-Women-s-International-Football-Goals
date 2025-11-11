# Hypothesis Testing: Men’s vs Women’s International Football Goals

## Problem Statement
You’re tasked with investigating whether women’s FIFA World Cup matches feature more goals than men’s FIFA World Cup matches since 2002. The analysis is scoped to official World Cup tournament games only, so qualifiers and friendlies are excluded to keep the samples comparable.

## Dataset Description
The analysis leverages two curated CSV files:

- `women_results.csv`: Every official women’s international match result, including the number of goals scored by both teams.
- `men_results.csv`: Every official men’s international match result from the same source.

Each record includes match metadata (dates, tournaments, countries) plus the match score, which allows calculating total goals per game.

## Methodology
1. Read the men’s and women’s match data using pandas and filter to FIFA World Cup games occurring on or after `2002-01-01`.
2. Create summary statistics for total goals per match in both datasets and visualize their distributions with histograms and density plots using matplotlib.
3. Formulate the hypotheses:
   - $H_0$: The average total goals scored in women’s matches equals the men’s average.
   - $H_A$: The women’s average is greater than the men’s.
4. Run the Mann-Whitney U test via `pingouin`/`scipy.stats` to compare distributions without assuming normality.
5. Highlight statistical significance using the 10% threshold and interpret the practical difference in scoring trends.

## Key Findings
- Women’s World Cup matches show a higher mean of total goals per match than the men’s, with Mann-Whitney U p-values below the 10% level.
- The distribution plots emphasize the consistently higher tail of the women’s scoring distribution.

## Technologies Used
- Python 3.9+
- pandas
- matplotlib
- pingouin
- scipy

## How to Run
1. Create and activate a Python virtual environment.
2. Install dependencies: `pip install -r requirements.txt`.
3. Launch `notebook.ipynb` in Jupyter Notebook or JupyterLab.
4. Ensure both `men_results.csv` and `women_results.csv` are present in this directory.

## Future Improvements
- Compare results across different tournament stages (group vs knockout rounds).
- Plot time trends to see if scoring gap widens or narrows across World Cup cycles.
- Extend to expected goals (xG) if such data becomes available for the sample years.
