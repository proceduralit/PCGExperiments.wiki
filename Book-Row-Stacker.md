# Book Row Stacker

Procedurally generating a row of books in Unreal Engine using PCG is fairly straightforward, but handling gaps and calculating lean angles was a fun challenge.

**Path: "/Game/BookRowStacker/L_BookRowStacker"**

> ##  PCG_BookShelf Graph 
> >  ### Shape Grammar
> >  I used Shape Grammar as I wanted to stack the row with random books with different thickness. So, I needed to generate the grammar rule procedurally based on the Books parameter.
> > ## -IMAGE-
> > PCG_Bookshelf_GenerateGrammar Graph
> > It's a loop through all the book static meshes in the Book parameter and in each loop add the loop index to the grammar rule.
> > ## -IMAGE-
> ### PCG_BookShelf_SplineProcess Graph