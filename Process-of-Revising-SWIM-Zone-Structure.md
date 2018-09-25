# So You've Decided to Revise the Zones in SWIM

Hopefully you didn't come to this decision lightly.  A lot of work and endlessly complicated steps are now in your future.  You might be saying, "well, why don't we simplify the process, and make it easier".  Good thought my friend, that's what I said too. 

Under the Gen2 SWIM version, land use data (zonal data) was spread out over a seemingly endless number of differing input files with differing formats.  The very idea of changing the zone structure was laughable and never attempted under Gen2.  A lot of thought and energy went into properly capturing all the input files that were related to zone attributes and changing their storage to a single location in SWIM 2.5 (where we stand today).  Therefore, a user can currently go to the SWIM version file (typically for the starting year, t0, but any network year will work), and review all ~160-170 [zone attributes](https://github.com/tlumip/tlumip/wiki/Coding-Network-Revisions).

For people (like myself) with travel demand modeling experience, you might think, "Great! I have all the information I need, right in one place.  What's the issue?"  Unfortunately, as I found out too, SWIM is complicated.  Like, really complicated.  At the heart of the complication is SWIM's land use model [AA](https://github.com/tlumip/tlumip/wiki/AA).  In a travel demand model, when you change the zone structure, you are really changing the land use inputs (givens) to a travel model.  In the case of SWIM, you can edit the zones and re-tabulate the ~160 zone attributes, but that's just the beginning.  You then need to ensure that all associated files are consistent with your overall changes and that the calibration of AA has not been impacted.  That leads us to two levels of complicated that you can head down:
  - Only impacting zones at the "alpha" level (transportation model) level
  - Making zone changes that impact both the alpha and the beta (land use model) level zones

The steps are still more complicated than you might initially anticipate either way you choose, but there are more details to be aware of if impacting the beta level (land use model) zones in addition to just the alpha.  Before you go any further with editing zones, make sure you are aware of some of the SWIM basics.  I would start with the [Coding Network Revisions Page](https://github.com/tlumip/tlumip/wiki/Coding-Network-Revisions) and then build from there.

## Steps to Update Zones When Isolating Changes to Just the Alpha Level

A good way to work towards improving SWIM while trying to avoid opening [Pandora's box](https://github.com/tlumip/tlumip/wiki/AA) is to leave beta zones unaltered and just work on refining the zone structure within each Beta zone; editing the alpha zone level.  Working at just the alpha zone level, and keeping the beta zone information as-is removes a fair amount of the complication but it doesn't fully simplify the process.  Those who attempt will still need to work through:
  - Saving existing zone data (for zones that aren't altered)
  - Keeping zone totals unchanged at the beta zone level 
  - Rebuilding the alpha (and possibly beta) zone structure for all years with SWIM network (version) files
  - Re-tabulate and load all zone attributes
  - Updating the alpha connectors for all years with SWIM networks.
  - Updating and iterating seed skims until stable
  - Updating other "seed" zonal inputs that deal with information by zone

While this is a lot of work, there are several good reasons to consider these steps:
  - Helping urban models nest properly in SWIM zones,
  - Finding SWIM zones that are too big or too small to be represented properly,
  - Finding a SWIM zone that simply cannot be fixed by connector placement.

The following sections will walk through the steps to modify SWIM zones at the alpha zone level.

### Saving Existing Zone Data 

Prior to any zone edits the original zone attributes need to be saved, example - “ZoneOrigAttributes.csv”.  Additionally, the connector “net” file (example, “Orig_Connector.net” and "Orig_ZoneCoordinates.csv") and the zone centroid coordinates need to be saved out.  This is done because a large percentage of the zones will likely not get altered in any zone revision, and saving out the original information will make it easier to add in revisions while retaining much of the network (zones) unchanged.

Here is the top three rows example for "Orig_ZoneCoordinates.csv":

| $ZONE:NO | XCOORD   | YCOORD  |
|----------|----------|---------|
| 1        | 754548.8 | 1381558 |
| 2        | 755783.8 | 1381248 |
| 3        | 756201.4 | 1383425 |

### Revising Alphas While Keeping Beta Totals Unchanged

Step one, take a breath in.. and out.  Now that you have fresh oxygen, you can start hacking the existing alpha zone structure.  For me, I chose to use existing shapes (like urban model zones) to split alpha zones.  I used the "Split Polygons" function in ArcMap.  
  - First you turn the polygons you want to split with into polylines with Data Management Tools -> Features -> Feature to Line.  Note that sometimes I had to hand extend the polylines I wanted to split with, to properly extend fully across the alpha zone I intended to split.
  - The user then selects the series of polylines that they intend to represent the new boundary for the split alpha zone. and uses the "Split Polygons" button in ArcMap.  This is an advanced function and requires a higher end license, for ODOT that means, Programs -> ArcGIS -> ArcGIS administrator -> Desktop -> choose “Advanced (ArcInfo) Concurrent Use.  Remember to set the license back to "Basic (ArcView) Concurrent Use" when you are done using the advanced features.

For help in splitting alpha zones, I would typically have census or employment density maps, road networks, or geographic figures (like rivers) in the background to help choose the best lines to split on.  If I felt a feature like a river was the best place to split.  I would turn that river shape into a polyline (if it wasn't already a line) and select that line to split the alpha zone.

While completing the splits one also needs to renumber the new alpha zones that are created.  To do this, I had a full list of all existing alpha zone numbers in use and would choose new alpha zone numbers accordingly (based on numbers that were available).  I kept a table on the slide to reference which old alpha zone numbers were split into which new alpha zone numbers.  This was very helpful in re-calculating zonal attributes and helped keep a good accounting as the process got more complicated, which it does immediately in the following steps.  Additionally, a master list should also be kept, here is an example that was titled "TextRecrodOfZoneChanges.txt" and will appear in script snipets below (this file was used to identify which zones need new information; new zone attributes, new connectors, new zone centroids):

```txt
# Alphas to remove
Rm <- c(#4001,4004,4010,4011,4026,4071,4072,4073,4093,4094,4096,4140,4141, # halo cut
        3068,3076,3069,3058,3059,3063,3066,3065,3070,3906,3910,3902,2913,2159, # combined list
        2917,2902,2904,2939,2935,2916,2936,2941,2937,2947,2943,2948,2949,2183,
        3909,2923,2919,2933,2928,2924,2931,2932,2801,2813,2814,2808,2803,2575,
        2809,2081,2079,3276,2083,2651,2649,2629,2623,2626,2606,2635,2636,303,
        2625,2612,2152,2142,2128,2127,2133,2135,2013,1387,2673,2880,2171,
        3848,3819,3816,3898,2844,3847,3241,3193,3291,3273,2864,2645, # Beta merges  
        2818,3055,2338,1470,2670,2861,2846,2779, # Remove the hand moved betas

        # From readme  (shape edited in some way, so data needs to be re-calc-ed)
        3054, #duplicates 2846,1470,2338,2670,2818,2844,3193,3241,3273,3291,3819,3816,3847,3848,3898
        2971,2772,2800,2802,2807,3071,3907,2856,2848,2423,2121, #duplicates 2846,2848,2645,2861,2864
        1319,2190,2297,2674,2273,2972,2867,2598,2759,2756,2781,2765,2758, #duplicates 2772,2781,2780
        2774,2766,1724,1729,2777,2778,2275,2776,2768,2767,2008,1731,2761,1826,1730, #duplicates 2774
        1824,1827,1725,1726,1727,2747,2748,2751,2752,2753,2750,2749,1716,1708, #duplicates 1724,1729
        2717,2718,2713,2757,2006,2007,2721,2727,2725,2711,2729,2730,2715,2716,2760,2676,
        2678,2684,2695,2712,2719,1704,2672,2734,2733,2697,2969,2683,2688, #duplicates 1708,2695,2676
        2700,2701,2702,2699,2706,2708,2732,2735,2709,2710,2707,2704,2703,2690,2691,2692,
        2705,2679,2680,2681,2682,2862,2860,3007,3011,3010,3009,3003,3008,2986,2989,3006,
        3004,3001,2968,3000,2998,2999,2995,2996,2997,2994,2993,2992,2990,2983,2985, #duplicates 2969
        2982,2981,2984,2987,2976,2977,2978,2980,2979,2966,2964,2965,2875,2874, #duplicates 2867,2972
        2866,2870,2314,2312,2313,2311,2080,2075,2613,2622,2621,
        2780, # one more special case (see Rn above), where the zone was re-numbered, but then edited so extremely, that it needed to be re-worked entirely
        3040, # extra zone from the Alpha zone to New Beta and 
        535,521,553,537,538,1290,1291,1292,281,282,283,285,273,2256,2299, #SplitZones
        1559,1588,2896,2838,2830,2877,2881,3860,2878,2696,2893,2973,2974, #SplitZones
        3062,3075,3060,3064,3057,2907,2899,2901,2910,2918,2905,2911,2915,2945,2934, # the following rows identified combined zones
        2946,2942,2950,2953,2921,2920,2926,2925,2929,2930,2820,2806,2804,2082,2077,
        2084,2630,2627,2632,2624,2605,2607,2610,2150,2134,2126,2132,2136,1392,2879,
        2172,2158,2182,2576,302,
        2285:2290,2292:2296, # woodburn zones 2297 already covered in beta zone edits above
        3840,3056,3067,3277) # additional zones impacted in Pendelton edits
```

Spiting Alpha zones is the easiest edit that can be made.  The total information is known for all zonal attributes within that alpha, the only thing left to do is determine the percentage of each attribute that goes to each new zone.  The problem starts to become increasingly complicated if split zones need to be merged into other splits of other alpha zones, which is a pretty likely case given the size and existing shaping of the SWIM zones.

The process is similar as is laid out above, however now two alphas (or more) are getting split and then pieces of each are getting merged together.  A separate table was kept to keep a record of how each alpha zone sections were being combined versus split.  As opposed to trying to keep track of what percentage needed to come from which zone to another zone, these zones were marked as needing a total re-calculation of attributes, versus a simple split.  The full totals for the total model area for each attribute were still held true, but all manipulated zones (beyond just getting split) were tagged with a full re-allocation, to be distributed within the model area (untouched zones retained all their attributes).

Besides tracking merged zones in a different way; additional zone attributes also need to be considered when merging sections of alpha zones:
  -  Beta
  -  PUMA
  -  County
  -  ALD regions

Basically, one needs to verify that the process of merging alpha zones isn't going to accidentally create new regions, districts, or aggregations working at higher levels of the model... unless you really mean to.

### Rebuilding the alpha (and possibly beta) zone structure for all years with SWIM network (version) files

After all the zone edits have been made and finalized in ArcGIS (or whatever software is being used to manage the zone boundary revisions), the changes will need to be brought back into Visum (the network and input management software for SWIM).  It's typically not just as simple as deleting the previous zones (alpha) and main zones (beta) layers in Visum and importing the revised shapefiles; although those are the basic steps.  Before that delete and import can occur (for both the alpha and beta zone layers), the alpha layer needs to be checked, the beta layer needs to be re-built from the revised alpha zone layer, and the resulting beta zone layer needs to be checked.  The example script below does this layer creation and basic checking (cleaning and checking is also completed in ArcGIS manually).  Here are some of the steps that the provided script below completes:

  - Ensuring that all zones have numbers
  - Ensuring that no zone numbers are repeated
  - Verifying that the total number of zones is the anticipated amount
  - Ensuring that none of the alpha (and then the creation of the beta layer) have mutli-part elements in the polygons - no overlaps or holes.
  - The script also provides examples of edits that can be documented and made in R as opposed to by hand in ArcGIS.

After these steps are completed either manually or with something like the script provided below, then the old zones and main zones can be deleted in Visum and the new alpha and beta shapefiles can be imported as zones and main zones into the Visum version files for all the reference networks (however many different networks exist for the different time periods; currently just 2010 and then a 2016+, but soon there will at least be a third future network).  

Important reminder - the external station series is the 5000 series in the alpha zone layer.  Unless the intention is to alter the external stations, when zones are being deleted from the given Version file, filter the zones so that the 5000 series (zones greater than or equal to 5000) are kept (not deleted).  The development and import process laid out in these steps is only focused on the internal zones (4999 and less).

Also note that the script pulls in a SWIM shapefile and an attribute csv that are not included here - however the path to where they sit on ODOT's "6420Only" drive is provided for those within ODOT.  An example of the "SplitZonesRecord.csv" that is called into the script is shown down in: [Updating and iterating seed skims until stable](https://github.com/tlumip/tlumip/wiki/Process-of-Revising-SWIM-Zone-Structure#updating-and-iterating-seed-skims-until-stable).  However, note that the example provided just shows the format.  The actual file used in the example script has many more zones identified.

```r
# 3-29-17
# This script is a record for how the zone revisions (in the alpha zone layer) were used to create a new Beta zone layer.

library(rgeos)
library(rgdal)

a <- readOGR(dsn="//s6000e/6420only/Statewide/Tools/SWIM/SWIM_2_5/ModelBuild/CalibrationWork/2017_reducedHalo_NetworkAndSkims/Revised_Alpha", layer="NewAlpha")

# Update fields taken from GIS
a@data <- a@data[,c("OBJECTID","NO","Shape_Area")]
names(a@data)[3] <- "AREASQFT"

# verify that no zone numbers are repeated, max should be = 1
max(table(a@data$NO))
# verify no NA's, sum should be zero
sum(is.na(as.numeric(a@data$NO)))

# verify no multi point polgons exist
table(unlist(lapply(a@polygons,function(x) length(x@Polygons)))) # all zones should have one part

# read in pre-existing data and linkages to new zones
atts <- read.csv("ZoneOrigAttributes.csv", as.is=T)
# get rid of combined zones:
atts <- atts[!atts$NO %in% c(3068,3076,3069,3058,3059,3063,3066,3065,3070,3906,3910,3902,2913,2917,2902,2904,2939,2935,2916,2936,2941,2937,2947,2943,2948,2949,3909,2923,2919,2933,2928,2924,2931,2932,2801, 
                             2813,2814,2808,2803,2809,2081,2079,3276,2083,2651,2649,2629,2623,2626,2606,2635,2636,2625,2612,2152,2142,2128,2127,2133,2135,2013,1387,2673,2880,2171,2159,2183,2575,303),]  
# beta zone merge list
atts <- atts[!atts$NO %in% c(3848,3819,3816,3898,2844,3847,3241,3193,3291,3273,2864,2645),]  

# remove numbers for zones hand moved
atts <- atts[!atts$NO %in% c(2818,3055,2338,1470,2670,2861,2846,2779),]
for(i in 1:8) atts[atts$NO==c(3818,3855,3838,3870,3873,3861,3846,2780)[i], "NO"] = c(2818,3055,2338,1470,2670,2861,2846,2779)[i]

# shift "NO" to rownames
rownames(atts) <- atts$NO

# need to hand switch a handful of Beta zone tags so that we don't create multi-part beta zone shapes
atts["2138","BZONE"] <- 2139 # was 2134
atts["2122","BZONE"] <- 2123 # was 2122
atts[atts$BZONE==2122,"BZONE"] <- 2145 # shifting to the centered zone on the correct side of the bay
atts["1043","BZONE"] <- 1000 # was 1025
# I don't like this solution for Beta 2009 (Astoria-Warrenton), but it's the best I have right now
atts[c("2009","2010"),"BZONE"] <- 2011 # was 2009
atts[atts$BZONE==2009,"BZONE"] <- 2019 # shifting to main Warrenton Zone

# Woodburn hand shift
atts["2285","BZONE"] <- 2286 # was 2283
atts["2289","BZONE"] <- 2287 # was 2288

# check Beta count, should be 517 (518 - 13 = 505, but plus 12 externals = 517
length(unique(atts$BZONE))  #517

# linkage from old zones to the new splits
Splits <- read.csv("SplitZonesRecord.csv", as.is=T)
# Only capture new zone numbers
Splits <- Splits[Splits[,1] != Splits[,2],1:2]
# verify that none of the new zone numbers exist in the previous zone system
Splits[as.character(Splits[,2]) %in% rownames(atts),]
# duplicate all split rows
sum(!as.character(Splits[,1]) %in% rownames(atts)) # needs to be zero, meaning that all zones are avaliable in the listing
temp <- atts[as.character(Splits[,1]),]
rownames(temp) <- temp$NO <- Splits[,2]
length(unique(rownames(temp)))==nrow(Splits) # needs to be true 
# combine the split list with the atts list
atts <- rbind(atts, temp)
rm(temp,i, Splits)

# find any zones that don't belong and hunt them down with murderess vengence.
atts$NO[!atts$NO %in% a@data$NO]   # 5000 series (external zones) can stay)
a@data$NO[!a@data$NO %in% atts$NO ]

# merge additional zone attributes to the 
NewAtts <- cbind(a@data[,2:3],atts[as.character(a@data$NO),names(atts)[names(atts)!= "NO"]]) 
write.csv(NewAtts[order(NewAtts[,1]),], "NewAlphaAttributes.csv", row.names=F)

# Add Beta zone data to shape, to aggregate up
a@data$BZONE <- atts[as.character(a@data$NO),"BZONE"]

# write out updated Alpha
writeOGR(a, "//s6000e/6420only/Statewide/Tools/SWIM/SWIM_2_5/ModelBuild/CalibrationWork/2017_reducedHalo_NetworkAndSkims/Revised_Alpha", "Alpha", driver="ESRI Shapefile")

# create a new Beta zone shape
b <- gUnaryUnion(a, a@data$BZONE)
DATA <- as.data.frame(unlist(lapply(b@polygons,function(x)x@ID)))
rownames(DATA) <- unlist(lapply(b@polygons,function(x)x@ID))
names(DATA) <- "NO"
b <- SpatialPolygonsDataFrame(b, DATA)
 plot(b)
 length(sort(table(b@data$NO)) )
table(unlist(lapply(b@polygons,function(x) length(x@Polygons))))  # all zones should have one part
b@data[which(unlist(lapply(b@polygons,function(x) length(x@Polygons)))>1),]
writeOGR(b, "//s6000e/6420only/Statewide/Tools/SWIM/SWIM_2_5/ModelBuild/CalibrationWork/2017_reducedHalo_NetworkAndSkims/Revised_Alpha", "NewBeta", driver="ESRI Shapefile")

# did manual cleaning, now checking the beta layer

d <- readOGR(dsn="//s6000e/6420only/Statewide/Tools/SWIM/SWIM_2_5/ModelBuild/CalibrationWork/2017_reducedHalo_NetworkAndSkims/Revised_Alpha", layer="NewBeta")
# verify that no zone numbers are repeated, max should be = 1
max(table(d@data$NO))
# verify no NA's, sum should be zero
sum(is.na(as.numeric(d@data$NO)))

# verify no multi point polgons exist
table(unlist(lapply(d@polygons,function(x) length(x@Polygons))))  # all zones should have one part
```

### Re-Tabulate and Load All Zone Attributes

At this point, a number of zone boundaries have been re-drawn, the shapes and zone numbers have been checked to verify that they are correct.  Old zones structures have been removed from the Visum version files and the revised zone boundaries have been loaded back in.  Now, the version files should have clean zone boundaries, but largely empty zone attribution data.

### Updating the alpha connectors for all years with SWIM networks.



### Updating and iterating seed skims until stable

One of the major "boot-strapped" inputs to SWIM is the large set of skims required by the land use model [AA](https://github.com/tlumip/tlumip/wiki/AA).  In the [outputs/t19](https://github.com/tlumip/tlumip/tree/master/root/scenario/outputs/t19) folder there are 84 matrices that are needed to get the model running.  Of these 84 matrices, 58 are at the alpha zone level and the remaining 26 are the beta zone level.  So if only alpha zones have been changed, only 58 matrices need to be updated (said with a smile).  One could approach this by using Visum (the traffic assignment software in SWIM) to create new free flow travel matrices for the area, and using those to seed.  The issue with this method is that the land use model sees no congestion either for the whole system or just those altered zones.  No congestion for the entire model area would create a very poor starting point for the model, so the analyst will need to keep track of which zones were altered so that only those cells in the old matrices get added or updated, leaving all unchanged zones with their original congested travel times.  The other aspect that complicates this, is that there are many matrices for many different modes, and it would be very difficult to try and develop free flow versions for all 58 different matrices, and then switch out the information for only the new zones from new matrices to the old original matrices.

Because of these complications, the method I chose (and am recommending) is to associate each new or altered zone with a near by zone.  The matrices are then updated to duplicate rows and cells for new or altered zones with information from near by or similar zones.  This information will be rough, but it makes for an easier process and (I would argue) a better starting point for the land use model.  

Either way you choose, one still needs to iterate the first two years of the model (currently 2009 and 2010).  The way it currently works is that:
  - the updated matrices are placed into t19 (2009),
  - the model is run until the end of t20 (2010) which generates a complete set of new matrices with correct travel times and distances based on the land use provided,
  - that land use wasn't perfect, so the 2010 skims (which are close enough to congested travel in 2009) are input into t19 and the model is run again through t20.  

This process is repeated several times, usually 3-5 depending on how much time is available.  No specific convergence criteria has been developed at this point given 84 total matrices to be reviewed, so the practice is just to run this loop for as many times as can be done in a week or so (or a reasonable number given available time constraints).

Here is the R coded provided to update the 58 matrices:

```r
source("readWriteZMXFile.R")

##################
# Alpha zone loop
##################

# Matrix files to work on 
Files <- c(paste(apply(expand.grid(c("op","pk"),c("auto","trk1"),c("fftime","dist","time","toll")),1,paste,collapse=""),".zmx", sep=""),
           paste(apply(expand.grid(c("op","pk"),c("dair"),c("drv","far","fwt","ivt")),1,paste,collapse=""),".zmx", sep=""),
           paste(apply(expand.grid(c("op","pk"),c("wicr"),c("awk","ewk","far","fwt","ivt","twt","xwk")),1,paste,collapse=""),".zmx", sep=""),
           paste(apply(expand.grid(c("op","pk"),c("wt"),c("awk","brd","ewk","far","fwt","ivt","twt","xwk")),1,paste,collapse=""),".zmx", sep=""),
           paste(apply(expand.grid(c("op","pk"),c("wltf"),c("ivt","ovt")),1,paste,collapse=""),".zmx", sep=""))

# Alphas to remove
Rm <- c(4001,4004,4010,4011,4026,4071,4072,4073,4093,4094,4096,4140,4141, # halo cut
        3068,3076,3069,3058,3059,3063,3066,3065,3070,3906,3910,3902,2913,2159, # combined list
        2917,2902,2904,2939,2935,2916,2936,2941,2937,2947,2943,2948,2949,2183,
        3909,2923,2919,2933,2928,2924,2931,2932,2801,2813,2814,2808,2803,2575,
        2809,2081,2079,3276,2083,2651,2649,2629,2623,2626,2606,2635,2636,303,
        2625,2612,2152,2142,2128,2127,2133,2135,2013,1387,2673,2880,2171,
        3848,3819,3816,3898,2844,3847,3241,3193,3291,3273,2864,2645, # Beta merges  
        2818,3055,2338,1470,2670,2861,2846,2779) # Remove the hand moved betas

# Alphas re-numbered
Rn <- as.character(c(2818,3055,2338,1470,2670,2861,2846,2779))
names(Rn) <-       c(3818,3855,3838,3870,3873,3861,3846,2780)

# linkage from old zones to the new splits
Splits <- read.csv("/SplitZonesRecord.csv", as.is=T)
# Only capture new zone numbers
Splits <- Splits[Splits[,1] != Splits[,2],1:2]


for(f in Files){
   x <- readZipMat(paste("t19_Update/",f,sep=""))

   # clear deleted Betas:
   x <- x[!rownames(x) %in% as.character(Rm),!colnames(x) %in% as.character(Rm)]

   # create new zone name vector
   nameUpdate <- rownames(x)
   names(nameUpdate) <- rownames(x)
   nameUpdate[names(Rn)] <- Rn
   
   # switch beta zone numbering to updated vector
   rownames(x) <- colnames(x) <- nameUpdate
   
   # verify that none of the new zone numbers exist in the previous zone system
   Splits[as.character(Splits[,2]) %in% rownames(x),]
   # duplicate all split rows
   sum(!as.character(Splits[,1]) %in% rownames(x))
   
   # Create a full set of new names
   FullNames <- c(nameUpdate, as.character(Splits[,1]))
   names(FullNames) <- c(nameUpdate, as.character(Splits[,2]))   
   FullNames <- FullNames[order(as.numeric(names(FullNames)))]
   
   # build new Full Matrix and rename
   x <- x[FullNames,FullNames]
   rownames(x) <- colnames(x) <- names(FullNames)
   
   # Write out final full matrix
   writeZipMat(x,paste("t19_Update2/",f,sep=""))
}
```

Here's the "SplitZonesRecord.csv" table referenced in the code above:

| SplitZone | NewNumber | Area      |
|-----------|-----------|-----------|
| 3267      | 3267      | Pendleton |
| 3267      | 3065      | Pendleton |
| 3277      | 3277      | Pendleton |
| 3277      | 3276      | Pendleton |
| 3277      | 3076      | Pendleton |

Read / write functions for ZMX format can be found here:
https://github.com/tlumip/tlumip/tree/master/root/scenario/model/helper_scripts/zmx

### Updating other "seed" zonal inputs that deal with information by zone


