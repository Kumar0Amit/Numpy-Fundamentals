# NumPy `ndarray` Properties and Internal Memory Layout

Before performing mathematical operations in NumPy, it's important to understand the **properties of an ndarray**.

Every NumPy array is an object (`numpy.ndarray`) that stores both:

1. **The actual data** (numbers)
2. **Metadata** (information describing the data)

For example,

```python
import numpy as np

arr = np.array([
    [10, 20, 30],
    [40, 50, 60]
])
```

Internally, NumPy stores:

```text
ndarray Object
│
├── Pointer to Data
├── Shape
├── Number of Dimensions
├── Datatype
├── Item Size
├── Total Size
├── Memory Layout
└── Other Metadata
```

---

# Sample Array

Throughout this chapter, we'll use:

```python
import numpy as np

arr = np.array([
    [10,20,30],
    [40,50,60]
])
```

Visual Representation

```text
      Columns
        0   1   2
      +---+---+---+
Row 0 |10 |20 |30 |
      +---+---+---+
Row 1 |40 |50 |60 |
      +---+---+---+
```

---

# 1. `shape`

## Purpose

Returns the size of the array in every dimension.

---

## Syntax

```python
arr.shape
```

---

Example

```python
print(arr.shape)
```

Output

```python
(2, 3)
```

Meaning:

* 2 rows
* 3 columns

---

For a 1D array

```python
arr = np.array([10,20,30])

print(arr.shape)
```

Output

```python
(3,)
```

Notice the comma.

This tells Python:

> This is a tuple containing one element.

Without the comma,

```python
(3)
```

would simply be the integer `3`.

---

For a 3D array

```python
arr = np.zeros((2,3,4))

print(arr.shape)
```

Output

```python
(2, 3, 4)
```

Meaning

```text
2 Blocks
   ↓
Each block has 3 rows
   ↓
Each row has 4 columns
```

---

# 2. `ndim`

## Purpose

Returns the **number of dimensions (axes)**.

---

Syntax

```python
arr.ndim
```

---

Example

```python
arr = np.array([1,2,3])

print(arr.ndim)
```

Output

```python
1
```

---

2D Example

```python
arr = np.array([
    [1,2],
    [3,4]
])

print(arr.ndim)
```

Output

```python
2
```

---

3D Example

```python
arr = np.zeros((2,3,4))

print(arr.ndim)
```

Output

```python
3
```

---

Relationship

```text
shape = (2,3,4)

↓

ndim = 3
```

Simply count the numbers in `shape`.

---

# 3. `size`

## Purpose

Returns the **total number of elements**.

---

Syntax

```python
arr.size
```

---

Example

```python
arr = np.array([
    [1,2,3],
    [4,5,6]
])

print(arr.size)
```

Output

```python
6
```

Because

```text
2 × 3 = 6
```

---

3D Example

```python
arr = np.zeros((2,3,4))

print(arr.size)
```

Output

```python
24
```

Because

```text
2 × 3 × 4 = 24
```

---

Rule

```text
size

=

Product of every value in shape
```

---

# 4. `dtype`

## Purpose

Returns the datatype of every element.

---

Syntax

```python
arr.dtype
```

---

Example

```python
arr = np.array([1,2,3])

print(arr.dtype)
```

Output

```python
int64
```

(Depending on the platform, you may see `int32`.)

---

Float Example

```python
arr = np.array([1.2,2.5])

print(arr.dtype)
```

Output

```python
float64
```

---

Boolean Example

```python
arr = np.array([True,False])

print(arr.dtype)
```

Output

```python
bool
```

---

String Example

```python
arr = np.array(["Python","NumPy"])

print(arr.dtype)
```

Output

```python
<U6
```

Meaning

* Unicode string
* Maximum length 6 characters

---

# Common NumPy dtypes

| Datatype     | Description           |
| ------------ | --------------------- |
| `int32`      | 32-bit integer        |
| `int64`      | 64-bit integer        |
| `float32`    | 32-bit floating point |
| `float64`    | 64-bit floating point |
| `bool`       | Boolean               |
| `complex128` | Complex number        |
| `<U10`       | Unicode string        |

---

# 5. `itemsize`

## Purpose

Returns the number of **bytes occupied by one element**.

---

Syntax

```python
arr.itemsize
```

---

Example

```python
arr = np.array([1,2,3], dtype=np.int32)

print(arr.itemsize)
```

Output

```python
4
```

Because

```text
int32

=

32 bits

=

4 bytes
```

---

Another Example

```python
arr = np.array([1,2,3], dtype=np.int64)

print(arr.itemsize)
```

Output

```python
8
```

---

Float Example

```python
arr = np.array([1.5], dtype=np.float64)

print(arr.itemsize)
```

Output

```python
8
```

---

# Common Item Sizes

| Datatype | Bytes |
| -------- | ----- |
| bool     | 1     |
| int8     | 1     |
| int16    | 2     |
| int32    | 4     |
| int64    | 8     |
| float32  | 4     |
| float64  | 8     |

---

# 6. `nbytes`

## Purpose

Returns the **total memory used by the array data**.

---

Syntax

```python
arr.nbytes
```

---

Example

```python
arr = np.array([1,2,3], dtype=np.int32)

print(arr.nbytes)
```

Output

```python
12
```

Because

```text
3 elements

×

4 bytes

=

12 bytes
```

---

Another Example

```python
arr = np.zeros((2,3), dtype=np.float64)

print(arr.nbytes)
```

Output

```python
48
```

Calculation

```text
2 × 3 = 6 elements

6 × 8 bytes

=

48 bytes
```

---

Relationship

```text
nbytes

=

size × itemsize
```

Example

```python
arr.size
```

```python
6
```

```python
arr.itemsize
```

```python
8
```

Therefore

```text
6 × 8 = 48 bytes
```

---

# Summary of Properties

| Property   | Meaning                  | Example |
| ---------- | ------------------------ | ------- |
| `shape`    | Size in each dimension   | `(2,3)` |
| `ndim`     | Number of dimensions     | `2`     |
| `size`     | Total number of elements | `6`     |
| `dtype`    | Datatype                 | `int64` |
| `itemsize` | Bytes per element        | `8`     |
| `nbytes`   | Total bytes occupied     | `48`    |

---

# How NumPy Stores Data Internally

This is one of the biggest reasons NumPy is so fast.

Suppose we have:

```python
arr = np.array([10,20,30,40], dtype=np.int32)
```

Internally, the data is stored like this:

```text
Memory

Address
1000 → 10
1004 → 20
1008 → 30
1012 → 40
```

Notice:

Each integer occupies **4 bytes**.

Every element is stored **immediately after the previous one**.

This is called **contiguous memory**.

---

## Compare with Python Lists

Python list

```python
numbers = [10,20,30]
```

Memory

```text
List

Pointer
Pointer
Pointer

↓

Integer Object

↓

Integer Object

↓

Integer Object
```

The integers are scattered around memory.

Each list element stores a pointer to a separate Python object.

---

NumPy array

```python
arr = np.array([10,20,30])
```

Memory

```text
10 | 20 | 30
```

One continuous block.

No pointers between elements.

---

# Why Is Contiguous Memory Faster?

Imagine a bookshelf.

### Python List

```text
Book A → Shelf 1

Book B → Shelf 20

Book C → Shelf 105
```

You must keep walking to different shelves.

---

### NumPy

```text
Book A Book B Book C
```

Everything is together.

The CPU can load multiple values at once into its cache.

This improves performance significantly.

---

# Internal Structure of `ndarray`

Conceptually, an `ndarray` contains two parts:

```text
ndarray Object
│
├── Metadata
│   ├── shape
│   ├── ndim
│   ├── dtype
│   ├── strides
│   ├── itemsize
│   ├── flags
│   └── pointer to data
│
└── Data Buffer
    ┌────┬────┬────┬────┐
    │ 10 │ 20 │ 30 │ 40 │
    └────┴────┴────┴────┘
```

The **metadata** tells NumPy **how to interpret** the raw bytes stored in the data buffer.

For example:

* `shape` tells NumPy how many rows and columns there are.
* `dtype` tells NumPy how many bytes each element occupies and how those bytes should be interpreted.
* `itemsize` tells NumPy the size of each element.
* `nbytes` tells NumPy how much memory the data occupies.

---

# Quick Memory Formula

Whenever you need to calculate the memory occupied by an array:

```text
Total Memory

=

Number of Elements

×

Bytes Per Element
```

Or in NumPy terms:

```text
nbytes = size × itemsize
```

---

# Key Takeaways

* Every NumPy array is an **`ndarray` object** containing both metadata and raw data.
* `shape` tells you the size of the array in each dimension.
* `ndim` tells you how many dimensions (axes) the array has.
* `size` is the total number of elements and equals the product of the values in `shape`.
* `dtype` describes the datatype of every element.
* `itemsize` tells you how many bytes a single element occupies.
* `nbytes` gives the total memory used by the array data and is calculated as `size × itemsize`.
* NumPy stores array elements in **contiguous memory**, which makes it much faster and more memory-efficient than Python lists for numerical computations.
