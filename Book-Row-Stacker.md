Procedurally generating a row of books in Unreal Engine using PCG is fairly straightforward, but handling gaps and calculating lean angles was a fun challenge.

**Path: "/Game/BookRowStacker/L_BookRowStacker"**

![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/BookRowStacker.png)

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
> > For each point except the first one, it first checks "IsOutOfRange" variable which defines if the book position is out of the length of the input spline or not. This variable is True if current book's thickness + Gap + previous boook position is greater than ShelfLength parameter. 

> > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_CheckOutOfRange.png)

> > Then the current book will be moved based on its gap value and last book position and data will be send to BPCG_Bookshelf_CalcLean for calculating the laen angle

> > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_MoveBook.png)


> > > ## BPCG_Bookshelf_CalcLean PCG Blueprint
> > > Current book and the previous book are the inputs for this PCG blueprint. The process of calculating the lean angle is done in PointLoopBody -> CalculateContact function.

> > > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_CalculateContactFunction.png)

> > > For finding the lean angle, first I needed to find the collision point of this book over the previous book after leaning. To find the point I used GetRaySphereIntersection function.

> > > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/RSIFar.png)

> > > GetRaySphereIntersection functions needs:
> > > * SphereCenter : BookPivot - (BookXAxis * (BookBoundMaxX*LeanDirection))
> > > * SphereRadius : BookBoundMaxZ

> > > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_RSISphere.png)

> > > * RayOrigin : PreviousBookPivot + (Rotated(PreviousBookBoundMaxX * LeanDirection))
> > > * RayDirection : Normalize(PreviousBookPivot + (Rotated(PreviousBookBoundMaxXZ * LeanDirection)) - RayOrigin )

> > > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_RSIRay.png)

> > > In the CalculateLeanAngle function, first we get the intersection result. Distance1 is the distance from the ray origin along RayDirection, so HitPoint = EdgeBtm + (EdgeDirection*Distance1).
> > > As the SphereRadius and the distance from SphereCenter to the HitPoint are equal, we can calculate the angle between them with LawOfCosine.

> > > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_LawOfCosinesFormula.png)

> > > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_LawOfCosinesGraph.png)

> > > Then return the LeanAngle to PointLoopBody to be saved in point attributes. 

> > > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_SaveLeanAngleAttribute.png)

> > > Rotation pivot of the book is the last thing that should be fixed before finishing the process. The pivot is in the middle of the book by default, but it doesn't work in this case as we need to have it on the left or right side of the book depend on the lean side.
> > > The new position of the book after rotation is calculated ansd saved on the UpdatedP attribute.

> > > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_UpdatedPAttribute.png)

> > Returning to the PCG_Bookshelf_CalcLean graph, the Rotation.Pitch of is updated by LeanAngle and Position is set to UpdatedP.

> > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_SetPointAttributes.png)

## Checking Book's Bottom Contact

In RaySphereIntersection, the current book height is the radius of the sphere by default, but in cases where the previous book has a high lean angle, the result is not correct, as there is an intersection at the bottom of the previous book. So, I added another step for finding this intersection.

> > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/RSIShort.png)
 
I added the "CheckBtmContact" parameter in the PCG graph parameter, which is off by default, and if you enable this, another RaySphereIntersection will be processed, but the radius of the sphere is the distance between the current book and the previous book. Then the result of this intersection will be compared with the intersection with the bigger sphere, and the lower value will be passed as the lean angle.

> > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/CalcLean_CheckNearIntersection.png)

> > ![](https://raw.githubusercontent.com/proceduralit/PCGExperiments/main/Wiki/BookRowStacker/ToggleFarNear.gif)