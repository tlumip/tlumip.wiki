[[images/swimlogo.png]]

# SWIM User's Guide
This Wiki contains the official SWIM user's guide. There is a chapter on how to set up and run the model, and then each submodule has its inputs and outputs described.

  1. [Running Scenarios](https://github.com/pbsag/tlumip/wiki/Running-Scenarios)
  2. SWIM Inputs --- [SI](https://github.com/pbsag/tlumip/wiki/SI)
  1. New Economic Development --- [NED](https://github.com/pbsag/tlumip/wiki/NED)
  1. Aggregate Land Development --- [ALD](https://github.com/pbsag/tlumip/wiki/ALD)
  1. Activity Allocation --- [AA](https://github.com/pbsag/tlumip/wiki/AA)
  1. Synthetic Population Generator --- [SPG](https://github.com/pbsag/tlumip/wiki/SPG)
  1. Passenger Transport --- [PT](https://github.com/pbsag/tlumip/wiki/PT)
  1. Commercial Transport --- [CT](https://github.com/pbsag/tlumip/wiki/CT)
  1. Assignment [TA, TR](https://github.com/pbsag/tlumip/wiki/Assignment)
  1. [Swim-small](https://github.com/pbsag/tlumip/wiki/Swim-Small)
  1. [SWIM-VIZ](https://github.com/pbsag/tlumip/wiki/swim-viz)
  1. [swimr](https://github.com/pbsag/tlumip/wiki/swimr)

## Installation
Check out the repository. This repository uses [`git-lfs`](https://git-lfs.github.com), which the user will need to install separately.

On initial checkout, the user will need to:

  1. Expand [`root/model/lib/dependencies64.zip`](root/model/lib): included versions of Python, Java, and R.
  2. Download ACS PUMS data into [`root/model/census`](root/model/census), using the [`download.bash`](root/model/census/download.bash) script.

SWIM uses [Visum 15](http://vision-traffic.ptvgroup.com/en-us/products/ptv-visum/) to manage network data and run highway assignments. The user will need to install a licensed version of this software prior to running SWIM.
