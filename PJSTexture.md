# CubicVR.PJSTexture

The PJSTexture class provides an adapter for Processing.js sketches making it possible to use PJS for generating or animating textures.  A PJSTexture can be used in place of a [[Texture]] where needed.  Note that framerate and size properties of the sketch will be bypassed with the *width* and *height* and *update()* calls you provide.  

## Constructor:
<br>
### _PJSTexture( pjs, width, height )_
**Parameters**:
*pjs* - The path to a Processing.js sketch, either relative or absolute, i.e. `./sketches/mysketch.pde` or `http://mydomain.com/mysketch.pde`.  
*width* - The width of the texture.  
*height* - The height of the texture.  
<br>
## Methods:
<br>

### _update()_
**Purpose**:  
Render the next frame of the Processing.js sketch to the texture.  
**Returns**:  
none  
<br><br>

For additional methods see the parent class [[Texture]].  

