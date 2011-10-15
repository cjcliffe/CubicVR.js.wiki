# CubicVR.PostProcessShader

Create a Shader for use in a [[PostProcessChain]].

## Constructor:

## _PostProcessShader( `shaderInfo` )_

**Parameters:**

*shaderInfo* - Object constructor.

**Object Constructor:**

* *shaderInfo*
  * `shader_vertex` : Vertex shader (**required**)
  * `shader_fragment` : Fragment shader (**required**)
  * `enabled` : boolean (default **true**)
  * `init([[Shader]])` : Callback
  * `onupdate([[Shader]])` : Callback
  * `onresize([[Shader]], width, height)` : Callback
  * `outputMode` : One of `enum.post.REPLACE`, `enum.post.BLEND`, `enum.post.ADD`, or `enum.post.ALPHACUT` (default `enum.post.REPLACE`)
  * `outputDivisor` : (default **1**)