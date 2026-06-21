# NumPy `arange()`, `linspace()`, and `logspace()` — Complete Guide

These three functions are used to generate sequences of numbers.

Although they may seem similar, they solve different problems.

| Function        | Generates Values Based On       |
| --------------- | ------------------------------- |
| `np.arange()`   | Step size                       |
| `np.linspace()` | Number of equally spaced values |
| `np.logspace()` | Logarithmic spacing             |

Understanding **when to use each one** is much more important than memorizing the syntax.

---

# 1. `np.arange()`

## Purpose

Creates an array of **evenly spaced values** using a fixed **step size**.

It works similarly to Python's built-in `range()`, but returns a NumPy array instead of a `range` object.

---

# Syntax

```python
numpy.arange([start,] stop[, step], dtype=None)
```

Parameters:

* **start** (Optional): Starting value. Default is `0`.
* **stop** (Required): Ending value (**not included**).
* **step** (Optional): Difference between consecutive values. Default is `1`.
* **dtype** (Optional): Datatype of the output.

---

# Example 1

```python
import numpy as np

arr = np.arange(5)

print(arr)
```

Output

```text
[0 1 2 3 4]
```

Since only one argument is given:

* start = 0
* stop = 5
* step = 1

---

# Example 2

```python
arr = np.arange(2, 10)

print(arr)
```

Output

```text
[2 3 4 5 6 7 8 9]
```

Notice:

`10` is **not included**.

---

# Example 3

```python
arr = np.arange(2, 20, 3)

print(arr)
```

Output

```text
[ 2  5  8 11 14 17]
```

Each value increases by **3**.

---

# Floating Point Step

```python
arr = np.arange(0, 1, 0.2)

print(arr)
```

Output

```text
[0.  0.2 0.4 0.6 0.8]
```

Again,

`1` is not included.

---

# Negative Step

```python
arr = np.arange(10, 0, -2)

print(arr)
```

Output

```text
[10 8 6 4 2]
```

---

# Force Datatype

```python
arr = np.arange(5, dtype=float)

print(arr)
```

Output

```text
[0. 1. 2. 3. 4.]
```

---

# Important Note

Because floating-point numbers cannot always be represented exactly in binary, using decimal step sizes with `arange()` may sometimes produce slightly unexpected results.

Example:

```python
np.arange(0, 1, 0.1)
```

may internally contain values like:

```text
0.30000000000000004
```

This is a limitation of floating-point arithmetic, not NumPy itself.

For precise evenly spaced values, `linspace()` is usually preferred.

---

# 2. `np.linspace()`

## Purpose

Creates **a specified number of equally spaced values** between two endpoints.

Unlike `arange()`, you specify:

* Where to start
* Where to end
* **How many values** you want

instead of specifying the step size.

---

# Syntax

```python
numpy.linspace(
    start,
    stop,
    num=50,
    endpoint=True,
    retstep=False,
    dtype=None,
    axis=0
)
```

---

# Parameters

| Parameter  | Description                                  |
| ---------- | -------------------------------------------- |
| `start`    | Starting value                               |
| `stop`     | Ending value                                 |
| `num`      | Number of values to generate                 |
| `endpoint` | Include stop value or not                    |
| `retstep`  | Return spacing between values                |
| `dtype`    | Datatype                                     |
| `axis`     | Axis for multidimensional outputs (advanced) |

---

# Example 1

```python
arr = np.linspace(0, 10, 5)

print(arr)
```

Output

```text
[ 0.   2.5  5.   7.5 10. ]
```

Notice:

There are **exactly five values**, including both endpoints.

---

# Example 2

```python
arr = np.linspace(1, 5, 9)

print(arr)
```

Output

```text
[1.  1.5 2.  2.5 3.  3.5 4.  4.5 5.]
```

---

# endpoint=False

```python
arr = np.linspace(0, 10, 5, endpoint=False)

print(arr)
```

Output

```text
[0. 2. 4. 6. 8.]
```

Here,

`10` is **not included**.

---

# retstep=True

```python
arr, step = np.linspace(0, 20, 5, retstep=True)

print(arr)
print(step)
```

Output

```text
[ 0.  5. 10. 15. 20.]

5.0
```

Useful when you need both the values and the spacing.

---

# Integer Output

```python
arr = np.linspace(1, 5, 5, dtype=int)

print(arr)
```

Output

```text
[1 2 3 4 5]
```

---

# Why Use `linspace()`?

Suppose you're plotting a graph from `0` to `2π`.

You want exactly **1000 points**.

You don't care about the step size.

```python
x = np.linspace(0, 2*np.pi, 1000)
```

This is one of the most common uses of `linspace()`.

---

# 3. `np.logspace()`

## Purpose

Creates numbers that are **evenly spaced on a logarithmic scale**.

Instead of spacing the numbers themselves equally, it spaces their **exponents** equally.

---

# Syntax

```python
numpy.logspace(
    start,
    stop,
    num=50,
    endpoint=True,
    base=10.0,
    dtype=None,
    axis=0
)
```

---

# Parameters

| Parameter  | Description           |
| ---------- | --------------------- |
| `start`    | Starting exponent     |
| `stop`     | Ending exponent       |
| `num`      | Number of values      |
| `base`     | Base of the logarithm |
| `endpoint` | Include last value    |
| `dtype`    | Datatype              |

---

# Example 1

```python
arr = np.logspace(0, 3, 4)

print(arr)
```

Output

```text
[   1.   10.  100. 1000.]
```

Why?

Because

```text
10^0 = 1
10^1 = 10
10^2 = 100
10^3 = 1000
```

Notice:

The inputs are **exponents**, not the actual values.

---

# Example 2

```python
arr = np.logspace(1, 4, 4)

print(arr)
```

Output

```text
[   10.   100.  1000. 10000.]
```

---

# Different Base

```python
arr = np.logspace(0, 5, 6, base=2)

print(arr)
```

Output

```text
[ 1.  2.  4.  8. 16. 32.]
```

Because

```text
2^0
2^1
2^2
2^3
2^4
2^5
```

---

# Floating Exponents

```python
arr = np.logspace(0, 2, 5)

print(arr)
```

Output

```text
[  1.           3.16227766  10.          31.6227766  100.       ]
```

These are:

```text
10^0
10^0.5
10^1
10^1.5
10^2
```

---

# Visual Comparison

## `arange()`

Step size is fixed.

```text
0   2   4   6   8
```

Difference:

```text
+2 +2 +2 +2
```

---

## `linspace()`

Number of values is fixed.

```text
0 ---- 2.5 ---- 5 ---- 7.5 ----10
```

Exactly five values.

---

## `logspace()`

Values increase exponentially.

```text
1 → 10 → 100 → 1000
```

Ratios are constant rather than differences.

---

# Practical Examples

## Generate Student Roll Numbers

```python
roll = np.arange(1, 101)
```

---

## Generate 500 Graph Points

```python
x = np.linspace(0, 1, 500)
```

---

## Learning Rate Search in Machine Learning

```python
rates = np.logspace(-5, -1, 5)

print(rates)
```

Output

```text
[1.e-05 1.e-04 1.e-03 1.e-02 1.e-01]
```

This is commonly used to test learning rates such as:

```text
0.00001
0.0001
0.001
0.01
0.1
```

---

# Comparison Table

| Feature                            | `arange()`         | `linspace()`       | `logspace()`                                 |
| ---------------------------------- | ------------------ | ------------------ | -------------------------------------------- |
| Based on                           | Step size          | Number of values   | Logarithmic spacing                          |
| End value included                 | ❌ Usually No       | ✅ Yes (default)    | ✅ Yes (default)                              |
| Handles decimal spacing accurately | Less reliable      | Yes                | Yes                                          |
| Uses logarithms                    | ❌ No               | ❌ No               | ✅ Yes                                        |
| Common use                         | Counting, indexing | Plotting, sampling | Scientific computing, ML, logarithmic scales |

---

# Which One Should You Use?

Use **`arange()`** when:

* You know the step size.
* You need counting or indexing.

Example:

```python
np.arange(0, 100, 5)
```

---

Use **`linspace()`** when:

* You know how many values you want.
* You are generating graph points or samples.

Example:

```python
np.linspace(0, 1, 1000)
```

---

Use **`logspace()`** when:

* Values should grow exponentially.
* You are working with logarithmic scales.
* You need values across many orders of magnitude.

Example:

```python
np.logspace(-3, 3, 7)
```

---

# Summary

| Function        | Purpose                                          | Returns   |
| --------------- | ------------------------------------------------ | --------- |
| `np.arange()`   | Generate values using a fixed step size          | `ndarray` |
| `np.linspace()` | Generate a fixed number of equally spaced values | `ndarray` |
| `np.logspace()` | Generate logarithmically spaced values           | `ndarray` |

---

# Key Takeaways

* `np.arange()` is similar to Python's `range()` but returns a NumPy array and supports floating-point steps.
* `np.linspace()` generates a specified number of equally spaced values and is generally preferred over `arange()` for plotting and numerical analysis.
* `np.logspace()` spaces **exponents** evenly, producing values that grow exponentially.
* Remember the distinction:

  * **`arange()` → Step size**
  * **`linspace()` → Number of values**
  * **`logspace()` → Logarithmic spacing**
