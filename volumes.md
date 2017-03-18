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
