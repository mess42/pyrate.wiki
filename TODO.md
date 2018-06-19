# TODO

## Neueste Entwicklungen/Diskussionsbedarf/Weiterentwicklung

* Uebernahme von github durch Microsoft: Wie verfahren wir jetzt?
* Handling: Staendiger Wechsel zwischen RayPath und RayBundle und Listen derselben scheisse
* Handling: Staendiger Wechsel zwischen OpticalElement und OpticalSystem scheisse
* Schlecht: RayBundle und RayPath kennen die Sequence nicht mehr; macht Umrechnen von Werten zwischen Koordinatensystemen schwer
* aiming: Preliminaries
   * Pilotkonzept OK, aber Nutzbarkeit Scheisse: Waer gut wenn das Pilotbundle automatisch gefunden werden wuerde
   * CalcXYUV-Matrix-Konzept teilweise umgesetzt; aber unhandlich; am besten Auslagern in Analysis-Klassen (Code Doppelung vermeiden)
   * Sampling Klassen auch mit selbst-gewaehlten Punkten und Normierung Fuettern. Einkuerzen nachtraeglich (entweder durch Normierungsfestlegung oder durch Zuschnitt).
* aiming: Umsetzung
   * Klasse mit field and pupil sampling
   * Collimated und Divergent Bundles sollen verschwinden und duch entsprechende Wahl der Aim Optionen festgelegt werden
   * Brauchen sinnvolle Standardeinstellungen (auch fuers Malen und Spot usw.)
   * Vielleicht Convenience-Funktionen bereitstellen


## EuroScipy 2017

* intersectNearPilot(pilotbundle, raybundle)
* parabolicApproximation(x0, x)
* opticalelement.calcXYUV durch backend interface ersetzen: moeglichkeiten a) pilot und seine kumpels b) autodiff c) ... (sorgfaeltig aendern: d.h. absondern und in backend reinfaken)
* 9x9 matrices (X, Re(K), Im(K)) x (...)
* flake8
* draw2d gefuellt

backend auf opticalsystem ebene. optical system stellt trace-funktion bereit:

* [(x1, k1), (x2, k2), ..., (xn, kn)] = os.trace(x0, k0) (vielleicht rueckgabe als hitlist dict)
dann benutzt backend die trace-funktion, um daraus first-order eigenschaften abzuleiten
XYUV[hitlist] = dtrace(xn, kn)

pyopencl
loopy


## Licensing

* ~~TBD: Is there a chance to relax the licensing model to be compatible with FreeCAD (i.e. LGPLv2 or later)?~~ I think this is not necessary anymore since pyrate is only an addon to FreeCAD and not directly bundled with it
* ~~TBD: Is the GPLv2 or later appropriate for the manual?~~ According to email: relax to CC SA ...
* ~~TBD: Do the Github Terms of Service violate the GPL?~~ According to discussion not relevant
* ~~TBD: check whether http://refractiveindex.info allows inclusion of its material database~~ According to website: It's public domain and you may copy and redistribute it even without permission (but maybe we should ask or writing a clone procedure of the git repo, which would be better than just copying)
* TBD: The authors list in the header of each source file is annoying due to being up-to-date reasons: Is it possible to use an authors.txt file and only write the standard disclaimer into the file (together with a years range)?
* TBD: is it possible to refer to the commit dates instead of writing a years range? (please provide an example)

## Gui

* Interface: write factory classes for materials, shapes and apertures (to create a certain type by giving a string argument; write string to type conversion into txt file)
* File structure of PyrateWorkbench
    * One file for every menu
    * Textfiles for text enumerations
    * Dialog py files (one file per large dialog, for smaller same type dialogs also one file)
    * Dialog ui files
    * One file for appropriate commands/tools, loosly organized like the menu structure (FieldTools, AimingTools, CreationTools, ViewTools, OptimizeTools, ...)
* Reorganize the constructors for certain objects and unify calling convention (doc, optical system, ...)
* Use Proxy property of FC object as "firewall" to prevent FC from JSON classes without coupling to JSON
* Provide FC-core interface class stub
* Discuss useful interface between both to prevent FC interface from breaking after restructuring/refactoring of core

## Source cleanups


* Write a header for every function and method
* Unify format of headers
* Split parts in surfshape.intersect that are used for all surface types (coordinate transfromation) into base class functionality
* Remove #print from debugging
* Unify naming and interlink conventions between parts of OpticalElement and OpticalSystem
* Remove code doubling in opticalelement.seqtrace (i.e. splitting of rays)
* Remove code doubling in reflect and refract procedures (isotropic materials, anisotropic materials)
* Remove reference of factor of 2pi/lambda for k vectors


## Conceptual Core Quick TODOs


* ~~Wavelengths in mm!(OK)~~
* ~~Definition of surfaces, materials, apertures, ... not in constructor(TBD, or keyword based), try to implement convience functions for highly symmetrical systems with sequential design (OK, refactoring done, convenience started)~~
* Pyrate: Base class with naming (like in LocalCoordinates) to provide a scheme were certain optimizable variables come from
* Implement field sampling algorithms on a ready to use basis
* Unify observer functionality
* Unify velocity critical parts under numpy (build large matrices which can be treated by numpy)
* Check wavelength dependency of aim and ray: aiming should be monochromatic and determines the stop size, all other wavelengths follow the size of the stop
* ~~Split up ClassWithOptimizableVariables and Optimizer class. This gives the opportunity to plug in every ClassWithOptimizableVariables with some merit function and some update procedure into the optimizer. This is useful if one not only wants to optimize a complete system but another structure.~~
* minor: use private variables {\tt \underline{\;}\,\underline{\;}variable} and {\tt @property} and {\tt @variable.setter} getter and setter decorators to achieve a controled access to private variables but access them in a manner one would do for public variables (i.e. {\tt object.variable})
* Check for algorithms and formulas which are only valid in rotational symmetric systems
* Check for algorithms that are valid without immersion
* ~~Optical system has to calculate absolute positions of its surfaces (including tilt) referenced to a given coordinate system. (OK)~~
* ~~Optical system has to calculate relative coordinate transforms (translation, rotation) between certain elements (OK)~~
* ~~Calculate coordinate transforms from ABCD/XYUV formalism (OK, atm calced by pilotbundle first order properties)~~
* ~~Calculate XYUV matrices as generalization of ABCD (OK)~~
* Simplify XYUV matrix usage
* ~~Raybundle.o array is referenced relative to the next surface vertex $\Rightarrow$ counter intuitive! (OK)~~
* ~~Use absolute coordinates for 2D and 3D drawing procedures (OK)~~
* every class one file
* Plots of typical rayfans, wave aberration, Seidel coefficients, aberration plots vs pupil or field coordinates, PSF, image simulation, MTF, OTF
* ~~ZMX import (requires material database, requires a lot of reverse engineering) (OK, usable)~~
* ZMX export (does this make sense? our concept allows much more degrees of freedom as you could save in a ZMX file)
* ~~GRIN (propagate function also for other materials), has to be adapted to LocalCoordinates~~
* ~~anisotropic media (uniaxial [partly in rtfm], biaxial) (OK)~~ (to be tested)
* ~~issue: getAllOptimizableVariables in opticalsystem? (OK)~~
* include Fresnel formulas in refraction method -> polarization and field strength
* ~~make E-field and Wavevector the fundamental parameters of a raybundle. The direction shall not be stored, but dynamically calculated by a method. (The ray can easily calculate the Poynting vector direction from E and k only. Calculating the wavevector from S is a mess. So E and k must be the fundamental values. The method ensures the direction is always calculated from current values and up to date) (OK)~~
* ~~traceToNextSurface should call surfaces, not its materials (OK)~~
* ~~rewrite functions with more than 5 arguments (mostly eliminated)~~
* write Sellmeier material compatible with refractiveindex.info nomenclature
* ~~mark surfshape functions whether they live in local or global coordinates~~
* correct E-field refraction to Fresnel compatibility
* ~~refer materials to local coordinate systems~~
* ~~refer shapes to local coordinate systems~~
* ~~refer apertures to local coordinate systems~~
* ~~material.propagate should consider apertures again (after aperture includes local coordinate systems)~~
* raybundle.clone() is not elegant: requires maintenance every time raybundle is modified (use deepcopy, see reflect and refract procedures)
* ~~make all demos work again (with opticalElements)~~
* ~~repair examples in class file footers~~ move them to unit tests
* make ~a~several ~unit~system tests: set up system, calculate rays in Zemax and compare ray position results in all intermediate planes
* ~~replace default arguments =[] in function headers with =None~~ (subst: == None to is None)
* ~~remove outdated classes (opticalSystemOld etc)~~
* ~~check whether it is necessary that rasters put special rays (chief) at first raster positions~~
* replace calculation of valid in constantindexglass.refract() : complex valued epsilons will never return real wavevectors; use damping criterion instead; damping can occur by both propagation and refraction; one check per propagate+refract cycle may be sufficient
* infinite conjugate aiming
* model glass should provide a constraint method, limiting the optimizableVariable values to regions in the Abbe-diagram and Pgf-diagram where glasses exist. Usage of this method by the optimizer as constraint is optional.

## Core Non-sequential branch
* ~~Background medium~~
* Volumes constrained by several surfaces and exactly one material
* ~~Surface shapes are in local coordinates~~
* nonseq has always fixed apertures, sequential optionally
* ~~seq has a list of surfaces, that are to be hit one by one~~; nonseq searches itself (what about multiple hits of the same surface? maybe omit closed form solution and use numerical solution)
* ~~Optical Element class for cemented lenses ?~~


## Core long term goals
* aiming with XYUV matrices
* real ray aiming
* interface: Multi configurations (Delta of systems)? 
     * Extra file in core code: calculate diff, provide diff and "calculate" new system from diff and old system
     * Variables with different values between different configurations
     * Check for cyclic dependencies
* Load/Save/Persistence system
* architecture of Load/Save/Persistence system for ClassWithOptimizableVariables (@fourbit suggested to think about pipe-filter architecture which is from the point of user experience very interesting)
* investigate class structure to be simplified by design concepts of gang of four (Gamma, Helm, Johnson, Vlissides)
* Optimization: discrete for glass types, genetic/evolutionary algorithms
* Image System data base and paraxial layout wizard
* adaptors to physical classes for input/output => e.g. tikz output for optical system and ZMX import/export
* ~~adapt core so that non-sequential raytracing of 3D lenses becomes possible~~
* increase numerical efficiency
* ~~split up pyrate in a raytracing core and surrounding stuff~~
* ~~Convenience functions: simple lens systems should be as easy to set up as simple lens systems in Zemax~~
* new Lens Editor GUI concept:
     * tabular but with movable rows (accoring to raytracing list) 
     * rows with reflect/refract flag
     * if surfaces during raytracing are used more than once: parameters may only changed at first defining position of surface
* concept to model vignetting during optimization

## RTFM

* double check Quadratic form intersection, take care especially for possibly missing factors of 2
* Pupil aiming for infinite object/image distance
* long term goal: Fresnel coefficients, generalized for anisotropic media
* ~~long term goal: develop a pilot ray concept to replace the ABCD aiming formalism~~
* ~~Use some pilot ray (in optical axis system) for calculating (exact) intersection points at each surface, calculate local curvature at intersection point and calculate focal power in $x, y$. Calculate also tilt (and maybe decenter) of pilot ray at each surface. Combine both results as a matrix product in a resulting XYUV matrix~~
* ~~Consider whether XYUV matrices should be 4x4, 5x5, 6x6, or 7x7.~~ 4x4 complex as long as there are no imag parts in the XX component, 6x6 else
* ~~add invariant form of dispersion to rtfm~~
* ~~add derivative of dispersion to rtfm/staging/pilot~~
* add NA in XYUV: NA = k-bandwidth for given meridional plane
* add F# in XYUV: F# = effective exposure in (paraxial) image plane
