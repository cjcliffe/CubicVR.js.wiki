# CubicVR.Event

The Event class is used to represent a universal triggerable event with a functional action.  The event class is often instantiated transparently by passing an event object initializer to a class that supports the addEvent routine.

## Constructor:

### _Event( obj_init )_

**Parameters**:

**Object Constructor**: 

* *id* - The event ID that will be triggered, it can be a custom event identifer or one of the CubicVR.enums.event built-in events. 
* *name* - A Name supplied to the event, used for reference and debugging only. 
* *interval* - The event interval in seconds, i.e. ` 1/10 ` for 10 calls per second.  Interval 0 runs every frame, default: ` 0 ` 
* *weight* - (not yet implemented) A numeric value representing weight for the event to ensure some actions are called before others.
* *enabled* - Whether this event is enabled.  A disabled event will bypass and drop any trigger calls.  default: ` true ` 
* *properties* - A user-defined set of parameters that can be obtained via ` event.getProperties() ` or individually via ` event.getProperty(name) ` and `  event.setProperty(name,value) ` 
* *buffered* - By default every ` Event ` is unbuffered, meaning a call to ` event.getEventProperties() ` will return a single result set.  If multiple events are triggered the ` action ` wil be called once for each.  When buffering is enabled ` event.getEventProperties() ` will return an array with all results since the last `  interval ` 
* *action* - A function in the format ` function(event, event_handler) ` where event is your ` Event ` object, and event_handler is the calling [[EventHandler]].  This will be called when the event is triggered. 

## Built-in Events:

Several classes in CubicVR already support events and have available triggers.  Binding these triggers to a SceneObject will automatically initiate the event handling system.  The following represent the options for the ` id ` event object constructor parameter. 

* **Scene**
  * ` enums.event.TICK ` - Called once per interval. 
  * ` enums.event.MOVE ` - Called when the SceneObject ` position ` changes. 

* **ScenePhysics**
  * ` enums.event.COLLIDE ` - Called when a [[RigidBody]] makes contact with a predefined list of [[RigidBody]] objects. 
  * ` enums.event.CONTACT ` - Called when a [[RigidBody]] makes contact with any other [[RigidBody]], includes a [[ContactMap]] for evaluating every contact. 
  * ` enums.event.CONTACT_GHOST ` - Called when a [[RigidBody]] makes contact or overlaps a ghost type [[RigidBody]], efficent for simple triggering. 
 
Warning that COLLIDE event may cause performance degredation if over-used. 
 

## Methods:

### _setId(id)_

**Purpose**:

Set the Event ID.

**Parameters**:

* *id* - A user-defined string, number or built-in enum of ` CubicVR.enums.event.* `

**Returns**:

none.

---
### _getId()_

**Purpose**:

Get the Event ID.

**Returns**:

The numeric or string event identifier.

---
### _setName(name)_

**Purpose**:

Set the name of the event, this is a user-defined property only.

**Parameters**:

* *name* - A name for the event.

**Returns**:

none.

---
### _getName()_

**Purpose**:

Get the user-defined name for the event.

**Returns**:

none.

---
### _enable()_

**Purpose**:

Enable the event and allow triggers to call it.

**Returns**:

none.

---
### _disable()_

**Purpose**:

Disable the event and bypass and discard any trigger calls.

**Returns**:

none.

---
### _isEnabled()_

**Purpose**:

Check the 'enabled' status of the event.

**Returns**:

true if enabled, false if not.

---
### _isBuffered()_

**Purpose**:

Check if the event is currently buffered.

**Returns**:

true if buffered, false if not.

---
### _setBuffered(bval)_

**Purpose**:

Set the buffering state for the event.  When buffered, multiple event triggers since the last interval will be packed into a single array returned by event.getEventProperties().  If buffering is disabled it will call your action for each event trigger since the last interval and contain a single record in event.getEventProperties();

**Parameters**:

* *bval* - ` true ` to enable buffering, ` false ` to disable.

**Returns**:

none.

---
### _setInterval(timeSeconds)_

**Purpose**:

Set the current timing interval, the interval is the rate at which the event is allowed to be called.

**Parameters**:

* *timeSeconds* - Minimum time in seconds between event calls.

**Returns**:

none.

---
### _getInterval()_

**Purpose**:

Get the currently defined timing interval.

**Returns**:

Current timing interval in seconds.

---
### _getRestInterval()_

**Purpose**:

Get the current 'rest' interval.  The rest interval is the time remaining between now and the next allowable trigger event action interval.

**Returns**:

none.

---
### _setRestInterval(time)_

**Purpose**:

Manually set the rest interval for the next frame

**Parameters**:

* *time* - Amount of time in seconds until the event is allowed to be called again.

**Returns**:

none.

---
### _rest(time)_

**Purpose**:

Alias for ` setRestInterval(time) `

**Parameters**:

* *time* - Amount of time in seconds until the event is allowed to be called again.

**Returns**:

none.

---

### _awake()_

**Purpose**:

Alias for ` setRestInterval(0) `, allow immediate execution on the next trigger.

**Returns**:

none.

---
### _setAction(action)_

**Purpose**:

Manually set the action callback function

**Parameters**:

* *action* - A new function in the format ` function(event, event_handler) ` to use for event triggering.

**Returns**:

none.

---
### _getProperty(propName)_

**Purpose**:

Return a user-defined property belonging to this event.

**Parameters**:

* *propName* - The name of the property to retrieve

**Returns**:

The value of the property.

---
### _setProperty(propName,value)_

**Purpose**:

Set the value of a user-defined event property.

**Parameters**:

* *propName* - The name of the property to set.
* *value* - The value to set the property to.

**Returns**:

none.

---
### _getProperties()_

**Purpose**:

Return the object containing the user-defined properties.

**Returns**:

An object containing all user-defined properties for the event.

---
### _setProperties(props)_

**Purpose**:

Set the useer-defined property object.

**Parameters**:

* *props* - An object containing user-defined properties.

**Returns**:

none.

---
### _getEventProperty(propName)_

**Purpose**:

Retrieve the event property (or if buffered, an array of event properties) object for a triggered event.  Each built-in event will contain it's own set of parameters, refer to the built-in events for details.

**Parameters**:

* *propName* - Name of property to get.

**Returns**:

Value of the event property.

---
### _setEventProperty(propName,value)_

**Purpose**:

Used internally or when managing custom event handlers, this is used to set the outgoing trigger event properties.

**Parameters**:

* *propName* - Name of property to set.
* *value* - Value to set.

**Returns**:

none.

---
### _getEventProperties()_

**Purpose**:

Get the event properties object. 

**Returns**:

Object containing all event properties or if buffered, an array of event properties.

---
### _setEventProperties(props)_

**Purpose**:

Used internally or when managing custom event handlers, this is used to set the outgoing trigger event properties object.

**Parameters**:

* *props* - An object containing the event properties.

**Returns**:

none.

---
### _getTimeSleeping()_

**Purpose**:

Get the amount of time the event has been inactive.

**Returns**:

The amount of time in seconds the event has been resting, including time between interval events.

---
### _getTimeActive()_

**Purpose**:

Get the amount of time the event has been active.

**Returns**:

The amount of time in seconds the event has been active.

---
### _getTimeUpdated()_

**Purpose**:

Get the last time in seconds that this event was updated.

**Returns**:

Return the absolute time in seconds that this event was last updated (not called).

---
### _getLastUpdateSeconds()_

**Purpose**:

Get the amount of time that occured between the start of the last interval and the immediate time.

**Returns**:

Return the amount of time in seconds since the event was last updated.

---

### _getUpdateCount()_

**Purpose**:

Get the amount of times this event has been updated

**Returns**:

An integer of the number of calls to update() that have occured since the last enable().

---
### _breakChain()_

**Purpose**:

During an event trigger call, this allows you to break any chained (buffered and waiting to call) events, preventing any further calls to that event for the current interval.

**Returns**:

none.

