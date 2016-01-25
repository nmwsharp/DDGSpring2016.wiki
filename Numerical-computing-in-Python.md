The core Python language does not provide support for numerical computing (no matrix/vector objects, no solvers, etc). The package `numpy`, short for NUMerical PYthon, is widely used for this purpose. We will always have `numpy` imported using the command `import numpy as np`, so `numpy` functions will be available with `np.functionName()`. See the numpy/scipy documentation for this purpose.

# Matrices and Vectors

Our core computational objects will be vectors and matrices, which are both represented as `numpy` arrays. Creating and modifying arrays is straightforward.

```python
# Create a 1D vector
v = np.array([1.5, 4.2, 2.2])

# Create a 2D array
M = np.array([[1.5, 2.0],
              [-2.0, 3.5]])

# Modify an element of each
v[2] = v[1]*7.3
M[1,0] = -11.1
```

By default, addition and multiplication are performed _element-wise_ on array objects. If we want to use real matrix operations, we need `np.dot()`. This function is used for matrix-vector multiplications as well as the vector-vector dot products you are used to.

# Solving linear systems
Coming soon...

# Sparse matrices
Coming soon...
