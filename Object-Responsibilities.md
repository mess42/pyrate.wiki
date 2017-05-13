# Responsibility of different objects

## RayBundles, RayPaths

* Always in global/root coordinates
* Can convert their content into some local coordinate system (TODO)

## Surfaces, Materials, Apertures, surShapes

* All functions provided eat arguments which are in the respective local coordinate system
* If there is any conversion needed, ask raybundle to do it (TODO)
* This means also that only functions which eat raybundle/raypath should need to convert to/from global/root coordinates
* Sometimes it is necessary to transform between local coordinates: then the respective classes should do that, but without introducing changes into the interface and without mingling the hierarchy. (I.e. Surface lies over Apertures and surShapes)

## Hierarchy

* OpticalSystem consists of BackgroundMaterial, many OpticalElements, can trace an initial RayBundle through system
* OpticalElements consists of Surfaces and Materials (with their respective connection), can trace an initial RayBundle through element; for sequential raytrace: one RayBundle is equivalent to one Surface-Material-Surface transfer; TODO: OpticalElements know the actual material transfer, therefore they should be responsible for calculating Fresnel coefficients
* Surfaces know surShapes and Apertures; finalize raytrace by appending last point on RayBundle and making rays outside of aperture invalid (intersect; calls surShape intersect)
* Materials propagate RayBundle (nextSurface known); reflect and refract at boundaries (actualSurface known)
