# Mandala Generator
Two GPU-driven PCG approaches for generating mandala patterns.

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/Mandala_Doc.png)

Path: /Game/PCG_Mandala/L_PCGMandala.L_PCGMandala

## PCG Graphs Structure
### Parent Graph
Path: /Game/PCG_Mandala/PCG/PCG_Mandala_Parent.PCG_Mandala_Parent

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/Mandala_Parent_Graph.png)

This graph is very simple, it has a loop subgraph that iterates over all the mandala layers defined by the user and switches between two different solutions for generating patterns: UV-Based and Point-Based.

* UV-Based converts UV space into polar coordinates and samples patterns directly in the transformed space.

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/Mandala_UVBased.png)

* Point-Based generates target points directly in polar coordinate space and uses them as references to copy and place source mandala patterns.

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/Mandala_PointBased.png)

Parameters for adding or removing layers or switching between methods are exposed, and you have access to them in the PCGI_Mandala graph instance.

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/PCGI_Mandala.png)

### UV-Based Graph
Path: /Game/PCG_Mandala/PCG/PCG_MandalaLayersLoop_UVBased.PCG_MandalaLayersLoop_UVBased

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/Mandala_UVBased_Graph.png)

In this graph, first the parameters of the layer is processed in PCG_Mandala_ExtractParameters subgraph to extract all the data needed for the GPU processor node.

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/Mandala/Mandala_ExtractParameters_Graph.png)
