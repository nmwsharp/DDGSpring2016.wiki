### Representations of geometry

What data structure should we use to represent geometry in our computations? Many programmers simply use a long list of vertices coupled with a long list of faces (each defined by vertex indices). Though this representation is sufficient, we will use a less common but much more versatile representation: the Halfedge mesh. This data structure is extremely simple, yet allows efficient traversal and modification of our geometry.

# The Halfedge Mesh

<p align="center">
<img src="http://www.cs.cmu.edu/afs/cs/user/nsharp/www/media/HalfedgeMesh_halfedge.png" alt="Halfedge Mesh Halfedge Diagram" width="450">
</p>

<p align="center">
<img align="middle" src="http://www.cs.cmu.edu/afs/cs/user/nsharp/www/media/HalfedgeMesh_face.png" alt="Halfedge Mesh Face Diagram" width="450">
</p>

<p align="center">
<img src="http://www.cs.cmu.edu/afs/cs/user/nsharp/www/media/HalfedgeMesh_edge.png" alt="Halfedge Mesh Edge Diagram" width="450">
</p>

<p align="center">
<img src="http://www.cs.cmu.edu/afs/cs/user/nsharp/www/media/HalfedgeMesh_vertsfdx.png" alt="Halfedge Mesh Vertex Diagram" width="450">
</p>

Note that a halfedge mesh implicitly defines an orientation over the surface. The same generally true of other mesh formats.

<p align="center">
<img src="http://www.cs.cmu.edu/afs/cs/user/nsharp/www/media/HalfedgeMesh_orientation.png" alt="Halfedge Mesh Orientation Diagram" width="700">
</p>