# Utilities API
Several utility functions are defined for your convenience

- `normalize(vec)` Normalize a 3D vector, or Nx3 array of vectors, in-place. Returns a reference to the input to support chaining.
- `normalized(vec)` Normalize a 3D vector, or Nx3 array of vectors, and return a new copy, leaving the original unmodified. Returns a reference to the new vector (or array of vectors).
- `norm(vec)` Computes the norm of a vector. This is an alias for [numpy.linalg.norm](http://docs.scipy.org/doc/numpy-1.10.0/reference/generated/numpy.linalg.norm.html), see there for more options.
- `cross(u,v)` Returns the cross product of two vectors u and v
- `dot(u,v)` Returns the dot product of two vectors u and v. Also used to multiply matrices. This is an alias for [numpy.dot](http://docs.scipy.org/doc/numpy-1.10.0/reference/generated/numpy.dot.html), see there for more documentation (although you may not give additional arguments).
- `regAngle(theta)` Returns the input angle modulo-mapped in to the range (-pi, pi]
- `circlePairs(list)` Iterates through a list returning tuples of the (i,i+1)'th element, including the last-first pair.
- `Vector3D(x,y,z)` Convenience method to construct a vector in 3D, which is actually a length-3 numpy array
- `printVec3(vec)` Print a 3-vector with nice formatting
