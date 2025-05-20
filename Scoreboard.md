# GNN Experiment Scoreboard

This table helps track and compare results between team members for each graph construction and model configuration. Please fill in the results as you test new combinations. Metrics are displayed as (Int/Ext) for internal and external validation.

Contributor | Graph | Model | Layers | Epochs | Pearson | MAE | RMSE | R² | Map
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
Baseline | original 50m  | GCN | 3 | 200 | 0.71 / 0.73 | 6.20 / 4.53 | 8.67 / 5.86 | 0.51 / 0.53 | none
Baseline | original 50m  | GAT | 3 | 200 | 0.75 / 0.73 | 5.78 / 4.70 | 8.14 / 5.86 | 0.57 / 0.53| none