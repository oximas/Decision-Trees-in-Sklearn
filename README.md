# Decision Trees with Scikit-Learn

This project demonstrates the use of **Decision Trees** for both **classification** and **regression** tasks using scikit-learn.  
It includes training models on two well-known datasets—**Iris** (classification) and **Diabetes** (regression)—and visualizing the trained trees using **Graphviz**.

---

## 📂 Project Structure
- `DecisionTreesSklearn.ipynb` — Main notebook containing the code.
- `iris_tree_gini.dot` — Exported DOT file for the Iris decision tree (classification).
- `iris_tree_gini.png` — Visualization of the Iris decision tree.
- `dia_tree2.dot` — Exported DOT file for the Diabetes decision tree (regression).
- `dia_tree2.png` — Visualization of the Diabetes decision tree.

---

## ⚙️ Requirements
Make sure you have the following installed:

- Python 3.x  
- [scikit-learn](https://scikit-learn.org/stable/)  
- [Graphviz](https://graphviz.gitlab.io/download/)  
- Jupyter Notebook / Google Colab  

Install dependencies with:
```bash 
pip install scikit-learn
```

On Linux/Mac:
```bash
sudo apt-get install graphviz
```
On Windows, download Graphviz from:  
[Graphviz Downloads](https://graphviz.gitlab.io/download/)

---

## 🚀 Usage

### 1. Clone the Repository
```bash
git clone https://github.com/oximas/Decision-Trees-in-Sklearn.git
cd Decision-Trees-in-Sklearn
```

### 2. Run the Notebook
Open the notebook in Jupyter or Colab:
```bash
jupyter notebook DecisionTreesSklearn.ipynb
```

### 3. Train & Visualize
- Run the **Iris Classification** section → generates `iris_tree_gini.png`.  
- Run the **Diabetes Regression** section → generates `dia_tree2.png`.  

---

## 📊 Results

### Iris Classification Tree
- Features used: Petal length & Petal width  
- Splits data into 3 flower species  
- Exported visualization: `iris_tree_gini.png`  

### Diabetes Regression Tree
- Features: All diabetes dataset features  
- Depth limited to 2  
- Exported visualization: `dia_tree2.png`  

---

## 🔮 Example Predictions
```python
# Predict Iris species
tree_clf.predict([[5, 1.5]])
# Example output: array([2])  # (Iris-virginica)
```

---

## 🧑‍💻 Author
- Developed by **Omar Ashraf**  
- Inspired by *Hands-On Machine Learning with Scikit-Learn & TensorFlow*  Decision Tree Chapter

---

## 📜 License
This project is open source and available under the **MIT License**.
