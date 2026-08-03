# CVNH Ten-Genus Butterfly Benchmark

This dataset contains the final ten-genus dorsal-view benchmark used in the CVNH 2026 paper:

Self-Supervised Vision Embeddings Reveal Phenotype--Taxonomy Structure in Digitized Butterfly Collections

## Contents

- `images/`: benchmark specimen images organized by genus
- `cvnh_10genus_metadata.csv`: specimen metadata and relative image paths
- `cvnh_10genus_metadata.parquet`: parquet version of the same metadata

## Dataset size

The benchmark contains 11,821 dorsal-view specimen images from ten Nymphalid genera.
The image files occupy approximately 1.38 GB on disk, with an average image size of 122.78 KB.

## Source pool

The larger 189,541-image dorsal archive served as the source pool for benchmark construction.
This release contains only the final ten-genus benchmark used in the experiments.

## Notes

Image redistribution rights may vary across contributing collections. Metadata includes source URLs or collection identifiers where available.
DINOv3-derived embeddings, if released separately, are subject to compatibility with the DINOv3 license.
