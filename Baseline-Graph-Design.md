We construct a graph-based representation of the road network using the GeoJSON dataset provided by our supervisors. Each road segment becomes a node, and edges are created between segments that physically touch based on their geometry. This spatial connectivity ensures that the graph reflects real-world road adjacency.

Before modeling, we optionally extract a **manageable subset** of the network by:

* Selecting a central segment,
* Expanding to include neighboring segments that touch the current subset,
* Continuing until we reach a fixed number of connected segments (e.g., 1500) or no further connections are found.

To improve data quality, we address **missing target values** (NO2d) using a simple imputation strategy:

* Short connected chains of missing values (up to a few segments) are filled with the average of their neighboring target values.
* Chains that are too long or isolated (i.e., surrounded by other missing segments) are dropped to avoid unreliable imputations.

The resulting cleaned graph and GeoDataFrame are saved for downstream graph learning tasks.

**Mean Imputation on chains with length <= 3**

- ✅ Imputed 982 nodes using neighbor-based chain mean.
- 🗑️ Dropped 949 nodes in 168 regions.

![image](https://github.com/user-attachments/assets/8b73210d-c54a-4a80-860c-8a264efbedb5)



### **(optional)**: Building a Connected Road Network

We start by loading the original GeoJSON file containing thousands of road segments in a city. Each segment represents a geometry (like a polyline) with additional features such as traffic or environmental indicators. For our first implementation we focus our analysis, we extract a connected subgraph of 1500 segments. This is done by:

- Selecting a road segment from the middle of the dataset,
- Expanding outward by including segments that physically touch the current area,
- Stopping when we’ve gathered 1500 connected segments.

This gives us a smaller area of the city where road segments are still meaningfully connected. Later we will focus on expanding our model to the entire dataset.

***