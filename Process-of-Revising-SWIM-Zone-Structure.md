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