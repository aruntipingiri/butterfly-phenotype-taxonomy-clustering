# Butterfly Phenotype–Taxonomy Clustering Benchmark

This repository supports the experiments reported in:

**Self-Supervised Vision Embeddings Reveal Phenotype–Taxonomy Structure in Digitized Butterfly Collections**

The project provides a reproducible benchmark for taxonomy-free visual clustering of dorsal-view Nymphalid butterfly specimen images. It includes metadata, notebooks, run-level outputs, tables, and figures for reproducing the paper results.

## Repository contents

- `notebooks/01_generate_dinov3_embeddings.ipynb`: optional notebook for regenerating DINOv3 embeddings from images.
- `notebooks/02_reproduce_tables_and_figures.ipynb`: notebook for reproducing the paper tables and figures from released metadata and run-level outputs.
- `data/`: benchmark metadata without large image or embedding artifacts.
- `outputs/tables/`: paper-facing summary tables.
- `outputs/figures/`: paper-facing figures and qualitative visualizations.

## Data and embeddings

Large image files and precomputed DINOv3 embeddings are distributed separately through the data archive. Source images are redistributed only where permitted by the corresponding source licenses; otherwise metadata provides source URLs or occurrence identifiers where available.

## License notes

This repository contains author-written code, benchmark metadata, and reproducibility notebooks. DINOv3 is used as a frozen feature extractor. DINOv3 model weights are not redistributed in this repository and remain subject to the DINOv3 license.

Precomputed DINOv3 embeddings, when provided, are released as a separate artifact with an explicit DINOv3 attribution and license notice.
