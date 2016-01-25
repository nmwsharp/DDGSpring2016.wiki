There are two primary modules you will need to be familiar with to implement geometric algorithms using this codebase, the HalfEdge Mesh datastructure and the MeshDisplay viewer. Both are documented here, along with some utilities.

For the purposes of this course, we will generally hand you skeleton code which handles setup, visualization, and boring computations, so you only need to implement the algorithm in question. However, if you wish to use this codebase for independent projects, you may find more complete documentation useful.

# HalfEdge Mesh API

(See the previous section for general information about the HalfEdge mesh datastructure)

### Constructing a mesh
To construct a HalfEdge mesh, use the `readMesh()` routine from the `InputOutput` class.
Simply pass in a string which contains a path to a mesh in the `.obj` or `.ply` file format:  `mesh = HalfEdgeMesh(readMesh("path/to/your/mesh.obj"))`.

This constructor has one important flag: `staticGeometry`, which is set to `True` by default. This flag tells the code that the mesh vertex positions and connectivity are constant, and thus many values can be pre-computed and cached for a significant performance speedup. If you need to modify mesh positions or connectivity, construct the mesh with `HalfEdgeMesh(readMesh("path/to/your/mesh.obj"), staticGeometry=False)`. Additionally, you can toggle this flag on and off after the mesh has been created with `mesh.staticGeometry = True` (or `False`).

### About *Imaginary* Faces/HalfEdges
One convenient property in a halfedge mesh is that all of the references in all of the structures are always valid. However, this isn't naturally satisfied by meshes with boundary. For instance, the `twin` of a halfedge on the boundary would not be defined. The solution followed by this library is to close any boundaries in the mesh by creating *imaginary* halfedges and faces (it is never necessary to create imaginary vertices or edges). These imaginary objects are skipped by default in most iterators and sets, but are occsionally useful when implementing algorithms.

### About *Properties*
Many of the values stored on the mesh below utilize the Python notion of a [*property*](https://docs.python.org/2/library/functions.html#property), which looks like a member but behaves like a method. For instance, to access the center of a face you can use:
```python
c = face.center
```
This actually executes a method which computes the center of the face, but it looks like you're just accessing a member. For the most part, the distinction does not matter to the user. One nice consequence is that you can't erroneously overwrite the center of a face
```python
face.center = Vector3D(1.1,2.3,5.8)  # throws an error!
```
If you wish to define your own properties on classes, simply annotate a function with the `@property` [dectorator](http://thecodeship.com/patterns/guide-to-python-function-decorators/). Additionally, the `@staticGeometry` dectorator will cause your new property to be automatically cached, as described above.
```python
@property
@cacheGeometry
def length(self):
    """Computes the length of a halfedge"""
    return norm(self.vector)
HalfEdge.length = length  # Add this new method to the existing class
```
Of course, it's not at all necessary to use properties in your own code. It is entirely reasonable to simply compute a value, then store it as a good old-fashioned variable on the object. Defining new properties may be useful when you wish to compute a value on the fly, or when you wish to avoid iterating through the mesh and pre-computing the value of a variable at every vertex/face/edge.

***
### The HalfEdgeMesh class
**Members & Properties:**
- `verts` A set of all vertices in the mesh
- `edges` A set of all edges in the mesh
- `halfEdges` A set of all halfEdges in the mesh (excluding *imaginary* halfedges)
- `faces` A set of all faces in the mesh (excluding *imaginary* faces)
- `halfEdgesFull` A set of all halfEdges in the mesh (including *imaginary* faces)
- `facesFull` A set of all faces in the mesh (including *imaginary* faces)
- `staticGeometry` A flag indicating whether the embedding and connectivity of this mesh are mutable (see above)

**Methods:**
- `checkMeshReferences()` Performs a set of sanity checks on the connectivity of a mesh, such as that `twin` references are always reflexive, every halfedge is the `next` of some other halfedge, and no references are `None` (= null in other languages). Useful for detecting errors if your methods are modifying mesh connectivity. Raises an error if any problems are found.
- `checkDegenerateFaces()` Checks that all faces of the mesh have positive area. Raises and error if any problems are found.
- `printMeshStats()` Prints several statistics about the mesh, such as number of edges/faces/vertices.
- `enumerateVertices(subset=None)` Returns a dictionary which assigns an integer from [0,N) to each vertex in the mesh. The optional argument `subset` is a set of vertices, if this argument is given only the vertices in that subset are indexed.

    ```python
    enumeration = mesh.enumerateVertices()
  for vertex in mesh.verts:
      ind = enumeration[vertex]
      print("Vertex has index: " + str(ind))
    ```

- `assignReferenceDirections()` Specifies a reference direction in the tangent space of each vertex in the mesh, often necessary for performing computations on the surface. After calling this method, a `vertex.referenceEdge` member will be set on each vertex.
- `applyVertexValue(value, attributeName)` Given a dictionary mapping `{vertex => value}`, stores the value on each vertex at the variable `attributeName`.

***
### The HalfEdge class

Construct a new halfedge using `HalfEdge(isReal=True, staticGeometry=False)`. Typically all halfedges are constructed when the containing mesh is created, and this is not necessary.

**Members & Properties:**
- `twin` The twin halfedge of this halfedge
- `next` The next halfedge of this halfedge
- `vertex` The vertex that this halfedge points to
- `edge` The edge comprised of this halfedge and its twin
- `face` The face that this halfedge borders
- `isReal` A boolean indicating whether this halfedge is real or imaginary
- `id` A unique ID number for this halfedge. This mainly exists for human debugging purposes so you don't have to identify objects by their memory address, it shouldn't be used for program logic.
- `isBoundary` A boolean indicating whether this halfEdge lies on the boundary of the mesh
- `vector` The vector (in R^3) represented by this halfedge

***
### The Vertex class
**Members & Properties:**
- `id` A unique ID number for this vertex. This mainly exists for human debugging purposes so you don't have to identify objects by their memory address, it shouldn't be used for program logic.
- `anyHalfEdge` Any one of the halfedges which exits this vertex
- `position` The location (in R^3) represented by this vertex
- `degree` The degree of this vertex, as an integer
- `isBoundary` A boolean indicating whether this vertex lies on the boundary of the mesh

**Methods:**
- `adjacentFaces(skipImaginary=True)` An iterator which returns the faces adjacent to this vertex (by default skipping any imaginary faces)
- `adjacentEdges()` An iterator which returns the edges adjacent to this vertex
- `adjacentHalfEdges()` An iterator which returns the halfedges adjacent to this vertex
- `adjacentVerts()` An iterator which returns the vertices adjacent to this vertex
- `adjacentEdgeVertexPairs()` An iterator which returns tuples of (edge, vertex) for the edges adjacent to this vertex and the vertices they lead to



***
### The Face class
**Members & Properties:**
- `id` A unique ID number for this face. This mainly exists for human debugging purposes so you don't have to identify objects by their memory address, it shouldn't be used for program logic.
- `anyHalfEdge` Any one of the halfedges which borders this face
- `isReal` A boolean indicating whether this face is real or imaginary
- `isBoundary` A boolean indicating whether this face touches the boundary of the mesh
- `center` The center (centroid) of a triangular face, as a point in R^3

**Methods:**
- `adjacentEdges()` An iterator which returns the edges that border this face
- `adjacentHalfEdges()` An iterator which returns the halfedges that border this face
- `adjacentVerts()` An iterator which returns the vertices that border this face


***
### The Edge class
**Members & Properties:**
- `id` A unique ID number for this edge. This mainly exists for human debugging purposes so you don't have to identify objects by their memory address, it shouldn't be used for program logic.
- `anyHalfEdge` Either of the two halfedges that compose this edge (unless this is a boundary edge, in which case it is guaranteed to be the real halfedge)
- `isBoundary` A boolean indicating whether this edge lies on the boundary of the mesh


# MeshDisplay Viewer


# Utilities
