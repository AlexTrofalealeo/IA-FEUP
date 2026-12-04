# IA (Inteligência Artificial) 2023/2024

> This repository contains the practical assignments for the **`Artificial Intelligence (IA)`** course in the **`Bachelor in Informatics and Computing Engineering (LEIC)`** at **`FEUP (Faculdade de Engenharia da Universidade do Porto)`**, academic year 2023/2024.

## Assignments

### [A1 - Sokobond AI Solver](https://github.com/AlexTrofalealeo/IA_Proj) _(Grade: 18/20)_

Implementation of the **Sokobond** puzzle game with an AI solver using various search algorithms. The project features a playable Pygame interface with 7 levels and supports both human and AI play modes.

**Key concepts & technologies:**
- **Search algorithms**: BFS, DFS, Iterative Deepening Search (IDS), Greedy Best-First Search, A*
- **Heuristics**: "Find Next" (greedy) and Minimum Spanning Tree (MST) for informed search
- **Game implementation**: Pygame for rendering, event handling, and game state management
- **Modular architecture**: Separate modules for game logic (`game.py`), board representation (`board.py`), molecules (`molecules.py`), and search algorithms (`algorithm.py`)

---

### [A2 - Spruce Tree Type Detection](https://github.com/AlexTrofalealeo/IA_Proj2)

Machine learning classification project to predict whether **Spruce** is the predominant tree type in forest land portions based on cartographic data (elevation, slope, distances to hydrology/roads/fire points, soil type).

**Key concepts & technologies:**
- **Data preprocessing**: Handling 38 binary soil type features (aggregated into single categorical), class imbalance treatment with SMOTE
- **Models evaluated**: Decision Tree, Random Forest, K-Nearest Neighbors, Neural Network (MLP), Support Vector Machine (LinearSVC)
- **Model selection**: GridSearchCV with StratifiedKFold (10 splits) for hyperparameter tuning
- **Evaluation metrics**: Priority on **F1 Score** and Confusion Matrix (due to class imbalance), with Accuracy, Precision, Recall as secondary metrics
- **Best model**: **Random Forest** achieved the highest F1 Score with reasonable training time
- **Libraries**: scikit-learn, pandas, numpy, scipy, matplotlib, seaborn, imbalanced-learn

---

Each project lives in its own repository and is linked here as a submodule.
