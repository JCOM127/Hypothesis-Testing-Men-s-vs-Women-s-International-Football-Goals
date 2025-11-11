# Hypothesis Testing: International Student Mental Health

## Problem Statement
Explore whether international students experience different mental health outcomes compared to domestic peers and whether the length of stay abroad is associated with depression, social connectedness, or acculturative stress.

## Dataset Description
The notebook ingests two survey files (`men_results.csv` and `women_results.csv`) and contains a `students` table derived from data provided by a Japanese university. Key fields include:

- `inter_dom`: student type (international/domestic)
- `stay`: years spent in the country (`stay_cate` is the categorical version)
- `todep`: depression score (PHQ-9)
- `tosc`: social connectedness score (SCS)
- `toas`: acculturative stress score (ASISS)
- `academic`, `age`, `japanese_cate`, `english_cate`: demographic and proficiency signals

## Methodology
1. Load the preprocessed survey datasets and visually inspect score distributions.
2. Use `pandas` and `matplotlib` to compute group statistics and draw histograms comparing domestic and international students.
3. Apply nonparametric testing (`pingouin`/`scipy.stats`) such as the Mann-Whitney U test to compare depression and culture-adaptation scores across groups.
4. Interpret effect sizes and p-values to assess whether observed differences are statistically meaningful.

## Key Findings
- Group-level summaries flag that international students tend to report higher stress and depression indicators.
- The Mann-Whitney U test is used to guard against distributional assumptions, and the reported p-values show which comparisons reach conventional significance thresholds.

## Technologies Used
- Python 3.9+
- pandas
- matplotlib
- pingouin
- scipy

## How to Run
1. Create and activate a virtual environment.
2. Install dependencies with `pip install -r requirements.txt`.
3. Open `notebook.ipynb` in JupyterLab or Jupyter Notebook.
4. Ensure `men_results.csv`, `women_results.csv`, and `mentalhealth.jpg` are in the same folder (they already are in this project).

## Future Improvements
- Add exploratory plots comparing stay durations with the social connectedness score.
- Document any data-cleaning steps in a dedicated preprocessing script for reuse.
- Extend the test set to include regression models that control for academic level and language proficiency.
