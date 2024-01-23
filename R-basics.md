Putting it here in case I forget: \
I need to cd into course folder, then run: `docker run -e PASSWORD=changeit \
  -v "$(PWD)":/home/rstudio/projects -p 8787:8787 \ risserlin/bcb420-base-image:winter2024-arm64` \
Then, go to `http://localhost:8787/`

## R specific commands
Running `library()` gives me a whole list of Packages in library ‘/usr/local/lib/R/site-library’. \
Running `search()` gives me a subset that is currently loaded in the console \
Typing `<alt>-<up-arrow>` shifts a line (or selected block) up or down, while holding `<alt>` while selecting things allows you to select columns. \

I had cloned the R project from github \
I successfully installed the seqinr package that was not installed previously \
Running `seqinr::words(3, c("A", "G", "C", "U"))` gives all 3 character permutations given the alphabet list provided. \
aaindex is the list of 544 physicochemical and biological properties for the 20 amino-acids. \

## Collections
* Vector (all elements same type); List (any types)
* Matrix (many vectors, all same type); Dataframe (many lists, can be any type)
* Creating df: 
`original_df <- data.frame( 
   Name = c("John", "Alice"), 
   Age = c(25, 30), 
   Married = c(TRUE, FALSE) 
)` 

This creates a dataframe with columns Name, Age and Married, with two rows, one for John and one for Alice.
* Adding row to df: `updated_df <- rbind(original_df, new_row)`
* Adding column to df: `original_df$new_column_name <- new_column` 

## Subsetting
### Basic
* `dat[sample(1:N, 3), 1:3]` gets: 3 random rows from 1 to N of the first three columns 
* `dat[-1, c(1,4)]` gets: all rows except the first, of the first and fourth columns 
* `dat$X1[1:3]` gets: the first three rows of the 'X1' column
* `dat[order(dat[ , 2]), ]` gets: all rows, ordered by the values in the 2nd column (of all columns) 
### Logic
* `dat[dat[ , 4] > 0 & dat[ , 5] < 0, ]` gets: all rows where 4th and 5th column are both > 0 (of all columns) 

Note to use single `$` (and) or `|` (or) to give vectorised output (TRUE FALSE TRUE FALSE) and avoid short-circuiting (stops at a FALSE)!
* `dat[apply(dat[ , 4:8], 1, function(x){all(x < 0.5)}), ]` gets: all rows that return TRUE for the function(x) (i.e. all columns' values in the rows < 0.5 
* `length(tf$seqLen > tf$seqLen[tf$name == 'abc'])` gets: the number of rows where their seqLen is greater than the seqLen of abc's
### Regex 
* `grep("^[a-z]", dat[ , 3])` gets: _the positions of_ all rows of the third column that STARTS with a lowercase alphabet (a-z)
* `grepl("[^a-z]", dat[ , 3])` gets: _a logical vector of_ all rows of the third column that contains anything that IS NOT a lowercase alphabet (a-z) `(i.e. FALSE FALSE TRUE TRUE FALSE)`
* `dat[grep("^[a-z]", dat[ , 3])]` gets: all rows of the third column that contains anything that STARTS with a-z
* `colnames(dat)[grep("^X", colnames(dat))]` gets: all colnames that start with X
* `unlist(strsplit(tolower(s), split = "")` splits a string (or a vector of strings) into a vector of individual characters 

## License
[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)
