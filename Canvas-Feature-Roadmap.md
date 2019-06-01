# **ALL FEATURES AND TIMELINES SUBJECT TO CHANGE**

## v0.7 Mod Author / Pack Maker Features

* Documented GLSL library and API
* Automatic binding of requested vertex attributes and varyings with standard GLSL access methods
* Automatic binding of custom and standard uniforms with standard GLSL access methods
* Rudimentary GLSL preprocessor with #include that accepts resource identifiers
* Shader material loading mechanism - create named shader materials via JSON files, no Java code necessary
* GLSL is mostly generated vs abuse of conditional compilation - easier debugging
* Custom textures with automatic binding of sampler uniforms in shader
* More flexibility in vertex formats (add more colors, uvs, etc.)
* Automatic physical vertex format selection
* Compact encoding of physical vertex formats (omit color if all white, for example) - invisible to shader authors due to standard GLSL access methods
* Automatic padding of physical vertex formats to reduce state changes (addresses #31, FPS improvement) - invisible to shader authors due to standard GLSL access methods
* VAO on systems that support it (FPS improvement)
* Sensible VBO buffering scheme vs current random madness (reduce GPU heap fragmentation, may prevent stuttering)
* Separate performance features that can be decoupled to a separate mod

## v0.8 Better Lighting
* Probable significant change to client chunk lighting - necessary for features below 
* Possible significant changes (improvements) to VoxelShape to allow for correct lighting and light propagation with irregular geometry. Most likely will use a fast Octree-based method from prior work. May be a separate mod.
* Colored static lights - color depth will likely be something less than 24-bit RGB.  Radius will be limited to 15 as with current torches. Will be purely aesthetic - color lights have same effect on mob spawning.
* Improved light smoothing. Exact propagation method TBD - needs to be very fast.
* Dynamic 1st person lighting from held items
* Depth pre-pass in shader - may give some FPS benefit but main use is light culling.
* Per-chunk simplified occlusion mesh for skylight shadows (below)
* Skylight shadows
* Directional diffuse shading for skylight based on vertex normals
* Completion of Item Rendering
* Maybe: Improved ambient occlusion (Likely to slip past v1.0, will be complicated.)
* Maybe: Bloom
* Maybe: Shadows from static block lights
* Unlikely: Bounce lighting
* Unlikely: Correct lighting of entities and particles (too complicated to do all at once)

## v0.9 Game Go Fast
* More aggressive chunk culling algorithm
* LOD chunk geometry for distant chunks - avoid drawing quads that could not possibly be visible within "near future" - will work somewhat similarly to translucent chunks currently do - except sort will be for filtering vs perspective correction. Likely will be disabled in spectator mode.
* Other targeted optimizations based on profiling and field reports
* Unlikely: memory-mapped buffers for off-thread chunk loading on supporting hardware

## v1.0 First Production Release 
* Fast, per-frame dynamic models for animation and other scenarios that currently require a BlockEntityRenderer
* Will otherwise be focused on bug fixes and performance stability

## v2.0
Features not listed above (and some of the features listed above) will likely be deferred to V2, which will probably target MC 1.15. In particular, entity- and particle-related features are unlikely to be pursued before Mojang shows us what is happening with Blaze3D. 

Possible V2.0 features include:
* Decal materials
* Text Rendering (no Block Entity Renderer required)
* Physically-based rendering