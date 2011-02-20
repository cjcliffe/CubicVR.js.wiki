# CubicVR.Mesh

The Mesh class is used to provide high-level interface to compose indexed VBO structures for use with renderObject().  It provides a manageable container for triangles, quads, UV coordinates, segment groups, normals and material information.

### Constructor
* **Mesh**(*name*)  

### Methods
* **addPoint**(*p*)
* **addFace**(*point_list*, *face_number*, *face_material*, *face_segment*)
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
