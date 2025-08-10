# Problem Set 3: Predicting Loan Repayment with Decision Trees and Random Forests

This project uses a real-world dataset from LendingClub.com to build a classification model that predicts whether a borrower will pay back their loan in full. The analysis covers the entire machine learning workflow, from exploratory data analysis and feature engineering to model implementation and evaluation.

The primary goal is to compare the performance of a single Decision Tree against a more complex Random Forest model and to explore techniques for handling imbalanced datasets.

---
## ## Key Analyses and Methods

### 1. **Exploratory Data Analysis (EDA)**
The project begins with a visualization of the dataset to understand the relationships between various features. This includes analyzing the distribution of FICO scores based on credit policy and repayment status, as well as exploring the count of loans by their purpose.

### 2. **Model Implementation and Evaluation**
Two primary classification models are built and compared:
* **Decision Tree:** A single Decision Tree classifier is trained to establish a baseline performance.
* **Random Forest:** A Random Forest classifier, which is an ensemble of multiple decision trees, is trained to see if a more complex model can improve prediction accuracy.

The models are evaluated using standard classification metrics, including **classification reports** and **confusion matrices**, to assess their precision, recall, and F1-score for each class.

### 3. **Handling Class Imbalance with SMOTE**
A key challenge in this dataset is the significant class imbalance (most loans are paid back). The initial models struggle to predict the minority class (loans not fully paid). To address this, the **Synthetic Minority Over-sampling Technique (SMOTE)** is applied to the training data. This technique generates synthetic samples for the minority class, creating a balanced dataset that helps the Random Forest model learn the patterns of both outcomes more effectively.

---
### ## Tools Used
* **`Pandas`**: For data loading and manipulation.
* **`Matplotlib` & `Seaborn`**: For data visualization and creating plots.
* **`Scikit-learn`**: For implementing the Decision Tree and Random Forest models, splitting the data, and evaluating performance.
* **`Imblearn`**: For applying the SMOTE technique to handle the imbalanced dataset.