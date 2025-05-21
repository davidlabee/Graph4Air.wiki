# GNN Experiment Scoreboard

This table helps track and compare results between team members for each graph construction and model configuration. Please fill in the results as you test new combinations. Metrics are displayed as (Int/Ext) for internal and external validation.

Contributor | Graph | Model | Layers | Epochs | Pearson | MAE | RMSE | R² | Map
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
Baseline | original 50m  | GCN | 3 | 200 | 0.74 / 0.75 | 5.77 / 4.47 | 8.13 / 5.62 | 0.55 / 0.56 | none
Baseline | original 50m  | GAT | 3 | 200 | 0.78 / 0.75 | 5.36 / 4.93 | 7.60 / 6.45 | 0.61 / 0.57| none