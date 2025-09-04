![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/BookRowStacker.png)

Procedurally generating a row of books in Unreal Engine using PCG is fairly straightforward, but handling gaps and calculating lean angles was a fun challenge.

**Path: "/Game/BookRowStacker/L_BookRowStacker"**

##  PCG_BookShelf Graph 

> ### Shape Grammar
> I used Shape Grammar because I wanted to stack rows with random books of different thicknesses. To achieve this, I needed to generate the grammar rule procedurally based on the books added in the graph's "Books" parameter.

> ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/GrammarAttributePoints.png)

> > ### PCG_Bookshelf_GenerateGrammar Graph
> > This graph loops through all the book static meshes in the *Book* parameter and, in each loop, adds the loop index to the grammar rule.

> > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/GenerateGrammar.png)


## PCG_BookShelf_SplineProcess Graph
> In this graph, book points are generated along the spline using the *SubdivideSpline* node, and then checked to see if their direction needs to be reversed.

> ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/SplineProcess_SubdivideSpline.png)

> Next, random gaps between books are calculated based on the *Distance_Max* parameter. Values lower than *DistanceThreshold* are set to zero.

> ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/SplineProcess_GapSize.png)

> > ## PCG_Bookshelf_CalcLean Graph
> > This graph loops through all points and calculates the lean angle for each based on its gap distance.
> > For each point (except the first), it first checks the **IsOutOfRange** variable, which determines whether the book’s position exceeds the length of the input spline. This is `True` if the current book’s thickness + gap + previous book position is greater than the *ShelfLength* parameter.

> > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_CheckOutOfRange.png)

> > The current book is then moved based on its gap value and the last book position. The data is sent to *BPCG_Bookshelf_CalcLean* for lean angle calculation.

> > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_MoveBook.png)


> > > ## BPCG_Bookshelf_CalcLean PCG Blueprint
> > > This blueprint takes the current book and the previous book as inputs. The lean angle is calculated in the **PointLoopBody → CalculateContact** function.

> > > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_CalculateContactFunction.png)

> > > To find the lean angle, I first needed the collision point of the leaning book against the previous one. I used the *GetRaySphereIntersection* function to determine this point.

> > > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/RSIFar.png)

> > > GetRaySphereIntersection requires:
> > > * SphereCenter : BookPivot - (BookXAxis * (BookBoundMaxX*LeanDirection))
> > > * SphereRadius : BookBoundMaxZ

> > > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_RSISphere.png)

> > > * RayOrigin : PreviousBookPivot + (Rotated(PreviousBookBoundMaxX * LeanDirection))
> > > * RayDirection : Normalize(PreviousBookPivot + (Rotated(PreviousBookBoundMaxXZ * LeanDirection)) - RayOrigin )

> > > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_RSIRay.png)

> > > In the **CalculateLeanAngle** function, we first get the intersection result. *Distance1* is the distance from the ray origin along *RayDirection*, so: HitPoint = EdgeBtm + (EdgeDirection*Distance1).
> > > Since *SphereRadius* equals the distance from *SphereCenter* to the *HitPoint*, we can calculate the angle between them using the Law of Cosines.

> > > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_LawOfCosinesFormula.png)

> > > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_LawOfCosinesGraph.png)

> > > The lean angle is then returned to **PointLoopBody** and saved as a point attribute.

> > > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_SaveLeanAngleAttribute.png)

> > > Finally, the book’s rotation pivot must be corrected. By default, the pivot is at the book’s center-bottom, but here it needs to be on the left or right side depending on the lean direction. The new position after rotation is calculated and stored in the *UpdatedP* attribute.

> > > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_UpdatedPAttribute.png)

> > Returning to the **PCG_Bookshelf_CalcLean** graph, *Rotation.Pitch* is updated using the *LeanAngle*, and *Position* is set to *UpdatedP*.

> > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_SetPointAttributes.png)

## Checking Book's Bottom Contact

In *RaySphereIntersection*, the book’s height is used as the sphere radius by default. However, if the previous book has a steep lean angle, this produces incorrect results because the bottom of the previous book may intersect first.  
To fix this, I added another step to check for bottom contact.

> > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/RSIShort.png)
 
I introduced the **CheckBtmContact** parameter (disabled by default). When enabled, an additional *RaySphereIntersection* is processed with the sphere radius set to the distance between the current and previous books. The result is compared with the larger sphere intersection, and the lower value is used as the lean angle.

> > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_CheckNearIntersection.png)

> > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/ToggleFarNear.gif)

### I hope you find this tool useful, whether to learn from, build upon, or use directly in your projects.
