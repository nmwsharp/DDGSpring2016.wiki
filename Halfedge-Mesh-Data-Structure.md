### Representations of geometry

What data structure should we use to represent geometry in our computations? Many programmers simply use a long list of vertices coupled with a long list of faces (each defined by vertex indices). Though this representation is sufficient, we will use a less common but much more versatile representation: the Halfedge mesh. This data structure is extremely simple, yet allows efficient traversal and modification of our geometry.

## Halfedges
Our mesh is defined by a collection of *halfedges*, each of which represents (unsurprisingly) half of an edge. Each of these halfedges contains references to two other halfedges, called `next` and `twin`. The structure of these references define the connectivity of the mesh.
<p align="center">
<img src="http://www.cs.cmu.edu/afs/cs/user/nsharp/www/media/HalfedgeMesh_halfedge.png" alt="Halfedge Mesh Halfedge Diagram" width="450">
</p>

The relationships between these `next` and `twin` operators imply the existence of faces, edges, and vertices (as described below). We will explicitly create objects which represent faces/edges/vertices in addition to our halfedges as a programming convenience. Each halfedge also contains references to the single face/edge/vertex that it is a part of.

With these, our halfedge structure looks like this:
```
Halfedge {
    twin  (Halfedge)
    next  (Halfedge)
    face
    vertex
    edge
    ...application data...
}
```

## Faces

If we repeatedly follow the `next` reference for a halfedge, we will travel in an orbit which defines a face. The face object contains a reference to just one of the halfedges which defines it, selected arbitrarily.

<p align="center">
<img align="middle" src="http://www.cs.cmu.edu/afs/cs/user/nsharp/www/media/HalfedgeMesh_face.png" alt="Halfedge Mesh Face Diagram" width="450">
</p>

```
Face {
    anyHalfEdge
    ...application data...
}
```


## Edges

If we repeatedly follow the `twin` reference for a halfedge, we will travel in a 2 element orbit which defines an edge. The edge object contains a reference to just one of the halfedges which defines it, selected arbitrarily.

<p align="center">
<img src="http://www.cs.cmu.edu/afs/cs/user/nsharp/www/media/HalfedgeMesh_edge.png" alt="Halfedge Mesh Edge Diagram" width="450">
</p>

```
Edge {
    anyHalfEdge
    ...application data...
}
```

## Vertices

Suppose we follow the `twin` reference for a halfedge, then follow the `next` reference of the result. If repeatedly follow this combined `twin.next` reference for a halfedge, we will travel in an orbit which defines a vertex. The vertex object contains a reference to just one of the (outgoing) halfedges which defines it, selected arbitrarily.

<p align="center">
<img src="https://www.cs.cmu.edu/afs/cs/user/nsharp/www/media/HalfedgeMesh_vertex.png" alt="Halfedge Mesh Vertex Diagram" width="450">
</p>

```
Vertex {
    anyHalfEdge
    ...application data...
}
```
If our mesh is sitting in space (which it usually is when doing practical computations), then we will have position data associated with each vertex. This data structure emphasizes the connectivity of the mesh, and the positions of its vertices in space are just another piece of application data -- this has deep connections with the mathematical framework we are developing!


***
Note that a halfedge mesh implicitly defines an orientation over the surface: we should really say that a halfedge mesh is a data structure for representing *oriented* surfaces (though you could ignore the orientation if you want to). The same generally true of other mesh formats.

<p align="center">
<img src="http://www.cs.cmu.edu/afs/cs/user/nsharp/www/media/HalfedgeMesh_orientation.png" alt="Halfedge Mesh Orientation Diagram" width="700">
</p>