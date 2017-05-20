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
