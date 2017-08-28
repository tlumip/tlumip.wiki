# Background and Purpose

A typical output/request of SWIM is the travel patterns it produces.  SWIM has a tour based model for the travel component within SWIM, [PT](https://github.com/tlumip/tlumip/wiki/PT).  The tour based model produces synthetic trip and tour records for the entire model population for the average model day.  This results in around 20 million trip records for the base year, and nearly double (~40 million) for 20-30 year-out future years.  This rich dataset can be used to answer many questions, so knowing how to access it and summarize it can be very important.

# Example script

text

```r
# define scenarios to be pulled
dbs <- c("M:/swim2/Reference/outputs/Reference.db")
names(dbs) <- c("Reference")

# setup connection to SQLite
library(RSQLite)
m = dbDriver("SQLite")
```