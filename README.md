# Common Algorithms in Python

Reference implementations of common algorithms with tests, organized by algorithm family.

## Status

- Active maintenance
- Educational and interview-prep reference with practical code organization

## Implemented Algorithms

### Sorting

- [Bubble Sort](src/sorting/bubble_sort.py)
- [Merge Sort](src/sorting/merge_sort.py)
- [Quick Sort](src/sorting/quick_sort.py)

### Searching

- [Linear Search](src/searching/linear_search.py)
- [Binary Search](src/searching/binary_search.py)

### Graph Algorithms

- [Dijkstra](src/graph_algorithms/dijkstra.py)
- [A*](src/graph_algorithms/a_star.py)

## Project Layout

```text
common-algorithms/
├── src/
│   ├── sorting/
│   ├── searching/
│   └── graph_algorithms/
└── tests/
```

## Quickstart

```bash
git clone https://github.com/tonianev/common-algorithms.git
cd common-algorithms
python3 -m venv .venv
source .venv/bin/activate
pip install -U pip pytest
```

## Run Tests

```bash
pytest -q
```

## Design Goals

- Keep implementations readable and focused
- Include tests for correctness and regressions
- Keep structure extensible for adding new algorithms

## License

MIT. See [LICENSE](LICENSE).
