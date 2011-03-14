# CubicVR.Transform

The Transform class is used in conjunction with renderObject and other [[mat4]].* utility functions.  It provides a implementation similar to the OpenGL fixed-functionality stack controller with additional cache optimizations and ability to clear the stack.  

## Constructor:

<br>

### _Transform( init_mat )_
**Parameters**:  
*init_mat* (optional) - An initial matrix for the transform, if not provided the identity matrix will be used.  

<br>

## Methods:

<br>

### _setIdentity()_
**Purpose**:  
Sets the current matrix in the stack to the identity matrix.  
**Returns**:  
transform instance for chaining.  
<br><br>

### _getIdentity()_
**Purpose**:  
Get an identity matrix.  
**Returns**:  
4x4 identity matrix in an array of 16 floats.  

<br><br>
### _getResult()_  
**Purpose**:  
Get the matrix for the current transformation.  
**Parameters**:  
*material* - A [[Material]] object to be applied to subsquent faces.  
**Returns**:  
4x4 matrix in an array of 16 floats.  

<br><br>
### _pushMatrix( mat )_  
**Purpose**:  
Push the stack controller one level, similar to glPushMatrix().  
**Parameters**:  
*mat* (optional) - a 4x4 matrix of 16 floats to push to the stack at this level, identity matrix is assumed if not supplied.  
**Returns**:  
transform instance for chaining.  

<br><br>
### _popMatrix()_  
**Purpose**:  
Pop a matrix off the stack controller one level, similar to glPopMatrix().  
**Returns**:  
transform instance for chaining.  

<br><br>
### _clearStack()_  
**Purpose**:  
Clear the entire stack regardless of depth.  
**Returns**:  
transform instance for chaining.  


<br><br>
### _translate( trans_vec )_  or  _translate( trans_x, trans_y, trans_z )_  
**Purpose**:  
Apply a translation to the transform.
**Parameters**:  
*trans_vec* - an vector format ` [ x, y, z ] ` to translate by.   
*trans_x* - x value to translate.  
*trans_y* - y value to translate.  
*trans_z* - z value to translate.  
**Returns**:  
transform instance for chaining.  


<br><br>
### _scale( scale_vec )_  or  _scale( scale_x, scale_y, scale_z )_  
**Purpose**:  
Apply a scale to the transform.  
**Parameters**:  
*scale_vec* - an array format ` [ x, y, z ] ` to scale each component by.   
*scale_x* - x value to scale.  
*scale_y* - y value to scale.  
*scale_z* - z value to scale.  
**Returns**:  
transform instance for chaining.  


<br><br>
### _rotate( rot_vec )_  or  _rotate( ang, x, y, z )_  
**Purpose**:  
Apply a rotation to the transform, follows the OpenGL fixed functionality syntax of ` glRotatef(angle, x, y, z); ` or by passing an array performs a standard X,Y,Z rotation of each component.  
**Parameters**:  
*rot_vec* - an array format ` [ ang_x, ang_y, ang_z ] ` to rotate each component by.   
*rot_x* - amount to apply to the x-axis.  i.e. ` trans.rotate(45, 1, 0, 0); `  
*rot_y* - amount to apply to the y-axis.  i.e. ` trans.rotate(45, 0, 1, 0); `    
*rot_z* - amount to apply to the z-axis.  i.e. ` trans.rotate(45, 0, 0, 1); `    
**Returns**:  
transform instance for chaining.  


