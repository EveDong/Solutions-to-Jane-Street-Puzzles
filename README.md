# Jane Street puzzle solutions

[Browse all 153 answers](ANSWERS.md) · [Open the notebook index](Index.ipynb) · [Jane Street archive](https://www.janestreet.com/puzzles/archive/)

Each [Jane Street puzzle](https://www.janestreet.com/puzzles/) from January 2014 through November 2026 has a separate Jupyter notebook with an answer, a derivation or check, and links to the puzzle and its official solution. The archive lists ten puzzles for 2020.

## Illustrated solutions

135 notebooks include a diagram with a short explanation. The figures are saved in the notebooks, so you can view them on GitHub or offline.

- [Hooks #6](solutions/2019/11-hooks-6.ipynb) shows how blanks split the highlighted column into four numbers.
- [Single-Cross](solutions/2020/02-single-cross.ipynb) pairs the possible starting points with the probability curve for different segment lengths.
- [Fences 2](solutions/2024/09-fences-2.ipynb) traces the loop and its reflection axis across a hexagonal grid.

## Archive by year

| Year | Notebooks | Solve | Check | Reasoning |
| :-- | --: | --: | --: | --: |
| [2026](solutions/2026/README.md) | 11 | 4 | 7 | 0 |
| [2025](solutions/2025/README.md) | 12 | 8 | 4 | 0 |
| [2024](solutions/2024/README.md) | 12 | 5 | 6 | 1 |
| [2023](solutions/2023/README.md) | 12 | 4 | 8 | 0 |
| [2022](solutions/2022/README.md) | 12 | 5 | 6 | 1 |
| [2021](solutions/2021/README.md) | 12 | 9 | 2 | 1 |
| [2020](solutions/2020/README.md) | 10 | 8 | 1 | 1 |
| [2019](solutions/2019/README.md) | 12 | 11 | 1 | 0 |
| [2018](solutions/2018/README.md) | 12 | 7 | 5 | 0 |
| [2017](solutions/2017/README.md) | 12 | 7 | 5 | 0 |
| [2016](solutions/2016/README.md) | 12 | 6 | 5 | 1 |
| [2015](solutions/2015/README.md) | 12 | 6 | 2 | 4 |
| [2014](solutions/2014/README.md) | 12 | 6 | 5 | 1 |
| **Total** | **153** | **86** | **57** | **10** |

## Reading the notebooks

- **Solve** notebooks compute an answer from clues, a derivation or a construction. Some use a manual transcription of a diagram or an interpretation of word clues.
- **Check** notebooks test a candidate, such as a board or a route, against the constraints or scoring rules. A feasible candidate alone does not prove optimality.
- **Reasoning** notebooks explain the answer in prose and mathematics. Some include code to draw the diagram.

To reproduce a result, select a Python 3 kernel in Jupyter and run the cells in order. The calculations and checks use the standard library. The optional plotting cells use Matplotlib and its NumPy dependency. The saved outputs were generated with Python 3.12.7 and Matplotlib 3.10.0.

This is an unofficial collection. The explanations draw on the published solutions linked in each notebook. Puzzle statements and artwork belong to their respective owners.
