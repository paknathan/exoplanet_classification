# Kepler Exoplanet Classification

Classifying 9,564 NASA Kepler signals as **confirmed planets**, **candidates** or **false positives** with classical machine learning, under strict data-leakage controls.

Team project for DATA 245 (Machine Learning), San José State University, Fall 2026.
This is my portfolio copy. The original team repository is [danwaseem/kepler-exoplanet-classification](https://github.com/danwaseem/kepler-exoplanet-classification).

## My contribution: PCA and clustering

I (Nathan Pak) worked on dimensionality reduction and unsupervised learning. All results below use 7,381 development signals and 5-fold cross-validation grouped by host star.

- **Compression:** PCA reduced 76 features to 25 components (90% of variance) while keeping 96–101% of macro-F1 across four classifier families. Random forest lost the most; k-NN improved slightly.
- **Preprocessing:** A signed-log transform on 53 heavy-tailed columns cut the components needed for 90% of the variance from 31 to 25.
- **Clustering:** K-Means with k = 3 did not recover NASA's labels (ARI 0.036), but its clusters were stable across folds (mean ARI 0.94). With k = 5, one cluster was 76% confirmed planets and another was 90% false positives, consistent with eclipsing binaries.
- **Leakage test:** Adding NASA's own vetting flags and score as features raised logistic regression macro-F1 from 0.774 to 0.902. The team excludes these columns, and this shows how much they would inflate results.

![Macro-F1 by number of principal components for four classifiers](figures/person4/pca_vs_original_four_models.png)

![Share of each NASA label inside the five K-Means clusters](figures/person4/kmeans_k5_vs_disposition.png)

**Where to look**

| What | Path |
| --- | --- |
| Notebook | [`04_pca_clustering.ipynb`](experiments/person4_pca_clustering/04_pca_clustering.ipynb) |
| Final experiments | [`person4_final_experiments.py`](experiments/person4_pca_clustering/person4_final_experiments.py) |
| Findings | [`pca_clustering_findings.md`](docs/person4/pca_clustering_findings.md) |
| Results and figures | [`results/person4/`](results/person4/), [`figures/person4/`](figures/person4/) |

## Team

| Member | Work |
| --- | --- |
| Nathan Pak | PCA, clustering, leakage sensitivity test |
| Danish Waseem | Shared data pipeline and column audit, decision tree, random forest, final test, demo |
| Sanjana Reddy Katham | Logistic regression, naive Bayes, baselines, calibration |
| Venkata Sai Bhavana Yarrapragada | k-NN, SVM, scaling and tuning |

## Team results

Each model was scored once on 1,820 held-out test signals.

| Model | Macro-F1 | Accuracy |
| --- | ---: | ---: |
| **Random forest** | **0.820** | **0.847** |
| RBF SVM | 0.797 | 0.826 |
| Logistic regression | 0.773 | 0.797 |
| Pruned decision tree | 0.768 | 0.814 |
| Linear SVM | 0.765 | 0.802 |
| k-NN | 0.729 | 0.775 |
| Naive Bayes | 0.673 | 0.705 |
| Majority baseline | 0.221 | 0.496 |

Full details, including confidence intervals, are in the [team summary](docs/shared/experimental_summary.md).

## How leakage was controlled

- NASA's vetting flags, disposition score and similar columns are excluded from the features.
- Signals from the same star always stay in the same split or fold.
- Imputation, scaling and PCA are fit on the training fold only.

## Run it

```bash
git clone https://github.com/paknathan/exoplanet_classification.git
cd exoplanet_classification
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Check the data and code
pytest

# Reproduce the PCA and clustering experiments (a few minutes)
python experiments/person4_pca_clustering/person4_final_experiments.py . outputs/person4
```

Tested with Python 3.13. The dataset is included in the repository.

## Limitations

- Twenty of the 76 features are centroid measurements closely related to one of NASA's vetting checks. Without them, macro-F1 drops by about 0.05 to 0.11, depending on the model.
- The PCA and clustering results come from cross-validation, not the held-out test set.
- The mostly confirmed cluster partly reflects how NASA validates planets in multi-planet systems, so it is not independent proof that a candidate is a planet.

## AI assistance

I used Claude (Anthropic) to help write the final experiment script, which covers the four-model comparison, clustering sensitivity and leakage test, and to draft documentation. I reviewed the code and results.

## Data

NASA Exoplanet Archive, Kepler Objects of Interest cumulative table, 2026-10-06 snapshot ([doi:10.26133/NEA4](https://doi.org/10.26133/NEA4)). This research has made use of the NASA Exoplanet Archive, which is operated by the California Institute of Technology, under contract with the National Aeronautics and Space Administration under the Exoplanet Exploration Program.
