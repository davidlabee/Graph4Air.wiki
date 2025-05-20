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


<hr>

<h3>🔍 Definitions</h3>

Term | Description
-- | --
Transductive Learning | The GNN sees the entire graph (all nodes and edges) during training. It only uses labels for a subset of nodes and predicts labels for unlabeled nodes in the same graph.
Inductive Learning | The GNN is trained on one or more graphs and then evaluated on completely unseen graphs or subgraphs. The model never sees the test nodes or their edges during training.


<hr>
<h3>✅ Recommended Practice in Transductive K-Fold GNNs</h3>
<p>To properly evaluate GNNs in a transductive setting (like node-wise K-Fold CV):</p>
<ol>
<li>
<p><strong>Keep full graph structure</strong> (<code inline="">edge_index</code>) — don’t fragment the graph.</p>
</li>
<li>
<p><strong>Mask the features of test nodes</strong> during training:</p>
<pre><code class="language-python">x_masked = data.x.clone()
x_masked[data.test_mask] = 0.0
</code></pre>
<p>This ensures test nodes do not influence neighboring training nodes.</p>
</li>
<li>
<p><strong>Mask the loss function</strong> to only use training nodes:</p>
<pre><code class="language-python">loss = loss_fn(pred[data.train_mask], y[data.train_mask])
</code></pre>
</li>
</ol>
<hr>
<h2>✅ Summary</h2>
<ul>
<li>
<p>We're using <strong>transductive learning</strong>, meaning we train and evaluate on the <strong>same graph</strong>, but using separate sets of labeled nodes.</p>
</li>
<li>
<p>To ensure fair evaluation and <strong>prevent information leakage</strong>, we:</p>
<ul>
<li>
<p>Mask the <strong>targets</strong> using <code inline="">train_mask</code>/<code inline="">test_mask</code>.</p>
</li>
<li>
<p>Mask the <strong>features of test nodes</strong> during training to block leakage via message passing.</p>
</li>
</ul>
</li>
<li>
<p>Optionally, edge masking can be used for stricter control, but it’s often not required if feature masking is done properly.</p>
</li>
</ul>
<p>Let me know if you'd like this turned into a markdown cell for your Colab notebook or paper!</p></body></html><!--EndFragment-->
</body>
</html>