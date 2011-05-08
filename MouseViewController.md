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

Mouse position, `[offsetLeft, offsetTop]`.

## Example usage:

*From [samples/cube_viewcontrol.html](https://github.com/cjcliffe/CubicVR.js/blob/3666b701d9d6c891a6533b9cd9b8ea66103542e3/samples/basic/cube_viewcontrol.html#L62)*:

```javascript
// ...

// New scene with our canvas dimensions and default camera with FOV 80
var scene = new CubicVR.Scene(canvas.width, canvas.height, 80);

// set initial camera position and target
scene.camera.position = [1, 1, 1];
scene.camera.target = [0, 0, 0];

// Start our main drawing loop, it provides a timer and the gl context as parameters
CubicVR.MainLoop(function(timer, gl) {
   scene.render();
});

// initialize a mouse view controller
var mvc = new CubicVR.MouseViewController(canvas, scene.camera);
```