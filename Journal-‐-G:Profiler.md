# Overview

- [x] Run through gprofiler and answer the following questions

# Duration
Expected: 15min\
Actual: 15min

# Questions
1. What is the top term returned in each data source?
- For GO: Immune System Process
- For Reactome: Immune System
- For Wiki Pathways: TYROBP Causal Network in Microglia
2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)
- For GO Immune System Process: 2871 genes
- For Reactome Immune System: 2085 genes
- For Wiki Pathways TYROBP Causal Network in Microglia: 60 genes
3. How many genes from our query are found in the above genesets?
- For GO: 291 genes
- For Reactome: 217 genes
- For Wiki Pathways: 27 genes

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?
- Yes that changed my results drastically. It removed all the large gene sets.
- GO's top term is antigen processing and presentation
- Reactome top term is Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell
- Wiki Pathways is TYROBP causal network in microglia

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?
- Immunoreactive because of the immune gene set enrichment.
6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?
- GO: response to stimulus, response to stress, cellular response to stimulus.

# Conclusions and next steps
- Using this tool, I can easily find gene set enrichment. This way I am able to see what pathways are enriched for in my differential expression analysis.

