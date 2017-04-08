Welcome to the pyrate wiki!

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

# Status of pyrate (according to email communication)

## Formulas

If you want to use formulas in issues or wikis, then the following example would be useful:

![equation](http://latex.codecogs.com/gif.latex?%5Cnabla%5Ctimes%20H%3D%5Cdot%7BD%7D%2BJ)

For generating the encoded URL, please use the http://www.url-encode-decode.com/ link.
But beware spaces get transformed into +, you need to substitute them by `%20` yourself.
Line breaks are possible to, just by inserting `\\`.

If you use python2 you may use the following code snipped

    import urllib
    urllib.quote(r'ds^2 = -c^2 dt^2 + dx^2 + dy^2 + dz^2\\ ds^2 = \eta_{\mu\nu} dx^\mu dx^\nu')

to get

![equation](http://latex.codecogs.com/gif.latex?ds%5E2%20%3D%20-c%5E2%20dt%5E2%20%2B%20dx%5E2%20%2B%20dy%5E2%20%2B%20dz%5E2%5C%5C%20ds%5E2%20%3D%20%5Ceta_%7B%5Cmu%5Cnu%7D%20dx%5E%5Cmu%20dx%5E%5Cnu)

## Unittests
Due to the growing complexity of the program we have to write some unittests for every functionality. 
Use the following external helper sites to assist improvement of the code

* [x] [Travis -- checks build and test passing of code](https://travis-ci.org/)
* [ ] [landscape -- checks code "health" via some metrics](https://landscape.io/)
* [x] [codecov -- checks how much of code is covered by unittests](https://codecov.io/)

Status: Travis CI, appveyor CI, Codecoverage available (Thanks @theinze!). Unit tests and smoke tests to be implemented.

Goal: 
* Develop unittests

Distant goal:
* Every change in the internal structure has to pass the unittests

## Aiming
Status: pyrate kann für objektseitig endlich konjugierte Systeme nach einem paraxialen ABCD-Modell in die Pupille zielen.

Ziel:
* Entwicklung eines Pilot-Strahl-Konzepts und Anpassung der bisherigen Funktionen auf das neue Konzept
* Unterstützung unendlich konjugierter Systeme 

Fernziel:
* Option für iteratives (langsames) Zielen mit echten (nicht-paraxialen) Strahlen für Systeme mit Pupillenaberration
* Konzept für Systeme mit Vignettierung

## Optimierung
Status: Die optimierbaren Variablen mögen pickles nicht.

Ziel:
* finale Festlegung der Objekt-Struktur zur Durchreichung der optimierbaren Variablen an den Optimierer
* Damped least square Verfahren, Festlegung einer optimalen default-Dämpfung
* zuverlässige und robuste Optimierung; Der Optimierer soll so gestaltet sein, dass "typische" Merit-Funktionen in möglichst vielen Fällen ein gut konditioniertes Optimierungskriterium darstellen.

Fernziel:
* komplexe Optimierungs-Strategien und globaler Optimierer (soft genetic, evolutionary, data base, neuronal network, ...)


## Speichern und Laden von Objektiven
Status: pickles mag die optimierbaren Variablen nicht

Ziel:
* Lösung, die sowohl Optimierung als auch speichern ermöglicht und die Python-Design-Philosophie möglichst wenig verletzt, also wenig C++ Pointer Zeug enthält.
* Idealerweise nur mit mainstream-Paketen wie numpy; Diese werden mit sehr hoher Wahrscheinlichkeit in ein paar Jahren noch unterstützt und auf neue python-Versionen gehoben


## Asphären
Status: Bisher nur Kegelschnitte möglich

Ziel:
* Entwicklung eines iterativen Verfahrens zur Schnittpunkt-Berechnung von Geraden mit Asphären
* Implementierung einer Mutterklasse für Asphären 
* Implementierung polynomielle Asphäre

Fernziel:
* Implementierung verschiedener Asphären- und Freiform-Beschreibungen
(Forbes mild & stark, polynomielle Freiform, Zernike sag, ... )
* Linearkombinationen? Grundform + Abweichung1 + ...



## Solves, Pickups, und Zwangsbedingungen
Status: 
* Abstrakt implementiert (Pickup mit Funktion und External mit Funktion)

Ziel:
* Konzept zur Übergabe von Zwangsbedingungen an den Optimierer
* Bereitstellung häufiger solves als fertige Funktionen

Konkretisierung:
* Die aktuellen Pickus halten dann Vorgaben streng ein und koennen auch vom Optimierer verwendet werden
* Das fuehrt zu ggf. zu instabilen Meritfunktionen
* Besser Pickups weich als constraints mit Lagrange-Multiplikatoren implementieren



# Some Ideas
...

## Local Coordinates
* Implemented it in a typical sequential design manner
* Is an aimAt function useful? YES it is. :-)

## Optimizer
### ClassWithOptimizableVariables / OptimizableVariable
* Is there any possibility to simplify it (i.e. to use it like: `opt.AddVariable("blub", value=10.0); print(opt.blub)`)?

## User interface
These ideas should simplify the user-pyrate interaction. This means they should simplify the extraction of
data from the optical system, the feed back of data into the system, and maybe in a distant future simplify
the interaction with the FreeCAD interface. :-)

### ExaminationClass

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


