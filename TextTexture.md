# CubicVR.TextTexture

## Constructor:

### _TextTexture( text, options )_

**Parameters**:

* *text* - A text string, or an array of lines of text.
* *options* - Options object.

**Options object**:

* *options*
   * `color` - Color, HTML format. (default: `#fff`)
   * `bgcolor` - Background color, HTML format. (optional)
   * `font` Font. (default: `18pt Arial`)
   * `align` 
   * `x`
   * `y`
   * `width`
   * `height`

## Methods:

### _update()_

---
### _clear()_

## Example usage:

*From [tests/text/text.html](https://github.com/cjcliffe/CubicVR.js/blob/904fbdffc22a8e99b974f2dea365ca573d931068/tests/text/text.html#L26)*:

```javascript
var textTexture = new CubicVR.TextTexture(['CubicVR.js', 'Rocks!'], {
   align: 'center',
   font: '18pt Arial'
});

var planeMaterial = new CubicVR.Material({
   color: [0, 0, 1],
   textures: {
      color: textTexture
   }
});

var planeMesh = CubicVR.primitives.plane({
   size: 1.0,
   material: planeMaterial,
   uvmapper: {
      projectionMode: CubicVR.enums.uv.projection.PLANAR,
      projectionAxis: CubicVR.enums.uv.axis.Z,
      scale: [1, 1, 1]
   }
});

planeMesh.triangulateQuads().compile().clean();

var sceneObject = new CubicVR.SceneObject(planeMesh);

scene.bindSceneObject(sceneObject);
```