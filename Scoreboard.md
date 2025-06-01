# GNN Experiment Scoreboard

This table helps track and compare results between team members for each graph construction and model configuration. Please fill in the results as you test new combinations. Metrics are displayed for internal and external validation.

## Comparison to Data-Only (internal validation)

Contributor | Graph | Model | Layers | Epochs | Pearson | MAE | RMSE | R² | Map
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
Baseline | original 50m  | GCN | 3 | 200 | 0.74 | 5.77  | 8.13 | 0.55 | none
Baseline | original 50m  | GAT | 3 | 200 | 0.78 | 5.36 | 7.60 | 0.61 | none
Pieter | hierachical-8  | GCN | 3 | 200 | 0.77 | 5.44 | 7.83 | 0.58 | none


## Comparison to Palmes Tubes (external validation)

Contributor | Graph | Model | Layers | Epochs | Pearson | MAE | RMSE | R² | Map
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
Baseline | original 50m  | GCN | 3 | 200 | 0.75 | 4.47 | 5.62 | 0.56 | none
Baseline | original 50m  | GAT | 3 | 200 | 0.75 | 4.93 | 6.45 | 0.57 | none
Pieter | hierachical-8  | GCN | 3 | 200 | 0.75 | 4.35 | 5.48 | 0.57 | none
