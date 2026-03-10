# Overview

- [ ] Run thresholded gene set analysis
- [ ] Interpret results
- [ ] Run non thresholded gene set analysis 
- [ ] Plot results on cytoscape
- [ ] Interpret results

# Duration
Expected: 10 hours\
Actual: 

# Thresholded gene set analysis
- Note: compiling R notebook as child in other notebook works, but I need to put quotes around the file name. 
- Trying to use the gprofiler2 r package, will compare the results from that with the website.
- Thinking about using both gprofiler and enrichr to test the differences
- Unfortunately, Enrichr is harder to understand and interpret, without clear ways to access the numbers.
- Exploring DAVID because it has the most citations and is still supported by cytoscape
- However, DAVID is hard to interpret and not familiar with me.
- Sticking with g:profiler, there is an r-package, and the website has the best intuitive graphical interface.
- g:profiler, although published many years ago, is still being updated regularly: last updated Sun Jun 15 2025

- Running g:profiler with all significantly DE genes.
- Initial thoughts: a lot of things to do with cell cycle/mitosis/DNA/mRNA processing. 
- Trying bader lab's Sep 1, 2025 gmt gene set list
- Not the easiest to interperet
- Does not separate into groups, so everything is lumped into section.


# Non-thresholded gene set analysis
- Using GSEA. 
- Tried fgsea to make it faster and easier to run with modifications, as it is scriptable
- Does not conform to GSEA output file to be added to cytoscape...
- 




# Conclusions and next steps