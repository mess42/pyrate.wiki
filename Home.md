## Introduction

Welcome to the pyrate wiki! This wiki is intended for posting status updates,
new ideas, some screenshots, and maybe some introductory documentation.

Pyrate is a program for scientific optical lens design. It is planned as a
scripting library which could be used to easily set up an initial optical design,
optimize the appropriate variables, review the results, and do some analysis.

We decided to use FreeCAD (https://freecadweb.org) as a graphical front end.
Due to our last refactor the GUI functionality is broken at the moment.

For the underlying physical stuff, please read the fundamental manual. :-)

To reproduce some of the following screenshots you may just play around a bit
with the demo files in the ~~main~~ demos directory: `~/pyrate$ python -m demos.demo_optimize`.

For setting up your own system, you may use one of our convenience functions
```python
import pyrateoptics

components = [
	(
         {"shape": "Asphere", "curv": 0.01, "cc": -1.0, "coefficients": [0.0, -0.001]},\
         {"decz": 10.}, None, "s1", {"is_stop": True}
    ),
	(
         {"shape": "Biconic", "curvx": 0.001, "curvy": -0.01},\
         {"decz": 20., "tiltx": 0.1}, None, "s2", {}
    ),
    (
         {"shape": "LinearCombination", "list_of_coefficients_and_shapes":
             [(1.0, {"shape": "ZernikeFringe", "normradius": 10, "coefficients":[0., 0., 0., 0., 0.0, 0.0, 0, 0, 0.0]}),\
             (1.0, {"shape": "Conic", "curv": 0.01, "cc": -1})]\
         },\
         {"decz": 20., "tiltx": 0.1}, None, "s3", {"is_mirror":True}
    )
]

(s, rt) = pyrateoptics.build_simple_optical_system(components, name="s")
# Notice: It is always a good idea to provide names for systems, elements and components.
# There is also a convenience function for rotationally symmetric systems `build_rotationally_symmetric_system`.

tiltx_s2 = s.elements["stdelem"].surfaces["s2"].rootcoordinatesystem.tiltx
tiltx_s3 = s.elements["stdelem"].surfaces["s3"].rootcoordinatesystem.tiltx
tiltx_s3.changetype("pickup",
                    functionobject=(
                            FunctionObject("f = function=(lambda x: -x)", ["f"]),
                            "f"),
                    args=(tiltx_s2,))
s.rootcoordinatesystem.update()
# Setting tiltx of s3 as -tiltx of s2 via pickup and update coordinate systems afterwards.
# Notice that the FunctionObject needs two arguments: the source code and the list of functions
# to be read from dict, while functionobject keyword needs a tuple where the FunctionObject is
# refered together with the function used for the pickup. There you have the opportunity to define
# one FunctionObject for several pickups or other things were functions are needed (i.e. GRIN media).

pyrateoptics.listOptimizableVariables(s, maxcol=30)
# Lists optimizable variables (the identifiers are keys to a dict which collects them all).

pyrateoptics.draw(s)
# This function can get a list of raypath argument to draw rays.
```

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

## Formulas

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