# CubicVR.loadCollada

## Usage

### _loadCollada( `url`, `image_prefix` )_

**Parameters**:

* `url` : Location of a Collada model (dae XML, JSON support planned).
* `image_prefix` : Path prefix for images.

**Returns**:

A [[Scene]].

## Example Usage

_From [samples/collada/collada_duck.html](https://github.com/cjcliffe/CubicVR.js/blob/bce944db31b21b10d80f3ec1aeee592134b3e296/samples/collada/collada_duck.html#L24):_

```javascript
// ...

// load the collada file, specify path for images
var colladaScene = CubicVR.loadCollada("Duck/duck_triangulate.dae","Duck/");

// need to know it's name in the default scene
var duckMesh = colladaScene.getSceneObject("LOD3sp").obj;

// SceneObject container for the mesh
var duckObject = new CubicVR.SceneObject(duckMesh);

// Add SceneObject containing the mesh to the scene
scene.bindSceneObject(duckObject);
```