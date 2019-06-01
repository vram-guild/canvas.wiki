# v0.7 Mod Author / Pack Maker Features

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
