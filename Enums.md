# CubicVR.enums

<h2 id="Frustum">Frustum</h2>

### plane

* `CubicVR.enums.frustum.plane.LEFT`
* `CubicVR.enums.frustum.plane.RIGHT`
* `CubicVR.enums.frustum.plane.TOP`
* `CubicVR.enums.frustum.plane.NEAR`
* `CubicVR.enums.frustum.plane.FAR`

<h2 id="Light">Light</h2>

### type

* `CubicVR.enums.light.type.NULL`
* `CubicVR.enums.light.type.DIRECTIONAL`
* `CubicVR.enums.light.type.SPOT`
* `CubicVR.enums.light.type.AREA`
* `CubicVR.enums.light.type.MAX`

### method

* `CubicVR.enums.light.method.GLOBAL`
* `CubicVR.enums.light.method.STATIC`
* `CubicVR.enums.light.method.DYNAMIC`

<h2 id="Texture">Texture</h2>

### map

* `CubicVR.enums.texture.map.COLOR`
* `CubicVR.enums.texture.map.ENVSPHERE`
* `CubicVR.enums.texture.map.NORMAL`
* `CubicVR.enums.texture.map.BUMP`
* `CubicVR.enums.texture.map.REFLECT`
* `CubicVR.enums.texture.map.SPECULAR`
* `CubicVR.enums.texture.map.AMBIENT`
* `CubicVR.enums.texture.map.ALPHA`
* `CubicVR.enums.texture.map.MAX`

### filter

* `CubicVR.enums.texture.filter.LINEAR`
* `CubicVR.enums.texture.filter.LINEAR_MIP`
* `CubicVR.enums.texture.filter.NEAREST`
* `CubicVR.enums.texture.filter.NEAREST_MIP`

<h2 id="UV">UV</h2>

### axis

* `CubicVR.enums.uv.axis.X`
* `CubicVR.enums.uv.axis.Y`
* `CubicVR.enums.uv.axis.Z`

### projection

* `CubicVR.enums.uv.projection.UV`
* `CubicVR.enums.uv.projection.PLANAR`
* `CubicVR.enums.uv.projection.SPHERICAL`
* `CubicVR.enums.uv.projection.CUBIC`
* `CubicVR.enums.uv.projection.SKY`

<h2 id="Shader">Shader</h2>

### map

* `CubicVR.enums.shader.map.COLOR`
* `CubicVR.enums.shader.map.SPECULAR`
* `CubicVR.enums.shader.map.NORMAL`
* `CubicVR.enums.shader.map.BUMP`
* `CubicVR.enums.shader.map.REFLECT`
* `CubicVR.enums.shader.map.ENVSPHERE`
* `CubicVR.enums.shader.map.AMBIENT`
* `CubicVR.enums.shader.map.ALPHA`

### uniform

* `CubicVR.enums.shader.uniform.MATRIX`
* `CubicVR.enums.shader.uniform.VECTOR`
* `CubicVR.enums.shader.uniform.FLOAT`
* `CubicVR.enums.shader.uniform.ARRAY_VERTEX`
* `CubicVR.enums.shader.uniform.ARRAY_UV`
* `CubicVR.enums.shader.uniform.ARRAY_FLOAT`
* `CubicVR.enums.shader.uniform.INT`

<h2 id="Motion">Motion</h2>

* `CubicVR.enums.motion.POS`
* `CubicVR.enums.motion.ROT`
* `CubicVR.enums.motion.SCL`
* `CubicVR.enums.motion.FOV`
* `CubicVR.enums.motion.LENS`
* `CubicVR.enums.motion.NEARCLIP`
* `CubicVR.enums.motion.FARCLIP`
* `CubicVR.enums.motion.INTENSITY`
* `CubicVR.enums.motion.X`
* `CubicVR.enums.motion.Y`
* `CubicVR.enums.motion.Z`
* `CubicVR.enums.motion.V`

<h2 id="Envelope">Envelope</h2>

### shape

* `CubicVR.enums.envelope.shape.TCB` - Tension/Continuity/Bias
* `CubicVR.enums.envelope.shape.HERM` - Hermite
* `CubicVR.enums.envelope.shape.BEZI` - 1D Bezier
* `CubicVR.enums.envelope.shape.LINE` - Linear
* `CubicVR.enums.envelope.shape.STEP` - Step (constant)
* `CubicVR.enums.envelope.shape.BEZ2` - 2D Bezier

### behavior

* `CubicVR.enums.envelope.behavior.RESET` - Reset to 0
* `CubicVR.enums.envelope.behavior.CONSTANT` - Maintain values
* `CubicVR.enums.envelope.behavior.REPEAT` - Repeat
* `CubicVR.enums.envelope.behavior.OSCILLATE` - Oscillate or "ping-pong"
* `CubicVR.enums.envelope.behavior.OFFSET` - Offset repeat (accumulate loop offsets)
* `CubicVR.enums.envelope.behavior.LINEAR` - Continue indefinitely at the incoming/outing tangents

<h2 id="post">Post Processing</h2>

### output

* `CubicVR.enums.post.output.REPLACE`
* `CubicVR.enums.post.output.BLEND`
* `CubicVR.enums.post.output.ADD`
* `CubicVR.enums.post.output.ALPHACUT`