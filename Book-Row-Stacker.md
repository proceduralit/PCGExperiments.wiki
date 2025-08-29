# Book Row Stacker

Procedurally generating a row of books in Unreal Engine using PCG is fairly straightforward, but handling gaps and calculating lean angles was a fun challenge.

To determine the lean angle:
I first calculated the edge position of the previous book.
Then used a sphere-line intersection algorithm to find a hit point.
Finally, I measured the angle between the initial upright state and that hit point.
The final transform applies a rotation around a dynamic pivot point based on the lean direction.