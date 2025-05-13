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
|Split| Pearson R | RMSE | MAE | Error plot |
|-----|-----------|------|-----|------------|
|80/20|0.71|8.81|6.30|![image](https://github.com/user-attachments/assets/b7b47a08-9591-4e8c-8a47-185b86cdb3ce)|
|60/40|0.72|8.76|6.26|![image](https://github.com/user-attachments/asets/0ca20589-092a-423c-b4c5-0bb19aecc024)|
|40/60|0.71|8.73|6.25|![image](https://github.com/user-attachments/assets/8e67f38d-4dc6-4a0f-8a48-7ed2f91571b0)|
|20/80|0.71|8.80|6.28|![image](https://github.com/user-attachments/assets/489388eb-037e-4320-bfe3-517c4d438605)|

**Baseline GAT**
|Split| Pearson R | RMSE | MAE | Error plot |
|-----|-----------|------|-----|------------|
|80/20|0.76|8.18|5.79|![image](https://github.com/user-attachments/assets/b23419f9-7a35-4c1d-a6e9-9d5a9f3d5fb7)|
|60/40|0.76|8.17|5.77|![image](https://github.com/user-attachments/assets/1c263980-5b2e-4deb-8086-04eec8914303)|
|40/60|0.76|8.14|5.76|![image](https://github.com/user-attachments/assets/c796f1d7-1547-4cc1-887c-4bbafb490813)|
|20/80|0.75|8.24|5.81|![image](https://github.com/user-attachments/assets/f734a129-60d2-4a73-98f9-27039d439946)|