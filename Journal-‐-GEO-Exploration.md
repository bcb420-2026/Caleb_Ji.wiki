# Overview
- [x] pull the bookdown repo into your student repo as a subtree
- [x] change into that new directory
- [x] open the bookdown with docker
- [x] To render the book just run bookdown:render(".") --> make sure that your Rstudio console is in the right directory.  the working directory should be set to the current bookdown's home directory. 
- [x] Enter your notes in your journal.

# Duration
expected: 2 hours \
actual: 3 hours

# Notes
- Added the github book to my repository as a subtree. Make sure the github actions are done on my computer and not on docker.
- Rendering the book is easily done by knitting the `index.Rmd` (this way didn't have to change my working directory)
- A little confused on sql syntax. Use the `WHERE` operator as a filter in a dataframe.
- Use the `gse` table to find series data, use the `gsm` table to find sample data, use the `gpl` table to find platform data.
- The database was updated on March 2024. Newer experiments are not searchable through sql on the database.

# Conclusion and future steps
- It is powerful to work with sql databases to find good experiments.
- I will play around with this to find a good dataset for me to use in my future projects.