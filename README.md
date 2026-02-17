# Breast Cancer Malignancy Classification

Machine Learning final project focused on classifying breast tumors as malignant (`M`) or benign (`B`) using the Wisconsin Diagnostic Breast Cancer dataset.

## Authors

- Zaid Al Hakioui
- Adriana Royuela

Universitat Pompeu Fabra, Barcelona (March 2024)

## Project Overview

This repository contains the data artifacts and deliverables used in the project:

- Data preprocessing and modeling in Weka (`.arff` files)
- Feature visualization in MATLAB Live Script (`.mlx`)
- Final report and presentation (`.pdf`)

Pipeline summary:

1. Dataset preparation from CSV to ARFF.
2. Preprocessing (remove ID, normalize features, randomize).
3. Train/test split (80/20).
4. Feature selection using:
   - Filtering (Information Gain-based subset)
   - Wrapper methods (subsets for Logistic Regression and ANN)
5. Model evaluation with cross-validation and test-set comparison.

## Dataset

- Source format in repo: `breast-cancer.csv`
- Instances: 569
- Predictive features: 30 numeric variables
- Target label: `diagnosis` (`M`/`B`)
- Class distribution:
  - `M`: 212
  - `B`: 357

## Repository Structure

- `breast-cancer.csv`: original tabular dataset.
- `breast-cancer_processed.arff`: processed full dataset in ARFF format.
- `breast-cancer_training_set.arff`: 80% training split (31 attributes including class).
- `breast-cancer_test_set.arff`: 20% test split (31 attributes including class).
- `breast-cancer_training_set_Filtering.arff`: training split after filtering selection (25 attributes including class).
- `breast-cancer_test_set_Filtering.arff`: test split after filtering selection (25 attributes including class).
- `breast-cancer_training_set_wrapperLogistic.arff`: wrapper-selected training subset for Logistic Regression (7 attributes including class).
- `breast-cancer_test_set_wrapperLogistic.arff`: wrapper-selected test subset for Logistic Regression (7 attributes including class).
- `breast-cancer_training_set_wrapperANN.arff`: wrapper-selected training subset for ANN (8 attributes including class).
- `breast-cancer_test_set_wrapperANN.arff`: wrapper-selected test subset for ANN (8 attributes including class).
- `Final_Project_features_plot.mlx`: MATLAB live script for plots and exploratory analysis.
- `ML_paper_project_Zaid_Adriana.pdf`: final written report.
- `Machine Learning Final Project presentation.pdf`: presentation slides.
- `Project.pdf`: project guidelines/assignment brief.

## Selected Feature Subsets

Filtering subset (24 predictors + class):

- `radius_mean`, `texture_mean`, `perimeter_mean`, `area_mean`
- `smoothness_mean`, `compactness_mean`, `concavity_mean`, `concave points_mean`
- `symmetry_mean`, `radius_se`, `perimeter_se`, `area_se`
- `compactness_se`, `concavity_se`, `concave points_se`
- `radius_worst`, `texture_worst`, `perimeter_worst`, `area_worst`
- `smoothness_worst`, `compactness_worst`, `concavity_worst`, `concave points_worst`
- `symmetry_worst`

Wrapper Logistic subset (6 predictors + class):

- `area_mean`
- `concave points_mean`
- `radius_se`
- `concave points_se`
- `texture_worst`
- `area_worst`

Wrapper ANN subset (7 predictors + class):

- `concave points_mean`
- `radius_worst`
- `texture_worst`
- `area_worst`
- `smoothness_worst`
- `concavity_worst`
- `fractal_dimension_worst`

## Reported Results (Test Set)

From the final report:

- Filtering + SVM: `95.614%` correctly classified instances
- Filtering + Logistic Regression: `94.7368%`
- Wrapper + Logistic Regression: `94.7368%`
- Wrapper + ANN: `93.8596%`

## Reproducibility Notes (Weka)

Recommended environment: Weka 3.8.6 (as used in the report).

High-level preprocessing sequence:

1. Load `breast-cancer.csv`.
2. Reorder attributes so class is last; remove ID attribute.
3. Normalize numeric features to `[0,1]`.
4. Randomize instances (seed `42`).
5. Create training/test split with `RemovePercentage` (80/20).
6. Apply feature-selection filters/wrappers to produce subset ARFF files.

## How To Use This Repository

1. Read `Project.pdf` for assignment context.
2. Open ARFF files in Weka to train/evaluate models on:
   - Full feature set (`training_set` / `test_set`)
   - Filtering subset
   - Wrapper subsets
3. Open `Final_Project_features_plot.mlx` in MATLAB to inspect visual analysis.
4. See `ML_paper_project_Zaid_Adriana.pdf` for full methodology and discussion.

