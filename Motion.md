# CubicVR.Motion

The Motion class represents a group of [[Envelope]] objects that are used for ID-based motion control of objects.  It's primary use is as the ` .motion ` property of a [[SceneObject]], [[Light]] or [[Camera]] in a [[Scene]] to provide animation but can be applied to nearly anything.

## Constructor:
<br>
### _Motion( env_init, key_init )_

**Parameters**:  
*env_init*(optional) - A default behavior constructor object for any [[Envelope]] channels created.  
*key_init* (optional) - An object constructor representing the default [[Envelope]] key structure/options. Used when not provided otherwise.
<br>
**Object Constructor(s)**:  

* *env_init*
  * in_behavior - Input behavior (before envelope start) from [[enums]] for this curve, default: ` enums.envelope.behavior.CONSTANT `.
  * out_behavior - Output behavior (after envelope end) from [[enums]] for this curve, default: ` enums.envelope.behavior.CONSTANT `.
    * ` enums.envelope.behavior.RESET ` - reset to 0
    * ` enums.envelope.behavior.CONSTANT ` - maintain values
    * ` enums.envelope.behavior.REPEAT ` - repeat
    * ` enums.envelope.behavior.OSCILLATE ` - oscillate or "ping-pong"
    * ` enums.envelope.behavior.OFFSET ` - offset repeat (accumulate loop offsets)
    * ` enums.envelope.behavior.LINEAR ` - continue indefinitely at the incoming/outing tangents
  
* *key_init*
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
  
<br>
## Standard Motions:
Several classes in CubicVR already support having an ` obj.motion ` property representing a Motion object that can be applied at the [[Scene]] level using the ` scene.evaluate(index) ` method.  Here are the standard control pairs that are supported (via CubicVR.[[enums]]):
<br/>
* **Position**
  * *Controller ID*
    * ` enums.motion.POS `  
  * *Motion Channels*
    * ` enums.motion.X `
    * ` enums.motion.Y `
    * ` enums.motion.Z `
  * *Support*: 
    * [[SceneObject]], [[Camera]], [[Light]]

* **Rotation**
  * *Controller ID*
    * ` enums.motion.ROT `  
  * *Motion Channels*
    * ` enums.motion.X `
    * ` enums.motion.Y `
    * ` enums.motion.Z `
  * *Support*: 
    * [[SceneObject]], Un-targeted [[Camera]] and [[Light]]

* **Scale**
  * *Controller ID*
    * ` enums.motion.SCL `  
  * *Motion Channels*
    * ` enums.motion.X `
    * ` enums.motion.Y `
    * ` enums.motion.Z `
  * *Support*: 
    * [[SceneObject]]

* **Camera**
  * *Controller IDs*
    * ` enums.motion.FOV ` - Field of View
    * ` enums.motion.LENS ` - Lens Focal Length
    * ` enums.motion.NEARCLIP ` - Near Clip plane
    * ` enums.motion.FARCLIP ` - Far Clip plane
  * *Motion Channels*
    * ` enums.motion.V ` - Value for controller
  * *Support*: 
    * [[Camera]]

* **Light**
  * *Controller IDs*
    * ` enums.motion.INTENSITY ` - Light Intensity
  * *Motion Channels*
    * ` enums.motion.V ` - Value for controller
  * *Support*: 
    * [[Light]]


<br>
## Methods:
<br>
### _setKey( controllerId, motionId, time, value, key_init )_ or _setKey( controllerId, motionId, key_init )_
**Purpose**:  
Add a new key frame to the Motion at the given envelope controller/motion id.  
**Parameters**:  
*controllerId* - One of the standard motion pairs (described above) or your own controllerId, any positive integer value is allowed    
*motionId* - One of the standard motion pairs (described above) or your own motionId, any positive integer value is allowed  
*time* - Time of keyframe to insert.  
*value* - Value of key.  

* *key_init* (optional) - An object constructor representing the new key structure/options.  Same as constructor plus time and value.  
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
The inserted [[Envelope]] key, structure matches *key_init* for setting properties.  
<br><br>

## _setArray( controllerId, time, value, key_init )_  
**Purpose**:  
Add an array of new motion keys to the Motion at the given envelope controller id.  Provides a simple way to avoid having to call setKey for individual motion channels since they are designed to align with their data types, i.e. ` [0: X, 1: Y, 2: Z] `  
**Parameters**:  
*controllerId* - One of the standard motion pairs (described above) or your own controllerId, any positive integer value is allowed    
*time* - Time of keyframe to insert.  
*value* - An array of values in the format: ` [#motionId: value, #motionId: value, ... ] `.  
*key_init* (optional) - see *setKey* for reference.  
  
**Returns**:  
An array of the inserted [[Envelope]] keys, structure matches *key_init* for setting properties (see *setKey*).  
<br><br>

### _envelope( controllerId, motionId )_
**Purpose**:  
Fetch (or create and fetch) the envelope given by controllerId and motionId channels.  
**Parameters**:  
*controllerId* - One of the standard motion pairs (described above) or your own controllerId, any positive integer value is allowed    
*motionId* - One of the standard motion pairs (described above) or your own motionId, any positive integer value is allowed  
**Returns**:  
A pre-existing [[Envelope]] with the given id's or a new [[Envelope]] initialized to *env_init* provided during construction.  
<br><br>


### _apply( time, target )_
**Purpose**:  
Evaluate all envelopes, interpolate and apply the values at the given time index to the object *target* via a function callback.  
**Parameters**:  
*time* - Time (or X value) to evaluate.  
*target* - An object with a function in the format: ` obj.control( controllerId, motionId, value ) ` relevant values in all envelopes will be called independently.  
**Returns**:  
none
<br><br>

### _evaluate( time )_
**Purpose**:  
Evaluate all envelopes, interpolate and return the values at the given time index.  
**Parameters**:  
*time* - Time (or X value) to evaluate.  
**Returns**:  
values of all envelope at given *time*, indexed array format: ` [ #controllerId#: [ #motionId#: value, #motionId#: value, ... ], #controllerId#: [ ... ], ... ] `  
<br><br>


### _setBehavior( controllerId, motionId, in_behavior, out_behavior )_  
**Purpose**:  
Set the incoming/outgoing (pre/post) behavior of individual envelopes.  
**Parameters**:  
*controllerId* - One of the standard motion pairs (described above) or your own controllerId, any positive integer value is allowed    
*motionId* - One of the standard motion pairs (described above) or your own motionId, any positive integer value is allowed  
*in_behavior* - Input behavior (before envelope start) from [[enums]].  See Motion constructor for options.  
*out_behavior* - Output behavior (after envelope end) from [[enums]].  See Motion constructor for options.  

**Returns**:  
none.  
<br><br>


### _setBehaviorArray( controllerId, in_behavior, out_behavior )_  
**Purpose**:  
Set the incoming/outgoing (pre/post) behavior for an array of motion envelopes.  
**Parameters**:  
*controllerId* - One of the standard motion pairs (described above) or your own controllerId, any positive integer value is allowed    
*in_behavior* - Input behavior array keyed by motionId format: ` [ #motionId#: behavior_in,  #motionId#: behavior_in,  .. ] `.  See Motion constructor for options.  
*out_behavior* - Output behavior array keyed by motionId format: ` [ #motionId#: behavior_out,  #motionId#: behavior_out,  .. ] `.  See Motion constructor for options.  

**Returns**:  
none.  
<br><br>

