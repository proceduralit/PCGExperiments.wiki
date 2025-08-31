# Book Row Stacker

Procedurally generating a row of books in Unreal Engine using PCG is fairly straightforward, but handling gaps and calculating lean angles was a fun challenge.

**Path: "/Game/BookRowStacker/L_BookRowStacker"**

##  PCG_BookShelf Graph 
> ### Shape Grammar
> I used Shape Grammar as I wanted to stack the row with random books with different thickness. So, I needed to generate the grammar rule procedurally based on the Books parameter.
> ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/GrammarAttributePoints.png)
> > ### PCG_Bookshelf_GenerateGrammar Graph
> > It's a loop through all the book static meshes in the Book parameter and in each loop add the loop index to the grammar rule.
> > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/GenerateGrammar.png)
## PCG_BookShelf_SplineProcess Graph
> In this graph, the book points will be generated along the spline by the SubdivideSpline node then checking if the direction need to be reversed. 
> ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/SplineProcess_SubdivideSpline.png)
> Then the random gap between books will be calculated based on the Distance_Max parameter and values lower than DistanceThreshold will be set to zero.
> ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/SplineProcess_GapSize.png)
> > ## PCG_Bookshelf_CalcLean Graph
> > This graph is a loop through all the points and for each point calculates the lean angle based on its gap distance.
> > For each point except the first one, it first checks "IsOutOfRange" variable which defines if the book position is out of the length of the spline or not. This variable is True if current book's thickness + Gap + previous boook position is greater than ShelfLength parameter. 
> > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_CheckOutOfRange.png)
