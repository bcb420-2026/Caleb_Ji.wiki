# Overview
- [x] Basic Course prep
- [x] R basics
- [x] Bioinformatics basics

# Duration
Expected Duration: 4 hours \

Actual Duration: 5 hours


# Notes
## Basic Course prep
- Went over this before I started the journal. 
- Make sure to reference code properly
- Back up your files regularly!
- Make sure to be respectful to people online

## R basics
### Chapter 3
- Use `ls()` to see what is in the workspace
- Do not save workspaces!
- You can use `.Rprofile` to create startup commands.
### Chapter 4
- RNotebooks are basically Rmd files. Their use is to mix code and explanations, as well give an easy way to rerun code.
### Chapter 5
- Use `apropos()` to find functions based on a regex string.
### Chapter 6
- `%%` is the modulo operator
- `%/%` is integer division
- Put brackets around a statement to print the result as well.
### Chapter 7
- Scalars are 'atomic' values -- also just vectors of length 1
- use `typeof()`, `class()`, and `mode()` to find more about R variables and functions.
- R vectors are 1 indexed
- use `:` to generate ranges, use `seq()` to generate sequences
- negative number indexing excludes those values
- Use boolean vectors to subset (filter)
- if subset length is smaller than total length, it will repeat until total length achieved
- named vectors can be indexed by name
- You can add elements to a vector, even skipping indices! (R will fill with NA)
- Many operations are vectorized (don't need for loops)
- Some bugs may come from functions that can take in vectors or scalars (different functionality for both)
- `dim()` can change the dimension of a vector into a matrix
- also can use `rbind()`, `cbind()`, `matrix()` or `array()` to do this.
- 2 dim: [row, column]
- 3 dim: [row, column, z]
### Chapter 8
- `stringsAsFactors = FALSE` is important for read table, R would turn all strings into factors
### Chapter 9
- `list` can have many different data types and have non-atomic elements like objects and functions
### Chapter 10
- `order()` orders row indices by a specific column
- `grep()` selects the rows that matches a regex string
### Chapter 11
- `is.` something to check for stuff
- `&` and `|` for `and` and `or` and is vectorized
- `&&` and `||` is scalarized
- `ifelse()` is a compact if else statement and can be vectorized!
- `table()` function tabulates outcomes
- `seq_along` is better for looping over sequence vector because `0` would not run the loop.
### Chapter 12
- name your parameters in the functions
### Chapter 14
- `plot()`, `barplot()`, `hist()`, `boxplot()` are all great ways to plot data


# Conclusion and Next Steps

- Make sure to follow R coding guidelines. 
- Use this new information to work on course assignment on RNA data processing.
