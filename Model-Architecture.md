## General GNN workflow

1. Train model on 80% nodes (train_mask).
> Learn meaningful patterns in data.
2. Measure test loss (MSE, R²) on 20% nodes (test_mask).
> Estimate generalization ability.
3. Apply trained model to all nodes for visualization/mapping.
> Simulate real-world usage where you want predictions everywhere.

## 🧪 NO₂ Prediction Using Graph Neural Networks: A Full Pipeline Overview

This project presents a complete geospatial machine learning pipeline for predicting NO₂ concentrations using **Graph Neural Networks (GNNs)**. It combines real-world spatial data, graph theory, and deep learning to model air pollution more accurately across a road network.

***

### 🗺️ Step 1: Building a Connected Road Network

We start by loading a GeoJSON file containing thousands of road segments in a city. Each segment represents a geometry (like a polyline) with additional features such as traffic or environmental indicators. To focus our analysis, we extract a **connected subgraph** of 1500 segments. This is done by:

- Selecting a road segment from the middle of the dataset,
- Expanding outward by including segments that **physically touch** the current area,
- Stopping when we’ve gathered 1500 connected segments.

This gives us a **realistic, spatially coherent area** of the city where road segments are meaningfully connected.

***

### ⚙️ Step 2: Feature Scaling and Distribution Checks

Once we’ve defined our study area, we prepare our input features:

- Standardize the feature values using `StandardScaler` to ensure zero mean and unit variance,
- Plot histograms of the scaled features and the target variable (NO₂),
- This helps verify the data quality and prepares it for neural network training.

***

### 🧱 Step 3: Graph Construction for PyTorch Geometric

Next, we turn the road network into a graph suitable for training GNNs:

- **Nodes**: each road segment,
- **Edges**: created between segments that **touch** each other,
- **Node Features**: scaled attributes like traffic or sensor readings,
- **Target**: NO₂ level for each segment.

We convert everything into PyTorch Geometric’s `Data` format and create a **train-test split** at the node level:
- 80% of nodes are used for training,
- 20% are held out for testing model generalization.

This setup allows us to train GNNs that learn from the graph structure.

***

### 🧠 Step 4: Baseline 1 - GCN Model

We define and train a **Graph Convolutional Network (GCN)**:

- It uses two GCN layers to propagate information through the graph,
- Trains over 200 epochs on training nodes,
- Evaluation is done using MSE and R² on test nodes only,
- The model’s performance is visualized using:
  - Loss curves (train vs. validation),
  - Scatter plot of predicted vs. actual NO₂ levels,
  - Spatial maps of predicted NO₂ levels across the network.

Importantly, **after evaluation**, we apply the model to **all nodes**, not just test nodes. This is standard practice when generating **real-world predictions and spatial visualizations** — even though evaluation metrics only use test data.

***

### 🧠 Step 5: Baseline 2 - GAT Model

We then explore a more powerful model — the **Graph Attention Network (GAT)**:

- Uses attention mechanisms to weigh neighbor contributions,
- Has three GATConv layers with multi-head attention,
- Follows the same training, evaluation, and visualization flow as the GCN.

The goal is to compare whether GAT better captures complex spatial patterns in NO₂ distribution compared to GCN.

***

### 🗺️ Step 6: Visualizing Predictions and Errors

Finally, we generate **geospatial visualizations**:

* Maps of **actual vs predicted NO₂** values across the road network,
* **Error maps** using a diverging color scale (red = overprediction, blue = underprediction),
* These maps offer a powerful way to **interpret model quality spatially** and identify hotspots
