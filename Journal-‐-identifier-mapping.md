# Overview

- [ ] Add the folder to the repository
- [ ] Read through the bookdown
- [ ] Complete exercises

# Duration
Expected: 2\
Actual: 1.5

# Notes
- ensembl should be mapped to hgnc, this specifies the commonly used gene name, and it removes a lot of non-gene ensembl ids
- Make sure to check what ids are not getting mapped to ensure that you are not doing something wrong
## Completing exercises
- "GSE119732" has id columns that contain ensembl ids and version suffixes
- The first 20 ids all have a `.`, thus all are versioned genes
- `strip_ensembl_version` did not work  properly for some reason. This was because I only used one bracket [] when getting the id column, but that returns a data frame and not a string vector, meaning the function got confused.
- Ensembl is always out of order!!!
- "GSE122380" has id columns that do not have version suffixes! 
- We do not need to strip the version suffixes!
- This would have been way easier if I just changed the geo param at the top of the worked examples R.



# Conclusions and next steps
- I can pull and access data from geo as well as ensembl to do proper mapping.
- I should use notebooks so that I can run a script with different parameters easily.
- I will use this in the assignment.
