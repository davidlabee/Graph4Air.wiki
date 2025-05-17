# GNN Experiment Scoreboard

This table helps track and compare results between team members for each graph construction and model configuration. Please fill in the results as you test new combinations.

| Contributor | Graph Construction | Model Name | # Layers | # Epochs | Pearson R | MAE  | RMSE | R2 | Map Link |
|-------------|--------------------|------------|----------|----------|-----------|------|------|----|----------|
|Baseline|50m seg + NaN Masking|GCN|3|200|0.71|6.22|8.68|0.51|none|
|Baseline|50m seg + NaN Masking|GAT|3|200|0.76|5.76|8.10|0.57|none|
| | | | | | | | | | |
|Baseline|50m seg + NaN Imputation|GCN|3|200|0.72|6.17|8.65|x|none|
|Baseline|50m seg + NaN Imputation|GAT|3|200|0.75|5.86|8.26|x|none|



