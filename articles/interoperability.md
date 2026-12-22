# Interoperability with SpatialExperiment and AnnData

Package maintainer R. Heller ([ORCID
0000-0001-8006-9742](https://orcid.org/0000-0001-8006-9742))

![cellspecR logo](figures/logo.svg)![cellspecR
logo](figures/logo-dark.svg)

During conversion to SpatialExperiment, the selected signal is retained
as the main assay and all raw measurements as an alternative experiment.
The conversion stores the images, channels, provenance and policy in
metadata.

``` r

if (requireNamespace("SpatialExperiment", quietly = TRUE)) {
  spe <- cs_as_spe(x, policy)
  dim(spe)
  y <- cs_from_spe(spe)
  identical(cs_measurements(x), cs_measurements(y))
} else {
  message("Install SpatialExperiment to run this section.")
}
#> Warning: replacing previous import 'S4Arrays::makeNindexFromArrayViewport' by
#> 'DelayedArray::makeNindexFromArrayViewport' when loading 'SummarizedExperiment'
#> [1] TRUE
```

AnnData conversion is optional and requires `anndataR`. The default
in-memory implementation runs in R and does not require a Python
runtime.

``` r

if (requireNamespace("anndataR", quietly = TRUE)) {
  result <- cs_as_anndata(x, policy)
  dim(result)
} else {
  message("Install anndataR to run this section.")
}
#> [1] 80  4
```
