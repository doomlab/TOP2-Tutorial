# From TOP 2015 to TOP 2025: Updated Transparency Standards and a Tutorial for Creating Synthetic Data

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24803318.svg)](https://doi.org/10.5281/zenodo.24803318)

[Erin M. Buchanan](https://orcid.org/0000-0002-9689-4189) (Harrisburg University of Science and Technology) and [Savannah C. Lewis](https://orcid.org/0000-0002-9948-1195) (University of Alabama)

ORCID: Buchanan, <https://orcid.org/0000-0002-9689-4189>; Lewis, <https://orcid.org/0000-0002-9948-1195>

This repository holds the manuscript source, data, and supplemental files for the paper. It describes the 2025 revision of the Transparency and Openness Promotion (TOP) Guidelines and gives a tutorial on creating synthetic data with `synthpop` in *R* and the `jaspSyntheticData` module in JASP.

## Contents

| Path | Contents |
|---|---|
| `manuscript.Rmd` | Manuscript source, including the *R* analyses |
| `manuscript.pdf` | Rendered manuscript |
| `data/` | Original and synthetic data, JASP files, and exported JASP results (see [data/README.md](data/README.md)) |
| `figures/` | Screenshots used in the manuscript |
| `tables/` | TOP Guidelines tables and the script that reads them |
| `references.bib`, `r-references.bib` | References |

## Reproducing the manuscript

1. Open `TOP2-Tutorial.Rproj` in RStudio, or set this folder as your working directory.
2. Install the packages:

   ```r
   install.packages(c("papaja", "synthpop", "rmarkdown"))
   ```

3. Install a LaTeX distribution if you do not have one, for example with `tinytex::install_tinytex()`.
4. Render the manuscript:

   ```r
   rmarkdown::render("manuscript.Rmd")
   ```

The manuscript was prepared with R 4.5.3, `papaja` 0.1.4, `synthpop` 1.9.2, and `rmarkdown` 2.32.

## JASP tutorial

The JASP steps use the `jaspSyntheticData` module, version 0.2.0 (<https://doi.org/10.5281/zenodo.23078460>). The JASP results in the manuscript are entered from the exported output in `data/`; rendering the manuscript does not rerun JASP.

## Data source

The original data come from the Psychological Science Accelerator's Trolley Problem Multilab Replication (PSA006): <https://github.com/bencebago/PSA-006-Trolley-problem>. Please cite that project if you reuse the data.

## License

The material created for this project is released under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0; see [LICENSE](LICENSE)). The PSA006 data, including the reduced version in `data/`, come from the source above and remain subject to its terms.
