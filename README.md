# N-Queens Local Search and Optimization

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Metaheuristics-blue)
![License](https://img.shields.io/badge/License-MIT-green)

Implementation and empirical comparison of five local-search and metaheuristic algorithms on the **N-Queens** problem.

## Overview

A board is represented as a length-N list where `state[c] = r` places the queen of column `c` on row `r`, which guarantees exactly one queen per column. The objective is to **minimize the number of attacking pairs** of queens. The notebook implements each algorithm from scratch and benchmarks them as the board grows.

## Algorithms

1. **Steepest-ascent Hill Climbing** - always moves to the best-improving neighbor
2. **First-choice Hill Climbing** - moves to the first randomly sampled improving neighbor
3. **Simulated Annealing** - accepts worsening moves with a temperature-decaying probability (geometric cooling)
4. **Local Beam Search** - keeps the best k states each iteration, sweeping k in {5, 10, 20}
5. **Genetic Algorithm** - selection, single-point crossover, and mutation on a population of boards

## Experiments

Each algorithm is evaluated on:

- **Best conflicts found** (lower is better)
- **Runtime** in seconds
- **Convergence curves** (average conflicts vs. steps, averaged over 30 runs)

Board sizes N = 20 and N = 25 are used to show how the methods scale.

## Results summary

For N = 20 over 30 runs:

| Algorithm | Best conflicts | Average runtime (s) |
|-----------|----------------|---------------------|
| Steepest Hill Climbing | 1 | 0.07 |
| First-Choice Hill Climbing | 1 | 0.04 |
| Simulated Annealing | 0 | 0.43 |
| Local Beam Search (k=10) | 0 | 26.4 |
| Genetic Algorithm | 1 | 0.13 |

Simulated Annealing and Local Beam Search reliably reach a conflict-free solution; the hill-climbing variants are fastest but get stuck in local optima. A full written analysis is provided in [report.pdf](report.pdf).

## Getting started

```bash
pip install -r requirements.txt
jupyter notebook nqueens_local_search.ipynb
```

## Tech stack

Python standard library (`random`, `math`, `time`) with `matplotlib` for convergence plots.

## License

Released under the MIT License. See [LICENSE](LICENSE).
