The optical system is a physical piece of matter.
It contains surface geometry data, aperture sizes, and material properties.
It does not contain ray information, like wavelength or pilot start direction. 
Every ray may use the physical pile of glass as it wants.
Conflicts may occur with the aperture size: If a desired NA is given, the aperture size has to be calculated with a certain wavelength.


optical system accomodates several volume elements or groups.

optical system
|
|-- lensgroup
|    |
|    |-- lensgroup
|    |    |
|    |    |- volume
|    |    |- volume
|    |-- volume
|
|- volume
|
|
|- list of sequential mode surface orders
|- global coordinate origin
|- coordinate systems to position lensgroups and volumes
|- background medium (material that occupies all space without volume elements)


each volume contains

volume
|- piecewise definition of surface shape
|   |- front surface
|   |- rear surface
|   |- side
|   |- some crazy milling on one side
|       |- getsag
|       |- getnormal
|       |- gethessian
|
|- volume coordinate origin
|- coordinate systems for surface shapes, relative to volume origin
|- material definition of "inside" dispersion

cemented lenses can be either modeled as separate volumes with a zero air gap or as a class "opticalElement".
The Class opticalElement would contain several materials, outer surfaces (glass-background), and inner surfaces (cement).

Advantage of separate volumes:
- lower complexity of optical system
- less code ?
- technically, rays can only be in 2 states: "in" or "out"-side a volume

Disadvantage of separate volumes:
- cemented surfaces are modelled "glass1-background-glass2"
- TIR can occur at the interface "glass1-background"; to solve that, one would have to allow evanescent waves
- real TIR rays will not be instantly deleted but propagated for a while -> whole raytracer slows down
- rays that are labelled "out" may actually be half-way through a cemented surface, and not really in the ackground medium (meaning of in/out state needs interpretation)
- passing a cemented surface is 2 full surface-raytraces (slow)
- rear surface of lens1 and front of lens2 need a surface pickup
- both surfaces must be optimized at once -> Langrange constraint
- numerical speed and robustness of optimization may suffer if the optimizer linearizes the merit function
- an analog to the Zemax operands MNCA (minimum center air) needs exceptions for cement -> not elegant

Advantage of opticalElement:
- clear distinction between "in an optical element" and "in background medium"

Disadvantage of opticalElement:
- complexity of opticalElement function higher than 2 separate volumes
- class has to check which material the ray is in, several "inside" states
- each material has a different set of border surfaces and corresponding materials
- raytracing may need several if-statements (slow in python)
