# 🔧 Model Hyperparameter Tuning Report

This document summarizes the **Optuna-based hyperparameter optimization** of GCN and GAT models on spatial NO₂ data.

---

## ⚙️ How Hyperparameter Tuning Works

### 🎯 Goal
The goal is to **optimize model-specific parameters** of the GCN and GAT neural networks using **Optuna**, given a fixed augmented graph structure (constructed earlier using best-known parameters).

---

### 🔍 What We Tune

For each trial in Optuna, a different set of model hyperparameters is tested. These include:

| Parameter        | Description |
|------------------|-------------|
| `num_layers`     | The number of layers in the GNN model. Deeper networks may capture more complex patterns but risk overfitting. Range: **2 to 4**. |
| `hidden_units`   | Number of hidden units per layer (feature dimension inside the network). Options: **16, 32, 64**. |
| `dropout`        | Dropout rate to prevent overfitting during training. Range: **0.0 to 0.5**. |
| `learning_rate`  | Controls how fast the model learns. Too high can cause instability; too low can slow convergence. Range: **1e-4 to 1e-2** (log-scaled). |
| `weight_decay`   | L2 regularization strength to penalize large weights (also helps reduce overfitting). Range: **1e-5 to 1e-3** (log-scaled). |
| `activation`     | Activation function used in each layer. Options: **`relu`** or **`elu`**. |

---

### 🧪 Evaluation Setup

1. **Fixed Graph Structure**  
   The graph is constructed once using the best augmentation parameters:
   - `best_graph_params_1` for **GCN**
   - `best_graph_params_2` for **GAT**

2. **Data Splitting**  
   - 80% of nodes with valid NO₂ labels are randomly assigned to the training set.
   - 20% are used for testing.
   - Outliers (identified using spatial residuals) are excluded from the training set to improve robustness.

3. **Model Initialization**  
   For each trial, a model is initialized using the sampled hyperparameters from Optuna.

4. **Training**  
   - The model is trained for **100 epochs** using the **Adam optimizer**.
   - Loss function: **Mean Squared Error (MSE)**.
   - Dropout is applied during training, as specified by the current trial.

5. **Evaluation Metric**  
   After training, the **Root Mean Squared Error (RMSE)** is computed on the test set.  
   This RMSE score is what **Optuna minimizes** to find the best configuration.

---

### 🤖 Why Optuna?

Optuna is chosen because it offers:

- ✅ **Efficiency**: Uses **Tree-structured Parzen Estimator (TPE)**, a Bayesian optimization method that intelligently explores the parameter space.
- ✅ **Flexibility**: Handles a mix of continuous, discrete, and categorical parameters seamlessly.
- ✅ **Scalability**: Can be parallelized or used with **pruners** to stop bad trials early.
- ✅ **Transparency**: Provides a clear record of each trial's parameters and resulting performance.

---

## 🎻 RMSE Distribution by Model

![Violin Plot]
![image](https://github.com/user-attachments/assets/fa027647-3b35-474a-bb32-62877b6ee3b6)


---

## 🏆 Top 5 Trials – GCN
|   trial |   RMSE |   num_layers |   hidden_units |   dropout |   learning_rate |   weight_decay | activation   |
|--------:|--------:|-------------:|---------------:|----------:|----------------:|---------------:|:-------------|
|      11 | 8.50311 |            4 |             64 |  0.333669 |      0.009974   |    0.000852712 | elu          |
|      22 | 8.52098 |            4 |             64 |  0.364121 |      0.0069868  |    1.68832e-05 | elu          |
|      44 | 8.52363 |            4 |             64 |  0.314075 |      0.00989999 |    5.0337e-05  | relu         |
|      13 | 8.53971 |            4 |             64 |  0.2924   |      0.00940753 |    1.90265e-05 | elu          |
|      32 | 8.56549 |            4 |             64 |  0.347641 |      0.00991175 |    1.4511e-05  | elu          |

---

## 🏆 Top 5 Trials – GAT
|   trial |   RMSE |   num_layers |   hidden_units |    dropout |   learning_rate |   weight_decay | activation   |
|--------:|--------:|-------------:|---------------:|-----------:|----------------:|---------------:|:-------------|
|      11 | 7.81174 |            4 |             64 | 0.00139557 |      0.00926987 |    0.000956859 | relu         |
|      13 | 7.83487 |            4 |             64 | 0.0942975  |      0.00978547 |    0.000796306 | relu         |
|      12 | 7.85961 |            4 |             64 | 0.0159049  |      0.00988458 |    0.00095301  | relu         |
|      22 | 8.00237 |            4 |             64 | 0.0074756  |      0.00988083 |    0.000962459 | relu         |
|      33 | 8.03097 |            4 |             64 | 0.00956214 |      0.00713489 |    0.000995029 | relu         |


---

📊 **Conclusion**

- GAT models outperformed GCN in this tuning round.
- Best GAT models achieved **RMSE < 8.0**.
- Common optimal settings included 4 layers, 64 hidden units, low dropout, and high learning rate.
