# Wine Quality Analysis: From Chemistry to Perceived Quality

**Case Study | Andrew Chongaway**

| | |
|---|---|
| **Domain** | Product quality analytics / predictive modeling |
| **Data** | Public UCI Wine Quality dataset — 6,497 red and white wines, 11 physicochemical predictors, expert sensory quality scores |
| **Methods** | Exploratory data analysis, correlation analysis, multiple linear regression, binary logistic classification, class-imbalance-aware evaluation |
| **Tools** | Python (pandas, matplotlib, seaborn, scikit-learn) |
| **Deliverables** | Reproducible analysis notebook ([`wine_quality_analysis.ipynb`](wine_quality_analysis.ipynb)) |

## Business Problem

Sensory quality drives price and positioning for wine producers, but expert tasting panels are slow and expensive. If routinely measured physicochemical properties could predict how a panel will score a wine, producers could screen product earlier and cheaper. The question mirrors a common analytics pattern in any quality-driven operation — including healthcare, where routinely captured measures stand in for costly gold-standard assessments: **how much of a subjective quality judgment can objective measurements actually predict?**

## Data and Methods

The combined UCI dataset (see [DATA.md](DATA.md)) contains 6,497 wines. Three predictors were selected on domain rationale: **alcohol** (positively associated with quality), **volatile acidity** (negatively — high levels read as vinegary), and **sulphates** (preservation, protecting flavor). Two modeling framings were tested on a 70/30 train-test split:

1. **Linear regression** predicting the raw quality score.
2. **Logistic classification** of high-quality wines (score ≥ 7), reflecting the categorical nature of most real decisions (feature the wine or don't).

## Results

| Analysis | Result |
|---|---|
| Alcohol–quality correlation | r = 0.444 (moderate, positive) |
| Linear regression | R² = 0.261, MSE = 0.539 |
| Logistic classification — accuracy | 0.826 |
| Logistic classification — high-quality recall | **0.230** |
| Class balance | 5,220 standard vs. 1,277 high-quality (~4:1) |

The headline numbers and the honest reading diverge, and that divergence is the finding:

- The regression's **R² of 0.26** means three chemical properties explain about a quarter of score variance. Real signal — but ~75% of what drives a taster's rating lies outside the model.
- The classifier's **82.6% accuracy is misleading**. With a 4:1 class imbalance, the model earns most of its accuracy by predicting the majority class; it misses roughly **three of every four genuinely high-quality wines** (recall 0.23). The confusion matrix — 1,527 true negatives against 84 true positives — confirms the pattern. Minority-class recall, precision, and F1 are the honest metrics here, and they show a weak model.

## Implications

Reported uncritically, this analysis would claim an "83% accurate quality classifier." Evaluated properly, it demonstrates why metric selection is itself an analytic decision — the difference between a model that looks deployable and one that would silently fail at its actual job. The companion [diabetes risk classification project](../) confronts the same imbalance problem directly, using class weighting and multi-metric evaluation (F1, ROC-AUC), and represents the methodological progression from this analysis.

## Limitations

- Quality scores are subjective sensory ratings, capping any model's ceiling.
- Only three of eleven available predictors were used; no interactions or non-linear terms.
- Red and white wines were pooled despite different chemistry profiles.
- No class-imbalance handling (weighting or resampling) was applied — identified here as the primary next step.

## Skills Demonstrated

Exploratory data analysis, hypothesis-driven predictor selection, regression and classification modeling, critical model evaluation under class imbalance, transparent reporting of negative and limiting findings.
