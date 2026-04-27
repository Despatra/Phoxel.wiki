### This is essentially a more detailed explanation of everything you can find in the shaderpack

## About


## Pathtracing
Max Bounces
> The maximum number of times a path can bounce around the scene before stopping, a path will stop reflecting if: it hits nothing (sampling the sky), the amount of light coming from that direction is under some threshold, or it has reached the max number of reflections set by this shader value

Light Samples
> How many times to sample light sources directly at each intersection, more accurately, the number of shadow rays we send out at each intersection, each shadow ray tests if a random point on a semi-random light in the scene is occluded

Fog Samples
> How many points we sample light in the current volume, the current volume being most commonly the atmosphere

## Post Processing
Temporal Accumulation
> Max number of frames we accumulate across time, using previously rendered frames as more samples. currently will lead to blurring, especially on moving objects

Depth of Field
> Blurs the screen at points considered out of focus