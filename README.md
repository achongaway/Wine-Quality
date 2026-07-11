# Wine Quality Analysis — Classification & Clustering

Supervised and unsupervised analysis of wine physicochemical data: predicting which wines earn a high quality score, and segmenting wines into natural groups by their chemistry.

## At a glance

| | |
|---|---|
| **Objective** | Predict high-quality wines from lab measurements, and identify natural quality/style groupings |
| **Domain** | Product quality analytics |
| **Dataset** | UCI Wine Quality (red + white *vinho verde*), 6,497 samples, 11 physicochemical features + quality score |
| **Methods** | Univariate feature screening; logistic regression, decision tree, random forest; class-weight balancing; K-means clustering with elbow + silhouette |
| **Tools** | Python, pandas, scikit-learn, matplotlib, seaborn |
| **Headline result** | Random forest reached ~83% accuracy, but minority-class recall (0.23–0.27) exposed the class-imbalance problem; alcohol and volatile acidity are the dominant quality signals |

## Business problem

Sensory quality scoring is slow, subjective, and expensive to scale. If routine lab chemistry can flag likely high-quality wines — or group wines into coherent style/quality tiers — producers and buyers gain a cheap, repeatable screen to prioritize tasting effort and inform sourcing. This project tests how far physicochemical data alone can go on both questions.

## Data and methods

The dataset holds 11 physicochemical measurements (acidity, sugar, chlorides, sulfur dioxide, density, pH, sulphates, alcohol) plus an ordinal sensory `quality` score.

**Feature screening.** Every physicochemical feature was ranked by its correlation with the quality score and by the standardized difference in its mean between high-quality (≥ 7) and other wines. Alcohol emerged as the strongest positive signal and volatile acidity the strongest negative, followed by sulphates and citric acid; these four were carried forward. The remaining features showed weaker separation and were excluded to keep the models interpretable.

**Classification.** Quality was collapsed to a binary target — high quality = score ≥ 7 — which is imbalanced (~20% positive). The four screened features were modeled on a stratified 70/30 split with three classifiers: logistic regression (baseline and class-weight-balanced), a depth-limited decision tree, and a random forest. Models were compared on accuracy alongside per-class precision/recall, and feature effects were read from coefficients and importances.

**Clustering.** All physicochemical features (quality excluded) were standardized, K was chosen via the elbow method, and a four-cluster K-means solution was profiled by feature means, scored with silhouette, and visualized in PCA space.

## Results

Every classifier landed around 82–83% accuracy, but that number is misleading: recall on the high-quality class sat at just 0.23–0.27, meaning the models earned their accuracy largely by predicting the majority "not high quality" class. Applying balanced class weights to logistic regression lifted high-quality recall to ~0.74 — but accuracy fell to ~72% and positive-class precision dropped, a textbook precision/recall trade-off rather than a free improvement. Random forest gave the best raw accuracy (~83%). Across all models, **alcohol and volatile acidity** were consistently the most informative features; higher alcohol and sulphates and lower volatile acidity characterize better wines.

Clustering produced four groups at a silhouette of ~0.26 — moderate, not clean, separation. The clusters read as a soft quality/style ladder ranging from an everyday table-wine group, through a higher-alcohol premium group and a high-acidity/high-sulphate group consistent with sparkling and white styles, to a low-quality high-acidity group.

## Implications

Lab chemistry carries a real but limited signal for quality. It is strong enough to rank and screen — alcohol and volatile acidity alone separate much of the field — but not to reliably *catch* every high-quality wine without accepting more false positives. For a production screen, the balanced model (high recall) or the raw-accuracy model would be chosen depending on whether the cost of missing a good wine outweighs the cost of over-flagging. The clustering offers an interpretable, chemistry-based segmentation useful for cataloging or merchandising, with the caveat that the tiers blur at the edges.

## Limitations

- `quality` is a subjective ordinal sensory score, further coarsened to a binary threshold at ≥ 7.
- Strong class imbalance (~20% positive) caps recall; evaluation rests on a single stratified split rather than cross-validation.
- Cluster separation is moderate (silhouette ~0.26), so cluster labels are interpretive rather than definitive.
- Feature selection rests on univariate screening (correlation and standardized mean difference); no wrapper or regularized selection method was applied.

## Skills demonstrated

Supervised classification and model comparison, handling class imbalance and reading precision/recall trade-offs, feature-importance interpretation, unsupervised clustering with principled K selection and cluster validation, and honest reporting of weak/negative results rather than headline accuracy alone.

## Repository contents

- `wine_quality_analysis.ipynb` — consolidated, reproducible notebook (feature screening + classification + clustering)
- `README.md` — this case study
- `requirements.txt` — pinned dependencies
- `DATA.md` — how to obtain `wine_quality.csv`
