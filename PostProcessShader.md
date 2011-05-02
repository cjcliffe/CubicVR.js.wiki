# CubicVR.PostProcessShader

## Constructor:

### _PostProcessShader(object shaderInfo)_

Parameter object properties:

* `shader_vertex` - Vertex shader (**required**)
* `shader_fragment` - Fragment shader (**required**)
* `enabled` - boolean (default **true**)
* `init([[Shader]])` - Callback
* `onupdate([[Shader]])` - Callback
* `onresize([[Shader]], width, height)` - Callback
* `outputMode` - One of `enum.post.REPLACE`, `enum.post.BLEND`, `enum.post.ADD`, or `enum.post.ALPHACUT` (default `enum.post.REPLACE`)
* `outputDivisor` - (default **1**)