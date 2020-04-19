# Introduction

Welcome to the pyrate wiki! This wiki is intended for posting status updates,
new ideas, some screenshots, and maybe some introductory documentation.

Pyrate is a program for scientific optical lens design. It is planned as a
scripting library which could be used to easily set up an initial optical design,
optimize the appropriate variables, review the results, and do some analysis.

We decided to use FreeCAD (https://freecadweb.org) as a graphical front end.
Due to our last refactor the GUI functionality is broken at the moment.

For the underlying physical stuff, please read the fundamental manual. :-)

To reproduce some of the following screenshots you may just play around a bit
with the demo files in the demos directory: `~/pyrate$ python demos/demo_optimize.py`.

## Create an Optical System

The way of defining an optical system is always the same:

* create an empty system via `system = OpticalSystem.p(name="opticalsystem")`
   * Notice you may also provide a background material via the `matbackground=mybackgroundmaterial` keyword, which is the intermediate material between optical elements (this is mainly to support immersion media), `None` is equivalent to `ConstantIndexGlass(system.rootcoordinatesystem, 1.0)`
* create an interelated set of `LocalCoordinates` via `lcX = LocalCoordinates.p(name="bla", decx=0., decy=0., decz=0., tiltx=..., tilty=..., tiltz=..., refname=other_localcoordinates.name)` 
   * where `decx, decy, decz, tiltx, tilty, tiltz` are always in relation to other_localcoordinates
   * there is a parameter `tiltThenDecenter` which determines whether the tilt or the decenter should be performed first (this is useful if you want to perform a coordinate transform and directly afterwards the inverse transform which takes the negative values of the former one and in reverse order)
* create surfaces by using `surfX = Surface.p(localcoordinates, shape=..., aperture=...)`
   * where `shape` is from `raytracer.surface_shapes` and `aperture` is from `raytracer.apertures`
* create materials from `raytracer.materials....`
   * The most simple materials are `ConstantIndexGlass` and `ModelGlass`
   * `mymaterial = ConstantIndexGlass.p(material_coordinatesystem, n=1.5)`
* create opticalelements by using `element = OpticalElement.p(localcoordinates, name="opticalelement")`
* add materials and surfaces to optical element
   * `element.addMaterial("material", mymaterial)`
   * `element.addSurface("surfX", surfX, (material1, material2))` `(material1, material2)` describes the material boundary for a sequential raytracing, using `None` is equivalent for using the background material of the optical system super object
* add element to optical system `system.addElement("element", element)`
* notice: all strings provided in the `add...` functions as first argument are used for sequence in the following
* define sequence of surfaces for sequential raytracing `seq = [("elem1name", [("surf1name", optionsdict1), ("surf2name", optionsdict2), ... ("surfnname", optionsdictn)]), ("elem2name", [ ... ])]`
   * in the sequence it is also possible to reuse elements (not yet implemented in reverse direction) or surfaces, this is for example useful for defining a laser resonator or if an element is to be travelled more than once (like lenses in an interferometric setup)
   * optionsdict is usually empty. There are two options possible:
      * "is_mirror" (True, False) -> changes the refraction into a reflection
      * "is_stop" (True, False) -> used to determine stop for ray aiming

Then raytrace via `raytrace` (or `Aimy` which is highly experimental and located in `pyrateoptics.aim`) and draw via `draw`. `raytrace` and `draw` are defined in `pyrateoptics.__init__.py`. 

For setting up your own system, it is recommended to use one of the convenience functions (also defined in `pyrateoptics.__init__.py`) `build_simple_optical_system` or `build_rotationally_symmetric_optical_system` for avoiding all the administrative overhead given above (see also the code snippets provided in README.md). 
It is further recommended to use an optical system setup by these functions
as a starting point and modify its properties afterwards directly. 
```python
import pyrateoptics
from pyrateoptics.core.functionobject import FunctionObject
from pyrateoptics.raytracer.analysis.optical_system_analysis\
    import OpticalSystemAnalysis

components = [
    (
         {"shape": "Asphere", "curv": 0.01, "cc": -1.0,
          "coefficients": [0.0, -0.001]},
         {"decz": 10.}, 1.5, "s1", {"is_stop": True}
    ),
    (
         {"shape": "Biconic", "curvx": 0.001, "curvy": -0.01},
         {"decz": 5., "tiltx": 0.1}, None, "s2", {}
    ),
    (
         {"shape": "LinearCombination", "list_of_coefficients_and_shapes":
             [(1.0, {"shape": "ZernikeFringe", "normradius": 10,
                     "coefficients": [-0.25, 0., 0., -0.25,
                                      0., 1., 0., 0., 0.]}),
              (1.0, {"shape": "Conic", "curv": 0.01, "cc": -1})]},
         {"decz": 35., "tiltx": 0.1}, None, "s3", {"is_mirror": True}
    ),
    (
         {"shape": "Conic", "curv": 0.01, "cc": -1.0},
         {"decz": -10.}, None, "im", {}
    )
]

# Notice: Check: The Zernike Fringe power term compensates the conic
# in s3, such that there is only the AST left. The AST is symmetric
# to the y axis such that there is a straight line drawn, later.

(opticalsystem, raytrace_order) =\
    pyrateoptics.build_simple_optical_system(components, name="s")
# Notice: It is always a good idea to provide names for systems, elements
# and components. There is also a convenience function for rotationally
# symmetric systems `build_rotationally_symmetric_optical_system`.

tiltx_s2 = opticalsystem.elements["stdelem"].surfaces["s2"].\
    rootcoordinatesystem.tiltx
tiltx_s3 = opticalsystem.elements["stdelem"].surfaces["s3"].\
    rootcoordinatesystem.tiltx
tiltx_s3.to_pickup((FunctionObject("f = lambda x: -x", ["f"]), "f"),
                   (tiltx_s2,))

opticalsystem.rootcoordinatesystem.update()
# Setting tiltx of s3 as -tiltx of s2 via pickup and update coordinate systems
# afterwards.

osa = OpticalSystemAnalysis(opticalsystem, raytrace_order, name="osa")
osa.aim(21, {"radius": 5.})
rays = osa.trace()
# traces 21 rays through system in a rectangular grid sampling a round pupil
# with radius 5 mm.

pyrateoptics.listOptimizableVariables(opticalsystem, max_line_width=75)
# Lists optimizable variables (the identifiers are keys to a dict which
# collects them all).

pyrateoptics.draw(opticalsystem, rays)
# This function can get a list of raypath argument to draw rays.
```

# Frequently Asked Questions

## I know of another raytracer project, why not combining forces?

Our goal is to provide a very general raytracer with arbitrary coordinate systems and nearly arbitrary materials and we want to see how far we could go this route.

This implies also some conceptual problems on the road which are difficult to solve and therefore our development is far slower than it could be.

This also implies that we cannot properly throw together code with projects where the goal is "to just get this
raytracer done and useable". At the end of the day our raytracer should also be useful, but maybe our goal is not compatible with other raytracer projects.

Nevertheless: we are always interested in contributions, questions, issues and if somebody implemented cool stuff or is interested in our stuff, we are happy to provide interfaces or code.

https://github.com/mess42/pyrate/issues/142

## What about the FreeCAD interface?

The FreeCAD interface has more or less the status of a mockup and is broken since the last large refactoring in 2017. Until now there is no good idea about getting a not-so-tight coupling between FreeCAD classes and pyrate classes. Since the API is not quite settled it is really difficult to start with a full fledged FreeCAD interface without rewriting all the stuff when there is a slight API change appearing. All ideas here are appreciated. If you are interested in digging into the matter, please have a look in the `freecad/PyrateWorkbench` directory.

https://github.com/mess42/pyrate/issues/136

https://github.com/mess42/pyrate/issues/134

https://github.com/mess42/pyrate/issues/91

## How does the optimizer work?

The optimizer decomposes in backend and frontend whereas the backend determines which optimization algorithm is used and the frontend determines which meritfunction or parameters to be used.

There were several discussions on that in the following issues:

https://github.com/mess42/pyrate/issues/140

https://github.com/mess42/pyrate/issues/137

## How to create a full sphere lens?

Since the `Conic` surface solves the ray intersection equation analytically and the two intersection points in a sphere correspond to the two roots of the quadratic equation, one cannot properly use two subsequent `Conic`s and expect a proper raytracing. In one issue and our own research, we came up with a few workarounds:

* *use an intermediate plano surface* (this is the most reliable solution without any downsides)
* use the `Asphere` type surface to avoid the quadratic analytical solution problem and use a numerical solver instead
* use a slightly deformed second surface (introduce radius deviation or slight conic const) -> this is no optimal solution when you need an exact sphere

https://github.com/mess42/pyrate/issues/149

https://github.com/mess42/pyrate/issues/50



# Some Impressions

![grin_1](https://user-images.githubusercontent.com/12564815/40586439-3adda2f0-61c2-11e8-89b7-ee88b96ff7d4.png)
![grin_2](https://user-images.githubusercontent.com/12564815/40586440-3b027a80-61c2-11e8-89b3-01572ace57e3.png)
![grin_spot](https://user-images.githubusercontent.com/12564815/40586441-3b23f1d8-61c2-11e8-87e6-e17fec4490fb.png)

An optimized plano-plano GRIN lens with 1.6 micron RMS centroid spot radius.

![Achromat](https://cloud.githubusercontent.com/assets/12564815/24765016/89a5d27c-1af6-11e7-9eb7-92d9687486c0.png)

An achromat.

![Mirrors with pilot rays](https://cloud.githubusercontent.com/assets/12564815/24765015/896ec6ba-1af6-11e7-85e5-87b29012d8b9.png)

Mirror system with pilot rays.

![Pyrate system with 100 circular field points](https://cloud.githubusercontent.com/assets/12564815/21287091/7c56f076-c464-11e6-9cf9-5d623be63db6.png)

Circular field sampling in FreeCAD Gui.

![pyrate_mirrors_comp_parabasal_exact](https://cloud.githubusercontent.com/assets/12564815/24820302/9b8cf4a0-1be8-11e7-8d8b-de0184587145.png)

Comparison of real raytrace (blue) with parabasal raytrace (orange).

![Prism](https://cloud.githubusercontent.com/assets/12564815/24831016/aedcb9d8-1c91-11e7-9ee1-2dcf4f3365b2.png)

Equal sided prism with blue and red light being dispersed.

![Isotropic GRIN medium](https://cloud.githubusercontent.com/assets/12564815/24837010/87ed06ae-1d2a-11e7-8794-bab44d618e4b.png)

Grin material with coordinate system tilted against global coordinate system.

![Rainbow Droplet](https://user-images.githubusercontent.com/12564815/28295078-7fcfed9c-6b5e-11e7-8710-13fce405dfe0.png)

Water droplet which bends the light of different wavelengths differently in order to create a rainbow.
The material data was obtained from https://refractiveindex.info by Mikhail N. Polyanskiy.

# Formulas

If you want to use formulas in issues or wikis, then the following example would be useful:

![equation](http://latex.codecogs.com/gif.latex?%5Cnabla%5Ctimes%20H%3D%5Cdot%7BD%7D%2BJ)

For generating the encoded URL, please use the http://www.url-encode-decode.com/ link.
But beware spaces get transformed into +, you need to substitute them by `%20` yourself.
Line breaks are possible to, just by inserting `\\`.

If you use python2 you may use the following code snipped

    import urllib
    s = urllib.quote(r'ds^2 = -c^2 dt^2 + dx^2 + dy^2 + dz^2\\ ds^2 = \eta_{\mu\nu} dx^\mu dx^\nu')
    print(s)

to get

![equation](http://latex.codecogs.com/gif.latex?ds%5E2%20%3D%20-c%5E2%20dt%5E2%20%2B%20dx%5E2%20%2B%20dy%5E2%20%2B%20dz%5E2%5C%5C%20ds%5E2%20%3D%20%5Ceta_%7B%5Cmu%5Cnu%7D%20dx%5E%5Cmu%20dx%5E%5Cnu)

If there is no python console available then you may use:

http://doc.pyschools.com/console

and type in the code given above there. Then copy the string printed by the print statement into the url http://latex.codecogs.com/gif.latex? right after the ?.