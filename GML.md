# CubicVR.GML

Load [Graffiti Markup Language](http://www.graffitimarkuplanguage.com/) data.

## Constructor:

### _GML( srcUrl )_

**Parameters**:

* *srcUrl* - URL of GML data. (**required**)

## Structure:

* GML
    * `name` - Name from GML `name` element.
    * `origin` - `[x, y, z]` origin from GML `origin` element. (default `[0, 0, 0]`)
    * `strokes` - Array of strokes.
    * `bounds` - `[x, y, z]` bounds from GML `screenBounds` element.
   * `upvector` - `[x, y, z]` from GML `up` element.

## Methods:

### _addStroke( points, tstep )_

### _recenter()_

### _generateObject( seg_mod, extrude_depth, pwidth, divsper, do_zmove )_

**Returns**:

A compiled [[Mesh]].