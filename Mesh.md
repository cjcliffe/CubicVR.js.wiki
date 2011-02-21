# CubicVR.Mesh

The Mesh class is used to provide high-level interface to compose indexed VBO structures for use with renderObject().  It provides a manageable container for triangles, quads, UV coordinates, segment groups, normals and material information.

## Constructor:
<br>
### _Mesh(name)_
<br>
## Methods:
<br>
### _addPoint(p)_
**Purpose**:  
Add one or more points to the mesh, a point is just a position in space relative to the mesh's center.  
**Parameters**:  
*p* - A single point or array of points, a point is an array with 3 float elements representing X, Y and Z coordinates: ` [1,2,3] `  
**Returns**:  
The index of the last point added in ` Mesh.points[] `.
<br><br>

### _addFace(point_list, face_number, face_material, face_segment)_
**Purpose**:  
Add a [[Face]] to the Mesh using the index of points that belong to this mesh.  
**Parameters**:  
*point_list* - An indexed list of points for this face, it can be an array of 3 or 4 point indices representing a Triangle or Quad: ` [0,1,2] ` or multiple faces represented in an array: ` [ [0,1,2],[2,3,0],[4,5,6,7] ] `  

**Returns**:  
Index of the last face added.  [[Face]] can be obtained through ` Mesh.faces[index] `  

<br><br>
* **setFaceMaterial**(*mat*)
* **getMaterial**(*material_name*)
* **booleanAdd**(*objAdd*, *transform*)
* **calcFaceNormals**()
* **triangulateQuads**()
* **calcNormals**()
* **compile**()
* **clean**()
* **setSegment**(*segment*, *state*)
* **showAllSegments**()
* **hideAllSegments**()
