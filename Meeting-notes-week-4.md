## 🗒️ Last Meeting’s Feedback

- **Graph Augmentation**: Avoid over-densifying the graph; ensure new edges reflect functional similarity while preserving spatial structure.  
- **GAT vs. GCN**: GAT outperforms GCN; investigate why attention helps in this context.  
- **Train/Test Splitting**: Random splits may not fit the use case; focus on spatial interpolation and map quality over raw accuracy.  
- **Aggregation**: Consider the road segment aggregation for hierarchical models; multi-graph by road type may be a faster alternative.  
- **Baseline Documentation**: Clearly describe and justify baseline models and evaluation choices in the wiki.

--- 
## 🗒️ Progress

**Progress Pieter:**
- Thought about the general GNN workflow -> [[Thinking about the Model Architecture]]
- Worked on the Model Architecture page for the Baseline Models -> [[Initial Baseline Model Architecture]]
- Created graph on a different aggregation level. Progress and thougts -> [[Pieter's Graph Design]]

**Progress David:**
- Worked on drafting and refining the introduction section of the thesis report in LaTeX.
- Conducted additional literature research on graph structure augmentation techniques, with a focus on similarity-based edge addition and spatial graph applications.
- Attempted to run multiple parameter configurations of the graph augmentation method on the full Amsterdam road network.
- Identified computational limitations when comparing all node pairs; kernel crashed repeatedly due to memory constraints.
- Developed and implemented a more efficient approach where only node pairs within the specified spatial range are compared. But still waiting a long time for results.

--- 
## 🗒️ New Meeting Notes

**Notes for David:**
- David's idea: create clusters of nodes to optimize the feature similarity augmentation
- Zhendong can give access to multiple cpu cores. This could be useful for David.
- Zhendong: parallelize the similarity function.
- Zhendong: rather than optimize by leaving nodes out we should find similarity between ALL pairs of nodes.

**Notes for Pieter:**
- ...

**General notes:**
- ...

