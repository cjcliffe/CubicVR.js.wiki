# CubicVR.Camera

The Camera class represents a camera, typically used in a [[Scene]].  By default [[Scene]] includes a camera of ` Scene.camera `.

## Constructor:

### _Camera( width, height, fov, nearclip, farclip )_

**Parameters**:

* *width* (optional) - Width of the viewport, typically canvas.width. default: ` 512 `
* *height* (optional) -  Height of the viewport, typically canvas.height. default: ` 512 `
* *fov* (optional) -  Field of View, specified in degrees.
* *nearclip* (optional) - Near clipping plane, pixels closer than this will be discarded.
* *farclip* (optional) - Far clipping plane, pixels further than this will be discarded.

## Structure:

* _Camera_
    * `position` - position, default ` [0.0, 0.0, 0.0] `
    * `rotation` - rotation, default ` [0.0, 0.0, 0.0] `
    * `target` - target point, default ` [0.0, 0.0, 0.0] `
    * `targeted` - targeted? default ` true `
    * `nearclip` - near clipping plane, default ` 0.1 `
    * `farclip` - far clipping plane, default ` 400.0 `
    * `fov` - field of view, in degrees, default ` 60.0 `

## Methods:

### _setTargeted( targeted )_

**Purpose**:

Set the targeting state of the camera.

**Parameters**:

* *targeted* - If true then camera will follow ` Camera.target ` point, otherwise camera follows ` Camera.position ` and ` Camera.rotation `

**Returns**:

none

---
### _setParent( parent )_

**Purpose**:

Set the parent object of the camera, position and rotation will become relative to the parent. use ` SceneObject.setParent(null) ` to remove the parent.

**Parameters**:

* *parent* - A parent object such as a [[SceneObject]] that contains a ` obj.tMatrix ` transform.

**Returns**:

none

---
### _setClip( nearclip, farclip )_

**Purpose**:

Set the camera clipping planes for near and far.

**Parameters**:

* *nearclip* - Near clipping plane, pixels closer than this will be discarded.
* *farclip* - Far clipping plane, pixels further than this will be discarded.

**Returns**:

none

---
### _setFOV( fov )_

**Purpose**:

Set the camera's Field of View.

**Parameters**:

* *fov* - Field of View in Degrees.

**Returns**:

none  

---
### _setLENS( lens )_

**Purpose**:

Set the camera Field of View via the Lens focal length.

**Parameters**:

* *lens* - Lens value in focal length.

**Returns**:

none

---
### _lookat( eyeX, eyeY, eyeZ, lookAtX, lookAtY, lookAtZ, upX, upY, upZ )_

**Purpose**:

Emulates `gluLookAt()` for directly manipulating the camera frustum.

**Parameters**:

* *eyeX* - Eye X coordinate position.
* *eyeY* - Eye Y coordinate position.
* *eyeZ* - Eye Z coordinate position.
* *lookAtX* - Target X coordinate position.
* *lookAtY* - Target Y coordinate position.
* *lookAtZ* - Target Z coordinate position.
* *upX* - Camera up-axis vector, X component.
* *upY* - Camera up-axis vector, Y component.
* *upZ* - Camera up-axis vector, Z component.

**Returns**:

none

---
### _getRayTo( x, y )_

**Purpose**:

Calculate a ray from the camera viewport X,Y position.

**Parameters**:

* *x* - X position in the viewport
* *y* - Y position in the viewport

**Returns**:

A vector in format ` [1.0, 0.0, 0.0] ` representing a ray in the world from the camera near to far plane at the specified X,Y in the volume.