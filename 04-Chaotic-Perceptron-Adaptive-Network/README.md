# Problem Set 4: A Chaotic Perceptron with an Adaptive Feature Network

This project explores a novel approach to the classic Perceptron algorithm by integrating principles from complex systems, including **adaptive networks** and **chaotic dynamics**. The goal is to build a classifier that not only learns from data but also dynamically modifies its own feature structure based on performance.

The model is developed from scratch and tested on the **Wine dataset** from Scikit-learn. Its performance is then compared to a standard Perceptron classifier.

---
## ## Key Concepts and Methods

### 1. **The Chaotic Perceptron**
A custom `ChaoticPerceptron` class is implemented. Instead of a fixed or decaying learning rate, this model uses a **chaotic tent map** to update the learning rate (`eta`) at each iteration. This introduces structured variability, allowing the model to explore the solution space more effectively and avoid getting stuck in local minima.

### 2. **Adaptive Feature Graph**
The features of the dataset are represented as nodes in a **NetworkX** graph. Before being fed to the Perceptron, the feature vectors are transformed by multiplying them with the normalized adjacency matrix of this graph. This process creates new features that are weighted averages of their connected neighbors.

### 3. **Performance-Driven Network Rewiring**
The most novel aspect of this model is its **adaptive plasticity**. The structure of the feature graph is not static. Periodically, the model's classification accuracy is evaluated, and the graph is "rewired" based on the result:
* If accuracy is low, a new edge is randomly **added**, encouraging new feature interactions.
* If accuracy is high, an existing edge is randomly **removed**, promoting a more efficient, sparse feature representation.

This feedback loop mimics processes like synaptic plasticity in neural networks.

### 4. **Results and Connection to Physical Systems**
The notebook visualizes the entire learning process, including the training accuracy, the chaotic evolution of the learning rate, and the initial vs. final states of the feature graph.

As discussed in the notebook, this adaptive model parallels physical processes like **plasticity and phase transitions**. The system evolves from a disordered state to a structured, high-performance regime, demonstrating a form of self-organization and emergent behavior driven by local rules.

---
### ## Tools Used
* **`Scikit-learn`**: For the Wine dataset, data scaling, and the baseline Perceptron model.
* **`NetworkX`**: For the creation, manipulation, and visualization of the adaptive feature graph.
* **`NumPy` & `Pandas`**: For numerical operations and data management.
* **`Matplotlib`**: For visualizing the results.