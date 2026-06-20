# NumPy Fundamentals — Creating Arrays and Performance Comparison

# 1. Creating Arrays from Python Lists

The most common way to create a NumPy array is by converting an existing Python list.

```python
import numpy as np

numbers = [10, 20, 30, 40, 50]

arr = np.array(numbers)

print(arr)
```

**Output**

```python
[10 20 30 40 50]
```

Notice the output does **not** contain commas.

This is simply NumPy's display format.

The object created is an **ndarray**.

```python
print(type(arr))
```

**Output**

```python
<class 'numpy.ndarray'>
```

---

## Creating an Empty Array

Although less common, you can also create an empty array.

```python
arr = np.array([])
print(arr)
```

Output

```python
[]
```

---

## Creating a Float Array

NumPy automatically detects the datatype.

```python
arr = np.array([1.2, 3.5, 7.8])

print(arr)
```

Output

```python
[1.2 3.5 7.8]
```

Datatype

```python
print(arr.dtype)
```

Output

```python
float64
```

---

## Mixed Integer and Float

```python
arr = np.array([10, 20.5, 30])

print(arr)
```

Output

```python
[10.  20.5 30. ]
```

Datatype

```python
float64
```

NumPy promotes every value to the safest common datatype.

---

## Creating a String Array

```python
arr = np.array(["Python", "NumPy", "Pandas"])

print(arr)
```

Output

```python
['Python' 'NumPy' 'Pandas']
```

Datatype

```python
print(arr.dtype)
```

Example Output

```python
<U6
```

Here:

* `U` means Unicode string.
* `6` represents the maximum number of characters stored in the array.

---

## Mixed Integer and String

```python
arr = np.array([10, "Python", 30])

print(arr)
```

Output

```python
['10' 'Python' '30']
```

Everything becomes a string because NumPy stores only one datatype in an array.

---

## Creating a Boolean Array

```python
arr = np.array([True, False, True])

print(arr)
```

Output

```python
[ True False  True]
```

Datatype

```python
bool
```

---

## Nested Lists (2D Array)

NumPy can convert nested Python lists into multidimensional arrays.

```python
matrix = np.array([
    [1, 2, 3],
    [4, 5, 6]
])

print(matrix)
```

Output

```python
[[1 2 3]
 [4 5 6]]
```

Each inner list becomes a row.

---

# 2. Python List vs NumPy ndarray

Although both store collections of data, they are designed for different purposes.

| Feature                 | Python List                  | NumPy ndarray       |
| ----------------------- | ---------------------------- | ------------------- |
| Purpose                 | General programming          | Numerical computing |
| Stores                  | References to Python objects | Raw values          |
| Datatypes               | Mixed                        | Homogeneous         |
| Memory                  | Larger                       | Smaller             |
| Speed                   | Slower                       | Faster              |
| Mathematical Operations | Manual loops                 | Vectorized          |
| Memory Layout           | Scattered                    | Continuous          |
| CPU Cache Friendly      | ❌ No                         | ✅ Yes               |
| Matrix Operations       | Not built-in                 | Built-in            |

---

## Example: Adding 5 to Every Element

### Python List

```python
numbers = [10, 20, 30, 40]

result = []

for num in numbers:
    result.append(num + 5)

print(result)
```

Output

```python
[15, 25, 35, 45]
```

---

### NumPy Array

```python
import numpy as np

numbers = np.array([10, 20, 30, 40])

result = numbers + 5

print(result)
```

Output

```python
[15 25 35 45]
```

The NumPy version is:

* Shorter
* Easier to read
* Much faster for large datasets

---

## Example: Multiplication

### Python List

```python
numbers = [1, 2, 3, 4]

result = []

for num in numbers:
    result.append(num * 10)

print(result)
```

Output

```python
[10, 20, 30, 40]
```

---

### NumPy

```python
numbers = np.array([1, 2, 3, 4])

print(numbers * 10)
```

Output

```python
[10 20 30 40]
```

Again, NumPy performs the operation element-wise without writing an explicit loop.

---

# 3. Comparing Execution Speed

One of the biggest reasons NumPy exists is performance.

Let's compare both approaches.

---

## Python List

```python
import time

numbers = list(range(10_000_000))

start = time.time()

result = []

for num in numbers:
    result.append(num + 5)

end = time.time()

print("Time:", end - start)
```

Example Output

```text
Time: 1.65 seconds
```

---

## NumPy

```python
import time
import numpy as np

numbers = np.arange(10_000_000)

start = time.time()

result = numbers + 5

end = time.time()

print("Time:", end - start)
```

Example Output

```text
Time: 0.05 seconds
```

---

## Why is NumPy Faster?

The operation:

```python
numbers + 5
```

looks simple, but internally NumPy:

* Uses optimized C code.
* Processes contiguous memory.
* Minimizes Python interpreter overhead.
* Takes advantage of CPU cache.
* Can leverage SIMD (Single Instruction, Multiple Data) instructions on modern processors.

Python, on the other hand:

* Executes a Python loop.
* Creates Python integer objects.
* Performs dynamic type checking for every iteration.
* Has significantly more interpreter overhead.

---

## Visual Comparison

### Python List

```text
Python Loop
     │
     ▼
Read Python Object
     │
Type Checking
     │
Create New Python Object
     │
Append to List
     │
Repeat Millions of Times
```

---

### NumPy

```text
One Vectorized Operation
           │
           ▼
Optimized C Loop
           │
Continuous Memory
           │
CPU Cache Friendly
           │
Fast Execution
```

---

## Important Note

For very small datasets (for example, 10 or 20 elements), you may not notice any performance difference.

NumPy truly shines when working with:

* Thousands of numbers
* Millions of numbers
* Large matrices
* Scientific computing
* Machine Learning
* Data Analysis
* Image Processing

---

# Key Takeaways

* `np.array()` converts Python lists into NumPy arrays.
* NumPy automatically infers the appropriate datatype.
* Nested lists become multidimensional arrays.
* Python lists are flexible but slower because they store references to Python objects.
* NumPy arrays store homogeneous data in contiguous memory, making them more memory-efficient and faster.
* Vectorized operations eliminate the need to write explicit Python loops for element-wise computations.
* NumPy achieves its speed through optimized C implementations, contiguous memory layout, and efficient CPU utilization.
