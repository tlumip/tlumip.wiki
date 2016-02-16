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

The current version of the model requires a computer with a 64-bit Windows operating system. The computer should have 48 gigabytes or more of RAM, and at least a few hundred gigabytes of free space on the model hard drive (a given model run may take up to 100 GB or more of hard drive space when finished).

## File Structure
The installed model has a general file structure as shown below (all paths relative to the installation location):

```
build/
src/
root/model/
  census/
  lib/
    java7/
    Python27/
    R-3.1.2/
root/scenario_name/
  model/
    config/
    code/
      aa/
      ct/
      model_runner/
      visum/
      viz/
  inputs/
    parameters/
    t[year]/
  outputs/
    t[year]/
```
The `build` and `src` directories are used in compiling the TLUMIP Java archive. This archive is stored in [`root/scenario/model/code/tlumip.jar`](https://github.com/pbsag/tlumip/blob/master/root/scenario/model/code/tlumip.jar), and details of building it are given in [`Building TLUMIP`](Build-tlumip)

The main [`root/model/`](https://github.com/pbsag/tlumip/tree/master/root/model) directory contains large files which are too onerous to copy for every scenario. These include the Census ACS PUMS files and the external provided program executables for Java, Python, etc. Though outside of the main scenario directories, it is an essential part of the model distribution and should be included when transferring the model.

Every scenario is contained within its own folder, with a unique name. The folder name is the same as the scenario name. Within the scenario, the `inputs/` folder contains the input files for a model run (i.e. those files that are an input to the model before it has started running). This includes parameters, template configuration properties, and bootstrap files (these latter files are held in the `t[year]/` directories). The `output/` folder holds the outputs of the model in the appropriate `t[year]/` directories.

The [`model/`](https://github.com/pbsag/tlumip/tree/master/root/scenario/model) directory holds the model files used to control the actually running and runtime configuration of the model. The `config/` directory contains the logging and DAF configuration files, and the runtime specification file. The details of these files are in [Running Scenarios](Running-Scenarios.md).

The [`model/code/`](https://github.com/pbsag/tlumip/tree/master/root/scenario/model/code) directory holds all of the code, scripts, and compiled Java executables to run the model. The details of these submodules are given in the individual sections.
