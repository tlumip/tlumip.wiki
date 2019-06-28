## Installation
Check out the repository. This repository uses [`git-lfs`](https://git-lfs.github.com), which is included with git.

```sh
# with git-lfs installed
git clone https://username@github.com/tlumip/tlumip
```
On initial checkout, the user will need to:

  1. Expand the SWIM specific zipped setups of Java, R, and Python at `root/model/lib/`.
  2. Download ACS PUMS data into `root/model/census`, using the `download.bash` script.
  3. To ensure external users contact ODOT staff when running SWIM for analysis, an input network and zone Visum version file must be obtained from ODOT.  This step is part of our modeling QA/QC policy.  For those wanting to use this repository as a starting point for setting up a scenario for their own region, ODOT staff can provide examples and instruction on the file requirements to make the model operational for development purposes.
  4.  Copy into the `root/scenario/inputs/t0` folder the Visum network and zone version file.  The filename is referenced in the `globalTemplate.properties` as the `ta.base.version.file` token.

SWIM uses [Visum](http://vision-traffic.ptvgroup.com/en-us/products/ptv-visum) to manage network data and run highway assignments. The user will need to install a licensed version of this software prior to running SWIM.  

The current version of the model requires a computer with a 64-bit Windows operating system. The computer should have 48 gigabytes or more of RAM, and at least a few hundred gigabytes of free space on the model hard drive (a given model run may take up to 100 GB or more of hard drive space when finished).

## File Structure
The installed model has a general file structure as shown below (all paths relative to the installation location):

```
build/
src/
root/model/
  census/
  lib/
    Java/
    Python/
    R/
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

## Re-Building the Zipped Setups
To re-build the Java setup:
  - install Java
  - zip the Java install folder
  - commit the revised setup to this repository

To re-build the SWIM specific Python:
  - install Anaconda Python
  - install VISUM
  - run build_swimpy.bat (if needed, first update the locations of the VISUM and Anaconda installs)
  - zip the swimpy setup
  - commit the revised setup to this repository

To re-build the SWIM specific R:
  - install R
  - install all the packages in R-requirements.csv
  - zip the R setup
  - commit the revised setup to this repository
