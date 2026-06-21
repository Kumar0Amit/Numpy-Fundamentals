# NumPy `array()` — Complete Guide

The `array()` function is the most fundamental function in NumPy.

It is used to create an **ndarray** (N-dimensional array) from Python objects such as lists, tuples, or nested sequences.

---

# Syntax

```python
numpy.array(
    object,
    dtype=None,
    copy=True,
    order='K',
    subok=False,
    ndmin=0,
    like=None
)
```

In practice, beginners usually use only the first few parameters.

```python
np.array(object)
```

---

# Parameters

## 1. object (Required)

This is the data you want to convert into a NumPy array.

It can be:

* List
* Tuple
* Nested list
* Nested tuple
* Existing NumPy array
* Range converted to list
* Any iterable

### Example

```python
import numpy as np

arr = np.array([1, 2, 3])

print(arr)
```

Output

```python
[1 2 3]
```

---

## Using a Tuple

```python
arr = np.array((10, 20, 30))

print(arr)
```

Output

```python
[10 20 30]
```

---

## Using Nested Lists

```python
arr = np.array([
    [1, 2],
    [3, 4]
])

print(arr)
```

Output

```python
[[1 2]
 [3 4]]
```

A nested list becomes a **2D array**.

---

# 2. dtype

`dtype` specifies the datatype of every element in the array.

If you don't specify it, NumPy infers the datatype automatically.

---

## Automatic Type Detection

```python
arr = np.array([1, 2, 3])

print(arr.dtype)
```

Output

```python
int64
```

(Depending on your operating system, it may be `int32`.)

---

## Force Float

```python
arr = np.array([1, 2, 3], dtype=float)

print(arr)
print(arr.dtype)
```

Output

```python
[1. 2. 3.]
float64
```

---

## Force Integer

```python
arr = np.array([1.8, 2.4, 3.9], dtype=int)

print(arr)
```

Output

```python
[1 2 3]
```

Notice that the decimal part is discarded.

---

## Force String

```python
arr = np.array([1, 2, 3], dtype=str)

print(arr)
```

Output

```python
['1' '2' '3']
```

---

## Common dtypes

```python
dtype=int
dtype=float
dtype=bool
dtype=str
dtype=np.int32
dtype=np.int64
dtype=np.float32
dtype=np.float64
dtype=np.uint8
dtype=np.complex128
```

---

# 3. copy

Controls whether NumPy should create a new copy of the data.

Default:

```python
copy=True
```

Example

```python
a = np.array([1, 2, 3])

b = np.array(a)

print(a is b)
```

Output

```python
False
```

A new array is created.

---

Sometimes you can avoid copying.

```python
b = np.array(a, copy=False)
```

This allows NumPy to reuse the existing memory when possible.

---

# 4. order

Determines how multidimensional arrays are stored in memory.

Possible values:

```python
order='C'
```

Row-major order (C language)

```python
order='F'
```

Column-major order (Fortran)

```python
order='K'
```

Keep original order whenever possible.

---

Example

```python
arr = np.array(
    [[1,2],
     [3,4]],
    order='F'
)
```

Beginners rarely need to change this.

---

# 5. subok

Default

```python
subok=False
```

If the input is a subclass of `ndarray`, this decides whether to preserve that subclass.

Example:

Suppose someone creates

```python
class MyArray(np.ndarray):
    pass
```

Then

```python
np.array(obj, subok=True)
```

tries to preserve the subclass.

Normally you never need this.

---

# 6. ndmin

Ensures the array has at least a specified number of dimensions.

---

Normal array

```python
arr = np.array([1,2,3])

print(arr.ndim)
```

Output

```python
1
```

---

Minimum 2 dimensions

```python
arr = np.array([1,2,3], ndmin=2)

print(arr)
print(arr.ndim)
```

Output

```python
[[1 2 3]]

2
```

---

Minimum 3 dimensions

```python
arr = np.array([1,2,3], ndmin=3)

print(arr)
```

Output

```python
[[[1 2 3]]]
```

Dimensions

```text
3D
┌───────────────┐
│ ┌───────────┐ │
│ │ 1 2 3     │ │
│ └───────────┘ │
└───────────────┘
```

---

# 7. like

Used mainly by advanced libraries that implement the NumPy array API.

Example

```python
np.array([1,2,3], like=another_array)
```

Most beginners can safely ignore this parameter.

---

# Return Value

`array()` always returns an **ndarray** object.

```python
arr = np.array([1,2,3])

print(type(arr))
```

Output

```python
<class 'numpy.ndarray'>
```

---

# What Can Be Passed to `array()`?

## List

```python
np.array([1,2,3])
```

Output

```python
[1 2 3]
```

---

## Tuple

```python
np.array((1,2,3))
```

Output

```python
[1 2 3]
```

---

## Nested List

```python
np.array([
    [1,2],
    [3,4]
])
```

Output

```python
[[1 2]
 [3 4]]
```

---

## Nested Tuple

```python
np.array(
(
    (1,2),
    (3,4)
))
```

Output

```python
[[1 2]
 [3 4]]
```

---

## Mixed Types

```python
np.array([1, 2.5, 3])
```

Output

```python
[1.  2.5 3. ]
```

Everything becomes `float`.

---

## String + Integer

```python
np.array([1, "Python", 3])
```

Output

```python
['1' 'Python' '3']
```

Everything becomes strings.

---

## Existing ndarray

```python
a = np.array([1,2,3])

b = np.array(a)

print(b)
```

Output

```python
[1 2 3]
```

---

# Things That Cause Errors

## Uneven Nested Lists

```python
np.array([
    [1,2],
    [3,4,5]
])
```

Modern NumPy raises an error similar to:

```text
ValueError:
setting an array element with a sequence
```

because NumPy expects regular (rectangular) arrays.

---

## Invalid Datatype Conversion

```python
np.array(
    ["a", "b"],
    dtype=int
)
```

Output

```text
ValueError:
invalid literal for int()
```

---

# Summary Table

| Parameter | Purpose                     | Beginner Importance |
| --------- | --------------------------- | ------------------- |
| `object`  | Input data                  | ⭐⭐⭐⭐⭐               |
| `dtype`   | Set datatype                | ⭐⭐⭐⭐⭐               |
| `copy`    | Copy or reuse data          | ⭐⭐☆☆☆               |
| `order`   | Memory layout               | ⭐☆☆☆☆               |
| `subok`   | Preserve ndarray subclasses | ⭐☆☆☆☆               |
| `ndmin`   | Minimum dimensions          | ⭐⭐⭐☆☆               |
| `like`    | NumPy-compatible array API  | ⭐☆☆☆☆               |

---

# What You Should Learn First

For most NumPy work, focus on just these parameters:

```python
np.array(data)
np.array(data, dtype=float)
np.array(data, ndmin=2)
```

The remaining parameters (`copy`, `order`, `subok`, and `like`) become useful only in more advanced scientific computing or library development.
