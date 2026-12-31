# Spatially Resolved Epithelial–Immune Heterogeneity Identifies an Endometriosis Subtype with Molecular Features of Endometriosis-Associated Ovarian Cancer 

Iacobelli, V. #, Mastrantoni, L. #, Alivernini, S. et al. Spatially resolved epithelial–immune heterogeneity identifies an endometriosis subtype with molecular features of endometriosis-associated ovarian cancer. *npj Precis. Onc.* (2026). https://doi.org/10.1038/s41698-026-01829-9

\# Equal contribution.

## Study overview

Clear cell and endometrioid ovarian carcinomas may arise from endometriosis, and
some endometriosis lesions show a cancer-like PD-L1 expression pattern. We used
GeoMx spatial transcriptomics to profile epithelial cells (PanCK), T cells (CD3)
and macrophages (CD68) in samples from 14 patients with simple endometriosis (SE),
endometriosis with cancer-like PD-L1 expression (ECLE), atypical endometriosis
(AE), endometrioid carcinoma (EC) or clear cell carcinoma (CCC).


## Contents

```
Functions_GitHub/   R Markdown notebooks 01-22 and R code
DATA_INPUT/         sample annotation, patient covariates, immunohistochemistry,
                    multiplex immunofluorescence counts, macrophage profile matrix
```

## Data

The raw GeoMx files of the 165 AOIs retained after quality control are on GEO
(GSE316381). Before running the notebooks, prepare them as follows:
1. **DCC files:** unzip the `.dcc.gz` files, remove the `GSM..._` prefix from the
   file names and put them into `DATA_INPUT/dccs/`
   (e.g. `GSM9451183_DSP-1001660013638-C-A02.dcc.gz` becomes
   `DSP-1001660013638-C-A02.dcc`).
2. **PKC file:** remove the `GSE316381_` prefix, compress the file as `.zip` and put
   it into `DATA_INPUT/pkcs/` (e.g. `Hs_R_NGS_WTA_v1.0.pkc` inside
   `Hs_R_NGS_WTA_v1.0.zip`).
   
All other inputs are in `DATA_INPUT/`.

## Running

Requires R (analyses run with R 4.6.0) and the Bioconductor/CRAN packages
loaded in `Functions_GitHub/Setup.R`. `14_Trajectory` also needs
SeuratExtend, which sets up its own Python environment for Palantir.

From `Functions_GitHub/`:

```r
source("Run_All.R")   # all notebooks, in order
```

Notebooks 01-05 build the objects used by the others. Results are written to
`OUTPUT/`.

## Notebooks

| Notebook | Content | Output |
|---|---|---|
| 01_Preprocessing | GeoMx import, QC, LOQ, filtering | Supp. Fig. 2 |
| 02_SPE_Preparation | SpatialExperiment object | |
| 03_Batch_Correction | TMM, RUV4 | Supp. Fig. 3 |
| 04_Seurat_Preparation | Seurat objects, PCA, UMAP | |
| 05_Deconvolution_Preparation | As 03, for deconvolution | |
| 06_Cohort_Summary | AOI summary, immunohistochemistry | Fig. 1b-d, Supp. Tables 2 and 3B |
| 07_Segment_Markers | Segment markers | Fig. 1e |
| 08_PanCK_PCA | PCA, correlation | Fig. 2a-b, Supp. Table 4 |
| 09_PanCK_Clustering | Clustering resolutions | Supp. Fig. 4 |
| 10_DGE_PanCK_Endometriosis | ECLE vs SE, ECLE vs AE | Fig. 2c-f |
| 11_DGE_PanCK_Endometriosis_Sensitivity | Adjusted for menstrual phase, COC | Supp. Fig. 5 |
| 12_DGE_PanCK_Cancer | Carcinoma vs SE and vs ECLE | Fig. 3 |
| 13_PanCK_Signatures | One-vs-all genes, module scores | Fig. 4 |
| 14_Trajectory | Palantir pseudotime and fates | Fig. 5 |
| 15_DGE_PanCK_Cancer_vs_Adjacent | Cancer vs adjacent epithelium | Supp. Fig. 6 |
| 16_DGE_CD68 | CD68+ ECLE vs SE, ECLE vs AE | Fig. 6a-b |
| 17_Deconvolution_CD68 | Macrophage subtypes | Fig. 6c-e, Supp. Fig. 7 |
| 18_DGE_CD3 | CD3+ ECLE vs SE, ECLE vs AE | Supp. Fig. 8 |
| 19_Deconvolution_CD3 | T-cell subtypes (safeTME) | Fig. 6f-h, Supp. Fig. 9 |
| 20_DGE_Bulk_ECLE | All AOIs, ECLE vs SE + AE | Fig. 7a-d |
| 21_Opal | Multiplex immunofluorescence | Fig. 8b, 8e |
| 22_Source_Data | All source data | `Source_Data.xlsx` |

## License

- **Code** (`Functions_GitHub/` and everything not listed below): [MIT License](LICENSE).
- **Data** (`DATA_INPUT/annotation/`, `clinical/`, `IHC/`, `opal/`): [CC BY-NC 4.0](LICENSE-DATA), free for non-commercial use with citation of the original publication.
- `DATA_INPUT/reference/` is derived from Tan et al. and keeps the terms of that dataset.

## Connected papers

If you found this work interesting, you may also like:

1. Mastrantoni, L., Camarda, F., Parrillo, C. et al. Gene actionability according to the ESMO Scale for Clinical Actionability of molecular Targets (ESCAT) in No Specific Molecular Profile (NSMP) endometrial cancer. *ESMO Open* **10**, 105755 (2025). https://doi.org/10.1016/j.esmoop.2025.105755
2. Trozzi, R., Salvi, M., Karimi, M. et al. Deciphering brain metastasis in epithelial ovarian cancer: multimodal analysis and potential biomarkers. *npj Precis. Onc.* **10**, 83 (2026). https://doi.org/10.1038/s41698-025-01206-y
3. Camarda, F., Mastrantoni, L., Parrillo, C. et al. Actionable mutations in early-stage ovarian cancer according to the ESMO Scale for Clinical Actionability of molecular Targets (ESCAT): a descriptive analysis on a large prospective cohort. *ESMO Open* **10**, 104090 (2025). https://doi.org/10.1016/j.esmoop.2024.104090
4. Nero, C., Trozzi, R., Persiani, F. et al. *POLE* mutations in endometrial carcinoma: Clinical and genomic landscape from a large prospective single-center cohort. *Cancer* **131**, e35731 (2025). https://doi.org/10.1002/cncr.35731
