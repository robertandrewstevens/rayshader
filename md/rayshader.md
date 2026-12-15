rayshader
================
Robert A. Stevens
2019-05-31

<https://github.com/tylermorganwall/rayshader/blob/master/README.Rmd>

![](volcano_r_small.gif)

Overview
--------

**rayshader** is an open source package for producing hillshaded maps of elevation matrices with raytracing and spherical texture mapping.

Installation
------------

    # To install the latest version from Github:
    # install.packages("devtools")
    devtools::install_github("tylermorganwall/rayshader")

Functions
---------

![](ray_small.png) ![](sphere_small.png) ![](imhof_small.png) ![](amb_small.png) ![](lamb_small.png) ![](alltogether_small.png)

Rayshader has five functions related to hillshading:

-   `ray_shade` uses user specified light directions to calculate a global shadow map for an elevation matrix
    -   By default, this also scales the light intensity at each point by the dot product of the mean ray direction and the surface normal
    -   Also implemented in function `lamb_shade`, this can be turned off by setting `lambert=FALSE`
-   `sphere_shade` maps an RGB texture to a hillshade by spherical mapping
    -   A texture can be generated with the `create_texture` function, or loaded from an image
    -   `sphere_shade` also includes 7 built-in palettes: "imhof1", "imhof2", "imhof3", "imhof4", "desert", "bw", "unicorn"
-   `create_texture` programmatically creates texture maps given five colors: a highlight, a shadow, a left fill light, a right fill light, and a center color for flat areas
    -   The user can also optionally specify the colors at the corners, but `create_texture` will interpolate those if they aren't given
-   `ambient_shade` creates an ambient occlusion shadow layer, darkening areas that have less scattered light from the atmosphere
    -   This results in valleys being darker than flat areas and ridges
-   `lamb_shade` uses a single user specified light direction to calculate a local shadow map based on the dot product between the surface normal and the light direction for an elevation matrix

-   `add_shadow` takes two of the shadow maps above and combines them, scaling the second one (or, if the second is an RGB array, the matrix) as specified by the user

Rayshader also has two functions to detect and add water to maps:

-   `detect_water` uses a flood-fill algorithm to detect bodies of water of a user-specified minimum area

-   `add_water` uses the output of `detect_water` to add a water color to the map
    -   The user can input their own color, or pass the name of one of the pre-defined palettes from `sphere_shade` to get a matching hue

And two functions to display and save your maps:

-   `plot_map`: Plots the current map. Accepts either a matrix or an array

-   `write_png`: Writes the current map to disk with a user-specified filename

-   `plot_3d`: Creates a 3D map, given a texture and an elevation matrix
    -   You can customize the appearance of the map, as well as add a user-defined water level

All of these functions are designed to be used with the magrittr pipe `%>%`.

Usage
-----

We use another one of rayshader's built-in textures - "desert":

![](rayshader_files/figure-markdown_github/unnamed-chunk-3-1.png)

`sphere_shade` can shift the sun direction:

![](rayshader_files/figure-markdown_github/unnamed-chunk-4-1.png)

`detect_water` and `add_water` adds a water layer to the map:

![](rayshader_files/figure-markdown_github/unnamed-chunk-5-1.png)

And we can add a raytraced layer from that sun direction as well:

![](rayshader_files/figure-markdown_github/unnamed-chunk-6-1.png)

And add ambient shade:

![](rayshader_files/figure-markdown_github/unnamed-chunk-7-1.png)

Rayshader also supports 3D mapping by passing a texture map (either external or one produced by rayshader) into the `plot_3d` function.

![](rayshader_files/figure-markdown_github/unnamed-chunk-8-1.png)

Saved file:

![](preview1.png)

You can also easily add a water layer by setting `water = TRUE` (and setting `waterdepth` if the water level is not 0). You can customize the appearance and transparancy of the water layer via arguments to `plot_3d`. Here's an example loading bathymetric/topographic data of Monterey Bay, CA:

![](rayshader_files/figure-markdown_github/unnamed-chunk-9-1.png)

Saved file:

![](preview2.png)
