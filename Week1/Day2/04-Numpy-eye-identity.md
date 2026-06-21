# NumPy `eye()` and `identity()` — Complete Guide

Both `np.eye()` and `np.identity()` create an **identity matrix**.

An identity matrix is a square matrix in which:

* Every element on the **main diagonal** is `1`.
* Every other element is `0`.

Example:

```text
1 0 0
0 1 0
0 0 1
```

Identity matrices are widely used in:

* Linear Algebra
* Machine Learning
* Computer Graphics
* Scientific Computing
* Matrix Operations

---

# What is an Identity Matrix?

An identity matrix is similar to the number **1** in normal arithmetic.

Just as:

```text
5 × 1 = 5
```

For matrices:

```text
A × I = A
```

where:

* `A` is any compatible matrix.
* `I` is the identity matrix.

It acts as the **multiplicative identity** for matrices.

---

# 1. `np.identity()`

## Purpose

Creates a **square identity matrix**.

---

# Syntax

```python
numpy.identity(n, dtype=float, like=None)
```

---

# Parameters

## 1. n (Required)

Size of the square matrix.

Example

```python
import numpy as np

arr = np.identity(3)

print(arr)
```

Output

```text
[[1. 0. 0.]
 [0. 1. 0.]
 [0. 0. 1.]]
```

Since `n = 3`

Rows = 3

Columns = 3

---

## 2. dtype

Default

```python
float
```

Example

```python
arr = np.identity(4, dtype=int)

print(arr)
```

Output

```text
[[1 0 0 0]
 [0 1 0 0]
 [0 0 1 0]
 [0 0 0 1]]
```

---

# 5×5 Identity Matrix

```python
arr = np.identity(5)

print(arr)
```

Output

```text
[[1. 0. 0. 0. 0.]
 [0. 1. 0. 0. 0.]
 [0. 0. 1. 0. 0.]
 [0. 0. 0. 1. 0.]
 [0. 0. 0. 0. 1.]]
```

---

# Return Value

Returns

```python
numpy.ndarray
```

---

# Limitation

`identity()` **always creates a square matrix**.

You cannot create

```text
3 × 5
```

or

```text
4 × 7
```

identity-like matrices using `identity()`.

---

# 2. `np.eye()`

## Purpose

Creates an identity-like matrix.

Unlike `identity()`, it can create:

* Square matrices
* Rectangular matrices
* Shifted diagonals

It is much more flexible.

---

# Syntax

```python
numpy.eye(
    N,
    M=None,
    k=0,
    dtype=float,
    order='C',
    like=None
)
```

---

# Parameters

## 1. N (Required)

Number of rows.

Example

```python
np.eye(3)
```

Output

```text
[[1. 0. 0.]
 [0. 1. 0.]
 [0. 0. 1.]]
```

---

## 2. M (Optional)

Number of columns.

Default

```python
M = N
```

If omitted,

the matrix is square.

---

Example

```python
arr = np.eye(3,5)

print(arr)
```

Output

```text
[[1. 0. 0. 0. 0.]
 [0. 1. 0. 0. 0.]
 [0. 0. 1. 0. 0.]]
```

Rows = 3

Columns = 5

---

Another example

```python
arr = np.eye(5,3)

print(arr)
```

Output

```text
[[1. 0. 0.]
 [0. 1. 0.]
 [0. 0. 1.]
 [0. 0. 0.]
 [0. 0. 0.]]
```

Rows = 5

Columns = 3

---

## 3. k (Diagonal Offset)

This is the most powerful feature of `eye()`.

Default

```python
k = 0
```

Meaning

Main diagonal.

---

### Main Diagonal

```python
np.eye(4)
```

Output

```text
1 0 0 0
0 1 0 0
0 0 1 0
0 0 0 1
```

---

### Upper Diagonal

```python
np.eye(4, k=1)
```

Output

```text
0 1 0 0
0 0 1 0
0 0 0 1
0 0 0 0
```

The diagonal moves **one column to the right**.

---

### Lower Diagonal

```python
np.eye(4, k=-1)
```

Output

```text
0 0 0 0
1 0 0 0
0 1 0 0
0 0 1 0
```

The diagonal moves **one row downward**.

---

### Larger Positive Offset

```python
np.eye(5, k=2)
```

Output

```text
0 0 1 0 0
0 0 0 1 0
0 0 0 0 1
0 0 0 0 0
0 0 0 0 0
```

---

### Larger Negative Offset

```python
np.eye(5, k=-2)
```

Output

```text
0 0 0 0 0
0 0 0 0 0
1 0 0 0 0
0 1 0 0 0
0 0 1 0 0
```

---

## 4. dtype

Example

```python
arr = np.eye(3, dtype=int)

print(arr)
```

Output

```text
[[1 0 0]
 [0 1 0]
 [0 0 1]]
```

---

## 5. order

Default

```python
order='C'
```

Row-major memory layout.

Can also use

```python
order='F'
```

Column-major order.

---

## 6. like

Advanced parameter for NumPy-compatible array libraries.

Usually ignored by beginners.

---

# Difference Between `identity()` and `eye()`

| Feature              | `identity()` | `eye()` |
| -------------------- | ------------ | ------- |
| Square matrix        | ✅ Yes        | ✅ Yes   |
| Rectangular matrix   | ❌ No         | ✅ Yes   |
| Shift diagonal (`k`) | ❌ No         | ✅ Yes   |
| Specify columns      | ❌ No         | ✅ Yes   |
| More flexible        | ❌ No         | ✅ Yes   |

---

# Visual Comparison

## `identity(4)`

```text
1 0 0 0
0 1 0 0
0 0 1 0
0 0 0 1
```

---

## `eye(4, k=1)`

```text
0 1 0 0
0 0 1 0
0 0 0 1
0 0 0 0
```

---

## `eye(4, k=-1)`

```text
0 0 0 0
1 0 0 0
0 1 0 0
0 0 1 0
```

---

## `eye(3,5)`

```text
1 0 0 0 0
0 1 0 0 0
0 0 1 0 0
```

---

# Practical Uses

## Identity Matrix for Matrix Multiplication

```python
A = np.array([
    [2, 4],
    [6, 8]
])

I = np.identity(2)

print(A @ I)
```

Output

```text
[[2 4]
 [6 8]]
```

The matrix remains unchanged.

---

## Creating a Mask

```python
mask = np.eye(5, dtype=int)

print(mask)
```

Useful for selecting diagonal elements.

---

## Offset Diagonal

```python
upper = np.eye(5, k=1)

print(upper)
```

Useful in matrix algorithms and graph representations.

---

# Summary

| Function                 | Purpose                                                                            | Returns   |
| ------------------------ | ---------------------------------------------------------------------------------- | --------- |
| `np.identity(n)`         | Creates a square identity matrix                                                   | `ndarray` |
| `np.eye(N, M=None, k=0)` | Creates square or rectangular identity-like matrices with optional diagonal shifts | `ndarray` |

---

# Key Takeaways

* An **identity matrix** contains `1`s on the main diagonal and `0`s elsewhere.
* `np.identity()` is simple and only creates **square** identity matrices.
* `np.eye()` is more powerful because it supports:

  * Rectangular matrices (`M`)
  * Shifted diagonals (`k`)
  * Square matrices
* Use `identity()` when you only need a standard identity matrix.
* Use `eye()` when you need greater flexibility, such as custom dimensions or shifted diagonals.
* Both functions return a NumPy `ndarray` and default to `float64` unless a different `dtype` is specified.
