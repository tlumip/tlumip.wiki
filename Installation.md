## Installation
Check out the repository. This repository uses [`git-lfs`](https://git-lfs.github.com), which the user will need to install separately.

```sh
# with git-lfs installed
git clone https://username@github.com/tlumip/tlumip
```

If you clone the repository before installing `git-lfs`, you can download the large file resources with

```sh
git lfs fetch
```

On initial checkout, the user will need to:

  1. Expand [`root/model/lib/dependencies64.zip`](root/model/lib): included versions of Python, Java, and R.
  2. Download ACS PUMS data into [`root/model/census`](root/model/census), using the [`download.bash`](root/model/census/download.bash) script.
  3. ODOT has added a third step to the installation meant to ensure external users contact ODOT staff when running SWIM for analysis. This step is part of our modeling QA/QC policy. The network and zone information specific to Oregon has been removed from this repository and resides on ODOT's secure servers.  In order to run this repository a user will need to obtain the PTV "version" files from ODOT staff.  For those wanting to use this repository as a starting point for setting up a scenario in SWIM for their own region, ODOT staff can provide examples and instruction on what the files need to contain and required formatting to make the model operational for development purposes.

SWIM uses [Visum 16](http://vision-traffic.ptvgroup.com/en-us/products/ptv-visum/) to manage network data and run highway assignments. The user will need to install a licensed version of this software prior to running SWIM.

The current version of the model requires a computer with a 64-bit Windows operating system. The computer should have 48 gigabytes or more of RAM, and at least a few hundred gigabytes of free space on the model hard drive (a given model run may take up to 100 GB or more of hard drive space when finished).

## Required Python Libraries
  - Included with Python - os, sys, zipfile, warnings, csv, gc, time, threading, datetime, shutil, struct, math, heapq
  - Included with VISUM - pythoncom, win32com, VisumPy, numpy
  - Third-party - [pandas](http://pandas.pydata.org/)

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
The `build` and `src` directories are used in compiling the TLUMIP Java archive. This archive is stored in [`root/scenario/model/code/tlumip.jar`](https://github.com/tlumip/tlumip/blob/master/root/scenario/model/code/tlumip.jar), and details of building it are given in [`Building TLUMIP`](Build)

The main [`root/model/`](https://github.com/tlumip/tlumip/tree/master/root/model) directory contains large files which are too onerous to copy for every scenario. These include the Census ACS PUMS files and the external provided program executables for Java, Python, etc. Though outside of the main scenario directories, it is an essential part of the model distribution and should be included when transferring the model.

Every scenario is contained within its own folder, with a unique name. The folder name is the same as the scenario name. Within the scenario, the `inputs/` folder contains the input files for a model run (i.e. those files that are an input to the model before it has started running). This includes parameters, template configuration properties, and bootstrap files (these latter files are held in the `t[year]/` directories). The `output/` folder holds the outputs of the model in the appropriate `t[year]/` directories.

The [`model/`](https://github.com/tlumip/tlumip/tree/master/root/scenario/model) directory holds the model files used to control the actually running and runtime configuration of the model. The `config/` directory contains the logging and DAF configuration files, and the runtime specification file. The details of these files are in [Running Scenarios](Running-Scenarios.md).

The [`model/code/`](https://github.com/tlumip/tlumip/tree/master/root/scenario/model/code) directory holds all of the code, scripts, and compiled Java executables to run the model. The details of these submodules are given in the individual sections.
