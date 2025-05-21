<html>
<body>
<!--StartFragment--><html>
<p>We construct a graph-based representation of the road network using the GeoJSON dataset provided by our supervisors. Each <strong>road segment becomes a node</strong>, and <strong>edges are created between segments that physically touch</strong> based on their geometry. This spatial connectivity ensures that the graph reflects real-world road adjacency, allowing message passing in the Graph Neural Network (GNN) to align with plausible pollutant dispersion patterns across neighboring roads.</p>
<hr>
<h2>🔍 Node Definition</h2>
<p>Each node in the graph corresponds to a <strong>50-meter road segment</strong>. This granularity captures localized pollution measurements while preserving the spatial resolution necessary for meaningful GNN learning.</p>
<p>Each node is associated with:</p>
<ul>
<li>
<p>Pollution features (e.g., average NO₂ level)</p>
</li>
<li>
<p>Contextual features (e.g., segment length, road type)</p>
</li>
<li>
<p>Temporal aggregation (if applicable)</p>
</li>
</ul>
<hr>
<h2>🔗 Edge Construction</h2>
<p>Edges are constructed by evaluating <strong>spatial intersection</strong> between line geometries in the GeoJSON file. If two segments touch at any point (including endpoints), an undirected edge is formed between them.</p>
<p><strong>Implementation Details:</strong></p>
<ul>
<li>
<p>Spatial joins and buffering via <code inline="">GeoPandas</code> and <code inline="">Shapely</code></p>
</li>
<li>
<p>Performance optimization using spatial indexing (e.g., R-trees)</p>
</li>
<li>
<p>Deduplication of edges and removal of self-loops</p>
</li>
</ul>
<p>The resulting graph is denoted as:</p>
<pre><code>G = (V, E)
V = set of road segments (~ N segments)
E = edges between spatially adjacent segments
</code></pre>
<hr>
<h2>📈 Graph Statistics</h2>

Metric | Value (Example)
-- | --
Number of Nodes | ?
Number of Edges | ?
Average Node Degree | ?
Largest Connected Component | ?% of nodes


<blockquote>
<p><em>Note: Values are indicative and based on a representative city dataset.</em></p>
</blockquote>
<hr>
<h2>📌 Design Rationale</h2>
<p>The baseline design prioritizes <strong>real-world interpretability</strong> and <strong>data fidelity</strong>:</p>
<ul>
<li>
<p>Spatial adjacency directly reflects how pollution can propagate across roads.</p>
</li>
<li>
<p>Graph is <strong>static</strong>, simplifying the training and evaluation pipeline.</p>
</li>
<li>
<p>This design serves as a reference point for advanced alternatives (e.g., feature-based edges, multi-resolution graphs, or dynamic topologies).</p>
</li>
</ul>
<hr>
<h2>✅ Advantages</h2>
<ul>
<li>
<p>Simple and intuitive construction</p>
</li>
<li>
<p>Preserves real-world road topology</p>
</li>
<li>
<p>Aligns with expected pollutant diffusion</p>
</li>
</ul>
<hr>
<h2>⚠️ Limitations</h2>
<ul>
<li>
<p>Cannot capture semantically similar but non-touching roads (e.g., parallel lanes)</p>
</li>
<li>
<p>Lacks long-range edge connections unless manually added</p>
</li>
</ul>
</body></html><!--EndFragment-->
</body>
</html>