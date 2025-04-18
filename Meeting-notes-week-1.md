# 🗓️ Meeting Notes – 15 April 2025, 15:00

## 👥 Attendees
- David  
- Pieter  
- Zhendong  
- Jules  

---

## 🧠 Discussion Points

### 📘 1. GitHub Wiki Structure
- David and Pieter created a GitHub Wiki for the project.
- It includes:
  - A short introduction
  - A section added by Pieter on Literature Overview
  - A section added by David with potential graph structures to be used in the modeling process

---

### 🔍 2. Literature Insights
- There is limited prior work directly aligned with our topic.
- The most relevant study was conducted in **New York**, where car trajectory data was used to model air pollution using a graph-based approach.

---

## 🧱 3. Graph Construction Methodology (from the New York study)

### 3.1 Road Network Preprocessing
- **Source**: Road segments from OpenStreetMap or NYC government datasets.
- **Processing**:
  - Dissolve overlapping polylines into unified geometries.
  - Split lines at intersections to create **discrete road segments**.

---

### 3.2 Graph Representation
- Constructs an **undirected graph** \( G = (V, E) \):
  - **Nodes** \( V \): Each road segment
  - **Edges** \( E \): Between adjacent segments (those sharing an intersection)
  - **Edge weights**:
    \[
    w_{vu} = \frac{l_v + l_u}{2}
    \]
    where \( l_v \) and \( l_u \) are the lengths of the two segments.

---

## 🤖 4. Graph-Based Modeling for PM2.5

- **Node Features**:
  - Local traffic, environmental, and built-environment features (282 features total)
  - Aggregated features from topological neighbors
- **Target**: PM2.5 concentration at each road segment
- **Model**: Graph-based LightGBM ensemble model trained on enriched node features

📄 [Paper Link (UU library access)](https://www-sciencedirect-com.utrechtuniversity.idm.oclc.org/science/article/pii/S2666916125000313)  
✍️ *Authors: Feifeng Jiang, Jun Ma*

---

## 🧪 5. Other Graph Structures Discussed

The following simpler graph construction methods were also discussed:

- **K-Nearest Neighbors (KNN)** – Baseline Spatial Graph  
- **Feature Similarity Graph**  
- **Road Network Topology Graph**  
- **Supersegment Aggregation Graph**  
- **Traffic Influence Graph**  
- **Land Use Hybrid Graph**  
- **Grid Cell Graph (UrbanAir-style)**  

These will be evaluated further in the next phase.

---

## 📅 Next Steps

**Next Meeting:**  
📆 **22 April 2025 – 09:00**

**Action Items:**  
- **David** and **Pieter** will prepare a **presentation** outlining:
  - The graph construction method they intend to use
  - Justification for the choice
  - Initial prototype or sketches if available