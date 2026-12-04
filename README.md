# Klasifikacija poremećaja iz autističnog spektra iz fMRI podataka

Razlikovanje ispitanika s poremećajem iz autističnog spektra (ASD) i ispitanika tipičnog razvoja (TD)
na temelju funkcionalne povezanosti mozga i strojnog učenja.
Po uzoru na metodologiju iz [Alves et al. (2023), *Scientific Reports*](https://doi.org/10.1038/s41598-023-34650-6).

## Podaci

| Skup | ASD / TD | Regije (ROI) | Značajke |
|---|---|---|---|
| Supplementary | 242 / 258 | 122 | 7 381 |
| ABIDE Preprocessed (CPAC, CC200) | 403 / 468 | 200 | 19 900 |

## Postupak

1. Spearmanova korelacijska matrica za svakog ispitanika
2. Gornji trokut matrice kao vektor značajki
3. Stratificirana podjela na train i test (75 / 25) i standardizacija prema train skupu
4. Odabir hiperparametara: `GridSearchCV` s 10-strukom unakrsnom validacijom, metrika ROC AUC
5. Evaluacija na izdvojenom test skupu

## Rezultati

| Skup | Model | CV AUC | Test AUC | Točnost | F1 |
|---|---|---|---|---|---|
| Supplementary | Logistička regresija | 0.752 | 0.761 | 0.672 | 0.667 |
| Supplementary | Random Forest | 0.660 | 0.756 | 0.712 | 0.690 |
| Supplementary | Naive Bayes | 0.606 | 0.663 | 0.608 | 0.566 |
| Supplementary | MLP | 0.736 | 0.773 | 0.656 | 0.645 |
| ABIDE | Logistička regresija | 0.713 | 0.809 | 0.743 | 0.733 |
| ABIDE | Random Forest | 0.671 | 0.678 | 0.656 | 0.566 |
| ABIDE | Naive Bayes | 0.610 | 0.607 | 0.564 | 0.550 |
| ABIDE | MLP | 0.681 | 0.759 | 0.693 | 0.667 |

Logistička regresija ima najviši CV AUC na oba skupa.

![Usporedba test AUC](figures/comparison_auc.png)

### Matrice zabune (logistička regresija)

| Supplementary | ABIDE |
|---|---|
| ![](figures/cm_supp_logreg.png) | ![](figures/cm_abide_logreg.png) |

### Krivulje učenja (logistička regresija, točnost)

| Supplementary | ABIDE |
|---|---|
| ![](figures/learning_curve_supp.png) | ![](figures/learning_curve_abide.png) |

Razlika između točnosti na treniranju (1.0) i validaciji (oko 0.65) očekivana je jer je značajki puno više nego ispitanika. Moguća poboljšanja su odabir značajki i jača regularizacija.

## Pokretanje

```bash
pip install -r requirements.txt
jupyter notebook asd_classification.ipynb
```

ABIDE se preuzima automatski preko `nilearn`. Supplementary podaci nisu u repozitoriju;
vremenske serije treba staviti u `data/matrices-bold-time-series/ASD/` i `.../HC/`.

## Ograničenja

- Test rezultati potječu iz jedne podjele podataka. Na ABIDE skupu test AUC (0.81) znatno je viši od CV AUC (0.71).
- Skaler je fitan na cijelom train skupu prije unakrsne validacije, a kod krivulja učenja na svim podacima.
- ABIDE dolazi iz više centara, a razlike među njima nisu korigirane.
