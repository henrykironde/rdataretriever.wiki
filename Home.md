Welcome to the rdataretriever wiki!

Developer Note:

Make sure you don't have instances of rdataretriever installed.

```R
remove.packages("rdataretriever")
getwd()
setwd("~/Documents/GitHub/rdataretriever")
install.packages("DBI")
install.packages("RPostgreSQL")
install.packages("RSQLite")
install.packages("reticulate")
install.packages("devtools")
update.packages(ask = FALSE, checkBuilt = TRUE)
library(reticulate)
library(devtools)
library(DBI)
library(RPostgreSQL)
library(RSQLite)
library(reticulate)
library(devtools)
install.packages(".", repos = NULL, type="source", quiet = FALSE, verbose = TRUE)
devtools::check()
roxygen2::roxygenise()
devtools::test()
devtools::check(force_suggests = FALSE)
devtools::document()
print(sessionInfo())
installed.packages()
#updateR()
?Sys.getenv()
.libPaths()
```


