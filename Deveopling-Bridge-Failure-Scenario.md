# Bridge Failure Scenario Development
## Input changes
For the bridge failure scenario three main inputs were changed:
  1. Adding network updates to the inputs directory in the year before the network change is to take place.  Example, the year 2016 (t26) would look at t25 (2015) and before for the network to use, not t26 (2016).
  2. Updating the network in the version file (which is a copy of the file from [`tlumip/root/scenario/inputs/t0`](https://github.com/pbsag/tlumip/tree/master/root/scenario/inputs/t0)) and placing it into the correct future folder.
  3. Adjusting the tstepsc.csv file as needed to have the transport model run in the desired years of network/skim changes

### Adding network change folder directories
The first step is to create new tXX folder in the [`tlumip/root/scenario/inputs`](https://github.com/pbsag/tlumip/tree/master/root/scenario/inputs) directory.  As noted above, the given year that is running always looks backward for the inputs to use.  So if t26 (2016) is running it looks to t25 for a network.  If no network exists in the t25 inputs folder (or if there is no t25 inputs folder, as is the case in the repo) than SWIM continues to look backward in time until it finds the latest network.  in the case of the repo the only network provided is in the t0 folder at, [`tlumip/root/scenario/inputs/t0`](https://github.com/pbsag/tlumip/tree/master/root/scenario/inputs/t0).  Noting that this instruction set was created in Feb 2016, and within a year or so, the repo should be updated with future folders and years (such as a new network in t23 and t26 to represent known/current network changes).

Once the new folders are created, Visum version files from the t0 folder should be copied into those folders and then edited in the following step to represent the changes in the network.

### Updating the Version File
Updating the Version File is as simple as opening the file in Visum and editing the link(s) of interest.  In the case of a Bridge Failure, one could simply delete links.  However for network comparability and for better documentation TPAU has found that it is better to simply restrict all access to the link as opposed to deleting it.  In the case of a weight restriction (to heavy trucks), the link would simply be restricted to the "e" class, which is the class or mode that trucks use in SWIM.  Personal cars use travels on class or mode "a".  Transit travels on modes "b" (intercity bus), "i" (intercity bus), "l" (light rail), "m" (heavy rail - Amtrak), "r" (other heavy rail), "t" (intercity rail - should likely be deleted), "x" (express bus - BRT).  There is also "n" for the air mode.  If a user closes a road they will want to block the travel of all modes except air, which shouldn't be coded on a street link anyway.



[`tsteps.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/model/config/tsteps.csv)