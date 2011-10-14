# CubicVR.Motion

The Motion class represents a group of [[Envelope]] objects that are used for ID-based motion control of objects.  It's primary use is as the ` .motion ` property of a [[SceneObject]], [[Light]] or [[Camera]] in a [[Scene]] to provide animation but can be applied to nearly anything.

## Constructor:

### _Motion( env_init, key_init )_

**Parameters**:

* *env_init* - A default behavior constructor object for any [[Envelope]] channels created. (optional)
* *key_init* - An object constructor representing the default [[Envelope]] key structure/options. Used when not provided otherwise. (optional)

**Object Constructor(s)**:

* *env_init*
  * `in_behavior` - Input behavior (before envelope start) from [[enums]] for this curve, default: ` "constant" `.
  * `out_behavior` - Output behavior (after envelope end) from [[enums]] for this curve, default: ` "constant" `.
* *key_init*
  * `shape`: One of [`enums.envelope.shape`](enums), default ` "tcb" `.
  * `tension`: If using `"tcb"`, tension value.
  * `continuity`: If using `"tcb"`, continuity value.
  * `bias`: If using `"tcb"`, bias value.
  * `param`: Parameters, if using `"herm"` or `"bez2"`.  X/Y tangent pairs in relative offsets, format: ` [inTime, inValue, outTime, outValue] `.

## Standard Motions:

Several classes in CubicVR already support having an ` obj.motion ` property representing a Motion object that can be applied at the [[Scene]] level using the ` scene.evaluate(index) ` method.  Here are the standard control pairs that are supported (via CubicVR.[[enums]]):

* **Position**
  * *Controller ID*
     * `"pos"`, `"position"` or ` enums.motion.POS `
  * *Motion Channels*
     * `"x"` or ` enums.motion.X `
     * `"y"` or ` enums.motion.Y `
     * `"z"` or ` enums.motion.Z `
  * *Support*:
     * [[SceneObject]]
     * [[Camera]]
     * [[Light]]

* **Rotation**
  * *Controller ID*
     * `"rot"`, `"rotation"` or ` enums.motion.ROT `
  * *Motion Channels*
     * `"x"` or ` enums.motion.X `
     * `"y"` or ` enums.motion.Y `
     * `"z"` or ` enums.motion.Z `
  * *Support*:
     * [[SceneObject]]
     * Un-targeted [[Camera]]
     * Un-targeted [[Light]]

* **Scale**
  * *Controller ID*
     * `"scl"`, `"scale"` or ` enums.motion.SCL `
  * *Motion Channels*
     * `"x"` or ` enums.motion.X `
     * `"y"` or ` enums.motion.Y `
     * `"z"` or ` enums.motion.Z `
  * *Support*:
     * [[SceneObject]]

* **Camera**
  * *Controller IDs*
     * `"fov"` or ` enums.motion.FOV ` - Field of View
     * `"lens"` or ` enums.motion.LENS ` - Lens Focal Length
     * `"nearclip"` or ` enums.motion.NEARCLIP ` - Near Clip plane
     * `"farclip"` or ` enums.motion.FARCLIP ` - Far Clip plane
  * *Motion Channels*
     * `"v"` or ` enums.motion.V ` - Value for controller
  * *Support*:
     * [[Camera]]

* **Light**
  * *Controller IDs*
     * `"intensity"` or ` enums.motion.INTENSITY ` - Light Intensity
  * *Motion Channels*
     * `"v"` or ` enums.motion.V ` - Value for controller
  * *Support*: 
     * [[Light]]

## Methods:

### _setKey( controllerId, motionId, time, value, key_init )_ or _setKey( controllerId, motionId, key_init )_

**Purpose**:

Add a new key frame to the Motion at the given envelope controller/motion id.

**Parameters**:

* *controllerId* - One of the standard motion pairs (described above) or your own controllerId, any positive integer value is allowed
* *motionId* - One of the standard motion pairs (described above) or your own motionId, any positive integer value is allowed
* *time* - Time of keyframe to insert.
* *value* - Value of key.
* *key_init* (optional) - An object constructor representing the new key structure/options.  Same as constructor plus time and value.
  * `time`: Time of keyframe to insert.
  * `value`: Value of key.
  * `shape`: One of [`enums.envelope.shape`](enums), default ` "tcb" `.
  * `tension`: If using `"tcb"`, tension value.
  * `continuity`: If using `"tcb"`, continuity value.
  * `bias`: If using `"tcb"`, bias value.
  * `param`: Parameters, if using `"herm"` or `"bez2"`.  X/Y tangent pairs in relative offsets, format: ` [inTime, inValue, outTime, outValue] `.

**Returns**:

The inserted [[Envelope]] key, structure matches *key_init* for setting properties.

---
### _setArray( controllerId, time, value, key_init )_

**Purpose**:

Add an array of new motion keys to the Motion at the given envelope controller id.  Provides a simple way to avoid having to call setKey for individual motion channels since they are designed to align with their data types, i.e. ` [0: X, 1: Y, 2: Z] `

**Parameters**:

* *controllerId* - One of the standard motion pairs (described above) or your own controllerId, any positive integer value is allowed
* *time* - Time of keyframe to insert.
* *value* - An array of values in the format: ` [#motionId: value, #motionId: value, ... ] `.
* *key_init* (optional) - see *setKey* for reference.

**Returns**:

An array of the inserted [[Envelope]] keys, structure matches *key_init* for setting properties (see *setKey*).

---
### _envelope( controllerId, motionId )_

**Purpose**:

Fetch (or create and fetch) the envelope given by controllerId and motionId channels.

**Parameters**:

* *controllerId* - One of the standard motion pairs (described above) or your own controllerId, any positive integer value is allowed
* *motionId* - One of the standard motion pairs (described above) or your own motionId, any positive integer value is allowed

**Returns**:

A pre-existing [[Envelope]] with the given id's or a new [[Envelope]] initialized to *env_init* provided during construction.

---
### _apply( time, target )_

**Purpose**:

Evaluate all envelopes, interpolate and apply the values at the given time index to the object *target* via a function callback.

**Parameters**:

* *time* - Time (or X value) to evaluate.
* *target* - An object with a function in the format: `obj.control( controllerId, motionId, value )` relevant values in all envelopes will be called independently.

**Returns**:

none

---
### _evaluate( time )_

**Purpose**:

Evaluate all envelopes, interpolate and return the values at the given time index.

**Parameters**:

* *time* - Time (or X value) to evaluate.

**Returns**:

Values of all envelope at given *time*, indexed array format: ` [ #controllerId#: [ #motionId#: value, #motionId#: value, ... ], #controllerId#: [ ... ], ... ] `.

---
### _setBehavior( controllerId, motionId, in_behavior, out_behavior )_

**Purpose**:

Set the incoming/outgoing (pre/post) behavior of individual envelopes.

**Parameters**:

* *controllerId* - One of the standard motion pairs (described above) or your own controllerId, any positive integer value is allowed
* *motionId* - One of the standard motion pairs (described above) or your own motionId, any positive integer value is allowed
* *in_behavior* - Input behavior (before envelope start) from [[enums]].  See Motion constructor for options.
* *out_behavior* - Output behavior (after envelope end) from [[enums]].  See Motion constructor for options.

**Returns**:

none

---
### _setBehaviorArray( controllerId, in_behavior, out_behavior )_

**Purpose**:

Set the incoming/outgoing (pre/post) behavior for an array of motion envelopes.

**Parameters**:

* *controllerId* - One of the standard motion pairs (described above) or your own controllerId, any positive integer value is allowed.
* *in_behavior* - Input behavior array keyed by motionId format: ` [ #motionId#: behavior_in,  #motionId#: behavior_in,  .. ] `.  See Motion constructor for options.
* *out_behavior* - Output behavior array keyed by motionId format: ` [ #motionId#: behavior_out,  #motionId#: behavior_out,  .. ] `.  See Motion constructor for options.

**Returns**:

none