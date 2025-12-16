Two GPU-driven PCG approaches for generating mandala patterns.

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/Mandala_Doc.png)

Path: /Game/PCG_Mandala/L_PCGMandala.L_PCGMandala

## PCG Graphs Structure
### Parent Graph
Path: /Game/PCG_Mandala/PCG/PCG_Mandala_Parent.PCG_Mandala_Parent

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/Mandala_Parent_Graph.png)

This graph acts as the main entry point and contains a loop subgraph that iterates over all mandala layers defined by the user and switches between two different pattern generation approaches: UV-Based and Point-Based.

* UV-Based converts UV space into polar coordinates and samples patterns directly in the transformed space.

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/Mandala_UVBased.png)

* Point-Based generates target points directly in polar coordinate space and uses them as references to copy and place source mandala patterns.

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/Mandala_PointBased.png)

Parameters for adding and removing layers or switching between methods are exposed, and you have access to them in the PCGI_Mandala graph instance.

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/PCGI_Mandala.png)

### UV-Based Graph
Path: /Game/PCG_Mandala/PCG/PCG_MandalaLayersLoop_UVBased.PCG_MandalaLayersLoop_UVBased

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/Mandala_UVBased_Graph.png)

In this graph, the PCG_Mandala_ExtractParameters subgraph reads the layer parameters and extracts all the data required by the GPU Point Processor node.

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/Mandala_ExtractParameters_Graph.png)

A custom HLSL node then generates all the required points directly on the GPU. The code is commented to make the logic easier to follow and modify.

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/Mandala_UVBased_HLSL.png)

### Point-Based Graph
Path: /Game/PCG_Mandala/PCG/PCG_MandalaLayersLoop_PointBased.PCG_MandalaLayersLoop_PointBased

In the Point-Based approach, after extracting the required layer data, the pattern generation is split into three main steps:

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/Mandala_PointBased_Graph.png)

1. A custom HLSL node that generates the target points, one point for each mandala element in the layer.
2. Points are generated based on the layer’s texture in default UV space, and the Copy Points node replicates the source pattern onto each target point.
3. Finally, point locations and rotations are adjusted using landscape data to properly align the result with the environment.

## Layers Data Asset
Each mandala layer is driven by a dedicated data asset. You can add as many layer data assets as needed to the PCGI_Mandala graph instance, allowing you to build complex, multi-layered mandala patterns.

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/Mandala_DataAsset.png)

### Parameters
* Texture: The image that defines the element shape. Textures can be packed into RGBA channels, allowing each channel to be treated as a separate pattern with its own settings (configured in the Texture Channels section).
* Invert U & V: Flip the image in the U and V directions.
* Number of Elements: Defines how many times the element is repeated around the circle.
* Layer Rotation: Applies a rotation offset to the entire layer.
* Texture Channels: Per-channel settings for the RGBA channels of the texture.

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/Mandala_DA_TextureChannels.png)

* * RGBA Toggles: Enable or disable sampling for each channel.
* * Threshold: Pixel values below this threshold are ignored, and no points will be generated.
* * Static Mesh: Assign a different static mesh per channel.
* * Offset, Scale, and Twist Range: Randomization ranges applied to position, rotation, and scale for added variation. 

UV-Based Parameters

* Number of Points: Total number of PCG points generated for the entire layer.
* Shrink U: Creates spacing between elements along the angular direction. (Should be less than 0.5.)
* Ring Start End: Defines the inner and outer radius of the layer ring.

Point-Based Parameters

* Number Of Points Per Element: Number of PCG points generated per element. The total point count for the layer is this value multiplied by the number of elements.
* Element Rotate and Scale: Applies rotation and scaling to the element pattern.
* Normalized Distance: The normalized radius of the ring, based on the bounds of the PCG actor.

I hope you find this tool useful, whether as a learning resource, a foundation to build upon, or something you can directly integrate into your own projects.