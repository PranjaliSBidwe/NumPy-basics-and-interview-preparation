# Day 1 – NumPy Fundamentals: Interview Questions and Answers

This document contains beginner-level NumPy interview questions based on the concepts covered in Day 1.

The questions include basic definitions, conceptual explanations, and simple output-based examples to help with interview preparation and quick revision.

---

## 1. Basic NumPy Questions

### Q1. What is NumPy?

**Answer:**

NumPy stands for Numerical Python. It is a Python library used for working with arrays and performing numerical operations.

It provides functions to create, manipulate, and perform mathematical operations on arrays efficiently.

### Q2. Why do we use NumPy in Python?

**Answer:**

We use NumPy because:

- It provides powerful tools for working with arrays.
- It performs numerical calculations efficiently.
- It supports multidimensional arrays.
- It provides built-in mathematical functions.
- It is widely used in Data Science, Machine Learning, and Data Analysis.

### Q3. How can you install NumPy?

**Answer:**

We can install NumPy using pip.

```python
%pip install numpy
```

### Q4. How do you import NumPy in Python?

**Answer:**

We import NumPy using the `import` keyword.

```python
import numpy as np
```

Here, `np` is the commonly used alias for NumPy.

### Q5. How can you check the installed NumPy version?

**Answer:**

We can use the `__version__` attribute.

```python
import numpy as np

print(np.__version__)
```

---

## 2. Array Basics

### Q6. What is an Array in NumPy?

**Answer:**

An array is a collection of elements arranged in one or more dimensions.

NumPy arrays are used to store and perform operations on numerical data efficiently.

### Q7. How do you create an array in NumPy?

**Answer:**

We use the `np.array()` function to create an array.

```python
import numpy as np

arr = np.array([10, 20, 30, 40])

print(arr)
```

**Output:**

```text
[10 20 30 40]
```

### Q8. What is the difference between a Python List and a NumPy Array?

**Answer:**

| Python List | NumPy Array |
|---|---|
| Created using square brackets. | Created using `np.array()`. |
| Can store different data types. | Generally stores elements of a common data type. |
| `+` joins two lists. | `+` performs element-wise addition between compatible arrays. |
| Less efficient for large numerical calculations. | Generally more efficient for numerical calculations. |

### Q9. How does the `+` operator work differently in Python Lists and NumPy Arrays?

**Answer:**

In Python Lists, the `+` operator joins two lists.

In NumPy Arrays, the `+` operator performs element-wise addition.

**Example:**

```python
import numpy as np

# Python Lists
list1 = [10, 20, 30]
list2 = [1, 2, 3]

print(list1 + list2)

# NumPy Arrays
arr1 = np.array([10, 20, 30])
arr2 = np.array([1, 2, 3])

print(arr1 + arr2)
```

**Output:**

```text
[10, 20, 30, 1, 2, 3]
[11 22 33]
```

---

## 3. Types of NumPy Arrays

### Q10. What are the different types of NumPy Arrays based on dimensions?

**Answer:**

NumPy supports arrays with different numbers of dimensions:

- **0D Array:** Contains a single element and has zero dimensions.
- **1D Array:** Contains elements along a single dimension.
- **2D Array:** Contains rows and columns.
- **3D Array:** Contains multiple 2D arrays.

### Q11. What is a 0D Array?

**Answer:**

A 0D Array is an array with zero dimensions. It contains a single element and is also called a scalar array.

**Example:**

```python
arr = np.array(10)

print(arr)
print(arr.ndim)
```

**Output:**

```text
10
0
```

### Q12. What is a 1D Array?

**Answer:**

A 1D Array contains elements arranged along a single dimension.

**Example:**

```python
arr = np.array([10, 20, 30])

print(arr)
print(arr.ndim)
```

**Output:**

```text
[10 20 30]
1
```

### Q13. What is a 2D Array?

**Answer:**

A 2D Array contains elements arranged in rows and columns.

**Example:**

```python
arr = np.array([[10, 20], [30, 40]])

print(arr)
print(arr.ndim)
```

**Output:**

```text
[[10 20]
 [30 40]]
2
```

### Q14. What is a 3D Array?

**Answer:**

A 3D Array contains multiple 2D arrays.

**Example:**

```python
arr = np.array([[[1, 2], [3, 4]],
                [[5, 6], [7, 8]]])

print(arr)
print(arr.ndim)
```

**Output:**

```text
[[[1 2]
  [3 4]]

 [[5 6]
  [7 8]]]
3
```

### Q15. What is the difference between 1D, 2D, and 3D Arrays?

**Answer:**

| Array | Description | Example Shape |
|---|---|---|
| 1D | Single dimension | `(3,)` |
| 2D | Rows and columns | `(2, 3)` |
| 3D | Multiple 2D arrays | `(2, 2, 2)` |

---

## 4. NumPy Array Properties

### Q16. What is the `ndim` attribute in NumPy?

**Answer:**

The `ndim` attribute returns the number of dimensions of an array.

**Example:**

```python
arr = np.array([[10, 20], [30, 40]])

print(arr.ndim)
```

**Output:**

```text
2
```

### Q17. What is the `shape` attribute in NumPy?

**Answer:**

The `shape` attribute returns the size of an array along each dimension in the form of a tuple.

**Example:**

```python
arr = np.array([[10, 20, 30], [40, 50, 60]])

print(arr.shape)
```

**Output:**

```text
(2, 3)
```

Here, 2 represents the number of rows and 3 represents the number of columns.

### Q18. What does `shape = (5,)` mean?

**Answer:**

It means the array is a 1D array containing 5 elements.

The comma indicates that it is a single-element tuple. It does not represent five rows or five columns.

### Q19. What is the `size` attribute in NumPy?

**Answer:**

The `size` attribute returns the total number of elements in an array.

**Example:**

```python
arr = np.array([[10, 20, 30], [40, 50, 60]])

print(arr.size)
```

**Output:**

```text
6
```

### Q20. What is the `dtype` attribute in NumPy?

**Answer:**

The `dtype` attribute returns the data type of the elements stored in an array.

**Example:**

```python
arr = np.array([10, 20, 30])

print(arr.dtype)
```

**Output:**

```text
int64
```

*Note: The exact integer data type can vary depending on the platform and how the array is created.*

### Q21. What is the `itemsize` attribute in NumPy?

**Answer:**

The `itemsize` attribute returns the memory occupied by a single element of an array in bytes.

**Example:**

```python
arr = np.array([10, 20, 30])

print(arr.itemsize)
```

**Output on an environment using int64:**

```text
8
```

### Q22. What is the `nbytes` attribute in NumPy?

**Answer:**

The `nbytes` attribute returns the total memory occupied by all elements of an array in bytes.

**Example:**

```python
arr = np.array([10, 20, 30])

print(arr.nbytes)
```

**Output on an environment using int64:**

```text
24
```

### Q23. What is the difference between `itemsize` and `nbytes`?

**Answer:**

| `itemsize` | `nbytes` |
|---|---|
| Returns memory used by one element. | Returns total memory used by all array elements. |
| Measures individual element memory. | Measures complete array element memory. |

**Formula:**

`nbytes = size × itemsize`

---

## 5. Output-Based Interview Questions

### Q24. What will be the output?

```python
import numpy as np

arr = np.array([10, 20, 30, 40, 50])

print(arr.ndim)
print(arr.shape)
print(arr.size)
```

**Answer:**

```text
1
(5,)
5
```

**Explanation:**

- `ndim` returns 1 because it is a 1D array.
- `shape` returns `(5,)` because it contains five elements.
- `size` returns 5 because there are five elements.

### Q25. What will be the output?

```python
arr = np.array([[1, 2, 3], [4, 5, 6]])

print(arr.ndim)
print(arr.shape)
print(arr.size)
```

**Answer:**

```text
2
(2, 3)
6
```

**Explanation:**

- `ndim` = 2 because it is a 2D array.
- `shape` = `(2, 3)` because it has 2 rows and 3 columns.
- `size` = 6 because it contains 6 elements.

### Q26. What will be the output?

```python
arr = np.array([10, 20, 30])

print(arr.itemsize)
print(arr.nbytes)
```

**Answer:**

```text
8
24
```

**Explanation:**

Assuming the array uses `int64`:

- Each element occupies 8 bytes.
- There are 3 elements.
- Total memory = 3 × 8 = 24 bytes.

### Q27. What will be the output?

```python
arr = np.array(50)

print(arr.ndim)
print(arr.shape)
print(arr.size)
```

**Answer:**

```text
0
()
1
```

**Explanation:**

It is a 0D array containing one element.

- `ndim` returns 0.
- `shape` returns an empty tuple `()`.
- `size` returns 1.

---

## 6. Important Quick Revision Questions

| Question | Short Answer |
|---|---|
| What is the full form of NumPy? | Numerical Python |
| Which function creates a NumPy array? | `np.array()` |
| Which alias is commonly used for NumPy? | `np` |
| Which attribute returns dimensions? | `ndim` |
| Which attribute returns array shape? | `shape` |
| Which attribute returns total elements? | `size` |
| Which attribute returns data type? | `dtype` |
| Which attribute returns memory of one element? | `itemsize` |
| Which attribute returns total array memory? | `nbytes` |
| What is the shape of a 1D array with 5 elements? | `(5,)` |

---

## Preparation Note

These questions cover the basic NumPy concepts learned in Day 1. Practice the code examples yourself and try answering the questions without looking at the answers.

More questions will be added as new NumPy topics are covered.