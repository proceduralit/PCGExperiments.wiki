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
Each layer of the mandala pattern is controlled by a data asset, and you can add as many of these data assets to PCGI_Mandala graph instance.

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/Mandala_DataAsset.png)

### Parameters
* Texture: an image that defines the element shape. The image can be layered in RGBA channels so each layer can have different settings that are accessible in the Texture Channel section.
* Invert U & V: Flip the image in the U and V directions.
* Number of Elements: The number of repeats of the element in a circle shape.
* Layer Rotation: Rotates the layer.
* Texture Channels: Settings for each RGBA channel in the image.

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/Mandala_DA_TextureChannels.png)

* * RGBA Toggles: Enable/disable checking the channel in the image.
* * Threshold: Values less than this value will be ignored, and no point will be generated.
* * StaticMesh: Different meshes can be assigned for each channel.
* * Offset, Scale, and Twist Range: Randomization range for position, rotation, and scale. 

UV-Based Parameters

* Number of Points: Number of PCG points for the entire layer.
* Shrink U: Makes a gap between each element, it should be less than 0.5.
* Ring Start End: Defines the start and end of the layer ring.

Point-Based Parameters

* Number Of Points Per Element: Number of PCG points per element, the number of points in the layer would be this number multiplied by the number of elements.
* Element Rotate and Scale: Scale and rotate the element.
* Normalized Distance: The normalized radius of the ring based on the bounds of the PCG actor.

I hope you find this tool useful, whether as a learning resource, a foundation to build upon, or something you can directly integrate into your own projects.