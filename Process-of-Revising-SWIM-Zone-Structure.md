# So You've Decided to Revise the Zones in SWIM

Hopefully you didn't come to this decision lightly.  A lot of work and endlessly complicated steps are now in your future.  You might be saying, "well, why don't we simplify the process, and make it easier".  Good thought my friend, that's what I said too. 

Under the Gen2 SWIM version, land use data (zonal data) was spread out over a seemingly endless number of differing input files with differing formats.  The very idea of changing the zone structure was laughable and never attempted under Gen2.  A lot of thought and energy went into properly capturing all the input files that were related to zone attributes and changing their storage to a single location in SWIM 2.5 (where we stand today).  Therefore, a user can currently go to the SWIM version file (typically for the starting year, t0, but any network year will work), and review all ~160-170 [zone attributes](https://github.com/tlumip/tlumip/wiki/Coding-Network-Revisions).

For people (like myself) with travel demand modeling experience, you might think, "Great! I have all the information I need, right in one place.  What's the issue?"  Unfortunately, as I found out too, SWIM is complicated.  Like, really complicated.  At the heart of the complication is SWIM's land use model [AA](https://github.com/tlumip/tlumip/wiki/AA).  In a travel demand model, when you change the zone structure, you are really changing the land use inputs (givens) to a travel model.  In the case of SWIM, you can edit the zones and re-tabulate the ~160 zone attributes, but that's just the beginning.  You then need to ensure that all associated files are consistent with your overall changes and that the calibration of AA has not been impacted.  That leads us to two levels of complicated that you can head down:
  - Only impacting zones at the "alpha" level (transportation model) level
  - Making zone changes that impact both the alpha and the beta (land use model) level zones

The steps are still more complicated than you might initially anticipate either way you choose, but there are more details to be aware of if impacting the beta level (land use model) zones in addition to just the alpha.  Before you go any further with editing zones, make sure you are aware of some of the SWIM basics.  I would start with the [Coding Network Revisions Page](https://github.com/tlumip/tlumip/wiki/Coding-Network-Revisions) and then build from there.

## Steps to Update Zones When Isolating Changes to Just the Alpha Level

A good way to work towards improving SWIM while trying to avoid opening [Pandora's box](https://github.com/tlumip/tlumip/wiki/AA) is to leave beta zones unaltered and just work on refining the zone structure within each Beta zone; editing the alpha zone level.  Working at just the alpha zone level, and keeping the beta zone information as-is removes a fair amount of the complication but it doesn't fully simplify the process.  Those who attempt will still need to work through:
  - Keeping zone totals unchanged at the beta zone level 
  - Updating and iterating seed skims until stable
  - Updating other "seed" zonal inputs that deal with information by zone
  - Rebuilding the alpha (and possibly beta) zone structure for all years with SWIM network (version) files
  - Updating the alpha connectors for all years with SWIM networks.

While this is a lot of work, there are several good reasons to consider these steps:
  - Helping urban models nest properly in SWIM zones,
  - Finding SWIM zones that are too big or too small to be represented properly,
  - Finding a SWIM zone that simply cannot be fixed by connector placement.

The following sections will walk through the steps to modify SWIM zones at the alpha zone level.

### Revising Alphas While Keeping Beta Totals Unchanged

Step one, take a breath in.. and out.  Now that you have fresh oxygen, you can start hacking the existing alpha zone structure.  For me, I chose to use existing shapes (like urban model zones) to split alpha zones.  I used the "Split Polygons" function in ArcMap.  
  - First you turn the polygons you want to split with into polylines with Data Management Tools -> Features -> Feature to Line.  Note that sometimes I had to hand extend the polylines I wanted to split with, to properly extend fully across the alpha zone I intended to split.
  - The user then selects the series of polylines that they intend to represent the new boundary for the split alpha zone. and uses the "Split Polygons" button in ArcMap.  This is an advanced function and requires a higher end license, for ODOT that means, Programs -> ArcGIS -> ArcGIS administrator -> Desktop -> choose “Advanced (ArcInfo) Concurrent Use.  Remember to set the license back to "Basic (ArcView) Concurrent Use" when you are done using the advanced features.

For help in splitting alpha zones, I would typically have census or employment density maps, road networks, or geographic figures (like rivers) in the background to help choose the best lines to split on.  If I felt a feature like a river was the best place to split.  I would turn that river shape into a polyline (if it wasn't already a line) and select that line to split the alpha zone.

While completing the splits one also needs to renumber the new alpha zones that are created.  To do this, I had a full list of all existing alpha zone numbers in use and would choose new alpha zone numbers accordingly (based on numbers that were available).  I kept a table on the slide to reference which old alpha zone numbers were split into which new alpha zone numbers.  This was very helpful in re-calculating zonal attributes and helped keep a good accounting as the process got more complicated, which it does immediately in the following steps.

Spiting Alpha zones is the easiest edit that can be made.  The total information is known for all zonal attributes within that alpha, the only thing left to do is determine the percentage of each attribute that goes to each new zone.  The problem starts to become increasingly complicated if split zones need to be merged into other splits of other alpha zones, which is a pretty likely case given the size and existing shaping of the SWIM zones.

The process is similar as is laid out above, however now two alphas (or more) are getting split and then pieces of each are getting merged together.  A separate table was kept to keep a record of how each alpha zone sections were being combined versus split.  As opposed to trying to keep track of what percentage needed to come from which zone to another zone, these zones were marked as needing a total re-calculation of attributes, versus a simple split.  The full totals for the total model area for each attribute were still held true, but all manipulated zones (beyond just getting split) were tagged with a full re-allocation, to be distributed within the model area (untouched zones retained all their attributes).

Besides tracking merged zones in a different way; additional zone attributes also need to be considered when merging sections of alpha zones:
  -  Beta
  -  PUMA
  -  County
  -  ALD regions

Basically, one needs to verify that the process of merging alpha zones isn't going to accidentally create new regions, districts, or aggregations working at higher levels of the model... unless you really mean to.

#### Re Initializing Skims
