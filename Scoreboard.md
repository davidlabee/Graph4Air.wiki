# GNN Experiment Scoreboard

This table helps track and compare results between team members for each graph construction and model configuration. Please fill in the results as you test new combinations. Metrics are displayed for internal and external validation.

## Comparison to Data-Only (internal validation)

Contributor | Graph | Model | Layers | Epochs | MAE | RMSE | R² | Hyperparameters
-- | -- | -- | -- | -- | -- | -- | -- | --
Baseline | original 50m  | GCN | 3 | 200 | 5.74 | 8.13 | ... | 64, 0.010, 0.5
Baseline | original 50m  | GAT | 3 | 200 | 5.45 | 7.90 | ... | 64, 0.010, 0.2
Pieter | hierarchical-4  | GCN | 3 | 200  | 5.82 | 8.28 | 0.53 | 64, 0.010, 0.5
Pieter | hierarchical-4  | GAT | 3 | 200  | 5.71 | 8.26 | 0.53 | 64, 0.010, 0.2
Pieter | hierarchical-8  | GCN | 3 | 200  | 5.47 | 7.81 | 0.58 | 64, 0.010, 0.2
Pieter | hierarchical-8  | GAT | 3 | 200  | 6.86 | 9.68 | 0.36 | 64, 0.010, 0.2



## Comparison to Palmes Tubes (external validation)

Contributor | Graph | Model | Layers | Epochs | MAE | RMSE | R² | Hyperparameters
-- | -- | -- | -- | -- | -- | -- | -- | --
Baseline | original 50m  | GCN | 3 | 200 | 4.21 | 5.30 | ... | 64, 0.010, 0.5
Baseline | original 50m  | GAT | 3 | 200 | 3.71 | 4.81 | ... | 64, 0.010, 0.2
Pieter | hierarchical-4  | GCN | 3 | 200  | 4.27 | 5.20 | 0.33 | 64, 0.010, 0.5
Pieter | hierarchical-4  | GAT | 3 | 200  | 3.67 | 4.67 | 0.46 | 64, 0.010, 0.2

