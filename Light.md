# CubicVR.Light

The Light class represents a light for use in a [[Scene]] or as a parameter to [[renderObject]] for direct rendering.  

## Constructor:
<br>
### _Light( light_type, lighting_method )_

**Parameters**:  
*light_type* - The light type (see setType() for options), or an object constructor.  The object constructor parameters are equivalent to the object structure, default: ` enums.light.type.POINT `.  
*lighting_method* - The light method, see setMethod() for options, default: ` enums.light.method.DYNAMIC `  
  
**Object Constructor**:  

* *light_type* init object
  * type - Light type, see setType() for options, default: ` enums.light.type.POINT `
  * method - Light management method, see setMethod() for options, default: ` enums.light.method.DYNAMIC `
  * diffuse - Diffuse Light color, default: ` [1.0,1.0,1.0] `
  * specular - Specular Light color, default: ` [0.1, 0.1, 0.1] `
  * intensity - Light intensity, default: ` 1.0 `
  * position - Light position in the world, default: ` [0.0,0.0,0.0] `
  * direction - Light direction (vector) for directional lights, default: ` [0.0,0.0,0.0] `
  * distance - Maximum light distance for point lights, default: ` 10.0 `

<br>
## Methods:
<br>
### _setType( light_type )_
**Purpose**:  
Set the light type.  
**Parameters**:  
*light_type* - An [[enum]] representing the light type, one of:  

* enums.light.type.POINT - A point light, uses ` Light.distance ` for maximum range.  
* enums.light.type.DIRECTIONAL - A directional light with infinite distance, uses ` Light.direction ` vector for direction.  
* enums.light.type.SPOT - not yet supported
* enums.light.type.AREA - not yet supported
  
**Returns**:  
none  
<br><br>

### _setMethod( method )_
**Purpose**:  
Set the method of the light, either static or dynamic.  Static lights have additional optimization when used in conjunction with an Octree.  
**Parameters**:  
*method* - An [[enum]] representing the light method, one of:  

* enums.light.method.DYNAMIC
* enums.light.method.STATIC
  
**Returns**:  
none  
<br><br>

### _setDiffuse( diffuse )_
**Purpose**:  
Set the diffuse value of the light.  
**Parameters**:  
*diffuse* - An R,G,B diffuse color value, format ` [1.0, 1.0, 1.0] `  
**Returns**:  
none  
<br><br>

### _setSpecular( specular )_
**Purpose**:  
Set the specular value of a light.  
**Parameters**:  
*specular* - An R,G,B color value, format ` [1.0, 1.0, 1.0] `  
**Returns**:  
none  
<br><br>

### _setIntensity( intensity )_
**Purpose**:  
Set the intensity of the light.  
**Parameters**:  
*intensity* - The intensity of a light, default is ` 1.0 `  
**Returns**:  
none  
<br><br>

### _setDistance( distance )_
**Purpose**:  
Set the maximum distance of a point light.  
**Parameters**:  
*distance* - Maximum falloff distance for the light, measured from ` Light.position `  
**Returns**:  
none  
<br><br>


### _setRotation( rotation )_
**Purpose**:  
Set the rotation of a directional light.  
**Parameters**:  
*rotation* - An X,Y,Z rotation value, format ` [0.0, 0.0, 0.0] `  
**Returns**:  
none  
<br><br>


### _setDirection( direction )_
**Purpose**:  
Set the direction of a directional light.  
**Parameters**:  
*direction* - An X,Y,Z vector value, format ` [0.0, 0.0, 0.0] `  
**Returns**:  
none  
<br><br>


