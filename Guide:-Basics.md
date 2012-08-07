#Basic Scene, Primitives and Materials

### Starter Document

To begin here's the result of the [Getting Started](./Guide:-Getting-Started) guide as a starting point:

```html
<!DOCTYPE html>
<html>  
    <head>
        <title>My Project</title>
        <script src="path_to/CubicVR.js" type="text/javascript"></script>
        <script type='text/javascript'>
            function webGLStart(gl,canvas) {
                // perform any initialisation here.

                // Start our main drawing loop, it provides a timer and the gl context as parameters
                CubicVR.MainLoop(function(timer, gl) {
                    // perform any per-frame operations here
                    // perform any drawing operations here
                });
            }
        </script>
    </head>
    <body onload="CubicVR.start('auto',webGLStart);"></body>
</html>
```

Now we add a simple scene with a box at `[x, y, z]` of `[0,0,0]` and a point light at `[1.0, 1.5, -2.0]` with the camera at `[1.0, 1.0, -1.0]` which is looking at `[0.0, 0.0, 0.0]`. 

Note that `x,y,z` coordinates are always an array of 3 floats where `x` is `[0]`, `y` is `[1]` and `z` is `[2]` respectively.  The coordinate system in CubicVR.js is right-handed with positive X facing right, positive Y facing up and positive Z facing out of the screen when viewing X/Y.

To prepare a scene with a simple scene constructor, we add the init code before the MainLoop since it only needs to be set once:

```js

function webGLStart(gl,canvas) {
    // init and setup here
    var scene = new CubicVR.Scene({
        camera: {
            name: "the_camera",
            fov: 60.0,
            position: [1.0, 1.0, -1.0],
            lookat: [0.0, 0.0, 0.0],
            width: canvas.width,
            height: canvas.height,
        }, 
        light: {
            name: "the_light",
            type: "point",
            position: [1.0, 1.5, -2.0]
        },
        sceneObject: {
            name: "the_box",
            position: [0.0, 0.0, 0.0],
            mesh: {
                primitive: {
                    type: "box",
                    size: 1.0
                },
                compile: true
            }
        }
    });

    // Add the default scene camera to the resize list to update on browser resize
    CubicVR.addResizeable(scene.getCamera());


    // Start our main drawing loop, it provides a timer and the gl context as parameters
    CubicVR.MainLoop(function(timer, gl) {
        // perform any per-frame operations here
        // perform any drawing operations here
        scene.render();
    });
}

```
And with just that, we now have a simple grey point-light cube on a black backdrop.  Now we'll break down the scene constructor and see what happened there, and what else can be done.

### Breaking it down (WIP)

```js

    // init and setup here
    var scene = new CubicVR.Scene({
        camera: {
            name: "the_camera",
            fov: 60.0,
            position: [1.0,1.0,-1.0],
            lookat: [0.0,0.0,0.0],
            width: canvas.width,
            height: canvas.height,
        }, 
```
```js
        light: {
            name: "the_light",
            type: "point",
            position: [1.0,1.5,-2.0]
        },
```
```js
        sceneObject: {
            name: "the_box",
            position: [0.0,0.0,0.0],
            mesh: {
                primitive: {
                    type: "box",
                    size: 1.0
                },
                compile: true
            }
        }
    });
```
