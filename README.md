# Gold Recovery Optimization — Zyfra

Predictive ML model to optimize gold recovery yield across flotation and purification stages in heavy industry.

## Problem
Zyfra needed to predict recovery rates at each stage of the extraction process to identify and eliminate non-profitable parameters — directly analogous to pharma batch release validation.

## Dataset
- 3 datasets: train, test, full
- Multi-stage process data: input, state and output parameters
- Target: rougher recovery + final recovery (weighted sMAPE)

## Methodology
1. Validated gold recovery formula — MAE ≈ 0
2. Outlier treatment via quantile filtering (1%–99%)
3. Forward-fill imputation aligned to process chronology
4. Feature engineering: homologated train/test feature sets
5. Trained Linear Regression, Decision Tree, Random Forest
6. Final evaluation with custom weighted sMAPE metric

## Results

| Stage | sMAPE |
|---|---|
| Rougher recovery | 13.7% |
| Final recovery | 10.3% |
| **Weighted final** | **11.17%** |

Best model: Random Forest evaluated with cross-validation.

## Key Takeaways
- Chrono-aligned imputation matters more than model complexity in time-structured process data
- Non-profitable parameters identified for operational restructuring
- Approach transferable to pharma QA and process validation contexts

## Stack
`Python` `Scikit-learn` `Pandas` `NumPy` `Matplotlib` `RandomForest` `StandardScaler`
