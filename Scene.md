# CubicVR.Scene

The Scene class is used to represent a collection of [[SceneObject]] objects that compose a scene.  Scene handles transforming, rendering, motion application and more.

## Constructor:
<br>
### _Scene( width, height, fov, nearclip, farclip, octree )_
**Parameters**:  
*width* (optional) - Width of the viewport, typically canvas.width. default: ` 512 `  
*height* (optional) -  Height of the viewport, typically canvas.height. default: ` 512 `  
*fov* (optional) -  Field of View, specified in degrees.  
*nearclip* (optional) - Near clipping plane, pixels closer than this will be discarded.  
*farclip* (optional) - Far clipping plane, pixels further than this will be discarded.  
*octree* (optional) - A [[Octree]], if supplied will be used for visibility culling during render().  
<br>
<br>
## Methods:
<br>
### _attachOctree( octree )_
**Purpose**:  
Attach an Octree *octree* to the Scene. The Octree provides automatic visibility/culling for the ` Scene.Camera `  
**Parameters**:  
*octree* - An initialized [[Octree]] object, ensuring sufficient dimensions for the Scene.  
**Returns**:  
none  
<br><br>

### _setSkyBox( skybox )_
**Purpose**:  
Attach a [[SkyBox]] to the Scene, a skybox provides a simple way to provide a background viewable from all angles.  
**Parameters**:  
*skybox* - A [[SkyBox]] object.  
**Returns**:  
none  
<br><br>

### _getSceneObject( name )_
**Purpose**:  
Retrieve a bound [[SceneObject]] with the given name of *name*  
**Parameters**:  
*name* - The name of the [[SceneObject]] to retrieve.  
**Returns**:  
SceneObject if successful, null if not found.  
<br><br>

### _bindSceneObject( sceneObj, pickable, use_octree )_
**Purpose**:  
Attach a [[SceneObject]] to the scene.  
**Parameters**:  
*sceneObj* - A valid [[SceneObject]]  
*pickable* - true if you wish this object to be pickable via bbRayTest(), false if not, default: ` false `  
*use_octree* - Whether or not to include this [[SceneObject]] in octree visibility calculations, default: ` true `  
**Returns**:  
none  
<br><br>

### _bindLight( lightObj, use_octree )_
**Purpose**:  
Attach a [[Light]] to the scene.  
**Parameters**:  
*lightObj* - A valid [[Light]]  
*use_octree* - Whether or not to include this [[Light]] in octree visibility calculations, default: ` true `  
**Returns**:  
none  
<br><br>

### _bindCamera( cameraObj )_
**Purpose**:  
Attach a [[Camera]] to the scene.  Replaces the ` Scene.camera ` binding with *cameraObj*  
**Parameters**:  
*cameraObj* - A valid [[Camera]]  
**Returns**:  
none  
<br><br>

### _evaluate( time_index )_
**Purpose**:  
Evaluate any motion controllers to the given *time_index* in seconds and apply relevant transformations.  
**Parameters**:  
*time_index* - Time to evaluate in Seconds.  
**Returns**:  
none  
<br><br>

### _render()_
**Purpose**:  
Render the scene from the current ` Scene.camera ` point of view.  
**Returns**:  
none  
<br><br>


### _bbRayTest( position, ray, axisMatch )_
**Purpose**:  
Cast a ray and test for any pickable objects that intersect that ray.  
**Parameters**:  
*position* - Source position for ray, typically ` Camera.position ` if picking  
*ray* - Ray vector from position, typicaly ` Camera.getRayTo( view_x, view_y ) `   
*axisMatch* - How many axes must have a solid picking match to be considered picked; (< 3 = fuzzy match) values 1-3, default: ` 2 `  
**Returns**:  
An array of SceneObjects indexed by distance.  The first element will be the best ray match.  
<br><br>


