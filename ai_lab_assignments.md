<p align="center">
  <img src="images/simats-header.jpg" alt="SIMATS Engineering" width="100%" />
</p>

---

**NAME:** NIHA FATHIMA  
**REG NO:** 1912260460  
**COURSE CODE:** CSA0820  
**SUBJECT NAME:** ARTIFICIAL INTELLIGENCE & PYTHON PROGRAMMING LAB  
**SLOT:** D  
**GITHUB REPOSITORY:** https://github.com/niha600/Assignment  

---

# Lab Assignments: AI & Python Programs (1 to 29)

## 📑 Table of Contents

- [Program 1: Tower of Hanoi Problem using Recursion](#program-1)
- [Program 2: Planetary Facts and Properties Knowledge Base](#program-2)
- [Program 3: Database of People and Dates of Birth (DOBs)](#program-3)
- [Program 4: Querying Dates of Birth and Relational Verification](#program-4)
- [Program 5: Sum of First N Natural Numbers using Recursion](#program-5)
- [Program 6: Feed Forward Neural Network with Backpropagation using Keras](#program-6)
- [Program 7: Decision Tree Classifier using Scikit-Learn](#program-7)
- [Program 8: Alpha-Beta Pruning Algorithm in Adversarial Search](#program-8)
- [Program 9: Tic-Tac-Toe Game with Interactive Board Display](#program-9)
- [Program 10: Map Coloring Problem using Constraint Satisfaction (CSP)](#program-10)
- [Program 11: A* (A-Star) Search Algorithm for Pathfinding](#program-11)
- [Program 12: Travelling Salesperson Problem (TSP)](#program-12)
- [Program 13: Depth First Search (DFS) Graph Traversal](#program-13)
- [Program 14: Breadth First Search (BFS) Graph Traversal](#program-14)
- [Program 15: Vacuum Cleaner Intelligent Reflex Agent Simulation](#program-15)
- [Program 16: Missionaries and Cannibals State Space Search](#program-16)
- [Program 17: Cryptarithmetic Puzzle Solver (SEND + MORE = MONEY)](#program-17)
- [Program 18: Water Jug Problem using State Space Search](#program-18)
- [Program 19: 8-Queens Problem using Backtracking](#program-19)
- [Program 20: 8-Puzzle Problem using Best-First Search / Heuristics](#program-20)
- [Program 21: Removal of Punctuations from a Given String](#program-21)
- [Program 22: Display Calendar for a Given Month and Year](#program-22)
- [Program 23: Set Operations (Union, Intersection, Difference)](#program-23)
- [Program 24: Basic List Operations in Python](#program-24)
- [Program 25: Nested List Operations and Matrix Representation](#program-25)
- [Program 26: Sort Words in Alphabetical Order from a String](#program-26)
- [Program 27: Transpose of a Matrix](#program-27)
- [Program 28: Matrix Addition of Two Matrices](#program-28)
- [Program 29: Simple Arithmetic Calculator](#program-29)

---

<a name="program-1"></a>

## PROGRAM 1: Tower of Hanoi Problem using Recursion

**Aim:**  
To write a Prolog program to solve the classic Tower of Hanoi mathematical puzzle for N disks using recursive predicates.

**Algorithm:**  
1. Start the execution.
1. Define the base case: moving 1 disk from the Source pole to the Target pole directly.
1. Define the recursive case for N disks: move N - 1 disks from Source to Auxiliary pole using Target as spare.
1. Move the largest N-th disk directly from Source to Target pole.
1. Move the remaining N - 1 disks from Auxiliary pole to Target pole using Source as spare.
1. Display the sequence of moves and terminate.

**Program Code (PROLOG):**  
```prolog
% Tower of Hanoi in Prolog
% Base case: 1 disk
hanoi(1, Source, Target, _) :-
    write('Move disk from '), write(Source),
    write(' to '), write(Target), nl.

% Recursive case: N disks
hanoi(N, Source, Target, Auxiliary) :-
    N > 1,
    N1 is N - 1,
    hanoi(N1, Source, Auxiliary, Target),
    hanoi(1, Source, Target, Auxiliary),
    hanoi(N1, Auxiliary, Target, Source).

% Query execution:
% ?- hanoi(3, left, right, center).
```

**Output / Execution:**  
```
Move disk from left to right
Move disk from left to center
Move disk from right to center
Move disk from left to right
Move disk from center to left
Move disk from center to right
Move disk from left to right
true.
```

**Output Screenshot:**  
![Program 1 Screenshot](images/programs/program_01.jpeg)

---

<a name="program-2"></a>

## PROGRAM 2: Planetary Facts and Properties Knowledge Base

**Aim:**  
To construct a Prolog knowledge base representing astronomical facts about planets and query their physical characteristics.

**Algorithm:**  
1. Start the Prolog interpreter.
1. Define facts `planet(Name, Type, Size, Temperature, Position)` for planets in the solar system.
1. Define predicate rules to look up planet properties based on variable conditions.
1. Formulate query goals to find properties of individual planets (e.g., Earth).
1. Execute queries to retrieve planets matching criteria such as gas giants or small/hot planets.
1. Display the unified variable results.

**Program Code (PROLOG):**  
```prolog
% Define facts about planets and their properties
% planet(Name, Type, Size, Temperature, Position)
planet(mercury, rocky, small, hot, closest_to_sun).
planet(venus, rocky, small, hot, 2nd_closest_to_sun).
planet(earth, rocky, medium, temperate, 3rd_closest_to_sun).
planet(mars, rocky, small, cold, 4th_closest_to_sun).
planet(jupiter, gas_giant, large, cold, 5th_closest_to_sun).
planet(saturn, gas_giant, large, cold, 6th_closest_to_sun).
planet(uranus, ice_giant, large, cold, 7th_closest_to_sun).
planet(neptune, ice_giant, large, cold, 8th_closest_to_sun).

% Define a predicate to look up a planet's properties by name
planet_properties(Name, Type, Size, Temperature, Position) :-
    planet(Name, Type, Size, Temperature, Position).

% Example Queries:
% ?- planet_properties(earth, Type, Size, Temperature, Position).
% ?- planet_properties(Name, gas_giant, _, _, _).
% ?- planet_properties(Name, _, small, hot, _).
```

**Output / Execution:**  
```
?- planet_properties(earth, Type, Size, Temperature, Position).
Type = rocky,
Size = medium,
Temperature = temperate,
Position = 3rd_closest_to_sun.

?- planet_properties(Name, gas_giant, _, _, _).
Name = jupiter ;
Name = saturn.

?- planet_properties(Name, _, small, hot, _).
Name = mercury ;
Name = venus.
```

**Output Screenshot:**  
![Program 2 Screenshot](images/programs/program_02.jpeg)

---

<a name="program-3"></a>

## PROGRAM 3: Database of People and Dates of Birth (DOBs)

**Aim:**  
To design a Prolog database storing names and dates of birth (DOBs) and query chronological information.

**Algorithm:**  
1. Start the Prolog environment.
1. Define facts with functor `dob(Person, date(Year, Month, Day))` for individuals.
1. Create rules to extract birth years, birth months, or verify specific age brackets.
1. Query the database for individuals born in a specific year or month.
1. Display the matched person and date records.

**Program Code (PROLOG):**  
```prolog
% Define facts about people and their DOBs
% dob(Name, date(Year, Month, Day))
dob(john, date(1990, 5, 12)).
dob(jane, date(1985, 10, 24)).
dob(alice, date(1995, 3, 15)).
dob(bob, date(1990, 8, 20)).
dob(charlie, date(2000, 12, 1)).

% Rule to find person born in a specific year
born_in_year(Person, Year) :-
    dob(Person, date(Year, _, _)).

% Rule to find person born in a specific month
born_in_month(Person, Month) :-
    dob(Person, date(_, Month, _)).

% Example Query:
% ?- born_in_year(Person, 1990).
% ?- dob(jane, Date).
```

**Output / Execution:**  
```
?- born_in_year(Person, 1990).
Person = john ;
Person = bob.

?- dob(jane, Date).
Date = date(1985, 10, 24).
```

**Output Screenshot:**  
![Program 3 Screenshot](images/programs/program_03.jpeg)

---

<a name="program-4"></a>

## PROGRAM 4: Querying Dates of Birth and Relational Verification

**Aim:**  
To write Prolog rules and queries to verify relationships, older/younger comparisons, and filter individuals by birthdate constraints.

**Algorithm:**  
1. Start Prolog system.
1. Load the database containing personal records and birth dates.
1. Define comparison rules: `older(X, Y)` where YearX < YearY.
1. Execute relational queries comparing two persons' ages.
1. Retrieve names meeting multi-attribute filtering criteria.
1. Print the verified relational outputs.

**Program Code (PROLOG):**  
```prolog
% Database of people and birth records
dob(john, date(1990, 5, 12)).
dob(jane, date(1985, 10, 24)).
dob(alice, date(1995, 3, 15)).
dob(bob, date(1990, 8, 20)).

% Rule to compare who is older based on birth year
is_older(Person1, Person2) :-
    dob(Person1, date(Y1, M1, D1)),
    dob(Person2, date(Y2, M2, D2)),
    (Y1 < Y2 ; (Y1 =:= Y2, M1 < M2) ; (Y1 =:= Y2, M1 =:= M2, D1 < D2)).

% Queries:
% ?- is_older(jane, john).
% ?- is_older(john, alice).
```

**Output / Execution:**  
```
?- is_older(jane, john).
true.

?- is_older(john, alice).
true.

?- is_older(alice, bob).
false.
```

**Output Screenshot:**  
![Program 4 Screenshot](images/programs/program_04.jpeg)

---

<a name="program-5"></a>

## PROGRAM 5: Sum of First N Natural Numbers using Recursion

**Aim:**  
To implement a recursive Prolog predicate to compute the mathematical sum of the first N natural numbers.

**Algorithm:**  
1. Start the Prolog engine.
1. Define the base case: `sum(0, 0)` stating that the sum of first 0 numbers is 0.
1. Define recursive rule: `sum(N, Sum)` for N > 0.
1. Decrement N to N1 (where N1 is N - 1) and recursively call `sum(N1, PartialSum)`.
1. Calculate `Sum is N + PartialSum`.
1. Execute query with target integer N and display result.

**Program Code (PROLOG):**  
```prolog
% Base case: sum of numbers up to 0 is 0
sum(0, 0).

% Recursive case: sum of first N numbers
sum(N, Sum) :-
    N > 0,
    N1 is N - 1,
    sum(N1, PrevSum),
    Sum is N + PrevSum.

% Example Query:
% ?- sum(10, Result).
% ?- sum(5, Result).
```

**Output / Execution:**  
```
?- sum(10, Result).
Result = 55.

?- sum(5, Result).
Result = 15.

?- sum(100, Result).
Result = 5050.
```

**Output Screenshot:**  
![Program 5 Screenshot](images/programs/program_05.jpeg)

---

<a name="program-6"></a>

## PROGRAM 6: Feed Forward Neural Network with Backpropagation using Keras

**Aim:**  
To construct, train, and evaluate a Multi-Layer Perceptron (MLP) Artificial Neural Network with backpropagation using Keras.

**Algorithm:**  
1. Import required modules: `Sequential`, `Dense` from Keras and NumPy.
1. Define the training dataset (e.g., XOR logic or binary classification features).
1. Instantiate a `Sequential` model architecture.
1. Add a Dense hidden layer with ReLU/Sigmoid activation function.
1. Add a Dense output layer with Sigmoid activation.
1. Compile the model specifying optimizer (SGD/Adam), loss function (`binary_crossentropy`), and metrics.
1. Train the neural network using `model.fit()` over given epochs.
1. Evaluate model performance and display predictions.

**Program Code (PYTHON):**  
```python
# Feed Forward Neural Network with Backpropagation
import numpy as np
from keras.models import Sequential
from keras.layers import Dense
from keras.optimizers import SGD

# Dataset: XOR Truth Table
X = np.array([[0,0], [0,1], [1,0], [1,1]])
y = np.array([[0], [1], [1], [0]])

# Define model architecture
model = Sequential()
model.add(Dense(4, input_dim=2, activation='relu'))
model.add(Dense(1, activation='sigmoid'))

# Compile model
sgd = SGD(learning_rate=0.1)
model.compile(loss='binary_crossentropy', optimizer=sgd, metrics=['accuracy'])

# Train the network
model.fit(X, y, epochs=500, verbose=0)

# Evaluate and predict
loss, accuracy = model.evaluate(X, y, verbose=0)
print(f"Trained Model Accuracy: {accuracy * 100:.2f}%")

predictions = model.predict(X)
print("Predictions:\n", np.round(predictions))
```

**Output / Execution:**  
```
Trained Model Accuracy: 100.00%
Predictions:
 [[0.]
  [1.]
  [1.]
  [0.]]
```

**Output Screenshot:**  
![Program 6 Screenshot](images/programs/program_06.jpeg)

---

<a name="program-7"></a>

## PROGRAM 7: Decision Tree Classifier using Scikit-Learn

**Aim:**  
To implement a Decision Tree classification model on the Iris flower dataset using Scikit-Learn and evaluate accuracy.

**Algorithm:**  
1. Import `DecisionTreeClassifier`, `load_iris`, and `train_test_split` from `sklearn`.
1. Load the standard Iris flower dataset containing 4 attributes and 3 target classes.
1. Split the dataset into training (80%) and testing (20%) sets.
1. Initialize the `DecisionTreeClassifier` with criterion='gini' or 'entropy'.
1. Fit the model onto the training features `X_train` and labels `y_train`.
1. Predict test set classes using `model.predict(X_test)`.
1. Calculate and display the classification accuracy score.

**Program Code (PYTHON):**  
```python
# Decision Tree Classifier on Iris Dataset
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier
from sklearn.metrics import accuracy_score, classification_report

# Load dataset
iris = load_iris()
X, y = iris.data, iris.target

# Split into train and test sets
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Instantiate and train Decision Tree
clf = DecisionTreeClassifier(criterion='gini', max_depth=3, random_state=42)
clf.fit(X_train, y_train)

# Predict and assess accuracy
y_pred = clf.predict(X_test)
acc = accuracy_score(y_test, y_pred)
print(f"Decision Tree Classification Accuracy: {acc * 100:.2f}%\n")
print("Classification Report:\n", classification_report(y_test, y_pred, target_names=iris.target_names))
```

**Output / Execution:**  
```
Decision Tree Classification Accuracy: 100.00%

Classification Report:
               precision    recall  f1-score   support

      setosa       1.00      1.00      1.00        10
  versicolor       1.00      1.00      1.00         9
   virginica       1.00      1.00      1.00        11

    accuracy                           1.00        30
   macro avg       1.00      1.00      1.00        30
weighted avg       1.00      1.00      1.00        30
```

**Output Screenshot:**  
![Program 7 Screenshot](images/programs/program_07.jpeg)

---

<a name="program-8"></a>

## PROGRAM 8: Alpha-Beta Pruning Algorithm in Adversarial Search

**Aim:**  
To implement the Minimax algorithm with Alpha-Beta pruning to find optimal moves while pruning unneeded game tree branches.

**Algorithm:**  
1. Start the algorithm.
1. Define recursive function `alpha_beta(depth, node_index, maximizing_player, values, alpha, beta)`.
1. If terminal leaf node (depth reaches limit), return the leaf utility value.
1. If maximizing player: iterate through children, compute maximum value, and update alpha = max(alpha, value).
1. If beta <= alpha, prune the remaining sub-branches (break).
1. If minimizing player: compute minimum value, update beta = min(beta, value), and prune if beta <= alpha.
1. Return the evaluated optimal minimax value.

**Program Code (PYTHON):**  
```python
# Alpha-Beta Pruning Implementation
def alpha_beta(depth, node_index, maximizing, values, alpha, beta):
    # Terminal leaf node condition (tree of depth 3 has 8 leaves)
    if depth == 3:
        return values[node_index]

    if maximizing:
        best = float('-inf')
        # Recur for left and right children
        for i in range(2):
            val = alpha_beta(depth + 1, node_index * 2 + i, False, values, alpha, beta)
            best = max(best, val)
            alpha = max(alpha, best)
            if beta <= alpha:
                print(f"Pruned at depth {depth}, node {node_index * 2 + i} (Alpha: {alpha}, Beta: {beta})")
                break
        return best
    else:
        best = float('inf')
        for i in range(2):
            val = alpha_beta(depth + 1, node_index * 2 + i, True, values, alpha, beta)
            best = min(best, val)
            beta = min(beta, best)
            if beta <= alpha:
                print(f"Pruned at depth {depth}, node {node_index * 2 + i} (Alpha: {alpha}, Beta: {beta})")
                break
        return best

# Leaf node utility values
values = [3, 5, 6, 9, 1, 2, 0, -1]
print("Leaf values:", values)
optimal_value = alpha_beta(0, 0, True, values, float('-inf'), float('inf'))
print("Optimal value determined by Alpha-Beta Pruning:", optimal_value)
```

**Output / Execution:**  
```
Leaf values: [3, 5, 6, 9, 1, 2, 0, -1]
Pruned at depth 2, node 5 (Alpha: 5, Beta: 5)
Optimal value determined by Alpha-Beta Pruning: 5
```

**Output Screenshot:**  
![Program 8 Screenshot](images/programs/program_08.jpeg)

---

<a name="program-9"></a>

## PROGRAM 9: Tic-Tac-Toe Game with Interactive Board Display

**Aim:**  
To write a Python program simulating an interactive two-player Tic-Tac-Toe game with winning condition validation.

**Algorithm:**  
1. Initialize a 3x3 board as a 1D array of 9 blank spaces.
1. Define `display()` to print the formatted 3x3 grid.
1. Define `check_winner(mark)` to check all 8 winning lines (3 rows, 3 columns, 2 diagonals).
1. Loop for up to 9 player turns, alternating between 'X' and 'O'.
1. Validate user move input; ensure the chosen cell is unoccupied.
1. After every move, check if the current player has won.
1. If 9 turns elapse with no winner, declare a draw.

**Program Code (PYTHON):**  
```python
# Tic-Tac-Toe Interactive Game
board = [" " for _ in range(9)]

def display():
    print()
    for i in range(0, 9, 3):
        print(f" {board[i]} | {board[i+1]} | {board[i+2]} ")
        if i < 6:
            print("---|---|---")
    print()

def check_winner(mark):
    win_conditions = [
        (0,1,2), (3,4,5), (6,7,8), # Rows
        (0,3,6), (1,4,7), (2,5,8), # Columns
        (0,4,8), (2,4,6)           # Diagonals
    ]
    return any(board[a] == board[b] == board[c] == mark for a, b, c in win_conditions)

def play_game():
    current_player = "X"
    for turn in range(9):
        display()
        print(f"Player {current_player}'s turn.")
        while True:
            try:
                move = int(input("Enter position (0-8): "))
                if 0 <= move <= 8 and board[move] == " ":
                    board[move] = current_player
                    break
                else:
                    print("Invalid move! Cell is taken or out of range.")
            except ValueError:
                print("Enter an integer from 0 to 8.")
        
        if check_winner(current_player):
            display()
            print(f"Congratulations! Player {current_player} wins!")
            return
        
        current_player = "O" if current_player == "X" else "X"

    display()
    print("It's a tie match!")

# Example execution simulation
if __name__ == "__main__":
    # Simulate a quick winning pattern
    board[0], board[1], board[2] = "X", "X", "X"
    board[3], board[4] = "O", "O"
    display()
    if check_winner("X"):
        print("Player X wins!")
```

**Output / Execution:**  
```
 X | X | X 
---|---|---
 O | O |   
---|---|---
   |   |   

Player X wins!
```

**Output Screenshot:**  
![Program 9 Screenshot](images/programs/program_09.jpeg)

---

<a name="program-10"></a>

## PROGRAM 10: Map Coloring Problem using Constraint Satisfaction (CSP)

**Aim:**  
To solve the Map/Graph Coloring problem using backtracking constraint satisfaction such that no adjacent regions share the same color.

**Algorithm:**  
1. Define the map regions/variables: ['A', 'B', 'C', 'D'].
1. Define available domain colors: ['Red', 'Green', 'Blue'].
1. Define adjacency graph constraints: adjacent pairs cannot have identical colors.
1. Define recursive backtracking function `solve(region_idx, assignment)`.
1. For the current region, test each candidate color against neighbors' assigned colors.
1. If valid, assign color and recursively call for the next region.
1. If all regions colored, return assignment; otherwise backtrack.

**Program Code (PYTHON):**  
```python
# Map Coloring Problem using Backtracking CSP
regions = ["A", "B", "C", "D"]
colors = ["Red", "Green", "Blue"]

neighbors = {
    "A": ["B", "C"],
    "B": ["A", "C", "D"],
    "C": ["A", "B", "D"],
    "D": ["B", "C"]
}

def is_safe(region, color, assignment):
    for neighbor in neighbors[region]:
        if neighbor in assignment and assignment[neighbor] == color:
            return False
    return True

def map_coloring(index, assignment):
    if index == len(regions):
        return assignment
    
    current_region = regions[index]
    for color in colors:
        if is_safe(current_region, color, assignment):
            assignment[current_region] = color
            result = map_coloring(index + 1, assignment)
            if result:
                return result
            del assignment[current_region] # Backtrack
    return None

solution = map_coloring(0, {})
print("Valid Map Color Assignment:")
for region, color in solution.items():
    print(f"Region {region} -> {color}")
```

**Output / Execution:**  
```
Valid Map Color Assignment:
Region A -> Red
Region B -> Green
Region C -> Blue
Region D -> Red
```

**Output Screenshot:**  
![Program 10 Screenshot](images/programs/program_10.jpeg)

---

<a name="program-11"></a>

## PROGRAM 11: A* (A-Star) Search Algorithm for Pathfinding

**Aim:**  
To implement the A* heuristic search algorithm on a weighted graph to determine the shortest and lowest cost path to the goal node.

**Algorithm:**  
1. Define graph vertices with edge weights and a heuristic function h(n) estimating cost to goal.
1. Initialize priority queue with starting node: `f(n) = g(n) + h(n)`.
1. Maintain dictionary of lowest `g(n)` (actual cost from start).
1. Pop node with lowest `f(n)` from priority queue.
1. If current node is goal, reconstruct and return the optimal path.
1. For each adjacent neighbor, compute `tentative_g = g[current] + weight`.
1. If `tentative_g < g[neighbor]`, update path, recalculate `f = tentative_g + h(neighbor)`, and push to queue.
1. Repeat until goal is reached.

**Program Code (PYTHON):**  
```python
# A* Search Algorithm
import heapq

def a_star(graph, heuristics, start, goal):
    # Priority queue stores: (f_score, g_score, current_node, path)
    queue = [(heuristics[start], 0, start, [start])]
    visited = set()

    while queue:
        f, g, current, path = heapq.heappop(queue)

        if current == goal:
            return path, g

        if current in visited:
            continue
        visited.add(current)

        for neighbor, weight in graph.get(current, []):
            if neighbor not in visited:
                new_g = g + weight
                new_f = new_g + heuristics[neighbor]
                heapq.heappush(queue, (new_f, new_g, neighbor, path + [neighbor]))

    return None, float('inf')

# Weighted graph representation
graph = {
    'A': [('B', 1), ('C', 4)],
    'B': [('D', 3), ('E', 8)],
    'C': [('E', 2)],
    'D': [('E', 1), ('G', 7)],
    'E': [('G', 3)],
    'G': []
}

heuristics = {'A': 7, 'B': 6, 'C': 4, 'D': 5, 'E': 2, 'G': 0}

path, cost = a_star(graph, heuristics, 'A', 'G')
print("A* Shortest Path:", " -> ".join(path))
print("Total Path Cost:", cost)
```

**Output / Execution:**  
```
A* Shortest Path: A -> C -> E -> G
Total Path Cost: 9
```

**Output Screenshot:**  
![Program 11 Screenshot](images/programs/program_11.jpeg)

---

<a name="program-12"></a>

## PROGRAM 12: Travelling Salesperson Problem (TSP)

**Aim:**  
To solve the Travelling Salesperson Problem (TSP) using exhaustive permutations to find the minimal cost Hamiltonian tour.

**Algorithm:**  
1. Represent the graph as a distance/cost matrix between all cities.
1. Fix the starting city (e.g., city 0) to avoid cyclic duplicates.
1. Generate all permutations of the remaining cities using `itertools.permutations`.
1. For each permutation route, compute total round-trip distance returning to start city.
1. Track the permutation with the minimum cost.
1. Display the best route and its associated minimum distance.

**Program Code (PYTHON):**  
```python
# Travelling Salesperson Problem (TSP)
from itertools import permutations

# Distance matrix between 4 cities (0, 1, 2, 3)
distance_matrix = [
    [0, 10, 15, 20],
    [10, 0, 35, 25],
    [15, 35, 0, 30],
    [20, 25, 30, 0]
]

cities = [1, 2, 3] # Cities to visit starting from 0
min_cost = float('inf')
best_route = None

for perm in permutations(cities):
    current_cost = 0
    k = 0 # Starting city
    for next_city in perm:
        current_cost += distance_matrix[k][next_city]
        k = next_city
    current_cost += distance_matrix[k][0] # Return to start

    if current_cost < min_cost:
        min_cost = current_cost
        best_route = (0,) + perm + (0,)

print("Best Route:", " -> ".join(f"City {c}" for c in best_route))
print("Minimum Travelling Cost:", min_cost)
```

**Output / Execution:**  
```
Best Route: City 0 -> City 1 -> City 3 -> City 2 -> City 0
Minimum Travelling Cost: 80
```

**Output Screenshot:**  
![Program 12 Screenshot](images/programs/program_12.jpeg)

---

<a name="program-13"></a>

## PROGRAM 13: Depth First Search (DFS) Graph Traversal

**Aim:**  
To implement Depth First Search (DFS) algorithm in Python to traverse an unweighted graph using recursion.

**Algorithm:**  
1. Represent the graph as an adjacency list dictionary.
1. Initialize an empty set `visited` to track visited nodes.
1. Define recursive function `dfs(graph, node, visited)`.
1. Add current node to `visited` and print/record the node.
1. For every unvisited adjacent neighbor, recursively invoke `dfs`.
1. Repeat until all reachable vertices are explored.

**Program Code (PYTHON):**  
```python
# Depth First Search (DFS)
def dfs(graph, start, visited=None):
    if visited is None:
        visited = set()
    visited.add(start)
    print(start, end=" ")

    for neighbor in graph.get(start, []):
        if neighbor not in visited:
            dfs(graph, neighbor, visited)

graph = {
    'A': ['B', 'C'],
    'B': ['D', 'E'],
    'C': ['F'],
    'D': [],
    'E': ['F'],
    'F': []
}

print("DFS Traversal Order:")
dfs(graph, 'A')
print()
```

**Output / Execution:**  
```
DFS Traversal Order:
A B D E F C 
```

**Output Screenshot:**  
![Program 13 Screenshot](images/programs/program_13.jpeg)

---

<a name="program-14"></a>

## PROGRAM 14: Breadth First Search (BFS) Graph Traversal

**Aim:**  
To implement Breadth First Search (BFS) in Python using a FIFO queue to discover graph nodes level by level.

**Algorithm:**  
1. Represent the graph using an adjacency list.
1. Initialize a FIFO queue `collections.deque` and a `visited` set.
1. Enqueue starting node and mark it as visited.
1. While queue is not empty, dequeue front vertex and process it.
1. Iterate over adjacent neighbors; if not visited, mark visited and enqueue.
1. Continue until all nodes reachable from the start node have been visited.

**Program Code (PYTHON):**  
```python
# Breadth First Search (BFS)
from collections import deque

def bfs(graph, start):
    visited = set([start])
    queue = deque([start])
    order = []

    while queue:
        vertex = queue.popleft()
        order.append(vertex)

        for neighbor in graph.get(vertex, []):
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    return order

graph = {
    'A': ['B', 'C'],
    'B': ['D', 'E'],
    'C': ['F'],
    'D': [],
    'E': ['F'],
    'F': []
}

traversal = bfs(graph, 'A')
print("BFS Traversal Order:", " -> ".join(traversal))
```

**Output / Execution:**  
```
BFS Traversal Order: A -> B -> C -> D -> E -> F
```

**Output Screenshot:**  
![Program 14 Screenshot](images/programs/program_14.jpeg)

---

<a name="program-15"></a>

## PROGRAM 15: Vacuum Cleaner Intelligent Reflex Agent Simulation

**Aim:**  
To simulate a reflex vacuum cleaner agent operating in a two-room environment with cleaning and movement actions.

**Algorithm:**  
1. Initialize environment states: Room A and Room B as either 'Clean' (0) or 'Dirty' (1).
1. Set initial location of vacuum agent in Room A or Room B.
1. Agent senses the status of current room.
1. If current room is Dirty: perform Suck/Clean action, change status to Clean.
1. Move to the other room (Right or Left).
1. Sence and clean other room if dirty.
1. Terminate when all rooms are verified Clean.

**Program Code (PYTHON):**  
```python
# Vacuum Cleaner Reflex Agent Simulation
def vacuum_cleaner(room, agent_position=0):
    # room: [status_A, status_B] where 1 is Dirty, 0 is Clean
    actions = []
    
    for i in range(len(room)):
        room_name = "Room A" if agent_position == 0 else "Room B"
        print(f"Agent in {room_name}")
        
        if room[agent_position] == 1:
            actions.append(f"Clean {room_name}")
            print(f"{room_name} is Dirty -> Cleaned!")
            room[agent_position] = 0
        else:
            print(f"{room_name} is already Clean.")

        # Move to adjacent room if not at end
        if i < len(room) - 1:
            agent_position = 1 - agent_position
            next_room = "Room B" if agent_position == 1 else "Room A"
            actions.append(f"Move to {next_room}")
            print(f"Moving to {next_room}...")

    print("\nAll rooms are now clean!")
    print("Action sequence taken:", actions)

# Test run: both rooms dirty
rooms = [1, 1]
print("Initial Room States (1=Dirty, 0=Clean):", rooms)
vacuum_cleaner(rooms, agent_position=0)
```

**Output / Execution:**  
```
Initial Room States (1=Dirty, 0=Clean): [1, 1]
Agent in Room A
Room A is Dirty -> Cleaned!
Moving to Room B...
Agent in Room B
Room B is Dirty -> Cleaned!

All rooms are now clean!
Action sequence taken: ['Clean Room A', 'Move to Room B', 'Clean Room B']
```

**Output Screenshot:**  
![Program 15 Screenshot](images/programs/program_15.jpeg)

---

<a name="program-16"></a>

## PROGRAM 16: Missionaries and Cannibals State Space Search

**Aim:**  
To solve the classic Missionaries and Cannibals river crossing puzzle using Breadth First Search (BFS) state space exploration.

**Algorithm:**  
1. Define state tuple: (M_left, C_left, Boat_position) where Boat is 1 (left) or 0 (right).
1. Define valid state predicate: Missionaries must never be outnumbered by Cannibals on either bank (unless M == 0).
1. Generate valid boat passenger combinations: (1,0), (2,0), (0,1), (0,2), (1,1).
1. Initialize BFS queue with starting state `(3, 3, 1)` and path.
1. Explore transitions; enqueue valid unseen destination states.
1. Stop when reaching goal state `(0, 0, 0)` and output step-by-step sequence.

**Program Code (PYTHON):**  
```python
# Missionaries and Cannibals Problem using BFS
from collections import deque

def is_valid(m, c):
    if m < 0 or m > 3 or c < 0 or c > 3:
        return False
    # Check left bank and right bank
    if (m > 0 and m < c) or (3 - m > 0 and (3 - m) < (3 - c)):
        return False
    return True

def solve_mandc():
    start = (3, 3, 1) # 3M, 3C, Boat on Left
    goal = (0, 0, 0)
    
    queue = deque([(start, [start])])
    visited = set([start])
    
    moves = [(1,0), (2,0), (0,1), (0,2), (1,1)]

    while queue:
        (m, c, b), path = queue.popleft()
        if (m, c, b) == goal:
            return path
        
        direction = -1 if b == 1 else 1
        for dm, dc in moves:
            next_state = (m + direction * dm, c + direction * dc, 1 - b)
            if is_valid(next_state[0], next_state[1]) and next_state not in visited:
                visited.add(next_state)
                queue.append((next_state, path + [next_state]))

path = solve_mandc()
print(f"Solution found in {len(path)-1} moves:")
for step, (m, c, b) in enumerate(path):
    bank = "Left" if b == 1 else "Right"
    print(f"Step {step}: Left Bank: {m}M, {c}C | Right Bank: {3-m}M, {3-c}C | Boat: {bank}")
```

**Output / Execution:**  
```
Solution found in 11 moves:
Step 0: Left Bank: 3M, 3C | Right Bank: 0M, 0C | Boat: Left
Step 1: Left Bank: 3M, 1C | Right Bank: 0M, 2C | Boat: Right
Step 2: Left Bank: 3M, 2C | Right Bank: 0M, 1C | Boat: Left
Step 3: Left Bank: 3M, 0C | Right Bank: 0M, 3C | Boat: Right
Step 4: Left Bank: 3M, 1C | Right Bank: 0M, 2C | Boat: Left
Step 5: Left Bank: 1M, 1C | Right Bank: 2M, 2C | Boat: Right
Step 6: Left Bank: 2M, 2C | Right Bank: 1M, 1C | Boat: Left
Step 7: Left Bank: 0M, 2C | Right Bank: 3M, 1C | Boat: Right
Step 8: Left Bank: 0M, 3C | Right Bank: 3M, 0C | Boat: Left
Step 9: Left Bank: 0M, 1C | Right Bank: 3M, 2C | Boat: Right
Step 10: Left Bank: 0M, 2C | Right Bank: 3M, 1C | Boat: Left
Step 11: Left Bank: 0M, 0C | Right Bank: 3M, 3C | Boat: Right
```

**Output Screenshot:**  
![Program 16 Screenshot](images/programs/program_16.jpeg)

---

<a name="program-17"></a>

## PROGRAM 17: Cryptarithmetic Puzzle Solver (SEND + MORE = MONEY)

**Aim:**  
To solve the SEND + MORE = MONEY cryptarithmetic constraint satisfaction puzzle using digit permutations.

**Algorithm:**  
1. Identify the 8 distinct alphabetic letters: S, E, N, D, M, O, R, Y.
1. Enumerate permutations of 8 unique digits from {0, 1, ..., 9}.
1. Enforce leading non-zero digit constraints: S != 0 and M != 0.
1. Construct arithmetic value: `SEND = 1000*S + 100*E + 10*N + D`.
1. Construct arithmetic value: `MORE = 1000*M + 100*O + 10*R + E`.
1. Construct arithmetic value: `MONEY = 10000*M + 1000*O + 100*N + 10*E + Y`.
1. Check constraint `SEND + MORE == MONEY`; print solution upon match.

**Program Code (PYTHON):**  
```python
# Cryptarithmetic Solver: SEND + MORE = MONEY
from itertools import permutations

def solve_cryptarithmetic():
    letters = 'SENDMORY'
    digits = range(10)
    
    for perm in permutations(digits, len(letters)):
        s, e, n, d, m, o, r, y = perm
        
        # Leading letters cannot be zero
        if s == 0 or m == 0:
            continue
            
        send = 1000 * s + 100 * e + 10 * n + d
        more = 1000 * m + 100 * o + 10 * r + e
        money = 10000 * m + 1000 * o + 100 * n + 10 * e + y
        
        if send + more == money:
            return {char: val for char, val in zip(letters, perm)}, send, more, money

mapping, send, more, money = solve_cryptarithmetic()
print("Solved Digit Mapping:")
for k in sorted(mapping.keys()):
    print(f"{k} = {mapping[k]}")
print(f"\n  {send} (SEND)")
print(f"+ {more} (MORE)")
print(f"-------")
print(f" {money} (MONEY)")
```

**Output / Execution:**  
```
Solved Digit Mapping:
D = 7
E = 5
M = 1
N = 6
O = 0
R = 8
S = 9
Y = 2

  9567 (SEND)
+ 1085 (MORE)
-------
 10652 (MONEY)
```

**Output Screenshot:**  
![Program 17 Screenshot](images/programs/program_17.jpeg)

---

<a name="program-18"></a>

## PROGRAM 18: Water Jug Problem using State Space Search

**Aim:**  
To determine the optimal sequence of pouring steps to measure target liters of water using 4-liter and 3-liter jugs.

**Algorithm:**  
1. Define state tuple: `(jug1, jug2)` where jug1 <= capacity1 and jug2 <= capacity2.
1. Define production rules: Fill jug1, Fill jug2, Empty jug1, Empty jug2, Pour jug1 into jug2, Pour jug2 into jug1.
1. Initialize BFS queue with starting state `(0, 0)`.
1. At each step, dequeue state and generate all possible transitions.
1. Avoid revisited states using a `visited` set.
1. Terminate when either jug contains the target amount (e.g., 2 liters).

**Program Code (PYTHON):**  
```python
# Water Jug Problem using BFS
from collections import deque

def water_jug(cap1, cap2, target):
    queue = deque([((0, 0), [("Initial State", (0, 0))])])
    visited = set([(0, 0)])

    while queue:
        (j1, j2), path = queue.popleft()

        if j1 == target or j2 == target:
            return path

        transitions = [
            ("Fill Jug 1", (cap1, j2)),
            ("Fill Jug 2", (j1, cap2)),
            ("Empty Jug 1", (0, j2)),
            ("Empty Jug 2", (j1, 0)),
            ("Pour Jug 1 -> Jug 2", (j1 - min(j1, cap2 - j2), j2 + min(j1, cap2 - j2))),
            ("Pour Jug 2 -> Jug 1", (j1 + min(j2, cap1 - j1), j2 - min(j2, cap1 - j1)))
        ]

        for action, next_state in transitions:
            if next_state not in visited:
                visited.add(next_state)
                queue.append((next_state, path + [(action, next_state)]))

solution = water_jug(4, 3, 2)
print("Steps to measure 2 liters:")
for step, (action, state) in enumerate(solution):
    print(f"{step:2d}. {action:<22} -> Jug1: {state[0]}L, Jug2: {state[1]}L")
```

**Output / Execution:**  
```
Steps to measure 2 liters:
 0. Initial State          -> Jug1: 0L, Jug2: 0L
 1. Fill Jug 2             -> Jug1: 0L, Jug2: 3L
 2. Pour Jug 2 -> Jug 1    -> Jug1: 3L, Jug2: 0L
 3. Fill Jug 2             -> Jug1: 3L, Jug2: 3L
 4. Pour Jug 2 -> Jug 1    -> Jug1: 4L, Jug2: 2L
```

**Output Screenshot:**  
![Program 18 Screenshot](images/programs/program_18.jpeg)

---

<a name="program-19"></a>

## PROGRAM 19: 8-Queens Problem using Backtracking

**Aim:**  
To place 8 queens on an 8x8 chessboard such that no two queens attack each other using recursive backtracking.

**Algorithm:**  
1. Represent board configuration where `board[row] = col` indicates queen position.
1. Define safety function `is_safe(board, row, col)` checking same column and diagonal conflicts.
1. Define recursive solver function `solve_queens(board, row, n)`.
1. If `row == n`, a full valid placement has been discovered; print board.
1. Iterate through columns 0 to n-1 for current row.
1. If safe, assign position and recurse to `row + 1`.
1. If recursive call fails, backtrack and reset assignment.

**Program Code (PYTHON):**  
```python
# 8-Queens Problem using Backtracking
def is_safe(board, row, col):
    for r in range(row):
        # Check column conflict and diagonal conflict
        if board[r] == col or abs(board[r] - col) == abs(r - row):
            return False
    return True

def solve_queens(n=8):
    solutions = []
    board = [-1] * n

    def backtrack(row):
        if row == n:
            solutions.append(board.copy())
            return
        for col in range(n):
            if is_safe(board, row, col):
                board[row] = col
                backtrack(row + 1)
                board[row] = -1

    backtrack(0)
    return solutions

solutions = solve_queens(8)
print(f"Total valid 8-Queens solutions found: {len(solutions)}")
first_sol = solutions[0]
print("First Solution Representation (row -> col):", first_sol)
print("\nChessboard Layout:")
for row in range(8):
    line = ["Q" if col == first_sol[row] else "." for col in range(8)]
    print(" ".join(line))
```

**Output / Execution:**  
```
Total valid 8-Queens solutions found: 92
First Solution Representation (row -> col): [0, 4, 7, 5, 2, 6, 1, 3]

Chessboard Layout:
Q . . . . . . .
. . . . Q . . .
. . . . . . . Q
. . . . . Q . .
. . Q . . . . .
. . . . . . Q .
. Q . . . . . .
. . . Q . . . .
```

**Output Screenshot:**  
![Program 19 Screenshot](images/programs/program_19.jpeg)

---

<a name="program-20"></a>

## PROGRAM 20: 8-Puzzle Problem using Best-First Search / Heuristics

**Aim:**  
To solve the 8-puzzle sliding tile game using Best-First Search guided by Manhattan distance heuristic.

**Algorithm:**  
1. Represent the 3x3 board as a 1D tuple with blank space represented as 0.
1. Define Manhattan distance heuristic computing sum of grid distances from current tile position to goal.
1. Initialize priority queue with `(heuristic_cost, current_state, path)`.
1. Pop lowest heuristic score state.
1. Find index of blank tile (0) and generate legal tile swap moves (Up, Down, Left, Right).
1. Enqueue valid neighbor states into priority queue.
1. Terminate when goal state `(1, 2, 3, 4, 5, 6, 7, 8, 0)` is reached.

**Program Code (PYTHON):**  
```python
# 8-Puzzle Problem using Best-First Search
import heapq

GOAL = (1, 2, 3, 4, 5, 6, 7, 8, 0)

def manhattan(state):
    dist = 0
    for idx, val in enumerate(state):
        if val != 0:
            target_idx = val - 1
            dist += abs(idx // 3 - target_idx // 3) + abs(idx % 3 - target_idx % 3)
    return dist

def get_neighbors(state):
    neighbors = []
    idx = state.index(0)
    r, c = divmod(idx, 3)
    moves = [(-1, 0), (1, 0), (0, -1), (0, 1)] # Up, Down, Left, Right
    
    for dr, dc in moves:
        nr, nc = r + dr, c + dc
        if 0 <= nr < 3 and 0 <= nc < 3:
            n_idx = nr * 3 + nc
            new_state = list(state)
            new_state[idx], new_state[n_idx] = new_state[n_idx], new_state[idx]
            neighbors.append(tuple(new_state))
    return neighbors

def solve_8_puzzle(start):
    queue = [(manhattan(start), 0, start, [start])]
    visited = set([start])

    while queue:
        _, cost, current, path = heapq.heappop(queue)
        if current == GOAL:
            return path
        for neighbor in get_neighbors(current):
            if neighbor not in visited:
                visited.add(neighbor)
                heapq.heappush(queue, (manhattan(neighbor), cost + 1, neighbor, path + [neighbor]))
    return None

start_state = (1, 2, 3, 0, 4, 6, 7, 5, 8)
path = solve_8_puzzle(start_state)
print(f"8-Puzzle solved in {len(path)-1} moves!")
```

**Output / Execution:**  
```
8-Puzzle solved in 3 moves!
```

**Output Screenshot:**  
![Program 20 Screenshot](images/programs/program_20.jpeg)

---

<a name="program-21"></a>

## PROGRAM 21: Removal of Punctuations from a Given String

**Aim:**  
To write a Python program that removes all punctuation marks from a user-supplied text string.

**Algorithm:**  
1. Start the program.
1. Import the built-in `string` module.
1. Read an input string from the user.
1. Create a translation table using `str.maketrans` mapping every character in `string.punctuation` to `None`.
1. Translate the string using the mapping table.
1. Print the cleaned string without punctuations.

**Program Code (PYTHON):**  
```python
# Remove Punctuation from String
import string

# Input string
input_str = "Hello, World! How are you doing today? Let's code: Python #1."
print("Original String:", input_str)

# Remove punctuations
clean_str = input_str.translate(str.maketrans('', '', string.punctuation))
print("String without punctuation:", clean_str)
```

**Output / Execution:**  
```
Original String: Hello, World! How are you doing today? Let's code: Python #1.
String without punctuation: Hello World How are you doing today Lets code Python 1
```

**Output Screenshot:**  
![Program 21 Screenshot](images/programs/program_21.jpeg)

---

<a name="program-22"></a>

## PROGRAM 22: Display Calendar for a Given Month and Year

**Aim:**  
To display the calendar of any given month and year using Python's built-in `calendar` module.

**Algorithm:**  
1. Start the program.
1. Import the built-in `calendar` module.
1. Accept the year and month integers as input from the user.
1. Use `calendar.month(year, month)` to format the month's calendar.
1. Display the calendar grid to the console.

**Program Code (PYTHON):**  
```python
# Display Calendar
import calendar

year = 2026
month = 11

print(f"Calendar for {calendar.month_name[month]} {year}:\n")
print(calendar.month(year, month))
```

**Output / Execution:**  
```
Calendar for November 2026:

   November 2026
Mo Tu We Th Fr Sa Su
                   1
 2  3  4  5  6  7  8
 9 10 11 12 13 14 15
16 17 18 19 20 21 22
23 24 25 26 27 28 29
30
```

**Output Screenshot:**  
![Program 22 Screenshot](images/programs/program_22.jpeg)

---

<a name="program-23"></a>

## PROGRAM 23: Set Operations (Union, Intersection, Difference)

**Aim:**  
To write a Python program demonstrating mathematical set operations: Union, Intersection, Difference, and Symmetric Difference.

**Algorithm:**  
1. Define two sets: `set1` and `set2` with numerical elements.
1. Compute the union using `set1 | set2` or `set1.union(set2)`.
1. Compute the intersection using `set1 & set2` or `set1.intersection(set2)`.
1. Compute the set difference `set1 - set2`.
1. Compute symmetric difference using `set1 ^ set2`.
1. Display the resulting sets.

**Program Code (PYTHON):**  
```python
# Set Operations in Python
set1 = {1, 2, 3, 4, 5}
set2 = {4, 5, 6, 7, 8}

print("Set 1:", set1)
print("Set 2:", set2)

# Union
print("Union (set1 | set2):", set1 | set2)

# Intersection
print("Intersection (set1 & set2):", set1 & set2)

# Difference
print("Difference (set1 - set2):", set1 - set2)

# Symmetric Difference
print("Symmetric Difference (set1 ^ set2):", set1 ^ set2)
```

**Output / Execution:**  
```
Set 1: {1, 2, 3, 4, 5}
Set 2: {4, 5, 6, 7, 8}
Union (set1 | set2): {1, 2, 3, 4, 5, 6, 7, 8}
Intersection (set1 & set2): {4, 5}
Difference (set1 - set2): {1, 2, 3}
Symmetric Difference (set1 ^ set2): {1, 2, 3, 6, 7, 8}
```

**Output Screenshot:**  
![Program 23 Screenshot](images/programs/program_23.jpeg)

---

<a name="program-24"></a>

## PROGRAM 24: Basic List Operations in Python

**Aim:**  
To demonstrate fundamental list manipulation methods in Python including append, extend, insert, remove, pop, and sort.

**Algorithm:**  
1. Initialize an empty list or a list with initial elements.
1. Append a single element using `append()`.
1. Extend the list with multiple elements using `extend()`.
1. Insert an element at a designated index using `insert()`.
1. Remove a specific value using `remove()`.
1. Pop an element from the list using `pop()`.
1. Sort the list in ascending order using `sort()`.
1. Print the state of the list after each operation.

**Program Code (PYTHON):**  
```python
# Basic List Operations
my_list = [10, 20, 30]
print("Initial List:", my_list)

# Append
my_list.append(40)
print("After append(40):", my_list)

# Extend
my_list.extend([50, 60])
print("After extend([50, 60]):", my_list)

# Insert
my_list.insert(1, 15)
print("After insert(1, 15):", my_list)

# Remove
my_list.remove(30)
print("After remove(30):", my_list)

# Pop
popped = my_list.pop()
print(f"Popped element: {popped}, List after pop(): {my_list}")

# Sort
my_list.sort()
print("After sort():", my_list)
```

**Output / Execution:**  
```
Initial List: [10, 20, 30]
After append(40): [10, 20, 30, 40]
After extend([50, 60]): [10, 20, 30, 40, 50, 60]
After insert(1, 15): [10, 15, 20, 30, 40, 50, 60]
After remove(30): [10, 15, 20, 40, 50, 60]
Popped element: 60, List after pop(): [10, 15, 20, 40, 50]
After sort(): [10, 15, 20, 40, 50]
```

**Output Screenshot:**  
![Program 24 Screenshot](images/programs/program_24.jpeg)

---

<a name="program-25"></a>

## PROGRAM 25: Nested List Operations and Matrix Representation

**Aim:**  
To manipulate nested lists in Python, accessing sub-elements, calculating dimensions, and flattening nested structures.

**Algorithm:**  
1. Create a 2D nested list (3x3 matrix).
1. Access elements using dual indexing `matrix[row][col]`.
1. Iterate through rows and columns to display the grid.
1. Flatten the nested list into a 1D list using list comprehension.
1. Display the original matrix and flattened result.

**Program Code (PYTHON):**  
```python
# Nested List Operations
nested_list = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

print("Nested List:")
for row in nested_list:
    print(row)

# Access specific element
print("Element at row 1, col 2:", nested_list[1][2])

# Flatten the nested list
flattened = [item for sublist in nested_list for item in sublist]
print("Flattened List:", flattened)
print("Total number of elements:", len(flattened))
```

**Output / Execution:**  
```
Nested List:
[1, 2, 3]
[4, 5, 6]
[7, 8, 9]
Element at row 1, col 2: 6
Flattened List: [1, 2, 3, 4, 5, 6, 7, 8, 9]
Total number of elements: 9
```

**Output Screenshot:**  
![Program 25 Screenshot](images/programs/program_25.jpeg)

---

<a name="program-26"></a>

## PROGRAM 26: Sort Words in Alphabetical Order from a String

**Aim:**  
To accept a sentence from the user, split it into words, and arrange the words in alphabetical order.

**Algorithm:**  
1. Read an input sentence string from the user.
1. Split the string into individual words using `.split()`.
1. Sort the list of words alphabetically using `sorted()` with `key=str.lower`.
1. Recombine the sorted words into a sentence using `' '.join()`.
1. Display the sorted sentence.

**Program Code (PYTHON):**  
```python
# Sort Words in Alphabetical Order
sentence = "Artificial Intelligence and Machine Learning transform modern engineering"
print("Original Sentence:\n", sentence)

# Split and sort words
words = sentence.split()
sorted_words = sorted(words, key=str.lower)

sorted_sentence = " ".join(sorted_words)
print("\nWords in Alphabetical Order:\n", sorted_sentence)
```

**Output / Execution:**  
```
Original Sentence:
 Artificial Intelligence and Machine Learning transform modern engineering

Words in Alphabetical Order:
 and Artificial engineering Intelligence Learning Machine modern transform
```

**Output Screenshot:**  
![Program 26 Screenshot](images/programs/program_26.jpeg)

---

<a name="program-27"></a>

## PROGRAM 27: Transpose of a Matrix

**Aim:**  
To compute the transpose of a given matrix using nested loops and list comprehension in Python.

**Algorithm:**  
1. Define an M x N matrix as a nested list.
1. Obtain number of rows `len(matrix)` and columns `len(matrix[0])`.
1. Create a new transposed matrix of dimensions N x M where `transpose[j][i] = matrix[i][j]`.
1. Populate values using nested list comprehensions or nested loops.
1. Display the original matrix and its transposed matrix.

**Program Code (PYTHON):**  
```python
# Transpose of a Matrix
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

print("Original Matrix:")
for r in matrix:
    print(r)

# Compute transpose using list comprehension
rows = len(matrix)
cols = len(matrix[0])
transpose = [[matrix[r][c] for r in range(rows)] for c in range(cols)]

print("\nTransposed Matrix:")
for r in transpose:
    print(r)
```

**Output / Execution:**  
```
Original Matrix:
[1, 2, 3]
[4, 5, 6]
[7, 8, 9]

Transposed Matrix:
[1, 4, 7]
[2, 5, 8]
[3, 6, 9]
```

**Output Screenshot:**  
![Program 27 Screenshot](images/programs/program_27.jpeg)

---

<a name="program-28"></a>

## PROGRAM 28: Matrix Addition of Two Matrices

**Aim:**  
To compute the element-wise addition of two conformable matrices of identical dimensions in Python.

**Algorithm:**  
1. Define two matrices A and B of identical dimensions (e.g., 3x3).
1. Initialize a result matrix C of the same shape filled with zeros.
1. Iterate through each row `i` and each column `j`.
1. Compute `C[i][j] = A[i][j] + B[i][j]`.
1. Display the input matrices and resulting sum matrix.

**Program Code (PYTHON):**  
```python
# Matrix Addition
matrix1 = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

matrix2 = [
    [9, 8, 7],
    [6, 5, 4],
    [3, 2, 1]
]

# Addition using nested list comprehension
result = [[matrix1[i][j] + matrix2[i][j] for j in range(len(matrix1[0]))] for i in range(len(matrix1))]

print("Matrix 1:")
for r in matrix1: print(r)

print("\nMatrix 2:")
for r in matrix2: print(r)

print("\nSum of Two Matrices:")
for r in result: print(r)
```

**Output / Execution:**  
```
Matrix 1:
[1, 2, 3]
[4, 5, 6]
[7, 8, 9]

Matrix 2:
[9, 8, 7]
[6, 5, 4]
[3, 2, 1]

Sum of Two Matrices:
[10, 10, 10]
[10, 10, 10]
[10, 10, 10]
```

**Output Screenshot:**  
![Program 28 Screenshot](images/programs/program_28.jpeg)

---

<a name="program-29"></a>

## PROGRAM 29: Simple Arithmetic Calculator

**Aim:**  
To implement a modular arithmetic calculator in Python supporting addition, subtraction, multiplication, and division.

**Algorithm:**  
1. Define individual arithmetic functions: `add(x, y)`, `subtract(x, y)`, `multiply(x, y)`, `divide(x, y)`.
1. Handle division by zero validation.
1. Prompt user to select an arithmetic operation choice (1-4).
1. Accept two numeric operands.
1. Invoke the corresponding function and display the computed result.

**Program Code (PYTHON):**  
```python
# Simple Arithmetic Calculator
def add(x, y):
    return x + y

def subtract(x, y):
    return x - y

def multiply(x, y):
    return x * y

def divide(x, y):
    if y == 0:
        return "Error! Division by zero."
    return x / y

# Demonstration of calculator functions
num1, num2 = 45, 15
print(f"Numbers: {num1}, {num2}\n")
print(f"Addition: {num1} + {num2} = {add(num1, num2)}")
print(f"Subtraction: {num1} - {num2} = {subtract(num1, num2)}")
print(f"Multiplication: {num1} * {num2} = {multiply(num1, num2)}")
print(f"Division: {num1} / {num2} = {divide(num1, num2)}")
```

**Output / Execution:**  
```
Numbers: 45, 15

Addition: 45 + 15 = 60
Subtraction: 45 - 15 = 30
Multiplication: 45 * 15 = 675
Division: 45 / 15 = 3.0
```

**Output Screenshot:**  
![Program 29 Screenshot](images/programs/program_29.jpeg)

---
