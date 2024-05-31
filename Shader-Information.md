# Features
## Path Tracer
### Visual Enhancements
* Traced Lights - These are lights the shader knows the location of, so it directly traces to the light rather than hoping it bounces into it
* Global Illumination (GI)
* Non-Screen-Space Reflections
* Fresnel's Law
### Performance Enhancements
* DDA Based Voxel Tracing
* Beam Optimization
## Raster Rendering
* Averaged Texture Color and Specular Storage (Non-Screen-Space Reflections an GI)
* Binary Search Based Parallax Occlusion Mapping (POM)
# Information
(Much of the information in this category can be found in the shader under "About")
## Quality
* Setting Your `Light Samples` Variable in the Shader Settings to `3` will allow the shader to clean up `traced lights`
* POM can have really bad artifacts sometimes. To fix this set your `Parallax Samples` to 6 or 7, then tweak `Parallax Steps` until the artifacts are gone