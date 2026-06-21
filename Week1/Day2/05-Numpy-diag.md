# NumPy `diag()` — Complete Guide

`np.diag()` is one of the most useful matrix functions in NumPy.

Unlike `eye()` and `identity()`, which **create identity matrices**, `diag()` works with **diagonals**.

It has **two different behaviors** depending on the input:

1. **If you give it a 1D array**, it creates a diagonal matrix.
2. **If you give it a 2D array**, it extracts the diagonal.

---

# What is a Diagonal?

Consider the matrix:

```text
1 2 3
4 5 6
7 8 9
```

The **main diagonal** is

```text
1
  5
    9
```

Elements:

```text
1, 5, 9
```

---

# Syntax

```python
numpy.diag(v, k=0)
```

---

# Parameters

| Parameter | Description            |
| --------- | ---------------------- |
| `v`       | Input array (1D or 2D) |
| `k`       | Which diagonal to use  |

---

# Behavior 1: Creating a Diagonal Matrix

If the input is **1D**, NumPy creates a square matrix.

---

## Example

```python
import numpy as np

arr = np.diag([1, 2, 3])

print(arr)
```

Output

```text
[[1 0 0]
 [0 2 0]
 [0 0 3]]
```

Notice:

* 1 goes on the first diagonal position.
* 2 goes on the second.
* 3 goes on the third.
* Every other position becomes 0.

---

## Another Example

```python
arr = np.diag([10, 20, 30, 40])

print(arr)
```

Output

```text
[[10  0  0  0]
 [ 0 20  0  0]
 [ 0  0 30  0]
 [ 0  0  0 40]]
```

---

# Behavior 2: Extracting the Diagonal

If the input is **2D**, `diag()` extracts the diagonal.

---

## Example

```python
matrix = np.array([
    [1,2,3],
    [4,5,6],
    [7,8,9]
])

print(np.diag(matrix))
```

Output

```text
[1 5 9]
```

It returns a **1D array**, not another matrix.

---

## Another Example

```python
matrix = np.array([
    [10,20,30],
    [40,50,60],
    [70,80,90]
])

print(np.diag(matrix))
```

Output

```text
[10 50 90]
```

---

# Parameter `k`

`k` determines **which diagonal** to use.

Default:

```python
k = 0
```

This means the main diagonal.

---

# Upper Diagonal (`k = 1`)

### Creating

```python
arr = np.diag([1,2,3], k=1)

print(arr)
```

Output

```text
[[0 1 0 0]
 [0 0 2 0]
 [0 0 0 3]
 [0 0 0 0]]
```

The values move **one column to the right**.

Notice the matrix becomes **4 × 4**.

Why?

Because the shifted diagonal needs extra space.

---

### Extracting

```python
matrix = np.array([
    [1,2,3],
    [4,5,6],
    [7,8,9]
])

print(np.diag(matrix, k=1))
```

Output

```text
[2 6]
```

The upper diagonal contains:

```text
2
  6
```

---

# Lower Diagonal (`k = -1`)

### Creating

```python
arr = np.diag([1,2,3], k=-1)

print(arr)
```

Output

```text
[[0 0 0 0]
 [1 0 0 0]
 [0 2 0 0]
 [0 0 3 0]]
```

The diagonal shifts **one row downward**.

---

### Extracting

```python
matrix = np.array([
    [1,2,3],
    [4,5,6],
    [7,8,9]
])

print(np.diag(matrix, k=-1))
```

Output

```text
[4 8]
```

---

# Larger Positive Offset

```python
arr = np.diag([5,6], k=2)

print(arr)
```

Output

```text
[[0 0 5 0]
 [0 0 0 6]
 [0 0 0 0]
 [0 0 0 0]]
```

---

# Larger Negative Offset

```python
arr = np.diag([5,6], k=-2)

print(arr)
```

Output

```text
[[0 0 0 0]
 [0 0 0 0]
 [5 0 0 0]
 [0 6 0 0]]
```

---

# Visual Representation

Input

```python
[10,20,30]
```

Output

```text
10 0  0
0 20  0
0 0 30
```

---

Input

```text
10 2 3
4 20 6
7 8 30
```

Output

```python
[10 20 30]
```

---

# Difference Between `diag()`, `eye()`, and `identity()`

| Function           | Purpose                                         |
| ------------------ | ----------------------------------------------- |
| `np.identity(3)`   | Creates an identity matrix                      |
| `np.eye(3)`        | Creates an identity-like matrix (more flexible) |
| `np.diag([1,2,3])` | Creates a diagonal matrix using your values     |
| `np.diag(matrix)`  | Extracts the diagonal from a matrix             |

---

# Practical Examples

## Creating a Diagonal Matrix

```python
values = np.array([4, 7, 9])

matrix = np.diag(values)

print(matrix)
```

Output

```text
[[4 0 0]
 [0 7 0]
 [0 0 9]]
```

---

## Extracting Student Marks

```python
marks = np.array([
    [90,80,70],
    [75,85,65],
    [60,50,95]
])

print(np.diag(marks))
```

Output

```text
[90 85 95]
```

---

# Common Mistake

Many beginners expect this:

```python
np.diag([1,2,3])
```

to return

```text
[1 2 3]
```

It does **not**.

Since the input is **1D**, it **creates** a diagonal matrix.

Only when the input is **2D** does it **extract** a diagonal.

A good rule to remember:

* **1D input → Build a diagonal matrix**
* **2D input → Extract the diagonal**

---

# Summary Table

| Input    | Output                    |
| -------- | ------------------------- |
| 1D array | Creates a diagonal matrix |
| 2D array | Extracts the diagonal     |
| `k = 0`  | Main diagonal             |
| `k > 0`  | Upper diagonal            |
| `k < 0`  | Lower diagonal            |

---

# Key Takeaways

* `np.diag()` has **two behaviors** based on the input.
* A **1D array** becomes a square diagonal matrix.
* A **2D array** returns its diagonal as a 1D array.
* The `k` parameter lets you work with diagonals above (`k > 0`) or below (`k < 0`) the main diagonal (`k = 0`).
* Unlike `np.eye()` and `np.identity()`, `diag()` allows you to place **custom values** on the diagonal or extract existing diagonal values from a matrix.
