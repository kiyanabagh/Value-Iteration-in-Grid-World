# Value Iteration in Grid World

Implementation of the Value Iteration algorithm for solving a Grid World Markov Decision Process (MDP). The project computes optimal state values and policies under different discount factors and visualizes results using a GUI.

---

## Features

* Value Iteration from scratch
* Supports deterministic and stochastic environments
* Handles walls, terminal states, and transition noise
* Extracts optimal policy (arrow directions)
* GUI visualization using tkinter
* Compares behavior across γ = 0.90, 0.95, 0.99
* Displays convergence iteration counts

---

## How to Run

1. Clone the repository or download the files
2. Open a terminal in the project folder
3. Run:

```bash
python3 MDP.py
```

4. Enter a grid file when prompted:

```
gridworld_easy.txt
gridworld_medium.txt
gridworld_hard.txt
```

---

## Output

* GUI window showing:

  * State values V(s)
  * Optimal policy (arrows)
* Separate visualization for each discount factor:

  * γ = 0.90
  * γ = 0.95
  * γ = 0.99
* Terminal displays number of iterations until convergence

---

## Grid Format

Each grid file defines:

* Grid size (rows, cols)
* Start state
* Terminal states with rewards
* Walls (blocked cells)
* Step reward
* Noise (transition uncertainty)

---

## Key Insights

* Lower γ favors short-term rewards and safer paths
* Higher γ favors long-term rewards and risk-taking
* Stochastic transitions significantly affect policy decisions
* Higher γ requires more iterations to converge

---

## Tech Stack

* Python
* tkinter
* math

---

## Notes

* No external RL libraries used
* Works with any valid gridworld specification file
* Designed for educational use in reinforcement learning and MDPs
