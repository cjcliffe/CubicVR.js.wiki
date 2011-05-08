# CubicVR.Octree

Creates an [Octree](http://en.wikipedia.org/wiki/Octree).

## Constructor:

### _Octree( size, max_depth, root, position, child_index )_

**Parameters**:

* *size* - Edge length of initial bounding box.
* *max_depth* - Maximum depth of the octree.
* *root* - An [[OctreeNode]] to be the root node (optional).
* *position* - (default: `[0,0,0]`)
* *child_index*

## Methods:

### _destroy()_

**Purpose**:

Empties an octree of all child nodes and references.

**Returns**:

none

---
### _remove ( node )_

**Purpose**:

Removes *node* from an octree.

**Parameters**:

* *node* - Node to remove.

**Returns**:

none

---
### _contains_point( point )_

**Purpose**:

Test if *point* lies within bounding box.

**Parameters**:

* *point* - `[x,y,z]`

**Returns**:

`true` or `false`

---
### _toString()_

*Purpose*:

Get useful debugging info about an octree.

*Returns*:

String info.

## Example usage:

*From [tests/octree/octree.html](https://github.com/cjcliffe/CubicVR.js/blob/749a94200f6a0607a8df3d1b2f3fb45ced2a8edd/tests/octree/octree.html#L65):*

```javascript
var octree, scene;

// ...

octree = new CubicVR.Octree(400, 6);
scene = new CubicVR.Scene(canvas.width, canvas.height, 40, 0.1, 200, octree);
```

## See also:

* [[Scene]]
* [[Light]]