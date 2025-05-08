**🧭 Baseline Graph Design**

We construct a graph-based representation of the road network using the GeoJSON dataset provided by our supervisors. Each road segment becomes a node, and edges are created between segments that physically touch based on their geometry. This spatial connectivity ensures that the graph reflects real-world road adjacency.

Before modeling, we optionally extract a **manageable subset** of the network by:

* Selecting a central segment,
* Expanding to include neighboring segments that touch the current subset,
* Continuing until we reach a fixed number of connected segments (e.g., 1500) or no further connections are found.

To improve data quality, we address **missing target values** (NO2d) using a simple imputation strategy:

* Short connected chains of missing values (up to a few segments) are filled with the average of their neighboring target values.
* Chains that are too long or isolated (i.e., surrounded by other missing segments) are dropped to avoid unreliable imputations.

The resulting cleaned graph and GeoDataFrame are saved for downstream graph learning tasks.


SOME VISUAL