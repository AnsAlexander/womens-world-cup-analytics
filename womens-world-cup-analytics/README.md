# Women's Soccer Performance Analytics
### 2023 FIFA Women's World Cup

**Ansley Alexander | Independent portfolio project | December 2026**

As a former collegiate soccer player and computer science student, I wanted to explore how match-event data can explain shot quality and scoring efficiency. This project combines statistics, sports-specific visualizations, and machine learning.

## Dataset at a glance

| Matches | Teams | Shooters | Shots | Goals from shots | Expected goals |
|---:|---:|---:|---:|---:|---:|
| 64 | 32 | 392 | 1,635 | 156 | 166.08 |

Shot conversion in the recorded dataset was 9.54%. Penalty shootout attempts are excluded; penalties during matches are included. Goals from shot events may differ from official score totals because own goals are not counted as player shot goals.

## Research questions

- Which teams generated the strongest scoring output, accounting for matches played?
- Which players exceeded or fell short of their expected goals?
- How do shot location and shot quality vary across teams?
- How well do simplified machine learning models estimate goal probabilities compared with a professional xG benchmark?

## Spatial analysis

Marker size represents StatsBomb expected goals (xG); green marks goals and orange marks non-goals.

![Spain women's team shot map](shot-map-spain.png)

*Data source: StatsBomb Open Data.*

## Predictive modeling

Logistic regression and Random Forest were evaluated using shot distance, shooting angle, body part, and shot type. Match groups were kept separate between training and testing (1,275 training shots; 360 test shots). StatsBomb xG was excluded from predictor features and used as a reference benchmark.

| Model | ROC-AUC (higher is better) | Brier score (lower is better) |
|---|---:|---:|
| Baseline probability | 0.5000 | 0.1061 |
| Original logistic regression | 0.7505 | 0.0896 |
| **Refined logistic regression** | **0.7517** | **0.0896** |
| Random Forest | 0.7264 | 0.0918 |
| StatsBomb xG benchmark | 0.8049 | 0.0780 |

![Model performance comparison](model-comparison.png)

*Data source: StatsBomb Open Data. Metrics are from the notebook's recorded run.*

## Findings

- Spain scored 18 match-score goals; Japan averaged 3.00 goals per match.
- Hinata Miyazawa scored five goals from 13 shots and 1.87 expected goals.
- Refined logistic regression delivered the strongest observed performance of the project's own models and reduced the Brier score by approximately 15.6% relative to the constant-probability baseline.
- Random Forest did not improve on logistic regression in this experiment.
- At the original model's 0.5 classification threshold, accuracy was 88.89%, but goal recall was only 14%; an all-non-goal classifier achieved 88.06% accuracy. Probability-based metrics were therefore more informative.
- The StatsBomb benchmark outperformed both models. The comparison is exploratory and uses the same test matches; it does not establish statistically significant superiority.

## Run the notebook

Open `Womens_World_Cup_Analytics.ipynb` in Google Colab or Jupyter and run all cells in order. The data is downloaded directly from StatsBomb's public repository; no credentials are required. The download may take several minutes. In a local Python environment, install dependencies with:

```bash
python -m pip install -r requirements.txt
```

Saved notebook outputs show the December 2026 run. Upstream data and library revisions may change results on future runs.

## Tools and methods

Python, Pandas, NumPy, Matplotlib, Seaborn, mplsoccer, scikit-learn, logistic regression, Random Forest, feature engineering, grouped train-test splitting, confusion matrices, ROC-AUC and Brier score.

## Limitations and next steps

One tournament is a limited sample. The models omit goalkeeper and defender locations and detailed pressure context, and the refined geometry assumes approximate pitch dimensions. The study does not establish persistent player finishing ability, and held-out competitions are needed before practical deployment. Future work could examine passing, contextual shot features and cross-tournament validation.

## Data attribution

Data: [StatsBomb Open Data](https://github.com/hudl/open-data), 2023 FIFA Women's World Cup (competition 72, season 107). Source code retrieves data from the provider; raw data files are not bundled.

**Before public release:** Add the official StatsBomb logo from the [media pack](https://statsbomb.com/media-pack/) to this README and the notebook attribution section, as requested by the data provider. This draft contains the written attribution but not the official logo.

Project developed and run in Google Colab by Ansley Alexander with AI-assisted coding and documentation support.
