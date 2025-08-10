# Problem Set 2: Network Theory, Simulation, and Representation

This notebook provides solutions to the second problem set for the "Complex Networks and Graph Theory" course. The project is divided into three parts, covering the theoretical and computational analysis of phase transitions in random networks, as well as fundamental concepts in graph representation.

---
## ## Analyses Performed

### **Part 1: The Giant Component in Erdős–Rényi Networks**
This section investigates the emergence of a giant component in Erdős–Rényi (ER) random graphs. The analysis includes:
* **Theoretical Derivation:** A mathematical derivation of the self-consistent equation `S = 1 - exp(-<k>S)` that determines the size of the giant component.
* **Phase Transition Analysis:** An analytical study of the critical threshold, demonstrating that the phase transition occurs when the average degree **`<k>` exceeds 1**.
* **Simulation vs. Theory:** A comparison between the simulated size of the largest connected component in generated ER graphs and the theoretical prediction, showing excellent agreement.
* **Discussion:** An exploration of the relevance of the giant component in real-world networks (e.g., epidemic spreading) and how network heterogeneity (like in scale-free networks) affects the transition.

### **Part 2: Component Size Distribution**
This part focuses on the distribution of finite cluster sizes in ER networks, particularly around the critical point.
* **Distribution Derivation:** A theoretical derivation of the component size distribution formula, explaining its power-law behavior at criticality (`p_s ~ s^(-3/2)`) and its exponential decay away from it.
* **Supercritical Regime:** An explanation for why large finite clusters are exponentially suppressed in the supercritical phase (`<k> > 1`).
* **Divergence of Average Size:** An investigation into how the average component size `<s>` diverges as the system approaches the critical point from below (`<k> → 1`).
* **Numerical Validation:** Simulations are performed to validate the theoretical predictions for the component size distribution at different values of `<k>`.

### **Part 3: Graph Representation and Properties**
The final section addresses fundamental concepts of graph theory using small example networks.
* **Representations:** Creation of adjacency matrices and link lists for given directed and undirected graphs.
* **Clustering Coefficient:** Calculation of the average clustering coefficient for a sample network.
* **Path and Cycle Counting:** A computational approach to count the number of paths of a specific length and cycles of length 4 in the example networks.
* **Theoretical Questions:** Analysis of the properties (degree distribution, number of components) of regular graphs where all nodes have a degree of `k=1` or `k=2`.

---
### ## Tools Used
* **`NetworkX`**: For graph creation, manipulation, and analysis.
* **`NumPy` & `SciPy`**: For numerical calculations and solving theoretical equations.
* **`Matplotlib`**: For all data visualization and plotting.