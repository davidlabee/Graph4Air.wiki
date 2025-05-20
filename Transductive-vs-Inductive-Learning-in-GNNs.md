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
Target Masking Only | loss is computed only on train_mask nodes | Prevents label leakage, but does not stop test info leaking via neighbors
Feature Masking of Test Nodes | Set test nodes’ features to 0 (or another neutral value) during training | Prevents test nodes from sending meaningful info during aggregation

</body></html><!--EndFragment-->

The goal is purely interpolation (predicting missing values inside a single graph), then yes — Target Masking Only is a common and acceptable practice.
But it’s only fair if you acknowledge that some leakage is allowed by design and your goal is not to test out-of-sample generalization.


</body>
</html>
