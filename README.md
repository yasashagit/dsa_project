# Data Structures and Algorithms from Scratch

The classic data structures and algorithms written in plain Python, then timed to see if they behave the way Big O says they should.

![Sorting times: bubble and insertion sort climb steeply while merge sort stays almost flat](docs/sorting.png)

Everything is explained and demonstrated in one notebook: [notebook/Demo_file.ipynb](notebook/Demo_file.ipynb). GitHub shows it with all the results, so there is nothing to install just to read it.

## Contributors

Built for the *Data Structures and Algorithms* course at Turku University of Applied Sciences, autumn 2025.

<table>
  <tr>
    <td align="center" width="260"><a href="https://github.com/Sairanyx"><img src="https://github.com/Sairanyx.png?size=200" width="100" alt="Eduard Rednic"><br><b>Eduard Rednic</b></a><br>AVL tree, binary tree, list, most of the notebook</td>
    <td align="center" width="260"><a href="https://github.com/yasashagit"><img src="https://github.com/yasashagit.png?size=200" width="100" alt="Oleksandr Yakovlev"><br><b>Oleksandr Yakovlev</b></a><br>Sorting and searching, hash table, binary search tree, linked list, stack, queue, array</td>
  </tr>
</table>

## What's inside

| Structure | Highlights | Code |
|---|---|---|
| Array, List | Insert, delete and search by index or value, on top of Python lists | [datastructures.py](dsa/datastructures.py) |
| Linked list | Singly linked, insert at the front or the end | [datastructures.py](dsa/datastructures.py) |
| Stack, Queue | LIFO and FIFO, with every main operation in O(1) | [datastructures.py](dsa/datastructures.py) |
| Hash table | Collisions handled by chaining, integer keys, fixed size | [hashtable.py](dsa/hashtable.py) |
| Binary tree | Filled level by level, four traversals | [trees.py](dsa/trees.py) |
| Binary search tree | Insert, search, delete and four traversals | [trees.py](dsa/trees.py) |
| AVL tree | Rebalances itself with rotations after every insert | [trees.py](dsa/trees.py) |

| Algorithm | Average time | Code |
|---|---|---|
| Bubble sort | O(n²) | [algorithms.py](dsa/algorithms.py) |
| Insertion sort | O(n²) | [algorithms.py](dsa/algorithms.py) |
| Merge sort | O(n log n) | [algorithms.py](dsa/algorithms.py) |
| Linear search | O(n) | [algorithms.py](dsa/algorithms.py) |
| Binary search | O(log n) | [algorithms.py](dsa/algorithms.py) |

## Results

**Sorting.** At 2,000 elements, bubble sort takes about 0.09 s and merge sort about 0.002 s.

**Searching.** In a list of one million items, linear search takes about 0.02 s. Binary search and the hash table stay so close to zero that they look flat.

| Linear and binary search | Linear search and hash table |
|---|---|
| ![Linear search time grows with the list, binary search stays near zero](docs/searching.png) | ![Linear search time grows with the list, hash table lookup stays near zero](docs/hash_table.png) |

The trees can draw themselves. This is the AVL tree after adding ten programming languages one by one:

<p align="center"><img src="docs/avl_tree.svg" alt="A balanced AVL tree with JavaScript at the root" width="380"></p>

## Run it yourself

You need Python 3 and, for the tree drawings, the [Graphviz](https://graphviz.org/download/) program itself.

```bash
git clone https://github.com/Sairanyx/dsa_project.git
cd dsa_project
pip install -r requirements.txt
cd notebook
jupyter notebook Demo_file.ipynb
```

Or use the code directly from the main folder:

```python
from dsa.algorithms import binary_search, merge_sort
from dsa.trees import AVLTree

numbers = merge_sort([9, 1, 7, 3, 5])
print(binary_search(numbers, 7))   # 3

tree = AVLTree()
for n in [1, 2, 3, 4, 5, 6, 7]:
    tree.insert(n)
tree.preprint()                    # 4 2 1 3 6 5 7
```

## Licence

Copyright 2025-2026 Eduard Rednic and Oleksandr Yakovlev. **All rights reserved.** You are welcome to read and run the code to learn from it, but please don't copy it or hand it in as your own. See [LICENSE](LICENSE).

---

Part of my portfolio. More projects and my studies: [journey-to-ai-robotics](https://github.com/Sairanyx/journey-to-ai-robotics)
