
# cellspecR <picture class="cttir-readme-logo"><source class="cttir-logo-dark-source" media="(prefers-color-scheme: dark)" srcset="man/figures/logo-with-name-dark.png" /><img src="man/figures/logo-with-name.png" align="right" alt="cellspecR logo" width="120" height="139" /></picture>

<!-- badges: start -->

[![R-CMD-check](https://github.com/CTTIR/cellspecR/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/CTTIR/cellspecR/actions/workflows/R-CMD-check.yaml)
[![pkgdown](https://github.com/CTTIR/cellspecR/actions/workflows/pkgdown.yaml/badge.svg)](https://cttir.github.io/cellspecR/)
[![License:
MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Lifecycle:
stable](https://img.shields.io/badge/lifecycle-stable-green.svg)](https://lifecycle.r-lib.org/articles/stages.html#stable)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24426370.svg)](https://doi.org/10.5281/zenodo.24426370)
<!-- badges: end -->

`cellspecR` defines the `cellspec` 1.0 table contract for segmented
cells from multiplexed tissue images. It reads tool exports, validates
structure and semantics, and writes an integrity checked directory for
downstream analysis.

> **Status: 1.0.0.** Integrity corrections are listed in `NEWS.md`. The
> `cellspec` 1.0 specification and the package API are stable. Readers
> that `cs_formats()` marks as experimental may still change with the
> export formats of their tools. cellspecR is not yet on CRAN.

## Installation

``` r
# install.packages("pak")
pak::pak("CTTIR/cellspecR")
```

## Quick start

``` r
x <- cs_example()
print(x)
#> <cellspec> spec 1.0.0
#>   cells     80 in 2 images (2 samples)
#>   features  19: 16 intensity, 2 shape, 1 other
#>   markers   4: DAPI, CD3e, Pan-Cytokeratin, FOXP3
#>   pixel     0.5 um/px
#>   adjacency none
#>   source    simulate 1.0.0 (cellspecR simulator 1.0.0)
cs_validate(x)
#> <cellspec validation> 45 checks: 0 fail, 0 warn, 0 skip, 45 pass
#> pass 45 other checks

policy <- cs_signal_policy(
  marker = c("CD3e", "FOXP3"),
  compartment = c("cell", "nucleus"),
  statistic = "mean"
)
signal <- cs_signal_matrix(x, policy)
dim(signal$signal)
#> [1] 80  2

destination <- file.path(tempdir(), "cellspec-example")
cs_write(x, destination, overwrite = TRUE)
cs_verify(destination)
#>                        file
#> cells.parquet cells.parquet
#> cellspec.json cellspec.json
#> 1                      DONE
#>                                                                       expected
#> cells.parquet 67ca57b984c08b81087d62183e3602dac68637447b40f3a7bf0697bc98557994
#> cellspec.json 990e5555e66725fefc2bd165df7022ed3aa217ed2a47df2b57e654a33986cdb9
#> 1             a6fe4004b01506e040b1f276afdac06d70416451a31a9fbf598536be3509f9de
#>                                                                       observed
#> cells.parquet 67ca57b984c08b81087d62183e3602dac68637447b40f3a7bf0697bc98557994
#> cellspec.json 990e5555e66725fefc2bd165df7022ed3aa217ed2a47df2b57e654a33986cdb9
#> 1             a6fe4004b01506e040b1f276afdac06d70416451a31a9fbf598536be3509f9de
#>                 ok
#> cells.parquet TRUE
#> cellspec.json TRUE
#> 1             TRUE
y <- cs_read_cellspec(destination)
identical(cs_cells(x), cs_cells(y))
#> [1] TRUE
```

## What the package provides

- `cs_read()` and `cs_detect_format()` for tool exports, plus
  `cs_column_map()` for explicit generic tables.
- `cs_new()`, accessors, subsetting and compact print and summary
  methods.
- `cs_validate()` and `cs_feature_support()` for structural and signal
  quality checks.
- Parquet or exact text storage with a JSON sidecar, SHA-256 manifest
  and atomic staging through `cs_write()` and `cs_read_cellspec()`.
- Explicit signal policies, marker maps, object binding and tiled
  ownership.
- Optional conversion to `SpatialExperiment` and AnnData,
  quality-control plots and a local Shiny review app.

The package does not segment images, normalise signals, gate cells or
perform spatial statistics. It keeps the table contract and provenance
at the boundary between those tools.

## Review an export

``` r
shiny::runApp(cs_app(), host = "127.0.0.1")
```

Upload a CSV/TSV, gzip-compressed table or supported RDS export, choose
its format and pixel size where required, then select **Read**. Results
and downloads are cleared when inputs change or a read fails. Canonical
directories can be opened locally with
`cs_app(path = "path/to/cellspec-directory")`; a browser file upload
accepts one file, not a directory.

Canonical integrity checks include hidden files and refuse symbolic-link
members. Use a directory containing actual files for portable handover.
Checksums detect changes but do not authenticate who produced the data.
Writers recheck destination contents before replacement; coordinate
simultaneous writers externally because this is not a file-locking
protocol.

## Data and reproducibility

The bundled export in `inst/extdata/` is synthetic and contains no
patient data. Reader fixtures record their generator, header grammar and
SHA-256 in `tests/testthat/fixtures/README.md`. Examples do not access
the network.

## Citation

If cellspecR contributes to work you publish, please cite it:

> R. Heller, E. Chteinberg, H. Witte (2026). cellspecR: Read, Validate
> and Store Multiplexed Imaging Cell Tables. R package version 1.0.0.
> <https://doi.org/10.5281/zenodo.24426370>

The Zenodo DOI of the software is `10.5281/zenodo.24426370`.
`citation("cellspecR")` returns the entry for the installed version, and
`CITATION.cff` holds the same metadata for GitHub and reference
managers.

## Authors

- R. Heller (maintainer), Ulm University, ORCID
  [0000-0001-8006-9742](https://orcid.org/0000-0001-8006-9742)
- Emil Chteinberg, Ulm University, ORCID
  [0000-0002-9231-9291](https://orcid.org/0000-0002-9231-9291)
- Hanno Witte, Ulm University, ORCID
  [0000-0001-5767-7125](https://orcid.org/0000-0001-5767-7125)

## Contributing and licence

Contributions follow the [CTTIR contributing
guide](https://github.com/CTTIR/.github/blob/main/CONTRIBUTING.md). The
package is released under the MIT licence.

## Use of LLM tools

Where applicable, LLM tools were used for narrowly defined,
non-authorial tasks: copyediting, prose refinement, Markdown/LaTeX
formatting, boilerplate scaffolding (such as CI configurations and build
scripts), and code refactoring. Tools included [Chat
AI](https://kisski.gwdg.de/leistungen/2-02-llm-service/), the KISSKI
(GWDG) service, and self-hosted **Mistral Small (24B, Apache-2.0)**
served through a local **vLLM architecture** on an Ubuntu Linux
workstation with Intel processors and NVIDIA GPUs. Self-hosted use also
includes models that were further trained (fine-tuned) or weight-edited
in-house for specific tasks. All self-hosted models ran locally, with no
data sent to third parties.

All scientific claims, methodological choices, analyses, interpretations
and conclusions remain the authors' own. Where applicable, LLM-generated
material must be reviewed and revised before inclusion, and references
must be verified against their DOI, arXiv ID or ISBN.

Local software setup: vLLM with Python/PyTorch, plus R and RStudio.

## Branding

Editable R sources and regeneration instructions are in
[tools/branding](https://github.com/CTTIR/cellspecR/tree/main/tools/branding).
