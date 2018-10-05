## Structural Changes

* Pool of OptimizableVariables with ids as reference
   * Pro: Decoupling optimizable variables from object hierarchy 
   * Pro: this might also be useful for multiconfigs (deep/swallow copy of pool)
   * Con: Pool always have to be referenced within class with optimizable variables (how to do that usefriendly?)
* Decompose OptimizableVariables into different types and provide converter functions

## Surface Shape Calculations by Sympy

* Create static variables for expressions which are shared between all instances of one class
* They should be calculated by sympy to avoid calculation errors
* Unit test? Hand Calculation?
* (The reason is that for some classes there are still no gradients or Hessians available due to the high effort for calculation and copy&paste implementation)


## Object creation and serialization from dictionary

* Separate creation (factory methods) and serialization (getDictionary) of aperture, shape, surface, ... from Optimizable variables (they are accessible via listOptimizableVariables) and can also modified from there. 

* For interaction with some user interface it is necessary that different objects can be represented as a dict
* This means a class should return a dict describing its structure to be reconstructable
* This also means the class can be created from that mentioned dict
* This is also useful for serialization with yaml


One meeting with Ralf and two new ideas. Sometimes it is useful to talk to other people :-)

## Surface Class Calculation Backend

* In order to make a C calculation available, introduce a separate backend for calculating intersections/sags/grads/Hessian and other surface quantities
* For this it is probably necessary to introduce a separate BackendBase class which has a certain interface
* Further as standard backend we will use the Python one
* Other possibilities are C, Fortran and so on
* An advantage would be to use existing C code which was originally intended to be used with other design programs

## ZMX Export

* An ZMX export from our geometry philosophy is difficult
* Although it is still possible to export the geometry by refering to a global reference system and writing every surface in the sequence in the form thickness -> CB surfn CB^(-1) -> -thickness and therefore construct a faksimile geometry
* The intended interface would be: z = ZMXExport(global_coordinate_system, optical_system, sequence)



## Phase Space Per Surface Aberration Formalism

Just heard at the OSA IODC 2017, and earlier at OSA FO 2015. Phase space aberration theory.

* Needs a base ray concept (we have one)
* Needs insertion of some dummy surfaces (no problem)
* Needs construction of ABCD matrices (also working)
* Needs real raytrace for some ray grid (no problem)
* Needs paraxial raytrace for same ray grid (no problem)
* Can distuingish transverse aberrations components in the image coming from different surfaces
* Needs some visualization for general XYUV aberrations

See "High order surface aberration contributions from phase space analysis of differential rays"
by Bo Chen and Alois M. Herkommer, Optics Express 24, 5934 (2016).
See also "Generalized Aldis theorem for calculating aberration contributions in freeform systems" by
Bo Chen and Alois M. Herkommer, Optics Express 24, 26999 (2016).

* ~In the last paper there is a freeform device given (including dummy surfaces) with an entrance pupil at the global coordinate system and all surfaces defined with respect to it. Also it only needs a collimated bundle in several entrance angles denoting the field points. The surfaces are biconics. Maybe it is useful to implement this system as a demo system~ and try to calculate the aberrations from the paper.

## ~Logging Class~

~For future usage it is not useful to perform print commands for text outputs of the program (in particular if one
thinks about GUI coupling). Therefore we should invent (or reuse) a logger class which brings the following features:~

* ~Different logging types ("err", "warn", "info", "debug") ordered by their priority~
* ~Different logging levels ("err" is printed always; 0 is disabled; 1 prints only "warn"; 2 prints "warn", "info"; 3 prints all (inclusive "debug"); default = 2)~
* Different output streams (~textfile, stdout, stderr,~ another logging process (maybe locked-in as observer), e.g. FreeCAD Log)
* How about controlling of output of Exceptions or RuntimeWarnings?
* ~Write name of throwing class (type + label) into log~
* See e.g. https://docs.python.org/2/library/logging.html
* This best practice guide may be also interesting: https://fangpenlin.com/posts/2012/08/26/good-logging-practice-in-python/

~First steps should be to analyze whether there is such a functionality in core python already available. Best would
be to have a base class which could be used to inherit from.~

## Automatic differentiation

Calculates via a sensitivity analysis the derivatives of a function with a low number of calculation steps from the
functoin itself. Is or may be used for

* Backpropagation algorithm of neural networks
* Calculating derivatives of the merit function for Jacobian based local optimization
* Calculating of XYUV matrices (with pilot ray and his buddies already somehow implemented)

## Intervall constrained real variables

* Should variables also be constrained to a real intervall? (OptimizableVariable)
* There exists some transformations mapping intervall variables to (-inf, inf) and therefore both could be represented equally in the optimizer backend
* What about complex variables? Decomposition in several real ones?
* add parameter to OptimizableVariable (interval=...) and transform variable before throwing into optimizer backend

## User interface
These ideas should simplify the user-pyrate interaction. This means they should simplify the extraction of
data from the optical system, the feed back of data into the system, and maybe in a distant future simplify
the interaction with the FreeCAD interface. :-)

### ExaminationClass (new name: ObjectAnalysis)

* Gets data points from specific object (ExaminationClassAdaptor) and takes care of showing them in different ways
* Different ways implemented by inheritance (TextfileExamination, PlotExamination, TableExamination)
* Class may obtain inputs and feed it back into ExaminationClassAdaptor

### ExaminationClassAdaptor

* Interface class between certain class and ExaminationClass
* Implementes methods:
  * getDataPoints()
  * setDataPoints()
* Idea is to obtain data from or writing to a class without writing too much code into the class itself
* This class implements the format of proper input and output (usually numpy arrays)
* This class checks the proper input and output
* Therefore depending on the ExaminationClass adapted to it, we can produce file output of several quantities,
  plots (e.g. spot diagrams), tables for in- and output
* Target classes maybe OpticalSystem, Surface, Material, all things the user should interfere with
* if the user cannot feed the data back into the target class: do not implement setDataPoints()
* if the user cannot aquire the data from the target class: do not implement getDataPoints()
* inherit all functional adaptors from abstract base class
