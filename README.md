# Fatigue-Life-Prediction-of-MMC-using-ML
Predicting fatigue life of aluminium metal matrix composites with ML (SVR, Random Forest, Gradient Boosting) and comparing against a Basquin-type baseline.

# Fatigue Life Prediction of Aluminium Metal Matrix Composites using ML

Predicts the fatigue life (cycles to failure) of aluminium metal matrix composites (MMCs) from material and loading parameters, and compares ML models against a classical Basquin-type baseline. B.Tech project, Netaji Subhas University of Technology (NSUT).

## Problem
Fatigue life of MMCs depends on many interacting factors (stress, notch severity, reinforcement, temperature), and the classical stress-life (Basquin) relation uses stress amplitude alone. This project tests whether ML models using all of these factors predict life better.

## Dataset
- 202 experimental fatigue data points compiled from published papers, 163 used after quality filtering
- 20 materials, 4 aluminium matrix families (2xxx, 6xxx, 7xxx, Al-Si), 6 reinforcement types (SiC, TiB2, ZrO2, BN, etc.)
- Target: log10(cycles to failure)
- Features: stress amplitude, stress concentration factor (Kt), stress ratio (R), temperature, reinforcement volume %, additive-manufactured flag, matrix family, reinforcement class
- Sources: [list the papers or DOIs here]

## Method
1. Filtered high-quality rows and encoded categorical features
2. 80/20 train-test split, standardised features for linear and SVR models
3. Trained Linear Regression, Random Forest, Gradient Boosting and SVR (RBF)
4. Compared against a stress-only Basquin-type regression

## Results

| Model | R² | MAE | RMSE |
|---|---|---|---|
| Linear Regression | 0.552 | 0.450 | 0.564 |
| Random Forest | 0.628 | 0.388 | 0.514 |
| Gradient Boosting | 0.639 | 0.373 | 0.506 |
| **SVR** | **0.721** | **0.336** | **0.445** |
| Basquin-type (stress only) | -0.015 | 0.665 | 0.849 |

MAE and RMSE are in log10(cycles). Stress amplitude (~60%) and Kt (~17%) were the most important features in the Random Forest.

![Predicted vs actual](images/predicted_vs_actual.png)

## Limitations
- Small dataset (163 points) from multiple sources, so results may not generalise to new material systems
- Single train-test split, no cross-validation yet [update when added]

## How to run
```bash
pip install -r requirements.txt
jupyter notebook MMC_Fatigue_Life_Prediction_ML.ipynb
```
