# Iris Dataset – Decision Tree, kNN, and Performance Evaluation

📌 **Project Overview**  
This project applies **machine learning classifiers** on the classic Iris dataset and evaluates their performance.  
It is divided into three parts:

1. 🌳 **Decision Tree Classifier** — trained with varying depths  
2. 🤖 **kNN Classification** — trained with different values of k and visualized decision boundaries  
3. 📊 **Performance Evaluation** — kNN (k=5) evaluated with confusion matrix, classification metrics, and ROC curves  

---

🚀 **How to Run the Code**

Follow these steps to run the project:

1️⃣ **Clone the Repository**

git clone https://github.com/varshika66/decisiontree-knn-evaluation
cd decisiontree-knn-evaluation


2️⃣ **Install Required Dependencies**

pip install -r requirements.txt


3️⃣ **Run the Script**

python decision_tree.py
python knn_classification.py
python performance_evaluation.py


📊 **Results & Analysis**

🌳**Decision Tree**

Trained with max_depth = 1, 2, 3

Depth=1: Underfits (low train/test accuracy)

Depth=2: Balanced, best generalization

Depth=3: Overfits (train ≈ 100%, test not improving)

🤖 **kNN Classification**

Trained with k = 1, 3, 5, 10 using sepal length and sepal width only

k=1: Jagged boundaries → overfitting

k=3,5: Smooth and balanced boundaries

k=10: Too smooth → underfitting

📊 **Performance Evaluation (k=5)**

Confusion Matrix: Almost all predictions correct

Accuracy: ≈ 97%

Precision / Recall / F1: Very high across all classes

ROC & AUC: AUC values ≈ 1.0, showing excellent separability


✍️ **Conclusion:**
With an appropriate learning rate and number of iterations, Gradient Descent converges very closely to the Closed-form solution.
---

📂 **Project Structure**
| File/Folder                 | Description                                    |
| --------------------------- | ---------------------------------------------- |
| `decision_tree.py`          | Implements Decision Tree with different depths |
| `knn_classification.py`     | kNN with k=1,3,5,10 + decision boundary plots  |
| `performance_evaluation.py` | kNN (k=5) + confusion matrix, metrics, ROC     |
| `requirements.txt`          | Required Python packages                       |
| `results/`                  | Saved plots and evaluation outputs             |
| `README.md`                 | Project documentation (this file)              |


---

## 🧑‍🎓 Student Information
- **Name:** Varshika Indukuri  
- **Student ID:** 700776627  
- **Course / Section:** CS 5710 
- **Assignment:** Decision Tree, kNN, and Performance Evaluation Programming 
- **Date:** 09/27/2025  

---


📜 **License**
This project is created for academic purposes and submitted as part of coursework.
Unauthorized use, distribution, or modification is prohibited without permission.