# Task 5: Decision Trees and Random Forests

Tree-based models on the Heart Disease (Cleveland) dataset.

## Steps
1. Trained a decision tree, showed overfitting and chose the depth by cross-validation.
2. Visualized the tree with Graphviz.
3. Trained a random forest and compared accuracy.
4. Interpreted impurity and permutation feature importances.
5. Evaluated with 10-fold cross-validation, plus a short regression example.

## Results
| Model | Test accuracy | 10-fold CV accuracy |
|---|---|---|
| Tree (no limit) | 0.738 | 0.689 |
| Tree (depth 3) | 0.869 | 0.795 |
| Random forest | 0.918 | 0.835 |

![Decision tree](decision_tree.png)

## Files
- `Task5_Decision_Trees_Random_Forests.ipynb`: code and outputs
- `decision_tree.png`, `decision_tree.dot`: the tree drawn with Graphviz
- `Heart-Disease-Cleveland.csv`: data, from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/45/heart+disease), with column names added and the target made binary

## Run
`pip install pandas numpy matplotlib scikit-learn graphviz jupyter`, install [Graphviz](https://graphviz.org/download/) and add it to PATH, then run all cells.
