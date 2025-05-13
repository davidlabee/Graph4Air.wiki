# GNN Experiment Scoreboard

This table helps track and compare results between team members for each graph construction and model configuration. Please fill in the results as you test new combinations.

| Contributor | Graph Construction | Model Name | # Layers | # Epochs | Pearson R | MAE  | RMSE | Map Link |
|-------------|--------------------|------------|----------|----------|-----------|------|------|----------|
|Baseline|50m seg + Mean Imputation|GCN|3|200|0.72|6.17|8.65|      |none|
|Baseline|50m seg + Mean Imputation|GAT|3|200|0.75|5.86|8.26|      |none|
|Pieter|MultiRes-8seg|GAT|3|200|0.81|5.13|7.42|none|
|             |                    |            |          |          |           |      |      |          |
|             |                    |            |          |          |           |      |      |          |
|             |                    |            |          |          |           |      |      |          |


> ✅ **Instructions:**
> - Fill in your name under "Contributor"
> - Describe the graph type briefly (e.g., `"50m segments"`, `"coarsened w/ PyMetis"`)
> - Provide model name (e.g., `"GAT"`, `"GCN"`)
> - Use integer for number of layers (e.g., `2`)
> - Report evaluation metrics on test data
> - Paste Colab or HTML link for map visualization in the last column
