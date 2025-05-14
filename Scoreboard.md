# GNN Experiment Scoreboard

This table helps track and compare results between team members for each graph construction and model configuration. Please fill in the results as you test new combinations.

| Contributor | Graph Construction | Model Name | # Layers | # Epochs | Pearson R | MAE  | RMSE | Map Link |
|-------------|--------------------|------------|----------|----------|-----------|------|------|----------|
|Baseline|50m seg + NaN Masking|GCN|3|200|0.73|6.13|8.56|none|
|Baseline|50m seg + NaN Masking|GAT|3|200|0.75|5.85|8.22|none|
|Baseline|50m seg + NaN Imputation|GCN|3|200|0.72|6.17|8.65|none|
|Baseline|50m seg + NaN Imputation|GAT|3|200|0.75|5.86|8.26|none|
|Pieter|MultiRes~3.8seg + NaN Imputation|GCN|3|200|0.77|5.55|7.95|none|
|Pieter|MultiRes~3.8seg + NaN Imputation|GAT|3|200|**0.80**|5.20|7.50|none|
|Pieter|MultiRes~6.3seg + NaN Imputation|GCN|3|200|0.77|5.56|7.97|none|
|Pieter|MultiRes~6.3seg + NaN Imputation|GAT|3|200|**0.80**|**5.16**|7.45|none|
|Pieter|MultiRes~10.0seg + NaN Imputation|GCN|3|200|0.77|5.60|7.99|none|
|Pieter|MultiRes~10.0seg + NaN Imputation|GAT|3|200|**0.80**|5.17|7.48|none|
|Pieter|MultiRes~10.0seg + NaN Masking|GCN|3|200|0.77|5.59|7.95|none|
|Pieter|MultiRes~10.0seg + NaN Masking|GAT|3|200|**0.80**|5.17|**7.40**|none|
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
