The core Python language does not provide support for numerical computing (no matrix/vector objects, no solvers, etc). The packages `numpy` and `scipy`, short for NUMerical PYthon and SCIentific PYthon, are widely used for this purpose. We will always have `numpy` imported using the command `import numpy as np`, so `numpy` functions will be available with `np.functionName()`. See the numpy/scipy documentation for more information.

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

# Get the dimensions of an array
print(M.shape)
```

By default, addition and multiplication are performed _element-wise_ on array objects. If we want to use real matrix operations, we need `np.dot()`. This function is used for matrix-vector multiplications as well as the vector-vector dot products you are used to.

# Solving linear systems
The most typical numerical task we will want to perform is solving linear systems, like `Ax=b`. The [`numpy.linalg` module](http://docs.scipy.org/doc/numpy/reference/routines.linalg.html) has a wide variety of routines for working with systems like these. Most of the time, we'll only need `numpy.linalg.solve()`, as in the example below.

```python
# Create random A and b arrays
A = np.random.rand(5,5)
b = np.random.rand(5,1)

# Solve Ax=b
# (almost certainly has a solution for random A,b)
x = np.linalg.solve(A,b)

# Note that x is a 5x1 matrix, rather than a length 5 vector.
# This means individual elements can be indexed with x[i,0]

# Verify the solution
valid = np.allclose(np.dot(A,x), b)
print(valid) # prints 'True'
```

For other operations like factorizations and eigenvalue problems, see the [`numpy.linalg` documentation](http://docs.scipy.org/doc/numpy/reference/routines.linalg.html).


# Sparse matrices
Many matrices that will arise in our computations will have zeros in almost every entry. These matrices should be represented as _sparse_ matrices, for dramatic computational benefits. The [`scipy.sparse`](http://docs.scipy.org/doc/scipy/reference/sparse.html) package provides sparse matrix computations in Python.

Three notes about working with sparse matrices:
- Unlike `numpy ==> np`, we will not use shortened import names for `scipy.sparse`. You can access the relevant routines as `scipy.sparse.method_name()` or `scipy.sparse.linalg.method_name()`.

- There are many different sparse matrix formats, each of which with varying strengths and weaknesses. As a simple policy when working with `scipy.sparse`, use the `lil_matrix` format while constructing your matrix, then convert to the `csr_matrix` format to perform computations. The example below demonstrates this pattern.

- Many of the linear algebra routines defined in `numpy.linalg` do not play nicely with sparse matrices (and in fact, some fail without errors). Instead, use the routines defined in [`scipy.sparse.linalg`](http://docs.scipy.org/doc/scipy/reference/sparse.linalg.html).


```python
import numpy as np
import scipy.sparse
import scipy.sparse.linalg
import random

# Create a matrix, initially filled with zeros
N = 1000
A = scipy.sparse.lil_matrix((N, N))
b = np.zeros((N,1)) # b might as well be dense

# Generate random A and b, where A is sparse
# (some care is required to generate a well-posed random problem)
for i in range(N):

    # Ensure the diagonal is nonzero
    A[i,i] = random.random()

    # Random data for the row
    for iRandom in range(5):
        j = random.randrange(N) # the column to put this value in
        val = random.random()   # the value
        A[i,j] = val

    # Random data for b
    b[i] = random.random()


# Convert the matrix to the CSR format, which allows faster arithmetic
A = A.tocsr()

# Solve the system
x = scipy.sparse.linalg.spsolve(A, b)

# Here, x is a length-N vector, so we access elements with x[i]

# Print out the first few elements
for i in range(10):
    print("x["+str(i)+"] = " + str(x[i]))
```
