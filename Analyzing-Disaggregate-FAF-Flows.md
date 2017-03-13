# Background

The [`CT`](https://github.com/tlumip/tlumip/wiki/CT) module creates discrete truck trips.  It creates these truck trips from two sources, [`FAF`] (http://faf.ornl.gov/fafweb/) and [`AA (Local)`](https://github.com/tlumip/tlumip/wiki/AA) results from within SWIM.  The FAF data represents Oregon in two zones; the Portland economic region (most of the valley, bigger than just Portland), and the remainder of Oregon.  Given the FAF's national scale, it does a much better job at estimating the commercial flows in and out of Oregon than SWIM could do, given that SWIM does not have the national level information contained within in it.  For these reasons, SWIM-CT relies on FAF for flows in and out of Oregon.  SWIM-CT also uses AA to create calculate truck trips that occur within the model boundary.

# Purpose

Because FAF is a trusted data set used across the country for a variety of transportation analysis questions, it is natural to want to gain information about how the FAF dataset is flowing across Oregon's road ways.  The process within CT takes the FAF dataset and disaggregates it to the SWIM zones (~3000), allowing for FAF flows to be modeled and analyzed along Oregon's roadways.  The process described below instructs how a SWIM user may pull out detailed FAF value and tonnage by commodity for a given link (repeat this process for as many locations you might be interested in).

## Step 1 - Run the select link process 
