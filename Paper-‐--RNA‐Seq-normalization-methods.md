# Overview

- [x] Read paper "Selecting between-sample RNA-Seq normalization
methods from the perspective of their assumptions"

# Duration
Expected: 30 min \
Actual: 25 min

# Notes
- Many RNA-seq normalization methods, and choosing the wrong one can cause issues in downstream results and create wrong results.
- Normalization is needed to account for things like length of gene, sequencing depth, and GC-content.

## Normalization by library size
- Remove sequencing depth issues by dividing by total number of reads
- Assumes the mRNA/cell is the same in each condition
- I.e. reads per kilobase per million mapped reads (RPKM) and FPKM
## Normalization by distribution
- Finds non-DE genes and normalizes based off of these
- Assumes technical effects change both DE and non-DE genes in the same way
- There is a symmetric amount of DE genes across conditions (up and down regulated)
- I.e. forces the distribution of genes based on quantile to be the same (Normalization by distribution)
- Or, PoissonSeq qhich iteratively tests for non-DE genes.
## Normalization by controls
- Wary of global increase in expression, this uses a control that has no DE for all conditions
- Controls only represent technical differences, not biological differences
- Housekeeping genes assume there is no DE in any condition, and can be normalized based off of these genes.
- Use synthetic spike-in controls that are not affected under investigations.
- Factor analysis of controls can help waive the issues with spike in controls.


# Conclusions and next steps
- There are various ways to perform RNA-seq normalization, and each one has their own assumptions.
- As I work with my own RNA-seq data, I should be careful to find the right nromalization method for my data.