
![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/GPUTexture/Smile.png)

In this experiment, I explored the power of the GPU Texture node in PCG, using it to sample color data from a texture and drive the procedural spawning of various static meshes according to those sampled values.

# PCG Graph Structure
Path: "/Game/GPUTextureBasic/PCG_GPUTexture"

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/GPUTexture/PCGGRaphStructure.png)

To maximize performance and keep the entire process on the GPU, avoiding costly CPU data transfers, the PCG graph for this experiment was structured as follows:

* **Get Landscape Data:** This node serves to query the height information from the landscape

* **Get Texture Data:** This crucial node allows us to sample color values from a specified texture based on UV coordinates. Critically, the "Skip Readback to CPU" parameter was enabled here, ensuring that the texture data remains on the GPU, aligning with our performance goals.

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/GPUTexture/GetTextureDataParameters.png)

* **Static Meshes:** This section of the graph is designed to define the various layers of static meshes we intend to spawn. Each layer can encompass multiple meshes, from which one will be randomly selected during the spawning process, adding natural variation.

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/GPUTexture/GraphParameters_Meshes.png)

The GetMeshStringKey() function is designed to retrieve all meshes within a given layer, then randomly select one and return its key value.

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/GPUTexture/Function_GetMeshStringKey.png)

* **Custom HLSL - Point Generator:** This is the core computational node where all the logic are performed using High-Level Shading Language (HLSL).

* **Static Mesh Spawner:** Finally, this node takes the generated PCG points and instantiates the corresponding static meshes. To maintain GPU-side operations, the "Execute on GPU" parameter is enabled. The path to the desired static mesh for each point is retrieved from the "MeshPath" attribute, which is specified in the "Attribute Name" parameter of this node.

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/GPUTexture/StaticMeshSpawnerParameters.png)