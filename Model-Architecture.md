**Big picture**

1. Train model on 80% nodes (train_mask).
  > Learn meaningful patterns in data.
2. Measure test loss (MSE, R²) on 20% nodes (test_mask).
  > Estimate generalization ability.
3. Apply model to all nodes for visualization/mapping.
  > Simulate real-world usage where you want predictions everywhere.