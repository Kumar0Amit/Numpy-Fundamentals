# NumPy `full()` and `empty()` — Complete Guide

After learning `np.zeros()` and `np.ones()`, the next useful array creation functions are:

* `np.full()` → Create an array filled with **any value you choose**
* `np.empty()` → Create an array **without initializing its values**

Although they look similar, they serve very different purposes.

---

# 1. `np.full()`

## Purpose

Creates a new NumPy array where **every element is the same value**.

Unlike:

* `zeros()` → fills with `0`
* `ones()` → fills with `1`

`full()` lets you choose **any value**.

---

# Syntax

```python
numpy.full(shape, fill_value, dtype=None, order='C', *, like=None)
```

Most commonly:

```python
np.full(shape, fill_value)
```

---

# Parameters

## 1. shape (Required)

Determines the dimensions of the array.

Example:

```python
import numpy as np

arr = np.full(5, 7)

print(arr)
```

Output

```python
[7 7 7 7 7]
```

---

## 2. fill_value (Required)

The value that every element will contain.

Example

```python
arr = np.full(6, 100)

print(arr)
```

Output

```python
[100 100 100 100 100 100]
```

---

## 3. dtype

If omitted, NumPy chooses a datatype based on `fill_value`.

Example

```python
arr = np.full(5, 3.14)

print(arr.dtype)
```

Output

```python
float64
```

---

Force integer

```python
arr = np.full(5, 3.14, dtype=int)

print(arr)
```

Output

```python
[3 3 3 3 3]
```

Notice the decimal part is discarded.

---

Force boolean

```python
arr = np.full(5, 1, dtype=bool)

print(arr)
```

Output

```python
[ True  True  True  True  True]
```

---

Force string

```python
arr = np.full(4, "Python")

print(arr)
```

Output

```python
['Python' 'Python' 'Python' 'Python']
```

---

## 4. order

Memory layout.

Default

```python
order='C'
```

Row-major order.

Another option

```python
order='F'
```

Column-major order.

Rarely changed by beginners.

---

## 5. like

Advanced interoperability parameter.

Usually ignored in beginner NumPy.

---

# 2D Example

```python
arr = np.full((3,4), 9)

print(arr)
```

Output

```python
[[9 9 9 9]
 [9 9 9 9]
 [9 9 9 9]]
```

Meaning

* 3 rows
* 4 columns
* Every element equals 9

---

# 3D Example

```python
arr = np.full((2,3,2), 5)

print(arr)
```

Output

```python
[[[5 5]
  [5 5]
  [5 5]]

 [[5 5]
  [5 5]
  [5 5]]]
```

---

# Common Uses of `full()`

Initialize temperatures

```python
temperature = np.full(30, 25)
```

Initialize salaries

```python
salary = np.full(1000, 50000)
```

Initialize a game board

```python
board = np.full((8,8), "-")
```

Output

```python
[['-' '-' '-' '-' '-' '-' '-' '-']
 ...
]
```

---

# Return Value

Returns an `ndarray`.

```python
arr = np.full(5, 10)

print(type(arr))
```

Output

```python
<class 'numpy.ndarray'>
```

---

# 2. `np.empty()`

## Purpose

Creates an array **without initializing its values**.

This is the biggest difference.

NumPy simply allocates memory.

It does **not** fill that memory with zeros or any other value.

---

# Syntax

```python
numpy.empty(shape, dtype=float, order='C', *, like=None)
```

Usually

```python
np.empty(shape)
```

---

# Example

```python
arr = np.empty(5)

print(arr)
```

Possible Output

```python
[6.923e-310 6.923e-310 0.000e+000 3.402e+038 1.245e-312]
```

Your output will almost certainly be different.

---

## Why Are the Numbers Random?

Suppose your computer memory looks like this.

```text
Memory

100
250
18
999
72
```

Another program previously used that memory.

When `np.empty()` asks the operating system for memory,

the operating system simply gives that memory block.

NumPy **doesn't erase it**.

So whatever bits already existed become the array contents.

These values are called:

> Uninitialized values

---

# Important

These numbers are **not random**.

They are simply whatever data happened to already exist in that memory location.

---

# Integer Example

```python
arr = np.empty(5, dtype=int)

print(arr)
```

Possible Output

```python
[8421504 0 7340032 1 920]
```

Again,

your output will be different.

---

# 2D Example

```python
arr = np.empty((2,3))

print(arr)
```

Possible Output

```python
[[4.652e-310 6.921e-310 0.000e+000]
 [1.235e-315 8.900e-307 2.310e-312]]
```

---

# Why Does `empty()` Exist?

Suppose you immediately overwrite every element.

```python
arr = np.empty(1_000_000)

for i in range(len(arr)):
    arr[i] = i
```

If NumPy had first filled the array with zeros,

it would waste time.

Instead,

`empty()` skips initialization,

making it faster.

---

# Performance Difference

Imagine creating an array of 100 million elements.

### `zeros()`

```python
np.zeros(100_000_000)
```

NumPy must

* allocate memory
* write 0 into every element

---

### `empty()`

```python
np.empty(100_000_000)
```

NumPy only

* allocates memory

No initialization occurs.

This makes `empty()` faster.

---

# When Should You Use `empty()`?

Use it **only** when you know you'll overwrite every element before reading it.

Example

```python
arr = np.empty(5)

for i in range(5):
    arr[i] = i * 10

print(arr)
```

Output

```python
[ 0 10 20 30 40]
```

Perfectly safe because every element was assigned before being read.

---

# When Should You Avoid `empty()`?

Never rely on its initial values.

Bad example

```python
arr = np.empty(5)

print(arr)
```

The output is meaningless.

---

# Comparison

| Function     | Initial Values       |
| ------------ | -------------------- |
| `np.zeros()` | All `0`              |
| `np.ones()`  | All `1`              |
| `np.full()`  | User-specified value |
| `np.empty()` | Uninitialized memory |

---

# Parameter Comparison

## `full()`

| Parameter    | Description                 |
| ------------ | --------------------------- |
| `shape`      | Dimensions of the array     |
| `fill_value` | Value to fill every element |
| `dtype`      | Datatype                    |
| `order`      | Memory layout               |
| `like`       | Advanced parameter          |

---

## `empty()`

| Parameter | Description             |
| --------- | ----------------------- |
| `shape`   | Dimensions of the array |
| `dtype`   | Datatype                |
| `order`   | Memory layout           |
| `like`    | Advanced parameter      |

---

# Practical Examples

## Create an 8×8 Chess Board Placeholder

```python
board = np.full((8,8), ".")

print(board)
```

Every square starts with `"."`.

---

## Create Storage for Sensor Data

```python
sensor = np.empty(1000000)
```

Later

```python
for i in range(1000000):
    sensor[i] = read_sensor()
```

Since every element is overwritten, `empty()` avoids unnecessary initialization.

---

# Summary

| Function     | Purpose                                     | Default dtype              | Returns   |
| ------------ | ------------------------------------------- | -------------------------- | --------- |
| `np.full()`  | Fill every element with a specified value   | Inferred from `fill_value` | `ndarray` |
| `np.empty()` | Allocate memory without initializing values | `float64`                  | `ndarray` |

---

# Key Takeaways

* `np.full()` creates an array where every element has the same value you specify.
* `fill_value` determines both the contents and, by default, the datatype of the array.
* `np.empty()` allocates memory but **does not initialize** its contents.
* The initial values returned by `np.empty()` are unpredictable and should never be relied upon.
* `np.empty()` is slightly faster than `np.zeros()` because it skips the step of writing initial values.
* Use `np.empty()` only when you will overwrite every element before reading from the array.
* For most beginners, `np.zeros()`, `np.ones()`, and `np.full()` are safer choices than `np.empty()`.
