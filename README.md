# Generating and counting mazes

How many different mazes fit on an n × m grid? A perfect maze is a **spanning tree** of the grid graph: every cell is connected, with no loops. That turns a puzzle into linear algebra.

![Three random 20 × 20 mazes](images/mazes.png)

## Results

| Grid | Number of mazes |
|---|---|
| 2 × 2 | 4 |
| 3 × 3 | 192 |
| 4 × 4 | 100,352 |
| 8 × 8 | 126,231,322,912,498,539,682,594,816 |

- **Three counting methods that agree:** brute force on small grids, Kirchhoff's matrix-tree theorem, and a closed-form product of cosines.
- **Exact arithmetic:** a floating-point determinant is already wrong on a 7 × 7 grid, so the determinant is computed on integers with Bareiss' algorithm.
- **Proof of the 2 × n recurrence:** a(n) = 4a(n-1) - a(n-2).
- **Known limitation:** the depth-first generator always returns a valid maze, but it is far from uniform. In 30,000 draws on a 3 × 3 grid, it produced only 14 of the 192 possible mazes.

## Run it

```
pip install -r requirements.txt
jupyter notebook labyrinthes.ipynb
```

The notebook is written in French.

## Next step

Implement Wilson's algorithm, which samples spanning trees uniformly, and compare both generators with a chi-squared test.

## About

Martin Boydron, Computer Science and Mathematics student at Université Paris-Saclay. This started as a university group project, for which I wrote the code.
