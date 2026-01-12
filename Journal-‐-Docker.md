# Overview
- [x] Create your own Docker image built from the course base docker image
- [x] Add additional libraries to the image:
- [DESeq2Links to an external site.](https://bioconductor.org/packages/release/bioc/html/DESeq2.html)
- [pheatmapLinks to an external site.](https://cran.r-project.org/web/packages/pheatmap/pheatmap.pdf)
- [enrichplotLinks to an external site.](https://bioconductor.org/packages/release/bioc/html/enrichplot.html)
- [x] Create a container with your Docker image
- [x] Use your image to create a basic RNotebook that does the following-
- create a 5 by 10 matrix of random integers
- define column names as cond1, cond2, cond3, cond4, cond5, ctrl1, ctrl2, ctrl3, ctrl4, ctrl5
- define row names as gene1, gene2, gene3 ...
- Compute the fold change for each gene.
- [x] Push your Docker file and your basic RNotebook to your github repo

# Expected duration
2 hours
Actual duration: 1.5 hours

# Notes
1. Pulled the docker image successfully
2. Confused on how to add packages to the image: I needed to create a dockerfile that builds off of the base-image, so I could add extra commands that installs the packages. I did this through the command line (didn't know how to do it through the desktop app).
3. Created the container easily
4. Was confused by the naming of RNotebook. I assumed it was an R markdown file.
5. Created the random number matrix. Got confused with DSeq2 data matrix configurations, their documentation was difficult to read with not usable vignette. Data must be converted to `DESeqDataSetFromMatrix`, with a coldata metadata which describes each columns condition, as well the results must be converted by the `results` function to get a readable result.
6. When linking folder to github repository, had to reconcile changes between the different branches before pushing. Used: `git config pull.rebase true` and followed it with `git pull`. 

# Conclusion
- Successfully used docker to create a new image, use the container to code in R, use an R package to process data, and linked folder with github.

# Next steps
- Continue to use the container to build more analyses and store the progress on github.
