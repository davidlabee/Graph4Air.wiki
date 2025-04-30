## 🚧 Thesis Goal: Exploring Spatial Aggregation in Road Segment Graphs

The goal of this thesis is to understand how the **spatial resolution of road segment graphs** affects the performance of Graph Neural Networks (GCNs and GATs) for predicting air pollution. 

We start with a **fine-grained graph**, where each node represents a 50m road segment. The idea is to **coarsen** this graph to test other aggregation levels — such as 100m, 200m, or 500m — and see how the model’s ability to learn and generalize changes.

By building multiple versions of the graph at different resolutions, we aim to answer:
- Does coarsening improve performance by reducing noise or over-smoothing?
- Is there an optimal segment size for pollution prediction?
- Can multi-resolution approaches combine the best of both fine and coarse views?

---

## 🧱 Approaches to Aggregating Road Segments

There are different ways to group or merge 50m road segments into larger units:

### 1. **Index-Based Grouping**
- Merge every *n* consecutive rows (e.g., 4×50m → 200m).
- Simple but risky — assumes the order of rows matches spatial order, which is not always true.

### 2. **Distance-Based Sorting**
- Sort all segments by distance from a starting point (e.g., segment centroid distance), then group them.
- Better than random order, but may not preserve connectivity in complex road networks.

### 3. **Clustering-Based Aggregation**
- Use spatial clustering (e.g., DBSCAN, KMeans) or grid-snapping to group segments within a certain radius.
- Allows flexibility but might break natural road continuity.

### 4. **Touch-Based Growing (Used in This Project ✅)**
- Start from one segment and grow a group by adding nearby **touching segments**.
- Stops when a group reaches a target size (e.g., 4 segments = ~200m).
- Preserves spatial continuity and real-world road shapes.

---

## 🧪 The `coarsen_by_touching()` Function (Current Method)

The coarsening method we use is a **touch-based, greedy grouping algorithm**. Here's how it works:

1. **Start with a single 50m road segment**
2. Grow a group by **adding touching neighbors**
3. Stop when the group reaches a target size (e.g., 4 segments)
4. Repeat for all unvisited segments

### Additional features:
- Groups of only 1 segment (singleton groups) are optionally **merged into the nearest larger group**
- Feature values (e.g., pollution, traffic) are **averaged across the group**
- The final result is a new GeoDataFrame with:
  - One row per coarsened unit
  - A `group_size` column (how many segments it contains)
  - A merged geometry
- Optionally: the function can **plot the result** and return **group mappings**

This approach allows us to build **graph-ready inputs** at 100m, 200m, or 500m resolution while keeping the real-world spatial structure intact.

---
