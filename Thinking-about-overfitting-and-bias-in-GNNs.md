# Bias and Variance in GNNs

## 1. Bias in GNNs
Bias refers to the model’s assumptions that simplify learning. In simple terms:

- High bias means the model is too simple — it underfits the data.

- Example: A linear model trying to fit a curved relationship.

### 1.1 Inductive bias of GNNs

GNNs assume that nearby nodes share similar properties (homophily). This bias toward local smoothness is built-in.

**This can lead to:**
- Oversmoothing: node representations become too similar across layers
- Bias toward dominant node types (e.g., over-represented neighborhoods)

**Handling:**
- Limit number of layers (e.g., 2–3 for most tasks)
- Use residual connections or Jumping Knowledge to preserve diverse signals

### 1.2 Message Passing Bias

GNNs pass information only along edges.

**This can lead to:** 
- Isolated node regions are poorly learned.
- Some edges can act as “shortcuts” and potentially spread noise.

Handling:
- Graph augmentation to connect isolated areas.
- Adding attention mechanisms (e.g., GAT) to prioritize informative neighbors.

## 2. Overfitting in GNNs
Overfitting happens when a model is too complex — it learns not just the general pattern, but also the noise in the training data.

- This leads to great performance on the training data but poor performance on new/unseen data.
- Overfitting is a sign of low bias but high variance.


### 2.1 ....



## Tests done on train/test splits
**Baseline GCN**
|Split| Pearson R | RMSE | MAE |
|-----|-----------|------|-----|
|80/20| Pearson R | RMSE | MAE |
|60/40 | Pearson R | RMSE | MAE |
|40/60| Pearson R | RMSE | MAE |
|20/80| Pearson R | RMSE | MAE |

**Baseline GAT**
|Split| Pearson R | RMSE | MAE |
|-----|-----------|------|-----|
|80/20| Pearson R | RMSE | MAE |
|60/40 | Pearson R | RMSE | MAE |
|40/60| Pearson R | RMSE | MAE |
|20/80| Pearson R | RMSE | MAE |