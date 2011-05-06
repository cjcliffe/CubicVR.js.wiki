# CubicVR.UVMapper

The UVMapper class provides a simple procedural interface to applying U,V coordinates to a [[Mesh]].

## Constructor:

### _UVMapper( init )_

**Parameters**:

* *init* - This can be undefined or an object constructor.

**Object Constructor**:

* init object
  * `rotation` - U,V Projection Rotation,  default: ` [0.0,0.0,0.0] `
  * `scale` - U,V Scale, default: ` [1.0,1.0,1.0] `
  * `center` - U,V Projection Center, default: ` [0.0,0.0,0.0] `
  * `projectionMode` - U,V Projection Mode, default: ` enums.uv.projection.PLANAR ` see setProjectionMode() for options.
  * `projectionAxis` - U,V Projection Axis, default: ` enums.uv.axis.X ` see setProjectionAxis() for options.
  * `wrapW` - Width wrap count for wrapping projectors, default: ` 1.0 `
  * `wrapH` - Height wrap count for wrapping projectors, default: ` 1.0 `

## Methods:

### _apply( mesh, material, segment )_

**Purpose**:

Apply the UVMapper to the given [[Mesh]] *mesh* using [[Material]] *material* on segment *segment*.

**Parameters**:

* *mesh* - A [[Mesh]] to apply this UVMapper to.
* *material* - A [[Material]] used on faces in the [[Mesh]] to apply UVMapper to.
* *segment* (optional) - A specific segment to apply this UVMapper to, default: ` 0 `

**Returns**:

none

---
### _setRotation( rotation )_

**Purpose**:

Set the U,V Projection Rotation.

**Parameters**:

* *rotation* - Rotation value to apply to the U,V projection, format ` [0.0, 0.0, 0.0] `

**Returns**:

none

---
### _setScale( scale )_

**Purpose**:

Set the U,V Projection Scale.

**Parameters**:

* *scale* - Scale value to apply to the U,V projection, format ` [0.0, 0.0, 0.0] `

**Returns**:

none

---
### _setCenter( center )_

**Purpose**:

Set the U,V Projection Center.

**Parameters**:

* *center* - Center value to apply to the U,V projection, format ` [0.0, 0.0, 0.0] `

**Returns**:

none

---
### _setProjectionAxis( projection_axis )_

**Purpose**:

Set the U,V Projection Axis.

**Parameters**:

* *projection_axis* - Set the U,V Projection Axis, possible CubicVR.[[enums]]:
   * `enums.uv.axis.X`
   * `enums.uv.axis.Y`
   * `enums.uv.axis.Z`

**Returns**:

none

---
### _setProjectionMode( projection_mode )_

**Purpose**:

Set the U,V Projection mode.

**Parameters**:

* *projection_mode* - Set the U,V Projection Mode, possible CubicVR.[[enums]]:
   * `enums.uv.projection.PLANAR`
   * `enums.uv.projection.CYLINDRICAL`
   * `enums.uv.projection.SPHERICAL`
   * `enums.uv.projection.CUBIC`
   * `enums.uv.projection.SKY`

**Returns**:

none

---
### _setWrapW( wrap_w )_

**Purpose**:

Set the U Projection Wrap Count, appplies to spherical and cylindrical projection modes.

**Parameters**:

* *wrap_w* - Number of times to wrap horizontally

**Returns**:

none  

---
### _setWrapH( wrap_h )_

**Purpose**:

Set the V Projection Wrap Count, appplies to spherical projection modes.

**Parameters**:

* *wrap_h* - Number of times to wrap vertically

**Returns**:

none