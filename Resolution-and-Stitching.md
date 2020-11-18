# Dependency Graph Resolution


# Stitching

## Defenition
Let's assume that we have dependency set D = {A,B,C}. 
If we have the isolated call graphs for A, B, and C then we can Stitch them with respect to D.
Precomputed FASTEN call graphs (RCGs, ERCGs, etc..) all have a section that indicates the calls going outside of the package.
This part of these graphs is called externalCalls.
These calls are the ones that we cannot fully resolve in isolation due to not having sufficient information about their libraries.
Once we have a dependency set the context is available for resolving such calls.
There is another section in the FASTEN precomputed graphs, called resolved calls.
This part is empty for CGs generated in isolation and it will be filled after the Stitching is done.
The Stitching Algorithm finds the valid targets for externalCalls within RCGs with respect to a provided dependency set.
For example, once the Dependency set D and RCGs of A, B, and C are available, Stitching can find out where the target of each externalCall belongs with respect to D.

Note that each RCG needs to be Stitched separately.
For example, if someone wants to figure out all the possible edges in every package existing in D,
he/she needs to first create a context (merger instantiation using D:`var merger = new Merger(D)`) and then Stitch A, B, and C.
There is a merger.mergeWithCHA(ERCG artifact) method provided for doing that.
This provides flexibility not to Stitch everything present in the dependency set and only Stitch the packages that are needed.

 
There are two options currently available for Stitching the Revision Call Graphs,
First Option wors with RCG objects which we have already stored as serialized Jsons in FASTEN servers,
and the second option uses the information available in the Graph and Metadata database.

## RCG Object Stitching

## Database Stitching



# Integration of Stitching and Resolution
Currently, both resolution and stitching are available in the `develop` branch.