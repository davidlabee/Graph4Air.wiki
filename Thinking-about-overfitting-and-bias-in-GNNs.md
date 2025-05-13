# Biases in GNNs

**What Is Bias?**

Bias refers to the model’s assumptions that simplify learning. In simple terms:

- High bias means the model is too simple — it underfits the data.

- Example: A linear model trying to fit a curved relationship.

### Inductive bias of GNNs

GNNs assume that nearby nodes share similar properties (homophily). This bias toward local smoothness is built-in.

**This can lead to:**
- Oversmoothing: node representations become too similar across layers
- Bias toward dominant node types (e.g., over-represented neighborhoods)

**Handling:**
- Limit number of layers (e.g., 2–3 for most tasks)
- Use residual connections or Jumping Knowledge to preserve diverse signals

### Message Passing Bias

GNNs pass information only along edges.

**This can lead to:** 
— Isolated node regions are poorly learned.
- Some edges can act as “shortcuts” and potentially spread noise.

Handling:
- Graph augmentation to connect isolated areas.
- Adding attention mechanisms (e.g., GAT) to prioritize informative neighbors.