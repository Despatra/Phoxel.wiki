## Release Alpha 0.0.1
> Released May 16th, 2024
>
> First release, which is only available to patrons. Released soon after the bare minimum was working, so it has few features.
>
> +Voxelization
>
> +Explicit Light Sampling for the sun, moon, and handheld lights
>
> +Used Beam optimization (using the rasterized image as the first intersection)
>
> -Many things were treated as full blocks which led to some strange artifacts.
>
> -Uses vanilla lighting for block lights
>
> -Incorrect entity rendering.
>
> -Handheld lights are limited
## Release Beta 0.1.0
> Released May 23rd, 2024
>
> Fixed entity rendering, and un-voxelized many partial blocks, first publicly available release.
>
> +Fixed entity rendering
>
> +Working settings menu
>
> +Very basic denoiser added
>
> -Settings menu was unorganized
## Release Beta 0.2.0
> Released May 23rd, 2024
>
> Added LabPBR support, reflections, and cleaned up the menu.
>
> +LabPBR support
>
> +Reflections
>
> +Colored GI
>
> +Clean menu with useful information
>
> -Poor texture handling, which led to *very* flickery textures and reflections
>
> -SeusPBR still unsupported, leading to strange results when used