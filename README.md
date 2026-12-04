# Autism Spectrum Disorder Classification from fMRI Data

Machine learning classification of individuals with autism spectrum disorder (ASD) and typically
developing (TD) controls, based on functional brain connectivity.

The approach follows the methodology of
[Alves et al. (2023), *Scientific Reports*](https://doi.org/10.1038/s41598-023-34650-6).

## Data

| Dataset | ASD / TD | Regions of interest | Features |
|---|---|---|---|
| Supplementary data | 242 / 258 | 122 | 7,381 |
| ABIDE Preprocessed (CPAC, CC200) | 403 / 468 | 200 | 19,900 |

## Methodology

1. **Functional connectivity:** a Spearman correlation matrix is computed from each subject's time series.
2. **Feature extraction:** the upper triangle of the matrix is flattened into a feature vector.
3. **Data split:** stratified 75/25 train-test split, with standardization fitted on the training set.
4. **Model selection:** hyperparameters are tuned with `GridSearchCV` using 10-fold cross-validation, scored by ROC AUC.
5. **Evaluation:** the selected models are assessed on the held-out test set.

Four classifiers are compared: logistic regression, random forest, Gaussian naive Bayes and a multilayer perceptron (MLP).

## Results

| Dataset | Model | CV AUC | Test AUC | Accuracy | F1 |
|---|---|---|---|---|---|
| Supplementary | Logistic Regression | 0.752 | 0.761 | 0.672 | 0.667 |
| Supplementary | Random Forest | 0.660 | 0.756 | 0.712 | 0.690 |
| Supplementary | Naive Bayes | 0.606 | 0.663 | 0.608 | 0.566 |
| Supplementary | MLP | 0.736 | 0.773 | 0.656 | 0.645 |
| ABIDE | Logistic Regression | 0.713 | 0.809 | 0.743 | 0.733 |
| ABIDE | Random Forest | 0.671 | 0.678 | 0.656 | 0.566 |
| ABIDE | Naive Bayes | 0.610 | 0.607 | 0.564 | 0.550 |
| ABIDE | MLP | 0.681 | 0.759 | 0.693 | 0.667 |

Logistic regression achieved the highest cross-validation AUC on both datasets.

![Test AUC comparison](figures/comparison_auc.png)

### Confusion matrices (logistic regression)

| Supplementary | ABIDE |
|---|---|
| ![Confusion matrix, supplementary data](figures/cm_supp_logreg.png) | ![Confusion matrix, ABIDE](figures/cm_abide_logreg.png) |

### Learning curves (logistic regression, accuracy)

| Supplementary | ABIDE |
|---|---|
| ![Learning curve, supplementary data](figures/learning_curve_supp.png) | ![Learning curve, ABIDE](figures/learning_curve_abide.png) |

The gap between training accuracy (1.0) and validation accuracy (about 0.65) is expected, since the
number of features far exceeds the number of subjects. Feature selection and stronger regularization
are possible improvements.

## Usage

```bash
pip install -r requirements.txt
jupyter notebook asd_classification.ipynb
```

The ABIDE dataset is downloaded automatically through `nilearn`. The supplementary data is not
included in this repository; place the time series in `data/matrices-bold-time-series/ASD/` and
`data/matrices-bold-time-series/HC/`.

## Limitations

- Test results come from a single data split. On ABIDE, the test AUC (0.81) is considerably higher than the cross-validation AUC (0.71).
- The scaler is fitted on the whole training set before cross-validation, and on the full dataset for the learning curves.
- ABIDE is a multi-site dataset, and no site harmonization is applied.
