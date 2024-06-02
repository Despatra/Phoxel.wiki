## Features
Visual Enhancements
* Explicit Light Sampling (ELS)
* Global Illumination (GI)
* Non-Screen-Space Reflections
* Fresnel's Law

Performance Enhancements
* DDA Based Voxel Tracing
* Beam Optimization

Raster Rendering
* Averaged Texture Color and Specular Storage (Non-Screen-Space Reflections an GI)
* Binary Search Based Parallax Occlusion Mapping (POM)
* Normal Mapping
## Basic Information
This is essentially a more detailed explanation of the information found in "About" in the shader settings page

Quality
* The shader profiles have been set such that you get a decent performance to quality ratio, but there are some other ways. One of the best alternatives is to increase your `max framerate` value found in the video settings to anywhere above 80. This way you can turn up `Temporal Accumulation` in the shader settings and get much less of a blur effect, I have found that if you can get your frame rate above 80 and set `Temporal Accumulation` to 2-4 that works pretty well.
* Setting Your `Light Samples` Variable in the Shader Settings to any multiple of `3` as of the most recent release of the shader will allow the it to clean up an `explicitly traced lights` by tracing to each one directly, rather than randomly sampling. This leads to nice even lighting for `ELS`.
* POM can have really bad artifacts sometimes. To fix this set your `Parallax Samples` to 6 or 7, then turn up or down `Parallax Steps` until the artifacts are handleable or gone. And don't worry too much about the performance impact, as due to the way the algorithm is built turning up `Parallax Steps` mainly affects the first few tests, and `Parallax Samples` if turned too high won't change anything. so you shouldn't see much of a performance impact