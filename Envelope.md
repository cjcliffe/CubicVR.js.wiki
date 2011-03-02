# CubicVR.Envelope

The Envelope class provides a generic way to create and evaluate simple or complex curves.  It's primary use is in conjunction with a [[Motion]] controller to animate a [[SceneObject]], [[Light]] or [[Camera]] in a [[Scene]] but can be used on it's own.

## Constructor:
<br>
### _Envelope( init )_

**Parameters**:  
*init* - This can be undefined or an object constructor.  

**Object Constructor**:  

* init object
  * in_behavior - Input behavior (before envelope start) from [[enums]] for this curve, default: ` enums.envelope.behavior.CONSTANT `.
  * out_behavior - Output behavior (after envelope end) from [[enums]] for this curve, default: ` enums.envelope.behavior.CONSTANT `.
    * ` enums.envelope.behavior.RESET ` - reset to 0
    * ` enums.envelope.behavior.CONSTANT ` - maintain values
    * ` enums.envelope.behavior.REPEAT ` - repeat
    * ` enums.envelope.behavior.OSCILLATE ` - oscillate or "ping-pong"
    * ` enums.envelope.behavior.OFFSET ` - offset repeat (accumulate loop offsets)
    * ` enums.envelope.behavior.LINEAR ` - continue indefinitely at the incoming/outing tangents
  
<br>
## Methods:
<br>
### _addKey( time, value, key_init )_ or _addKey( key_init )_
**Purpose**:  
Add a new key frame to the Envelope.  
**Parameters**:  
*time* - Time of keyframe to insert.  
*value* - Value of key.  

* *key_init* (optional) - An object constructor representing the new key structure/options.  
  * time: Time of keyframe to insert.
  * value: Value of key.
  * shape: one of the following [[enums]], default ` enums.envelope.shape.TCB `:
    * ` enums.envelope.shape.TCB ` - Tension / Continuity / Bias
    * ` enums.envelope.shape.HERM ` - Hermite
    * ` enums.envelope.shape.BEZ2 ` - 2D Bezier
    * ` enums.envelope.shape.LINE ` - Linear
    * ` enums.envelope.shape.STEP ` - Step (constant)
    * ` enums.envelope.shape.BEZI ` - 1D Bezier
  * tension: If using TCB shape, tension value.
  * continuity: If using TCB shape, continuity value.
  * bias: If using TCB shape, bias value.
  * param: Parameters for HERM and BEZ2.  X/Y tangent pairs in relative offsets, format: ` [inTime, inValue, outTime, outValue] `.
  
  
**Returns**:  
The inserted key, structure matches *key_init* for setting properties.  
<br><br>

### _evaluate( time )_
**Purpose**:  
Evaluate the envelope, interpolate and return the value at the given time index.  
**Parameters**:  
*time* - Time (or X value) to evaluate.  
**Returns**:  
value of envelope at given *time*  
<br><br>

### _empty()_
**Purpose**:  
Checks if the Envelope has any keys.  
**Returns**:  
true if the Envelope has no keys, false otherwise.  
<br><br>

