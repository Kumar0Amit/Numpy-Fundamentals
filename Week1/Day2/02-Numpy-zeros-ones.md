# NumPy `zeros()` and `ones()` — Complete Guide

After learning `np.array()`, the next commonly used functions are `np.zeros()` and `np.ones()`.

These functions create arrays filled entirely with zeros or ones. They are extremely useful for initializing arrays before computation.

---

# 1. `np.zeros()`

## Purpose

Creates a new NumPy array where **every element is `0`**.

---

## Syntax

```python
numpy.zeros(shape, dtype=float, order='C', *, like=None)
```

In practice, you'll usually write:

```python
np.zeros(shape)
```

---

# Parameters

## 1. shape (Required)

Specifies the size of the array.

It can be:

* An integer → 1D array
* A tuple → Multi-dimensional array

---

### Example: 1D Array

```python
import numpy as np

arr = np.zeros(5)

print(arr)
```

Output

```python
[0. 0. 0. 0. 0.]
```

Notice that the default datatype is `float`.

---

### Example: 2D Array

```python
arr = np.zeros((3, 4))

print(arr)
```

Output

```python
[[0. 0. 0. 0.]
 [0. 0. 0. 0.]
 [0. 0. 0. 0.]]
```

Meaning:

* 3 rows
* 4 columns

---

### Example: 3D Array

```python
arr = np.zeros((2, 3, 4))

print(arr)
```

Output (formatted)

```python
[[[0. 0. 0. 0.]
  [0. 0. 0. 0.]
  [0. 0. 0. 0.]]

 [[0. 0. 0. 0.]
  [0. 0. 0. 0.]
  [0. 0. 0. 0.]]]
```

Dimensions represent:

```
2 blocks
    ↓
Each block has 3 rows
    ↓
Each row has 4 columns
```

---

## 2. dtype

Default:

```python
float
```

You can change it.

---

### Integer Zeros

```python
arr = np.zeros(5, dtype=int)

print(arr)
```

Output

```python
[0 0 0 0 0]
```

---

### Boolean Zeros

```python
arr = np.zeros(5, dtype=bool)

print(arr)
```

Output

```python
[False False False False False]
```

Because

```
0 → False
```

---

### Complex Numbers

```python
arr = np.zeros(3, dtype=complex)

print(arr)
```

Output

```python
[0.+0.j 0.+0.j 0.+0.j]
```

---

## 3. order

Controls how multidimensional arrays are stored in memory.

Default

```python
order='C'
```

Meaning:

Row-major order.

Another option

```python
order='F'
```

Meaning:

Column-major order.

Beginners rarely need to change this.

---

## 4. like

Advanced parameter used by libraries compatible with the NumPy array API.

Most users can ignore it.

---

# Return Value

Returns a NumPy ndarray.

```python
arr = np.zeros(4)

print(type(arr))
```

Output

```python
<class 'numpy.ndarray'>
```

---

# Common Uses of `zeros()`

### Initialize an Array

```python
scores = np.zeros(10)
```

Creates space for ten scores.

---

### Create a Blank Image

Images are just matrices.

```python
image = np.zeros((1080, 1920))
```

Creates a black grayscale image.

---

### Initialize Machine Learning Weights

```python
weights = np.zeros(100)
```

---

### Matrix Initialization

```python
matrix = np.zeros((5, 5))
```

Useful in algorithms.

---

# 2. `np.ones()`

## Purpose

Creates an array where **every element is `1`**.

---

## Syntax

```python
numpy.ones(shape, dtype=float, order='C', *, like=None)
```

Usually written as

```python
np.ones(shape)
```

---

# Example: 1D Array

```python
arr = np.ones(5)

print(arr)
```

Output

```python
[1. 1. 1. 1. 1.]
```

---

# Example: 2D Array

```python
arr = np.ones((2, 4))

print(arr)
```

Output

```python
[[1. 1. 1. 1.]
 [1. 1. 1. 1.]]
```

---

# Example: Integer Ones

```python
arr = np.ones(5, dtype=int)

print(arr)
```

Output

```python
[1 1 1 1 1]
```

---

# Boolean Ones

```python
arr = np.ones(5, dtype=bool)

print(arr)
```

Output

```python
[ True  True  True  True  True]
```

Because

```
1 → True
```

---

# Complex Ones

```python
arr = np.ones(3, dtype=complex)

print(arr)
```

Output

```python
[1.+0.j 1.+0.j 1.+0.j]
```

---

# 3D Example

```python
arr = np.ones((2, 2, 3))

print(arr)
```

Output

```python
[[[1. 1. 1.]
  [1. 1. 1.]]

 [[1. 1. 1.]
  [1. 1. 1.]]]
```

---

# `zeros()` vs `ones()`

| Function     | Default Value        |
| ------------ | -------------------- |
| `np.zeros()` | Every element is `0` |
| `np.ones()`  | Every element is `1` |

Everything else (parameters, syntax, return type) is identical.

---

# Parameter Comparison

| Parameter | Description                         |
| --------- | ----------------------------------- |
| `shape`   | Size of the array                   |
| `dtype`   | Datatype of elements                |
| `order`   | Memory layout (`'C'` or `'F'`)      |
| `like`    | Advanced interoperability parameter |

---

# Shape Examples

## 1D

```python
np.zeros(5)
np.ones(5)
```

```
[0 0 0 0 0]

[1 1 1 1 1]
```

---

## 2D

```python
np.zeros((2, 3))
```

```
0 0 0
0 0 0
```

```python
np.ones((2, 3))
```

```
1 1 1
1 1 1
```

---

## 3D

```python
np.zeros((2, 2, 2))
```

```
Block 1

0 0
0 0

Block 2

0 0
0 0
```

---

# Practical Example

Suppose you're recording marks for 100 students, but no marks have been entered yet.

```python
marks = np.zeros(100)
```

Later, you update them.

```python
marks[0] = 95
marks[1] = 87
marks[2] = 91
```

Now only those positions change.

---

Suppose you're creating a mask where every value starts as active.

```python
mask = np.ones(20, dtype=bool)

print(mask)
```

Output

```python
[ True  True  True ...]
```

You can later disable specific positions.

```python
mask[5] = False
mask[10] = False
```

---

# Summary

| Function     | Purpose                           | Default dtype | Returns   |
| ------------ | --------------------------------- | ------------- | --------- |
| `np.zeros()` | Creates an array filled with `0`s | `float64`     | `ndarray` |
| `np.ones()`  | Creates an array filled with `1`s | `float64`     | `ndarray` |

---

# Key Takeaways

* `np.zeros()` creates an array filled entirely with zeros.
* `np.ones()` creates an array filled entirely with ones.
* The `shape` argument determines the dimensions of the array.
* By default, both functions create arrays of type `float64`.
* Use the `dtype` parameter to create integer, boolean, complex, or other types of arrays.
* Both functions return a NumPy `ndarray`.
* These functions are commonly used to initialize arrays before performing numerical computations.
