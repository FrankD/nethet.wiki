## Todo

* Improve plotting functions of networks 
* DiffNet: implement edge importance

## Structure Vignette

* generate heterogeneous network data
* use net.cv.glasso to get network
* show some plots of networks: scatter, usual network plot using library(network) (plot.2networks in auxfunc.R), dotplot
* DiffNet (assess significance of network differences); use generate.2networks to get networks with overlap; apply DiffNet (under H0) and (under HA)
* GGMGSA
* MixGlasso
* Extension: DiffRegr

Useful Link: [Creating Bioconductor packages in RStudio](http://www.bioconductor.org/developers/how-to/buildingPackagesForBioc/#creating-packages-rstudio)

## Open Questions

* Should we rename some functions to have uniform naming conventions? _Yes, at some point_

## Possible Additional Features

* Option to remove/merge highly correlated variables prior to mixglasso estimation. _Yes/No (later)_
* How about a `predict` function for mixglasso that fits new unobserved datapoints to the closest cluster?

## Convention function names

* use small letters
* separate words by a underscore "_" (example: diffnet_multisplit); use the "." only for generic functions, e.g. plot.diffnet
