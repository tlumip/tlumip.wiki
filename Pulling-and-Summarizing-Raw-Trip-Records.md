# Background and Purpose

A typical output/request of SWIM is the travel patterns it produces.  SWIM has a tour based model for the travel component within SWIM, [PT](https://github.com/tlumip/tlumip/wiki/PT).  The tour based model produces synthetic trip and tour records for the entire model population for the average model day.  This results in around 20 million trip records for the base year, and nearly double (~40 million) for 20-30 year-out future years.  This rich dataset can be used to answer many questions, so knowing how to access it and summarize it can be very important.

The example snippets of r script below help show how to gain access to the trip records and provide examples for how to filter and summarize the information.

# Example script

The first step that needs to be completed (before a data can be pulled), is for the SWIM scenario(s) of interest to be [run](https://github.com/tlumip/tlumip/wiki/running-scenarios).  Assuming that has been completed, the analyst then needs to identify the scenario(s) of interest and the specific years of interest.  SWIM scenarios typically contain 10 years with travel demand model data (SWIM runs for 30 years, every third year runs the travel component).  Pulling and analyzing detailed trip tables (records) for every year is typically not warranted, so the analyst will typically need to sort through the SWIM run to determine a specific year or years of interest and pull trip records for just those years.  See, [Assessing Local Land Use Growth Patterns](https://github.com/tlumip/tlumip/wiki/Assessing-Local-Land-Use-Growth-Patterns) for instructions on how to pull land use growth patterns.  That information can/should be used to pick the correct years for further analysis.

This first step specifies the location of the scenario and the year of interest.  Note that the model runs in reference to the original build year of 1990.  So the starting year (time zero) is "t0".  2016 in the example below can be found in the output folder "t26".

```r
# first identify the scenario / year of interest
# in this case the reference scenario, year t26 (2016)
dataDir <- "L:/D_Copy/swim2/Reference/outputs/t26"
```

Once the scenario and year are identified the following lines can be used to pull in the three trip tables of interest.  For those less-familiar with SWIM; [PT](https://github.com/tlumip/tlumip/wiki/PT) runs a short-distance travel ([SDT](https://github.com/tlumip/tlumip/wiki/PT#short-distance-travel-sdt)) and a long-distance travel([LDT](https://github.com/tlumip/tlumip/wiki/PT#long-distance-travel-ldt)) component.  The model handles each of these types of travel separately, and therefore the output (trip tables) are found in two different files which need to be summarized and assessed separately.