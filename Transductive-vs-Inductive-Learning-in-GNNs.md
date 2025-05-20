<html>
<head>
    <style>
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            margin: 40px;
        }
        h2, h3 {
            color: #2C3E50;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 1em;
        }
        th, td {
            padding: 12px;
            border: 1px solid #ccc;
            text-align: left;
            vertical-align: top;
        }
        hr {
            border: none;
            border-top: 1px solid #ccc;
            margin: 2em 0;
        }
    </style>
</head>
<body>

<hr>
<h2>Transductive vs Inductive Learning in Graph Neural Networks (GNNs)</h2>
<p>
Understanding the distinction between <strong>transductive</strong> and <strong>inductive</strong> learning is essential when designing experiments and evaluating generalization strategies in Graph Neural Networks (GNNs).
</p>
<hr>

<h3>Learning Paradigms</h3>
<table>
    <tr>
        <th>Term</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><strong>Transductive Learning</strong></td>
        <td>
            The GNN has access to the entire graph structure (nodes and edges) during training. 
            It uses labels from a subset of nodes and predicts the labels of the remaining (unlabeled) nodes within the same graph.
        </td>
    </tr>
    <tr>
        <td><strong>Inductive Learning</strong></td>
        <td>
            The GNN is trained on one or more graphs and is evaluated on completely unseen graphs or subgraphs. 
            Neither test nodes nor their edges are visible during training.
        </td>
    </tr>
</table>

<h3>Masking Strategies in Transductive Learning</h3>
<p>
In transductive setups, masking strategies are used to avoid information leakage from test nodes during training. The following table outlines common approaches:
</p>
<table>
    <tr>
        <th>Masking Strategy</th>
        <th>What It Does</th>
        <th>Purpose</th>
    </tr>
    <tr>
        <td><strong>Target Masking Only</strong></td>
        <td>Loss is computed only on nodes included in the training mask.</td>
        <td>Prevents label leakage, but does not stop test node information from leaking through message passing.</td>
    </tr>
    <tr>
        <td><strong>Feature Masking of Test Nodes</strong></td>
        <td>Test node features are set to zero or a neutral value during training.</td>
        <td>Prevents test nodes from contributing meaningful information to neighboring training nodes.</td>
    </tr>
</table>

<h3>Interpolation Scenario</h3>
<p>
When the goal is purely interpolation — that is, predicting missing labels within a single known graph — applying only target masking is a commonly accepted and practical approach. 
However, it is important to acknowledge that this setup allows for some degree of information flow from test nodes to training nodes through shared edges. 
Such leakage is acceptable only if the objective is not to measure out-of-sample generalization, but rather to leverage all available structure and features to fill in missing values within the same graph.
</p>

</body>
</html>

