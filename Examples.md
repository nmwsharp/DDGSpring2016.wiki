# Skeleton Function Examples

Much of the homework in this class will consist of filling out skeleton methods, this examples are individual methods rather than complete programs.


### Basic iterators 1
Write a function which returns the length of the longest edge adjacent to a vertex
```python
def longestEdge(self):

    longestLen = -1
    for halfedge in self.adjacentHalfEdges():
        if norm(halfedge.vector) > longestLen:    # this is one way of finding a max
            longestLen = norm(halfedge.vector)

    return longestLen
```

### Basic iterators 2
Write a function which, at a face, will output the average degree of the vertices that neighbor that face. Also write a function which will return the largest value of this quantity for any face in the mesh.

```python
def meanDegree(self):
    degreeSum = 0.0
    n = 0.0
    for vert in self.adjacentVerts():
        degreeSum += vert.degree
        n += 1.0
    degreeMean = degreeSum / n
    return degreeMean

def maxMeanDegree():
    maxMeanDegree = -1.0
    for f in mesh.faces:
        maxMeanDegree = max((maxMeanDegree, f.meanDegree)) # alternate way of taking max
    return maxMeanDegree
```

### Basic iterators and vector arithmetic
Write a function which will, at a vertex, compute the mean direction of all outgoing edges


### Projection and neighboring edge-vertex pairs
For a given vertex `v0`, we can consider the projection of an edge adjacent to `v0` on to `v0`. Write a function which runs on a vertex and reports the neighboring vertex for which this projection is the greatest.


# Complete Program Examples

These methods are complete programs, although they exclude the repetitive importing code at the beginning of each program.

### Computing with vector data
This program reads a mesh, computes a new vector at each vertex, and displays the result.


### Scalar quantities on faces
This program reads a mesh, computes the average vertex degree at each face, and displays the result.