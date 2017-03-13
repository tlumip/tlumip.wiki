# Background

The [`CT`](https://github.com/tlumip/tlumip/wiki/CT) module creates discrete truck trips.  It creates these truck trips from two sources, [`FAF`] (http://faf.ornl.gov/fafweb/) and [`AA (Local)`](https://github.com/tlumip/tlumip/wiki/AA) results from within SWIM.  The FAF data represents Oregon in two zones; the Portland economic region (most of the valley, bigger than just Portland), and the remainder of Oregon.  Given the FAF's national scale, it does a much better job at estimating the commercial flows in and out of Oregon than SWIM could do, given that SWIM does not have the national level information contained within in it.  For these reasons, SWIM-CT relies on FAF for flows in and out of Oregon.  SWIM-CT also uses AA to create calculate truck trips that occur within the model boundary.

# Purpose

Because FAF is a trusted data set used across the country for a variety of transportation analysis questions, it is natural to want to gain information about how the FAF dataset is flowing across Oregon's road ways.  The process within CT takes the FAF dataset and disaggregates it to the SWIM zones (~3000), allowing for FAF flows to be modeled and analyzed along Oregon's roadways.  The process described below instructs how a SWIM user may pull out detailed FAF value and tonnage by commodity for a given link (repeat this process for as many locations you might be interested in).

# Analysis Steps

## Step 1 - Identify the model link(s) of interest
First, open up either the input Visum network version file at "inputs\t0" or open up a resulting Visum network, which has auto and truck volumes at - "outputs\ year of choice \ "NT_PATHS.ver".  Note that t0 is 1990 for SWIM, so t20 is 2010. Also Note that "NT_PATHS.csv" is suggested as it is the final period run for the day in SWIM, and therefore the field "DAILY_VOL_TOTAL" is populated.  This is the field one would typically want to use to understand what type of traffic has been modeled in SWIM across the network (volumes by period can also be reviewed). After reviewing the network, make note of the From-To node number combinations for the link(s) of interest.

## Step 2 - Run the select link process in SWIM
Take the link From-To numbers from Step 1 and code them in the "selectLinks.csv" file found in "inputs\t0", example:

| FROMNODE | TONODE | DIRECTION | STATIONNUMBER |
|----------|--------|------------|---------------|
| 29684 | 29469 | IN | 1_NB |

(Note that Direction can be either IN or OUT, it doesn't matter for a single link location, and Station number can be any identifier meaningful to the analysis - I like to use a number and a direction, as shown in the example).

It is important to be aware that truck flows must be extracted one location at a time, so even though the input file "selectLinks.csv" is designed to work with multiple locations, for this analysis only one location at a time may be coded.

After the selectLinks.csv file is updated, the user needs to navigate to "model\config\tsteps.csv".  Alter the file so that only select link is to be run.  And update the year to the year or years of interest:

| Year | SL - Generate Select Link Data |	SL - Append Select Link To Trips|
|----------|--------|------------|
| 20 | 1 | 1 |
