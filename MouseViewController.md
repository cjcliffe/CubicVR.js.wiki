# CubicVR.MouseViewController

The MouseViewController creates a simple orbital view controller for a canvas and a [[Camera]].

## Constructor:

### _MouseViewController( canvas, camera )_

**Parameters**:

* *canvas* - A canvas element.
* *camera* - A [[Camera]].

## Methods:

### _setCamera( camera )_

**Purpose**:

Set the camera to be controlled.

**Parameters**:

* *camera* - A [[Camera]].

**Returns**:

none

---
### _getMousePosition()_

**Purpose**:

Get the mouse's relative position on the canvas.

**Returns**:

Mouse position, `[x, y]`.