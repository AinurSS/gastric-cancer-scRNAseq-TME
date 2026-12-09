# Single-cell atlas of the gastric cancer tumour microenvironment

Analysis code for the Frontiers Brief Research Report:

> **[ARTICLE TITLE]**
> Ainur Ashenova, [co-authors]. *Frontiers in [JOURNAL]* (submitted).

This repository contains the Jupyter notebooks used to integrate two public gastric cancer single-cell RNA-sequencing (scRNA-seq) datasets, **GSE183904** and **OMIX001073**. The notebooks also annotate the major cell types and analyse three compartments at higher resolution: **epithelial**, **myeloid** and **T/NK**. Each of those three ends with Hallmark gene set enrichment analysis (GSEA).

---

## Repository contents

| Notebook | Description | Main outputs |
|---|---|---|
| `01_main_dataset_processing.ipynb` | Loads both datasets and harmonises their metadata. Runs quality control for each dataset, merges them, normalises, selects highly variable genes (HVGs), runs PCA, Harmony batch correction, UMAP and Leiden clustering, and annotates the major cell types. | `GC_combined_final_full_genes.h5ad`, marker genes for each cluster, cluster composition by tissue (Supplementary Figures 1–2) |
| `02_Epithelial_Analysis.ipynb` | Subclusters the epithelial and enteroendocrine cells. Removes doublets and contaminating populations, re-integrates with Harmony and annotates gastric and intestinal epithelial lineages and states. Compares cell-type composition between tumour and normal/paratumour tissue. | `adata_epi_final1.h5ad`, epithelial marker tables (Supplementary Table 5) |
| `03_Myeloid_Analysis.ipynb` | Subclusters the myeloid cells and annotates monocytes, macrophages, dendritic cells, mast cells, and inflammatory, interferon-responsive and proliferating states. Compares composition between tumour and normal tissue. | `myeloid_clean_reclustered.h5ad`, myeloid marker tables (Supplementary Figure 3) |
| `04_TNK_Analysis.ipynb` | Subclusters the T and NK cells and annotates CD4/CD8, Treg, exhausted, MAIT, γδ T, NK, proliferating and interferon-responsive states. Removes myeloid/dendritic-cell contamination. Compares composition between tumour and normal tissue. | `T_NK_final_clean_annotated_subtypes.h5ad`, T/NK marker tables (Supplementary Figure 4) |
| `05_Epithelial_GSEA.ipynb` | Hallmark GSEA comparing each epithelial cluster against the other epithelial clusters | GSEA result tables and pathway dot plot |
| `06_Myeloid_GSEA.ipynb` | Hallmark GSEA comparing each myeloid cluster against the other myeloid clusters | GSEA result tables and pathway dot plot |
| `07_TNK_GSEA.ipynb` | Hallmark GSEA comparing each T/NK cluster against the other T/NK clusters | GSEA result tables and pathway dot plot |
| `html/` | HTML copies of every notebook with all outputs, for viewing without Jupyter | – |

**Run the notebooks in numerical order.** Notebook 01 produces the integrated object, notebooks 02–04 read it, and notebooks 05–07 read the final objects from 02–04.

---

## Data

The raw data are publicly available and **are not included** in this repository because of their size.

| Dataset | Source | Samples used | Cells before QC |
|---|---|---|---|
| GSE183904 | [NCBI GEO](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE183904) | 40 samples (primary tumour and normal) | 158,641 |
| OMIX001073 | [NGDC OMIX](https://ngdc.cncb.ac.cn/omix/release/OMIX001073) | 29 samples (tumour, paratumour and blood) from 10 patients | 166,533 |

Patient and sample details are in Supplementary Tables 1–3 of the article.

### Setting file paths

The notebooks were run on a high-performance computing cluster and contain **absolute paths**, for example:

```python
BASE_DIR = "/data/BCI-CRC/GC_Ainur_Ashenova/Datasets/OMIX001073-20-03"
INPUT_FILE = Path('/data/home/ha25064/Research Thesis/adata_epi_final1.h5ad')
```

Before running a notebook, change these paths to where you saved the downloaded data and want the outputs to go.

---

## Methods summary

| Step | Settings |
|---|---|
| QC (GSE183904) | 200 < genes per cell < 6,000 and mitochondrial reads < 10% |
| Highly variable genes | 3,000 genes (`batch_key="dataset"`) |
| Dimensionality reduction | PCA with 50 components; 30 used for the neighbour graph |
| Batch correction | Harmony (`harmonypy`) on patient and dataset |
| Clustering | Neighbour graph with 15 neighbours, Leiden resolution 0.4–0.5, UMAP |
| Marker genes | Wilcoxon rank-sum test (`scanpy.tl.rank_genes_groups`) |
| Pathway analysis | Preranked GSEA (`gseapy`) on the full Wilcoxon score ranking. Gene sets: `MSigDB_Hallmark_2020`; 1,000 permutations; gene set size 15–500; seed 42 |

The GSEA is **cluster-versus-rest** characterisation within each compartment. It is not a tumour-versus-normal comparison and does not make patient-level statistical inferences.

---

## Software requirements

The analysis was run with **Python 3.12.10**. Main packages:

- `scanpy`, `anndata`
- `harmonypy`
- `gseapy`
- `numpy`, `pandas`, `scipy`
- `matplotlib`
- `leidenalg`, `igraph` (needed for Leiden clustering)

Install them with:

```bash
pip install scanpy anndata harmonypy gseapy numpy pandas scipy matplotlib leidenalg igraph jupyter
```

The exact package versions are listed in `requirements.txt`.

Hardware: the integrated dataset has more than 300,000 cells. Notebook 01 needs a lot of RAM (64 GB or more recommended); an HPC node is the most practical way to run it.

---

## How to cite

If you use this code, please cite the article:

> [Full citation, to be added on publication]

and the archived code:

> Ashenova A. (2026). *[Repository title]* (Version 1.0) [Code]. Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX

---

## Licence

This code is released under the [MIT License](LICENSE).

## Contact

Ainur Ashenova – [email or ORCID]
