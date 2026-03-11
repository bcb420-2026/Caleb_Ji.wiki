# Overview

- [x] Run thresholded gene set analysis
- [x] Interpret results
- [x] Run non thresholded gene set analysis 
- [x] Plot results on cytoscape
- [x] Interpret results

# Duration
Expected: 10 hours\
Actual: 12 hours

[Rendered page link](https://bcb420-2026.github.io/Caleb_Ji/A2_Caleb.html)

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
- It has very nice visuals that I can use right off the bat

# Cytoscape
- Some difficulty getting the right files downloaded and imported to enrichment map
- Accidentally formatted files wrong and cytoscape did not tell me! They just assumed some columns were what they were not
- There are a lot of networks! How can I properly organize them all.
- I am trying to use legend creator to make the legends but I am having difficulty on customizing it
- Thankfully I found a good tutorial online to help me customize the legend.
- Cytoscape is very slow.

# Interpretation
- Interestingly, there's not that much of a difference between the two analyses even though ORA had way less genes.
- It seems that many things are very biologically engrained




# Conclusions and next steps
- I have some very interesting results, some because there is no real change when change is expected.
- This should be polished up and produced into a formal presentation

