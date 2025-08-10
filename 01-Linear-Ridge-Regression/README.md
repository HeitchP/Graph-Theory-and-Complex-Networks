# Problem Set 1: Linear and Ridge Regression

This problem set focuses on implementing linear regression models from the ground up to predict housing prices using the Boston Housing Dataset. The project covers the entire workflow from model implementation and validation on synthetic data to application and evaluation on a real-world dataset.

---
## ## Key Concepts and Methods

### 1. **Model Implementation**
* **Normal Equation:** A custom class, `NormalLR`, was built to solve for the optimal weights of a linear regression model using the closed-form Normal Equation solution.
* **Ridge Regression:** To address potential overfitting, a `RidgeRegression` class was also implemented. This model introduces L2 regularization to penalize large weights and improve model generalization.

### 2. **Validation and Evaluation**
* **Synthetic Data:** The `NormalLR` model was first validated on a generated synthetic dataset to ensure its correctness before applying it to real data.
* **Boston Housing Dataset:** The primary dataset used for training and evaluation. The data was preprocessed and split into 80% for training and 20% for testing.
* **RMSE Metric:** The Root Mean Squared Error (RMSE) was used as the primary metric to evaluate and compare the performance of the models.

### 3. **Hyperparameter Tuning**
* The regularization strength (`alpha`) for the Ridge Regression model was tuned by experimenting with a range of values to find the one that minimized the RMSE on the test set.

---
## ## Output

The final predictions from the best-performing model on the test dataset are saved to a `submission.csv` file in the standard format.