![image](https://github.com/user-attachments/assets/9b77bede-f43f-429a-b9e0-35396ffe2e3c)

- `x`: Node feature matrix extracted from the GeoDataFrame (one row per segment)
- `edge_index`: Edge list defining how nodes (segments) are connected
- The model uses `x` and `edge_index` assuming that the row index in `x` matches the node ID in `edge_index`


### 🗺️ Step 1 **(optional)**: Building a Connected Road Network

Now that we have thought about some potential challenges we can start working on the model. We start by loading a GeoJSON file containing thousands of road segments in a city. Each segment represents a geometry (like a polyline) with additional features such as traffic or environmental indicators. For our first implementation we focus our analysis, we extract a connected subgraph of 1500 segments. This is done by:

- Selecting a road segment from the middle of the dataset,
- Expanding outward by including segments that physically touch the current area,
- Stopping when we’ve gathered 1500 connected segments.

This gives us a smaller area of the city where road segments are still meaningfully connected. Later we will focus on expanding our model to the entire dataset.

***

### ⚙️ Step 2: Feature Scaling and Distribution Checks

We prepare our input features:

- Standardize the feature values using `StandardScaler` to ensure zero mean and unit variance,
- Plot histograms of the scaled features and the target variable (NO₂),
- This helps verify the data quality and prepares it for neural network training.

***

### 🧱 Step 3: Graph Construction for PyTorch Geometric

Next, we turn the road network into a graph suitable for training GNNs:

- **Nodes**: each road segment,
- **Edges**: created between segments that touch each other,
- **Node Features**: scaled attributes like traffic,
- **Target**: NO₂ level for each segment.

We also impute some of the **missing values**
 - We handle missing target values by identifying connected chains of missing nodes, imputing short(<=3) chains using the mean of neighboring known values, and dropping larger disconnected regions. This we will be training/testing our model on the imputed nodes but **not on the dropped nodes**.

We convert everything into PyTorch Geometric’s `Data` format and create a **train-test split** at the node level:
- 80% of nodes are used for training,
- 20% are held out for testing model generalization.

This setup allows us to train GNNs that learn from the graph structure.

***

### 🧠 Step 4: Baseline 1 - GCN Model

We define and train a **Graph Convolutional Network (GCN)**:

- It uses three GCN layers to propagate information through the graph,
- Trains over 200 epochs on training nodes,
- Evaluation is done using MSE and R² on test nodes only,
- The model’s performance is visualized using:
  - Loss curves (train vs. validation),
  - Scatter plot of predicted vs. actual NO₂ levels,
  - Spatial maps of predicted NO₂ levels across the network.

Importantly, after evaluation, we apply the model to all nodes, not just test nodes. (Even though evaluation metrics only use test data.)

***

### 🧠 Step 5: Baseline 2 - GAT Model

We then explore a more powerful model — the **Graph Attention Network (GAT)**:

- Uses attention mechanisms to weigh neighbor contributions,
- Has three GATConv layers with multi-head attention,
- Follows the same training, evaluation, and visualization flow as the GCN.

The goal is to compare whether GAT better captures complex spatial patterns in NO₂ distribution compared to GCN.

***

### 🧪 Step 6: Visualizing Predictions and Errors

Finally, we generate **geospatial visualizations**:

* Maps of actual vs predicted NO₂ values across the road network,
* Error maps using a diverging color scale (red = overprediction, blue = underprediction),
* These maps offer a powerful way to interpret model quality spatially and identify hotspots

***
