# 🧠 Baseline Model Architecture

This page describes the architecture and training pipeline used for our baseline Graph Neural Network models, focusing on the prediction of NO₂ levels over a spatially connected road network.

We implement two models:

* **Graph Convolutional Network (GCN)**
* **Graph Attention Network (GAT)**

Both models are built using PyTorch Geometric and trained on a static graph of road segments. The graph construction process is described in detail on the [[Baseline Graph Design]] page.

---

## 🧪 Step 1: Loading the Data

We begin by loading the GeoJSON dataset using `geopandas` to create a GeoDataFrame. This includes road segment geometries and attributes used for feature extraction and modeling. We also load the corresponding Baseline Graph which was created in an earlier step.

---

## ⚙️ Step 2: Feature Scaling and Quality Checks

Before modeling standardize all input features using `StandardScaler` (zero mean, unit variance),


---

## 🔄 Step 3: Train / Validation / Test Splits

To ensure robust model development, we split the data as follows:

* **85% of nodes** are used for model development (training + validation),
* **15% of nodes** are held out as a test set for final performance evaluation.

Inside the 85% training portion:

* We apply **5-fold cross-validation** to simulate unseen data,
* One fold is used for validation; four folds for training,
* This helps tune hyperparameters and monitor for overfitting.

---

## 🧠 Step 4: GNN Architectures

### GCN (Baseline 1)

* A 3-layer Graph Convolutional Network (`GCNConv`),
* Uses ReLU activations, dropout for regularization,
* Trains over 200 epochs with early stopping (optional),
* Evaluated using MSE and R² on validation and test sets.

### GAT (Baseline 2)

* A 3-layer Graph Attention Network (`GATConv`) with multi-head attention,
* Uses the same pipeline and training configuration as GCN,
* Designed to capture spatial heterogeneity via learned attention weights.

---

## 🎯 Step 5: Hyperparameter Tuning

We perform grid search over the following parameters:

* Hidden layer size (e.g., 16, 32, 64),
* Learning rate (e.g., 0.001, 0.005, 0.01),
* Dropout rate (e.g., 0.2, 0.4, 0.6),
* Number of attention heads (for GAT only)

The optimal configuration is selected based on average validation performance across the k-fold splits.

---

## 🧪 Step 6: External Validation with Palmes Tubes

For external validation, we use NO₂ measurements from **Palmes tubes**:

* Tube locations are manually matched to road segments in the graph, see [[Tubes Validation]],
* We compare our predictions for these matched road segments to the NO₂ values for these tubes,
* This external set is **not used** during training or tuning.

This setup provides a second, realistic benchmark for generalization.

---

## 📉 Step 7: Loss Function and Metrics

The models are trained to minimize:

* **Loss**: Mean Squared Error (MSE)

We report the following evaluation metrics:

* **R² (coefficient of determination)**
* **Pearson correlation coefficient (ρ)**
* **Mean Absolute Error (MAE)**
* **Root Mean Squared Error (RMSE)**

---

## ⚙️ Step 8: Training Notes

* Training is done using the **Adam optimizer**,
* Batch processing is not required due to full-graph training,
* If `cuda` is available, training is done on GPU,
* Final internal validation model is re-trained on **all training + validation nodes** before testing.
* Final full model is re-trained on **all training + validation + test nodes** before creating the road segments NO₂ map. 

