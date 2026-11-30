# AVL Tree Insertion in C++

A C++ implementation of an AVL tree (a self-balancing binary search tree), together with a worked example showing how the tree is built and how it rebalances itself when a new key is inserted.

## What this project does

The program inserts the keys `40, 30, 50, 20, 60, 35, 45, 46, 41, 70` into an AVL tree, prints the in-order traversal, then inserts `44` and prints the traversal again. The insertion of `44` is the only one that makes the tree unbalanced, so it is the one that triggers a rotation.

The PDF in this repository walks through the same example visually:

- The tree after the first ten keys
- The insertion of `44` and the node that becomes unbalanced
- The rotations that restore balance
- A flowchart of the whole process: insert, check for imbalance, correct it

## Files

| File | Description |
|------|-------------|
| `avl_tree.cpp` | C++ source code |
| `AVL_Tree_Construction.pdf` | Step-by-step tree diagrams and flowchart |

## How an AVL tree works

An AVL tree is a binary search tree in which every node satisfies:

```
balance factor (BF) = height(left subtree) - height(right subtree)
-1 <= BF <= 1
```

After each insertion, heights are updated from the new node back up to the root. If a node reaches a balance factor of +2 or -2, it is fixed with one of four cases:

| Case | Condition | Fix |
|------|-----------|-----|
| Left-Left (LL) | BF > 1 and new key is in the left child's left subtree | Right rotation |
| Right-Right (RR) | BF < -1 and new key is in the right child's right subtree | Left rotation |
| Left-Right (LR) | BF > 1 and new key is in the left child's right subtree | Left rotation on the left child, then right rotation |
| Right-Left (RL) | BF < -1 and new key is in the right child's left subtree | Right rotation on the right child, then left rotation |

## Worked example: inserting 44

After the first ten keys the tree is balanced with root `40`:

```
              40
           /      \
        30          50
       /  \        /  \
     20    35    45    60
                /  \     \
              41    46    70
```

Inserting `44` places it as the right child of `41`. Going back up, nodes `41`, `45` and `50` are still within range, but the root `40` now has a balance factor of `2 - 4 = -2`. Its right child `50` leans left, so this is the **Right-Left (RL) case**:

1. Right-rotate `50`
2. Left-rotate `40`

The final balanced tree has root `45`:

```
              45
           /      \
        40          50
       /  \        /  \
     30    41    46    60
    /  \     \            \
  20    35    44           70
```

## Build and run

Requires a C++ compiler such as `g++` or `clang++`.

```bash
g++ -Wall -Wextra -o avl_tree avl_tree.cpp
./avl_tree
```

## Expected output

```
AVL Tree before inserting 44: 20 30 35 40 41 45 46 50 60 70
AVL Tree after inserting 44: 20 30 35 40 41 44 45 46 50 60 70
```

Both lines are sorted, which confirms the binary search tree property holds before and after the rotations.

## Code overview

| Function | Purpose |
|----------|---------|
| `createNode(value)` | Allocates a new node with height 1 |
| `height(n)` | Returns a node's height (0 for an empty subtree) |
| `getBalance(n)` | Returns the balance factor of a node |
| `rightRotate(y)` / `leftRotate(x)` | Single rotations; update heights and return the new subtree root |
| `insert(node, value)` | Recursive BST insertion followed by rebalancing; duplicate keys are ignored |
| `inorder(root)` | Prints the keys in sorted order |

Insertion runs in O(log n) time because the tree height is always O(log n).

## Notes

- Nodes are allocated with `new` and are not freed before the program exits. This is harmless for this small demo, but a longer-running program would need a function that deletes the tree.
- Only insertion is implemented; deletion is not included.
