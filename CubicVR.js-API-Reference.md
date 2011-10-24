# CubicVR.js API Reference 
 
## CubicVR namespace
 
### Core classes and objects:

* [[GLCore]]
* [[IdentityMatrix]]
* [[MainLoop]]
* [[Timer]]
* [[MouseViewController]]

### Global functions:

* [[start]]
* [[init]]
* [[get]]
* [[getCanvas]]
* [[setFixedSize]]
* [[addResizable]]
* [[setGlobalAmbient]]
* [[setGlobalDepthAlpha]]
* [[setDefaultFilter]]  
* [[setSoftShadows]]
* [[setCanvasSizeFactor]]
* [[setQuality]]
* [[registerEvent]]


### Utility and Math libraries:

* [[vec2]]
* [[vec3]]
* [[mat4]]
* [[util]]
* [[primitives]]  

### Geometry and Scene loaders:

* [[loadCollada]]  
* [[loadMesh]] 

### Direct [[Mesh]] rendering:

* [[renderObject]]

### Mesh and Material classes:

* [[Face]]
* [[Material]]
* [[Mesh]]
* [[PDF]]
* [[Polygon]]
* [[Texture]]
    * [[CanvasTexture]]
    * [[NormalMapGen]]
    * [[PJSTexture]]
    * [[TextTexture]]
    * [[VideoTexture]]
* [[UVMapper]]

### Scene-related classes:

* [[Camera]]
* [[GML]]
* [[Landscape]]
* [[Light]]
* [[Scene]]
* [[SceneObject]]
* [[Octree]]
* [[PostProcessChain]]
* [[PostProcessShader]]
* [[RenderBuffer]]
* [[SkyBox]]

### Physics classes:

* [[CollisionMap]]
* [[ScenePhysics]]
* [[RigidBody]]

### Animation classes:

* [[Envelope]]
* [[Motion]]

### Utility classes:

* [[Event]]
* [[EventHandler]]
* [[Quaternion]]
* [[Shader]]
* [[Timer]]
* [[Transform]]

### Enums:

* [Event](enums#Event)
* [Frustum](enums#Frustum)
* [Octree](enums#Octree)
* [Light](enums#Light)
* [Texture](enums#Texture)
* [UV](enums#UV)
* [Shader](enums#Shader)
* [Motion](enums#Motion)
* [Envelope](enums#Envelope)
* [Post Processing](enums#Post)
