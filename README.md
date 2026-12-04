# Autism Spectrum Disorder Classification from Resting-State fMRI

Classification of individuals with autism spectrum disorder (ASD) and typically developing (TD)
controls using functional brain connectivity and supervised machine learning.

## Overview

Autism spectrum disorder is diagnosed through behavioural assessment, which motivates research into
objective, imaging-based markers. This project investigates how well ASD can be distinguished from
typical development using patterns of functional connectivity derived from fMRI time series.

The work follows the methodology of
[Alves et al. (2023)](https://doi.org/10.1038/s41598-023-34650-6) and evaluates four classifiers on
two datasets. It is not an exact reproduction: the feature representation, model set and evaluation
protocol differ from the original study.

## Datasets

| Dataset | Subjects | ASD / TD | Regions of interest | Features | Train / test |
|---|---|---|---|---|---|
| Supplementary data | 500 | 242 / 258 | 122 | 7,381 | 375 / 125 |
| ABIDE Preprocessed | 871 | 403 / 468 | 200 (CC200 atlas) | 19,900 | 653 / 218 |

The ABIDE data is taken from the Preprocessed Connectomes Project (C-PAC pipeline, band-pass
filtering, quality-checked subjects only).

## Methodology

```
fMRI time series -> Spearman correlation matrix -> upper triangle -> standardization -> classifier
```

**Functional connectivity.** For each subject, pairwise Spearman rank correlations are computed
between the time series of all regions of interest. Undefined values are set to zero.

**Feature extraction.** The matrix is symmetric, so only its upper triangle (without the diagonal)
is retained, giving `n(n-1)/2` features for `n` regions.

**Preprocessing.** The data is split into training and test sets (75/25, stratified,
`random_state=42`). The standardization parameters are estimated on the training set and then
applied to both sets.

**Model selection.** Hyperparameters are chosen by grid search with stratified 10-fold
cross-validation on the training set, using ROC AUC as the selection criterion.

| Model | Hyperparameter grid |
|---|---|
| Logistic regression | `C`: 0.01, 0.1, 1, 10 |
| Random forest | `n_estimators`: 100, 200; `max_depth`: 10, 20, None |
| Gaussian naive Bayes | `var_smoothing`: 1e-9, 1e-7, 1e-5 |
| Multilayer perceptron | `hidden_layer_sizes`: (100,), (100, 50); `alpha`: 0.0001, 0.001 |

**Evaluation.** Each selected model is assessed on the held-out test set using ROC AUC, accuracy,
F1 score, precision, recall and confusion matrices.

## Results

| Dataset | Model | CV AUC | Test AUC | Accuracy | F1 |
|---|---|---|---|---|---|
| Supplementary | Logistic regression | **0.752** | 0.761 | 0.672 | 0.667 |
| Supplementary | Random forest | 0.660 | 0.756 | 0.712 | 0.690 |
| Supplementary | Naive Bayes | 0.606 | 0.663 | 0.608 | 0.566 |
| Supplementary | MLP | 0.736 | 0.773 | 0.656 | 0.645 |
| ABIDE | Logistic regression | **0.713** | 0.809 | 0.743 | 0.733 |
| ABIDE | Random forest | 0.671 | 0.678 | 0.656 | 0.566 |
| ABIDE | Naive Bayes | 0.610 | 0.607 | 0.564 | 0.550 |
| ABIDE | MLP | 0.681 | 0.759 | 0.693 | 0.667 |

![Test AUC comparison across models and datasets](figures/comparison_auc.png)

### Key findings

- Logistic regression achieved the highest cross-validation AUC on both datasets, with the MLP second.
- On the supplementary data, the MLP had the highest test AUC (0.773) and the random forest the highest accuracy (0.712).
- On ABIDE, logistic regression led on test AUC, accuracy and F1 score.
- Naive Bayes performed worst on both datasets.
- The performance obtained here is considerably lower than the AUC close to 1.0 reported in the reference study. Because the two protocols differ, the figures are not directly comparable.

### Confusion matrices (logistic regression)

| Supplementary | ABIDE |
|---|---|
| ![Confusion matrix, supplementary data](figures/cm_supp_logreg.png) | ![Confusion matrix, ABIDE](figures/cm_abide_logreg.png) |

### Learning curves (logistic regression, accuracy)

| Supplementary | ABIDE |
|---|---|
| ![Learning curve, supplementary data](figures/learning_curve_supp.png) | ![Learning curve, ABIDE](figures/learning_curve_abide.png) |

The model reaches a training accuracy of 1.0, while validation accuracy stays at about 0.65. Such a
gap is expected when the number of features far exceeds the number of subjects, and it indicates
overfitting.

## Limitations

- Test results come from a single train-test split. On ABIDE, the test AUC (0.81) is considerably higher than the cross-validation AUC (0.71), so the latter is the more cautious estimate.
- The scaler is fitted on the whole training set before cross-validation, and on the full dataset for the learning curves.
- ABIDE is a multi-site dataset, and no site harmonization is applied.
- Age, sex and head motion are not modelled as confounding variables.
- The models are intended for research purposes and are not a diagnostic tool.

## Future work

- Nested cross-validation for a less biased performance estimate
- Site harmonization (e.g. ComBat) and leave-one-site-out evaluation
- Feature selection and stronger regularization
- Graph-based representations of brain connectivity

## Repository structure

```
├── asd_classification.ipynb   # full analysis
├── figures/                   # plots used in this README
├── requirements.txt           # Python dependencies
└── README.md
```

## Getting started

```bash
git clone https://github.com/hanadolovcak/asd-fmri-classification.git
cd asd-fmri-classification
pip install -r requirements.txt
jupyter notebook asd_classification.ipynb
```

ABIDE is downloaded automatically through `nilearn`. The supplementary data is not included in this
repository; place the time series in `data/matrices-bold-time-series/ASD/` and
`data/matrices-bold-time-series/HC/`.

## References

1. Alves, C. L. et al. (2023). Diagnosis of autism spectrum disorder based on functional brain networks and machine learning. *Scientific Reports*, 13, 8072. https://doi.org/10.1038/s41598-023-34650-6
2. Di Martino, A. et al. (2014). The autism brain imaging data exchange: towards a large-scale evaluation of the intrinsic brain architecture in autism. *Molecular Psychiatry*, 19, 659–667.
3. Craddock, C. et al. (2013). The Neuro Bureau Preprocessing Initiative: open sharing of preprocessed neuroimaging data and derivatives. *Frontiers in Neuroinformatics* (conference abstract).

## Author

Hana Dolovčak, Faculty of Electrical Engineering and Computing (FER), University of Zagreb
