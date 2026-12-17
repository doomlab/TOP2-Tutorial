# Data

Data files for the *R* (`synthpop`) and JASP (`jaspSyntheticData`) tutorials in `manuscript.Rmd`.

## Source

The data come from the Psychological Science Accelerator's Trolley Problem Multilab Replication (PSA006): <https://github.com/bencebago/PSA-006-Trolley-problem>

## Files

| File | Contents | Original or synthetic |
|---|---|---|
| `psa006_trolley.csv` | Full PSA006 data (27,502 rows, 145 columns). Input for the *R* tutorial. | Original |
| `trolley_reduced.csv` | Reduced version of `psa006_trolley.csv` for analysis: real participants, 3,495 rows, 5 variables. Input for the JASP synthesis. | Original |
| `jasp_01_synthesis.jasp` | JASP file for the synthesis step and regression on the original data. Stores a copy of `trolley_reduced.csv`. | Contains original data |
| `jasp_01_synthesis.html` | Exported JASP results from the synthesis step and regression on the original data. | Results only |
| `trolley_synthetic_jasp.csv` | Synthetic dataset created in JASP (3,495 rows, 5 variables). | Synthetic |
| `jasp_02_regression.jasp` | JASP file for the regression on the synthetic data. | Synthetic |
| `jasp_02_regression.html` | Exported JASP regression results. | Results only |

## Variables in the 5-variable datasets

| Variable | Description |
|---|---|
| `trolley_1_rate` | Moral acceptability of the footbridge pole dilemma (1 = completely unacceptable, 9 = completely acceptable) |
| `util_score` | Mean of the nine Oxford Utilitarianism Scale items (1 = strongly disagree, 7 = strongly agree) |
| `Region` | World region (Eastern, Southern, Western) |
| `Age` | Age in years |
| `Gender` | Male or Female |

## Note on `.jasp` files

A `.jasp` file stores a full copy of the loaded dataset. When the original data cannot be shared, share the synthetic CSV and the exported `.html` results, not the `.jasp` file built on the original data. The `.jasp` files may also record file paths and names from before the files here were renamed.
