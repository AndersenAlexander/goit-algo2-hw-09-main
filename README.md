# Homework on the topic "Local Search, Heuristics and Simulated Annealing"

## Task Description

Implement a program to minimize the Sphere function `f ( x ) = ∑ i = 1 n x i 2`,
using three different approaches to local optimization:

- Hill Climbing algorithm

- Random Local Search

- Simulated Annealing

![Results](./assets/print_screen_1.png)

### Specifications

1. The function limits are defined as x i ∈ [ − 5 , 5 ] for each parameter x i.

2. The algorithms must return the optimal point (a list of x coordinates) and the value
of the function at this point.

3. Implement three optimization methods:

- `hill_climbing` — hill climbing algorithm.

- `random_local_search` — random local search.

- `simulated_annealing` — simulated annealing.

4. Each algorithm should accept an `iterations` parameter, which specifies the maximum
number of iterations for the algorithm to execute.

5. Algorithms should terminate execution under one of the following conditions:

- The change in the value of the objective function or the position of a point in the solution space between
two consecutive iterations becomes less than epsilon, where epsilon is the accuracy parameter and determines the sensitivity of the algorithm to small improvements.

- The annealing algorithm takes into account the temperature: if the temperature decreases
to a value less than epsilon, the algorithm terminates execution, since this
indicates that the search capacity of the algorithm is exhausted.

### Acceptance Criteria

📌 The homework acceptance criteria are a mandatory condition for the mentor to consider the homework. If any of the criteria is not met, the mentor
sends the homework for revision without evaluation. If you "just need to clarify"😉 or
you get stuck at any stage of execution - contact the mentor in
Slack). The algorithms work within the specified range $x_i \in [-5, 5]$.
The program finds an approximation to the global minimum of the function. The results of
all three algorithms are presented in text in an understandable form.

### Program Template

```python
import random import math

# Sphere Function Definition

def sphere_function(x): return sum(xi ** 2 for xi in x)

# Hill Climbing

def hill_climbing(func, bounds, iterations=1000, epsilon=1e-6): pass

# Random Local Search

def random_local_search(func, bounds, iterations=1000, epsilon=1e-6): pass

# Simulated Annealing

def simulated_annealing(func, bounds, iterations=1000, temp=1000,
cooling_rate=0.95, epsilon=1e-6): pass

if **name** == "**main**":

# Function Bounds

bounds = [(-5, 5), (-5, 5)]

# Algorithm Execution

print("Hill Climbing:") hc_solution, hc_value = hill_climbing(sphere_function,
bounds) print("Solution:", hc_solution, "Value:", hc_value)

print("\nRandom Local Search:") rls_solution, rls_value =
random_local_search(sphere_function, bounds) print("Solution:", rls_solution,
"Value:", rls_value)

print("\nSimulated Annealing:") sa_solution, sa_value =
simulated_annealing(sphere_function, bounds) print("Solution:", sa_solution,
"Value:", sa_value)
```

### Example of execution

```bush
Hill Climbing: Solution: [0.0005376968388007969, 0.0007843237077809137]
Value: 9.042815690435702e-07

Random Local Search: Solution: [0.030871215407484165, 0.10545563391334589]
Value: 0.012073922664800917

Simulated Annealing: Solution: [0.024585173708439823, -0.00484719941675793]
Value: 0.0006279261084599791
```

## Preparing and uploading homework

1. Create a public repository `goit-algo2-hw-09`.
2. Complete the assignment and submit it to your repository. Download the working
files to your computer and attach them to the LMS as a `zip`.
3. The archive name must be in the format `DZ9_NAME`.
4. Attach a link to the repository `goit-algo2-hw-09` and send for
verification.

## Submission format

- Attached repository files in zip format with the name `DZ9_NAME`.

- Link to the repository.

## Evaluation format

Pass / Fail

### Result of the completed DZ

![Results](./assets/print_screen_2.png)