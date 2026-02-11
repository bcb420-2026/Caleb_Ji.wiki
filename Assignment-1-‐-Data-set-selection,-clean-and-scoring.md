# Overview
- [x] Select a dataset
- [x] Clean data
- [x] Normalize data
- [x] Differential Gene expression
- [x] Interpret results

# Duration
Expected: 6 hours \
Actual: 8 hours


[https://bcb420-2026.github.io/Caleb_Ji/A1_Caleb.html](Assignment page)


# Dataset selection
- There's a lot of datasets on GEO. Filtering to 2024 so that my results do not get clogged with 2026 results that I can't access on the R sql database
- Searching for tumor related series on GEO, making sure the goal is clear (simple control and test samples) as well as having a manageable amount of samples. Making sure I understand the premise is important.
- My first dataset did not have a publication associated with it oops!
- Now making sure the GEO accessions I find have publications associated with them.
- Trying a new one for breast cancer -- hopefully its good.
- The breast cancer one did not have the data to download. Third time's the charm with brain cancer. 
- One weird thing that happened was that the downloaded file was labeled `.tsv.gz` bit it was not a `.gz` file, as the readr could not read it. Once I changed it to `.tsv` and readr did not auto decompress, it worked. 

Final dataset:
[https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE253362](GSE253362)


[https://pubmed.ncbi.nlm.nih.gov/39901019/](Paper)

# Cleaning data
- Choosing to use the `edgeR` package and represent my data in a DGE list (hopefully this works well.)
- Some issues with passing dataframes into the strip ensembl version functions, the issue being that even `DGE[["genes"]]` is a dataframe still.

- I will remove all genes with no hgnc mapping

- Only one gene ensembl id is mapped two two HGNC gene symbols: `ENSG00000230417`. 
- They are both LINC: `LINC00595`, `LINC00856`. These are different names for the same thing. In [https://www.genecards.org/cgi-bin/carddisp.pl?gene=LINC00856](genecards), `LINC00856` has `LINC00595` as its alias, but the opposite is not true. Therefore I am choosing `LINC00595` to represent them both

- I will combine all genes that map to the same hgnc symbol by adding up their counts. This is because they should not be counted independently.

# Normalize data
- Since I am using the `edgeR` package, I chose to use TMM with cpm normalization. My data is simple RNAseq data, so it should work well.
- Normalization did not change much in the quartile box plots, but created more apparent separation between lowly and highly expressed genes.

# Differential expression
- I decided to keep going with edgeR, and use the QLF test
- There were a lot of differentially expressed genes, many being oncogenes and tumor suppressors.
- I decided to ensure that they have a log fold change of at least 1, or -1, to be significant
- Tried just labeling the top genes w.r.t the FDR, but missing a lot of genes with high fold change but lower FDR.
- Changed the y-axis of the volcano plot from p-value to FDR to make the significance line more accurate.


- Not sure if it is possible to have a figure title on a heatmap...
- Many oncogenes and tumor suppressors as the top differentially expressed genes!


# Conclusion and next steps

A smooth and repeatable process to find differential expression was created. 
Continuing with gene set analysis would provide more insight into the results.



