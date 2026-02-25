# Overview

- [x] Obtain gene rank files
- [x] Run GSEA and answer questions

# Duration
Expected: 30 min\
Actual: 20 min

# Notes

1. Explain the reasons for using each of the above parameters.
- Maximum gene set size removes a lot of the large and generic gene sets. Since these are large, they usually get a lot of significance, but they are so generic that they cannot be properly interpreted for functionality.
- Minimum gene set size removes the very small gene sets that might be 100% enriched by chance. These are usually too specific, or not fully fleshed out gene sets that should not be considered.
- Gene set permutation allows for the p-value testing of GSEA, which provides the statistical likelihoods and signficance of our results.

2. What is the top gene set returned for the Mesenchymal sub type? 
The top gene set for the Mesenchymal sub type is `Hallmark Epithelial Mesenchymal Transition` from msigdb.
- P-value of 0
- FDR of 0
- ES of 0.86
- NES of 2.55
- 56% of genes were in its leading edge (85 genes)
- Top gene associated with this gene set is FBN1, a core gene to create microfibrils for connective tissues.

3. What is the top gene set returned for the Immunoreactive subtype? 
The top gene set for the Immunoreactive sub type is `Hallmark Interferon Alpha Response` from msigdb.
- P-value of 0
- FDR of 0
- ES of -0.85
- NES of -2.93
- 72% of genes were in its leading edge (59 genes)
- Top gene associated with this gene is gbp4, a gtpase that regulates innate immunity.


# Conclusions and next steps
- This analysis pipeline of non-thresholded gene-set enrichment analysis is highly applicable to my assignment.
