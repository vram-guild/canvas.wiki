## Ingredients

A shader on a block or item requires three things:

1. Vertex and/or fragment source files containing GLSL code for your shader. The code must follow the conventions and API defined by Canvas.

2. At least one RenderMaterial that contains the shaders.

3. Quads on block or item models that reference the RenderMaterial containing the shaders.

When all of these ingredients are present, Canvas will automatically compile the shader, feed it all necessary vertex data and uniforms, and activate it for any visible quads associated with the material.

## Shader Sources

Shaders sources are declared to Canvas via namespaced identifiers. The path is relative to the assets/<namespace> folder and contains the full file path and extension. The extension is necessary because they tend to vary between `.glsl`, `.frag` and `.vert` depending on the intended usage.  Material shaders are expected to reside in `assets/<namespace>/shaders/material` but this is not a hard restriction.

The way that Canvas receives the shader names depends on how the material is defined...

## Defining Materials
There are two ways to define RenderMaterials with shaders:

1) Use Java code and the extended version of [MaterialFinder](https://github.com/grondag/frex/blob/master/src/main/java/grondag/frex/api/material/MaterialFinder.java) with [ShaderBuilder](https://github.com/grondag/frex/blob/master/src/main/java/grondag/frex/api/material/ShaderBuilder.java) to create a [`RenderMaterial`](https://github.com/FabricMC/fabric/blob/1.16/fabric-renderer-api-v1/src/main/java/net/fabricmc/fabric/api/renderer/v1/material/RenderMaterial.java) compatible with the Fabric Renderer API.

2) Use the FREX JSON material loader as demonstrated in [the tutorial](https://github.com/grondag/canvas/wiki/Quick-Start-Tutorial).  Documentation is currently scarce, but there are examples of usage [in the Canvas asset tree](https://github.com/grondag/canvas/tree/one/src/main/resources/assets/canvas/materials). 

## Registered Materials 
Note that materials can be registered and retrieved using namedspaced identifiers. This feature is [part of the core Rendering API](https://github.com/FabricMC/fabric/blob/1.16/fabric-renderer-api-v1/src/main/java/net/fabricmc/fabric/api/renderer/v1/Renderer.java) and is a useful way to share materials created by Java code with other mod authors or pack makers.

## Applying Materials to Models
There are several ways to apply a material to a block or item model.

1) Implement [`FabricBakedModel`](https://github.com/FabricMC/fabric/blob/1.16/fabric-renderer-api-v1/src/main/java/net/fabricmc/fabric/api/renderer/v1/model/FabricBakedModel.java) and directly associate the materials as the quads are built using [`MeshBuilder`](https://github.com/FabricMC/fabric/blob/1.16/fabric-renderer-api-v1/src/main/java/net/fabricmc/fabric/api/renderer/v1/mesh/MeshBuilder.java) or [`QuadEmitter`](https://github.com/FabricMC/fabric/blob/1.16/fabric-renderer-api-v1/src/main/java/net/fabricmc/fabric/api/renderer/v1/mesh/QuadEmitter.java).  This method requires Java code.

2) Transform an existing model using a [`QuadTransform`](https://github.com/FabricMC/fabric/blob/b93343929290e74133568dc51f2fe4eeb1ff1938/fabric-renderer-api-v1/src/main/java/net/fabricmc/fabric/api/renderer/v1/render/RenderContext.java#L85).  However, this typically requires a `FabricBakedModel` that encapsulates the transformed model. This method also requires Java code.

3) Use [FREX](https://github.com/grondag/frex) material maps as described in the tutorial. These maps are quite flexible and good for handling vanilla models. They can handle per-sprite associations but cannot change the model otherwise. See the Canvas asset tree for [examples](https://github.com/grondag/canvas/tree/one/src/main/resources/assets/minecraft/materialmaps/block).

4) Use [JMX](https://github.com/grondag/json-model-extensions) to [create JSON models](https://github.com/grondag/json-model-extensions/wiki) that reference registered materials.

5) Use [Exotic Matter](https://github.com/grondag/exotic-matter-2) to reference registered materials. (Generally XM models are created with Java code so this is only attractive if you are already planning to use XM.)     