<html>
<body>
<hr>
<h2>🧠 Transductive vs Inductive Learning in GNNs</h2>
<p>In Graph Neural Networks (GNNs), understanding the difference between <strong>transductive</strong> and <strong>inductive</strong> learning is essential for designing proper experiments and generalization strategies.</p>
<hr>
<h3>🔍 Definitions</h3>

Term | Description
-- | --
Transductive Learning | The GNN sees the entire graph (nodes and edges) during training. It only uses labels for a subset of the nodes and predicts on the unlabeled nodes in the same graph.
Inductive Learning | The GNN is trained on one or more graphs and evaluated on completely unseen graphs or subgraphs. No test node or its edges are seen during training.


<!--StartFragment--><html><head></head><body>
Masking Strategy | What It Does | Purpose
-- | -- | --
Target Masking Only | loss_fn is computed only on train_mask nodes | Prevents label leakage, but does not stop test info leaking via neighbors
Feature Masking of Test Nodes | Set test nodes’ features to 0 (or another neutral value) during training | Prevents test nodes from sending meaningful info during aggregation
Edge Masking (optional) | Remove edges connected to test nodes during training | More strict; prevents any message passing from/to test nodes

</body></html><!--EndFragment-->
</body>
</html>
</body>
</html>