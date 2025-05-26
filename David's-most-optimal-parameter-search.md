
# Hyperparameter Tuning with Optuna for Graph Neural Networks (GCN & GAT)

This document explains the hyperparameter tuning strategy using **Optuna** for optimizing GCN and GAT models in predicting NO₂ levels over road segments. It includes outlier handling, graph augmentation, model training, evaluation, and results.

---

## 📌 Step 1: Outlier Detection and Classification

Before model training, we identify and handle spatial outliers in the NO₂ measurements.

### Detection

- Each road segment is compared to the mean NO₂ value of its neighbors (within 1-hop in the graph).
- The **residual** between a segment's value and its neighbors' mean is computed.
- Outliers are those where the residual exceeds a **threshold × MAD (Median Absolute Deviation)**.
- The threshold can differ based on road type:
  - Highways (`TRAFMAJOR > 20,000`): threshold = **9.0**
  - Others: threshold = **5.0**

### Classification

Each outlier is classified as an **error** or a **real extreme** using 3 heuristics:

1. **Palmes Tube Comparison**  
   Nearby official Palmes tube NO₂ measurements (within 50m) are compared.  
   If the outlier is > 2× the Palmes value → classified as **error**.

2. **Neighborhood Agreement**  
   If most neighbors within 200m also have high NO₂ → classified as **real extreme**.

3. **Traffic-based Prediction**  
   A linear model trained on `TRAFNEAR` → `NO2d`.  
   If prediction error > 3× RMSE → **error**, else **real extreme**.

Only **non-error segments** are used in training to avoid bias.

---

## 🧠 Step 2: Graph Construction and Augmentation

A graph is created where nodes are road segments and edges represent physical connections or added similarity links:

- **Base Graph**: Built from spatial adjacency (segments touching).
- **Augmented Edges**:  
  - Based on land use features (grouped).
  - Top-N nodes with highest intensity in a group are selected.
  - KNN is applied on their normalized feature vectors.
  - Pairs are added as new edges if:
    - Cosine similarity exceeds threshold.
    - Physical distance is between min and max bounds.
    - Nodes aren't too close in original graph (by hop distance).
    - Edge limits per node and global max edge constraints are respected.

---

## 🧪 Step 3: Model Training & Evaluation

Two GNN architectures were used:

- **GCN**: Graph Convolutional Network with 3 layers.
- **GAT**: Graph Attention Network with 3 layers and 2 heads.

### Optuna Optimization

Optuna is used to optimize hyperparameters like:

- `top_n`: number of high-intensity nodes per group
- `neighbors`: number of KNN neighbors
- `sim_thresh`: similarity threshold for adding edges
- `min_dist`, `max_dist`: spatial bounds for edge creation
- `hop_thresh`: how close nodes can be in original graph
- `max_edges`: global cap on new edges
- `per_node_cap`: edge cap per node

#### Why Optuna?

Optuna uses:

- **TPE (Tree-structured Parzen Estimator)**: a Bayesian optimizer that models promising vs. unpromising hyperparameter regions.
- **Early Stopping (Pruning)**: unpromising trials are aborted early (e.g., using `HyperbandPruner`) to save time.

This makes Optuna efficient for exploring large, high-dimensional spaces with limited resources.

---

## 🏆 Results Summary

Trials were run for both models with 50 iterations each. After tuning:

- Best **GCN** and **GAT** parameter sets were selected.
- External validation was done against Palmes tubes.
- Final models were trained and predictions were saved in a GeoJSON.

Check the [optuna_trials_with_model.csv](optuna_trials_with_model.csv) file for detailed trial results.

---

## ✅ Output

Final predictions for `NO2_pred_GCN` and `NO2_pred_GAT` were stored in:

```
/content/drive/MyDrive/Universiteit Utrecht/Thesis/outputs/road_segments_with_predictions_optuna.geojson
```
