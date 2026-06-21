# NumPy Data Types (`dtype`) — Complete Guide

One of NumPy's biggest advantages is that **every array has a fixed datatype**.

Unlike Python lists, where each element can be a different type, a NumPy array stores **homogeneous data**.

This allows NumPy to:

* Use less memory
* Perform computations much faster
* Store data in contiguous memory

---

# What is `dtype`?

`dtype` stands for **Data Type**.

It tells NumPy:

* What kind of data is stored.
* How many bytes each element occupies.
* How the bits should be interpreted.

Example

```python id="c9x4a2"
import numpy as np

arr = np.array([10, 20, 30])

print(arr.dtype)
```

Output

```python id="7u0jmx"
int64
```

This means:

* Every element is an integer.
* Every integer occupies **8 bytes** (on most 64-bit systems).

---

# Why Does NumPy Have So Many Integer Types?

Python has only one integer type:

```python id="2t9tvo"
x = 100
```

Python automatically increases memory if needed.

NumPy is different.

It gives you control over memory.

Instead of one integer type, NumPy provides multiple integer types.

---

# Integer Data Types

## 1. `int8`

Stores **8 bits**.

```text id="2h0yzq"
8 bits

=

1 byte
```

Range

```text id="s8bnl0"
-128 to 127
```

Example

```python id="jex5r5"
arr = np.array([10,20,30], dtype=np.int8)

print(arr.dtype)
```

Output

```python id="5bfr89"
int8
```

Memory per element

```text id="v3yr7b"
1 byte
```

---

## 2. `int16`

Stores

```text id="lksd4e"
16 bits

=

2 bytes
```

Range

```text id="0g0ol0"
-32,768 to 32,767
```

Example

```python id="tyv8di"
arr = np.array([1000,2000], dtype=np.int16)
```

Memory

```text id="jlwm1b"
2 bytes
```

---

## 3. `int32`

Stores

```text id="pkl6k0"
32 bits

=

4 bytes
```

Range

```text id="ucvibd"
-2,147,483,648

to

2,147,483,647
```

Memory

```text id="jlwm2b"
4 bytes
```

---

## 4. `int64`

Stores

```text id="jlwm3b"
64 bits

=

8 bytes
```

Range

Very large

Approximately

```text id="jlwm4b"
±9 × 10¹⁸
```

Memory

```text id="jlwm5b"
8 bytes
```

---

# Comparison

| Type  | Bytes | Range          |
| ----- | ----- | -------------- |
| int8  | 1     | -128 to 127    |
| int16 | 2     | -32K to 32K    |
| int32 | 4     | ±2.1 Billion   |
| int64 | 8     | ±9 Quintillion |

---

# Floating Point Types

Floating-point numbers store decimal values.

---

## `float32`

Stores

```text id="jlwm6b"
32 bits

=

4 bytes
```

Example

```python id="9w6ep0"
arr = np.array([1.5,2.8], dtype=np.float32)

print(arr.dtype)
```

Output

```python id="jlwm7b"
float32
```

Memory

```text id="jlwm8b"
4 bytes
```

---

## `float64`

Stores

```text id="jlwm9b"
64 bits

=

8 bytes
```

Example

```python id="jlwm10b"
arr = np.array([1.5,2.8], dtype=np.float64)
```

Output

```text id="jlwm11b"
float64
```

Memory

```text id="jlwm12b"
8 bytes
```

---

# Difference Between `float32` and `float64`

| float32                 | float64          |
| ----------------------- | ---------------- |
| 4 bytes                 | 8 bytes          |
| Less precision          | Higher precision |
| Less memory             | More memory      |
| Faster on some hardware | More accurate    |

---

Example

```python id="jlwm13b"
arr = np.array([1.123456789], dtype=np.float32)

print(arr)
```

Output (approximately)

```text id="jlwm14b"
[1.1234568]
```

Using float64

```python id="jlwm15b"
arr = np.array([1.123456789], dtype=np.float64)

print(arr)
```

Output

```text id="jlwm16b"
[1.123456789]
```

More digits are preserved.

---

# Boolean Type

Datatype

```python id="jlwm17b"
bool
```

Stores

```text id="jlwm18b"
True

or

False
```

Memory

```text id="jlwm19b"
1 byte
```

Example

```python id="jlwm20b"
arr = np.array([True,False,True])

print(arr.dtype)
```

Output

```text id="jlwm21b"
bool
```

---

# Object Type

Datatype

```python id="jlwm22b"
object
```

Unlike other dtypes,

`object` stores references to Python objects.

Example

```python id="jlwm23b"
arr = np.array([1, "Python", True], dtype=object)

print(arr)
print(arr.dtype)
```

Output

```text id="jlwm24b"
[1 'Python' True]

object
```

Internally,

NumPy stores pointers to Python objects instead of raw values.

This behaves much more like a Python list and loses many of NumPy's performance advantages.

---

# Viewing the Current Datatype

```python id="jlwm25b"
arr = np.array([1,2,3])

print(arr.dtype)
```

Output

```text id="jlwm26b"
int64
```

---

# Creating Arrays with Specific Datatypes

Example

```python id="jlwm27b"
arr = np.array([1,2,3], dtype=np.float32)

print(arr)
print(arr.dtype)
```

Output

```text id="jlwm28b"
[1. 2. 3.]

float32
```

---

# `astype()`

## Purpose

Creates a **new array** with a different datatype.

Original array remains unchanged.

---

# Syntax

```python id="jlwm29b"
arr.astype(new_dtype)
```

---

## Integer → Float

```python id="jlwm30b"
arr = np.array([1,2,3])

new = arr.astype(float)

print(new)
print(new.dtype)
```

Output

```text id="jlwm31b"
[1. 2. 3.]

float64
```

---

## Float → Integer

```python id="jlwm32b"
arr = np.array([1.9,2.8,3.6])

new = arr.astype(int)

print(new)
```

Output

```text id="jlwm33b"
[1 2 3]
```

Notice

Decimals are **truncated**, not rounded.

---

## Integer → String

```python id="jlwm34b"
arr = np.array([1,2,3])

new = arr.astype(str)

print(new)
```

Output

```text id="jlwm35b"
['1' '2' '3']
```

---

## Integer → Boolean

```python id="jlwm36b"
arr = np.array([0,1,5])

print(arr.astype(bool))
```

Output

```text id="jlwm37b"
[False  True  True]
```

Rule

```text id="jlwm38b"
0

↓

False

Anything else

↓

True
```

---

## Boolean → Integer

```python id="jlwm39b"
arr = np.array([True,False])

print(arr.astype(int))
```

Output

```text id="jlwm40b"
[1 0]
```

---

# Important

`astype()` does **not** modify the original array.

Example

```python id="jlwm41b"
arr = np.array([1,2,3])

new = arr.astype(float)

print(arr.dtype)
print(new.dtype)
```

Output

```text id="jlwm42b"
int64

float64
```

---

# Memory Implications

Suppose we have one million numbers.

---

## Using `int64`

```python id="jlwm43b"
arr = np.zeros(1_000_000, dtype=np.int64)
```

Each element

```text id="jlwm44b"
8 bytes
```

Total memory

```text id="jlwm45b"
1,000,000 × 8

=

8 MB
```

---

## Using `int8`

```python id="jlwm46b"
arr = np.zeros(1_000_000, dtype=np.int8)
```

Each element

```text id="jlwm47b"
1 byte
```

Memory

```text id="jlwm48b"
1 MB
```

Huge savings.

---

# Example

```python id="jlwm49b"
a = np.zeros(1000, dtype=np.int8)

b = np.zeros(1000, dtype=np.int64)

print(a.nbytes)
print(b.nbytes)
```

Output

```text id="jlwm50b"
1000

8000
```

Same number of elements.

Eight times more memory.

---

# Choosing the Right Datatype

Use:

| Datatype | When to Use                                                  |
| -------- | ------------------------------------------------------------ |
| int8     | Small integers (0–127, etc.)                                 |
| int16    | Moderate-sized integers                                      |
| int32    | Most integer computations                                    |
| int64    | Very large integers                                          |
| float32  | Machine Learning, Graphics, Deep Learning (memory-efficient) |
| float64  | Scientific computing, simulations, high precision            |
| bool     | Masks, filtering, logical operations                         |
| object   | Mixed Python objects (avoid unless necessary)                |

---

# Internal Memory Representation

Suppose

```python id="jlwm51b"
arr = np.array([10,20,30], dtype=np.int32)
```

Memory

```text id="jlwm52b"
Address

1000 → 10
1004 → 20
1008 → 30
```

Each value occupies **4 bytes** because `int32` uses 32 bits.

If the dtype changes to `int64`:

```python id="jlwm53b"
arr = np.array([10,20,30], dtype=np.int64)
```

Memory

```text id="jlwm54b"
Address

1000 → 10
1008 → 20
1016 → 30
```

Now each element occupies **8 bytes**.

This illustrates how the chosen dtype directly affects memory layout.

---

# Summary

| Datatype | Bytes        | Typical Use                           |
| -------- | ------------ | ------------------------------------- |
| int8     | 1            | Very small integers                   |
| int16    | 2            | Small integers                        |
| int32    | 4            | General integer computations          |
| int64    | 8            | Large integers                        |
| float32  | 4            | Memory-efficient decimal calculations |
| float64  | 8            | High-precision decimal calculations   |
| bool     | 1            | Logical values                        |
| object   | Pointer size | Mixed Python objects                  |

---

# Key Takeaways

* Every NumPy array has a **single fixed datatype (`dtype`)**.
* Choosing a smaller datatype can significantly reduce memory usage.
* `int8`, `int16`, `int32`, and `int64` differ mainly in **range** and **memory consumption**.
* `float32` uses half the memory of `float64` but provides lower precision.
* `object` arrays store references to Python objects and are much slower than native NumPy dtypes.
* `astype()` creates a **new array** with the requested datatype and does not modify the original array.
* Memory usage depends on both the number of elements and the size of each element:

```text
Total Memory = Number of Elements × Bytes Per Element
```

Choosing the appropriate datatype is one of the simplest ways to make NumPy programs faster and more memory-efficient.
