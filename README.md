# Artificial Intelligence Lab (CYS-241L)

Lab work for the Artificial Intelligence course: Labs 04 to 11 and the mid project.

| | |
|---|---|
| **Student** | Muhammad Zain |
| **Roll number** | 2025(S)-CYS-97 (Section B) |
| **Instructor** | Hafiz Muhammad Mubashar Imran |
| **Semester** | 4th semester, CYS 2026 Spring |
| **University** | University of Engineering and Technology, Lahore |

## Uploaded labs

| Lab | Topic | Files |
|---|---|---|
| [Lab 04](#lab-04-bfs-and-dfs) | Breadth-first and depth-first search | [Report](Lab_04/2025-cys-97_lab-04%20%281%29.docx), [Notebook](Mid%20Project/2025-CYS-97_Zain%20%281%29.ipynb) |
| [Lab 05](#lab-05-dijkstra-and-a-search) | Dijkstra's algorithm and A* search | [Report](Lab_05/Lab05_Report.docx), [Code](Lab_05/code_Lab05.py), [Code and output](Lab_05/LAB5%20TASKS.docx) |
| [Lab 06](#lab-06-naive-bayes-spam-detection) | Naive Bayes spam detection | [Report](Lab_06/Zain_97%20REPORT%20LAB6.docx), [Notebook](Mid%20Project/Zain_97.ipynb) |
| [Lab 07](#lab-07-minimax-and-alpha-beta-pruning) | Minimax and Alpha-Beta pruning | [Notebook](Lab_07/2025-CYS-97_Zain_Lab07.ipynb) |
| [Lab 08](#lab-08-greedy-algorithms-and-a-pathfinding) | Greedy algorithms and A* pathfinding | [Report](Lab_08/Lab%2008%20Report_.pdf), [Code](Mid%20Project/Task%20A%2CB%2CC%2CD.ipynb) |
| [Lab 09](#lab-09-data-cleaning) | Data cleaning (NYC Airbnb) | [Notebook](Lab_09/2025_CYS_97_Zain-Lab_09.ipynb) |
| [Lab 10](#lab-10-data-visualisation-and-linear-regression) | Data visualisation and linear regression | [Notebook](Lab_10/2025%28S%29CYS_97_Zain-Lab_10.ipynb) |
| [Lab 11](#lab-11-classification-models) | Classification: Logistic Regression, KNN, Decision Tree | [Notebook](Lab_11/2025scys97_Zain_Lab11.ipynb) |
| [Mid project](#mid-project-tic-tac-toe-ai) | Tic-Tac-Toe AI | [Report](Mid%20Project/Report_TicTacToe_AI.docx), [Code](Mid%20Project/Zain_97-tictactoe.py) |

The code for Labs 04, 06 and 08 is stored in the `Mid Project` folder. The links above open the right file.

## What each lab covers

### Lab 04: BFS and DFS

- BFS and DFS on small graphs, including two DFS visiting orders.
- Malware spread through a 30-device network, hour by hour, and which device to isolate first.
- Search through a file system of 61 items to find suspicious files, and why DFS needs a visited set.

### Lab 05: Dijkstra and A* search

- **Attack path analysis:** the lowest-effort path from the internet to each system. The Database-Server is reached in 25 hours of effort.
- **Malware spread timeline:** infection times across 30 devices and 35 connections.
- **Incident-response dispatch:** road routes between 27 cities. For Lahore to Quetta (915 km), A* expanded 10 cities and Dijkstra expanded 21.

### Lab 06: Naive Bayes spam detection

- Multinomial Naive Bayes trained on 5,172 emails with 3,000 word counts each.
- Test accuracy: **95.46%** on 1,035 emails.
- Includes a confusion matrix, a comparison of test sizes and a spam checker for typed text.

### Lab 07: Minimax and Alpha-Beta pruning

- Minimax on game trees typed in by the user, with input checking.
- Alpha-Beta pruning on the same trees. On the 9-leaf example it checked 7 leaves and gave the same answer.

### Lab 08: Greedy algorithms and A* pathfinding

- Greedy coin change and activity selection, with cases where greedy is not optimal.
- Greedy Best-First Search against A* on grid maps. On the lab map, A* found a 15-step path and greedy found a 23-step path.

### Lab 09: Data cleaning

- NYC Airbnb dataset: missing values, duplicates, invalid values and price outliers (IQR method).
- 48,895 rows before cleaning, 45,912 after. The cleaned file is used in Labs 10 and 11.

### Lab 10: Data visualisation and linear regression

- Price distribution plots, box plots, bar charts and a correlation heatmap.
- Simple linear regression that predicts price from minimum nights, with an 80/20 train and test split.
- Test results: MAE 54.60, RMSE 67.30, R² about 0. Minimum nights alone does not explain the price.

### Lab 11: Classification models

Listings are classed as affordable (price up to 100) or expensive (above 100).

| Model | Test accuracy |
|---|---|
| Logistic Regression | **81.87%** |
| Decision Tree | 81.84% |
| K-Nearest Neighbors | 79.79% |

### Mid project: Tic-Tac-Toe AI

- A computer player that uses Minimax with Alpha-Beta pruning, so the best a human can get is a draw.
- Can be played in the terminal or in a Tkinter window, and has built-in test cases.
- From an empty board, pruning cut the nodes visited from 549,945 to 34,202.

## How to run

**Notebooks (`.ipynb`):** open them in Google Colab or Jupyter. The outputs are saved, so the results can be read without running anything.

**Lab 08 code:** this file holds plain Python text, so open it in a text editor and run it as a `.py` file.

**Tic-Tac-Toe (Python 3):**

```bash
cd "Mid Project"
python Zain_97-tictactoe.py
```

A menu opens: 1 for the terminal game, 2 for the window game, 3 for the test cases, 4 to exit.

**Datasets** are not included in this repository. To run the code again you need:

| Lab | Files |
|---|---|
| Lab 05 | The five `lab05_*.csv` files |
| Lab 06 | `emails.csv` |
| Lab 09 | `NYC_Airbnb.csv` |
| Labs 10 and 11 | `NYC_Airbnb_Cleaned.csv` (created by Lab 09) |

**Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`
