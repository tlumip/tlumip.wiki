# Introduction

This wiki describes the implementation of PopulationSim in the Oregon
Statewide Transportation/Land Use Integrated Model (SWIM-TLUMIP) and
instructions for running the module within the SWIM-TLUMIP modeling
system.

The current implementation of the Synthetic Population Generator (SPG)
modules, SPG1 and SPG2, have been replaced with PopulationSim, and are
named POPSIMSPG1 and POPSIMSPG2 respectively. POPSIMSPG1 generates a
synthetic population with controls specified only at the regional level.
This produces a frequency distribution of households by household size,
which is necessary for the [Activity Allocation
(AA)](https://github.com/tlumip/tlumip/wiki/AA) component of SWIM.
POPSIMSPG2 runs with controls at both the alpha zone level and the
regional level to generate a detailed synthetic population for use by
the [Person Transport (PT)](https://github.com/tlumip/tlumip/wiki/PT)
and [Transit Assignment
(TR)](https://github.com/tlumip/tlumip/wiki/Transit-Assignment).

**Method: **

PopulationSim follows the steps below to create synthetic households and
persons.

-   Initial Seed Balancing

-   Meta Control Factoring

-   Final Seed Balancing

-   Integerize Final Seed Weights

-   Expand Households

Details on PopulationSim can be found here
<https://rsginc.github.io/populationsim/index.html>

# How to Run:

The primary file for running PopulationSim for SWIM is
PopulationSimSPG.py. This python script contains multiple methods that
run sequentially to implement PopulationSim. The arguments required to
run this script are the properties files for the two POPSIMSPG modules
(popsimspg1.properties or popsimspg2.properties) and the run mode for
the respective modules (runSPG1 or runSPG2). A sample command to run the
module independent of the SWIM model is as follows –

(path)/python PopulationSimSPG.py (path)/popsimspg1.properties runSPG1

or

(path)/python PopulationSimSPG.py (path)/popsimspg2.properties runSPG2

To manually run PopulationSim for SWIM do the following:

-   Edit the tsteps csv file to run POPSIMSPG1 or POPSIMSPG2 to create a
    SWIM properties file

<!-- -->

-   Run build\_run.bat to build the SWIM POPSIMSPG1 or POPSIMSPG2
    properties file

<!-- -->

-   Run the command above, for example:

E:/tlumip\_test/root/model/lib/swimpy/python.exe
E:/tlumip\_test/root/scenario/model/code/populationsimspg.py
E:/tlumip\_test/root/scenario/outputs/t20/popsimspg2.properties runSPG2

Each of the POPSIMSPG modules call multiple python functions to
implement PopulationSim. The python functions for the two modules are as
follows –

**runSPG1:**

-   **createDirectories** : This module creates the necessary
    directories to store PopulationSim inputs and outputs for each
    scenario year. A *PopulationSim* directory gets created inside the
    outputs directory of each scenario year. The *PopulationSim*
    directory also contains sub-directories including *config*, *data*
    and *output*. These directories contain the standard inputs and
    outputs for PopulationSim. These outputs are then post-processed to
    create SPG format outputs for SWIM.

-   **createSeed** : This module creates the seed data for running
    PopulationSim. This module is run for each year and the seeds are
    copied over for each scenario year. The seed data is created using
    the PUMS (Public Use Microdata Sample) household and person data for
    the states of Oregon, California and Washington. PUMAs within the
    SWIM halo are filtered from the complete data set to obtain seed
    data for the SWIM PopulationSim module.

-   **copySeeds** : This module copies the seeds created for the first
    scenario year to subsequent years. The seeds need not be created in
    every iteration as they remain static over time.

-   **spg1Controls** : This module creates the control data for
    POPSIMSPG1. This module utilizes multiple inputs including *Jobs to
    Workers Factor*, *Workers per Household marginals*, *household size
    distribution*, *NED population* and *employment forecast* and the
    *household seed* file. These inputs are a mix of model inputs, and
    outputs of previous modules (NED). The locations of input and output
    files of each module are listed in the tables below.

-   **run\_spg1** : This module executes the PopulationSim program with
    the seed and control created above.

-   **spg1PostProcess** : This module processes the standard
    PopulationSim outputs and generates SPG format outputs for use by
    downstream SWIM modules. For example, this process converts
    *synthetic\_households.csv* to *HouseholdsByHHCategory.csv* which is
    used by AA and SPG2.

**runSPG2:**

-   **createDirectories** : This module creates the necessary
    directories to store PopulationSim inputs and outputs for each
    scenario year. A *PopulationSim* directory gets created inside the
    outputs directory of each scenario year. The *PopulationSim*
    directory also contains sub-directories including *config*, *data*
    and *output*. These directories contain the standard inputs and
    outputs for PopulationSim. These outputs are then post-processed to
    create SPG format outputs for SWIM.

-   **copySeeds** : This module copies the seeds created for the first
    scenario year to subsequent years.

-   **spg2Controls** : This module creates the control data for
    POPSIMSPG2. This module utilizes multiple inputs including SPG1
    outputs such as *synthetic\_households.csv*,
    *synthetic\_persons.csv* and *HouseholdsByHHCategory.csv*. It also
    uses *laborDollarProduction.csv* and *ActivityLocations2.csv* which
    are outputs of the AA module. SPG2 derives regional controls from
    SPG1 regional controls file and utilizes the
    *puma\_beta\_alpha\_xwalk.csv* file to combine data from different
    geographies. The locations of input and output files of each module
    are listed in the tables below.

-   **run\_spg2** : This module executes the PopulationSim program with
    the seed and control created above.

-   **spg2PostProcess** : This module processes the standard
    PopulationSim outputs and generates SPG format outputs for use by
    downstream SWIM modules. The standard PopulationSim output includes
    *synthetic\_households.csv* and *synthetic\_persons.csv*, both of
    which have a number of fields indicated by the user. The SPG format
    of these outputs are *SynPopH.csv* and *SynPopP.csv*, which have
    different fields and field names, hence they are created during the
    post-processing step. The post-processing step also creates the
    *SynPopTAZSummary.csv* file which summarizes the synthetic
    population by TAZ.

The following tables contains information about the inputs and outputs
of various steps in the implementation of PopulationSim. PopulationSim
requires input files, input PUMS data and files that are created the
during the process itself.

*PopulationSimBase* directory is also an input required for the module
to run and is included in the latest repository. This directory contains
the settings files for SPG1 and SPG2 which are copied over to each
scenario year’s directory by the module itself. This is needed as
controls for each year change but the settings remain the same over
time. Hence the static files are stored in the *PopulationSimBase*
directory which are then copied to the scenario year directory for every
scenario year.

# Data Preparation

This section describes the data preparation performed for implementing
PopulationSim for SWIM-TLUMIP. This includes creating the seed data and
control data for synthesizing population and they are described in
section 1.1 and 1.2 respectively. A brief description of some important
input files are as follows.

**ACS Occupation Categories File:**

acs\_occupation\_2005\_2009.csv lists all occupations from Census and
maps them to a PECAS occupation label. This file was modified to include
occupation categories that were missing, in comparison to the PUMS seed
data. The missing categories were identified and included in the
acs\_occupation\_2005\_2009\_forPopSim.csv file and the closest
occupationLabel was assigned.

**JobsToWorkersFactor File:**

The NED model produces both jobs (employment) and workers (persons),
reflecting the mismatch between US Bureau of Economic Analysis job data
and Census worker data. NED forecasted jobs are adjusted by fixed
factors into workers, accounting for mismatches between industry
categories as well as workers working multiple jobs.

**WorkersPerHouseholdMarginalsxYEAR File:**

This file is created using census data. The current file has workers per
household records from 1990 to 2000. Households are grouped by number of
worker categories such as 0, 1, 2, 3, 4 and 5.4 (average number of
workers in 5+ worker households).

## Create Seed Data

PopulationSim uses seed data consisting of households and persons to
generate the synthetic population for a given region. RSG used ACS PUMS
2013-2017 data as the seed household and seed persons data. Data was
downloaded for states of Oregon, Washington and California, concatenated
together and filtered for the PUMAs that are within the SWIM region. The
filtered data contains 31 Oregon PUMAs, 9 Washington PUMAs and 1
California PUMA. The filtered household and person data were processed
further to create the missing control variables. A ‘Category’ field was
created in the household seed file which contains the category of the
household by size and income. In the person seed file, each worker was
assigned a split\_industry\_id based on their Industry and Occupation
IDs. The creation of these variables is described in detail in following
paragraphs.

**Household ‘Category’ Variable:**

SPG2 uses households by household size and income as a control variable
at the alpha zone level, hence the seed household data must contain this
category field. Household size variable is divided into 2 categories –
1to2 and 3plus and household income is categorized into 9 categories,
with varying ranges of income. These two variables are then combined to
create 18 categories of households by size and income. It should be
noted that the HINCP field was multiplied with adjustment factors to
convert all records (2013-2017) to 2017 dollars and later multiplied by
another factor to convert 2017 dollars to 2009 dollars.

**Table 1 HOUSEHOLD CATEGORY VARIABLE DEFINITIONS**

  |VARIABLE|HOUSEHOLD SIZE|HOUSEHOLD INCOME (\$)
 |------------------|--------------------|---------------------------|
 | HH0to8k1to2      | 1 to 2             |  0 to 8000|
 | HH0to8k3plus     | 3 or more          |  0 to 8000|
 | HH8to15k1to2     | 1 to 2             |  8000 to 15000|
 | HH8to15k3plus    | 3 or more          |  8000 to 15000|
 | HH15to23k1to2    | 1 to 2             |  15000 to 23000|
 | HH15to23k3plus   | 3 or more          |  15000 to 23000|
 | HH23to32k1to2    | 1 to 2             |  23000 to 32000|
 | HH23to8k32plus   | 3 or more          |  23000 to 32000|
 | HH32to46k1to2    | 1 to 2             |  32000 to 46000|
 | HH32to46k3plus   | 3 or more          |  32000 to 46000|
 | HH46to61k1to2    | 1 to 2             |  46000 to 61000|
 | HH46to61k3plus   | 3 or more          |  46000 to 61000|
 | HH61to76k1to2    | 1 to 2             |  61000 to 76000|
 | HH61to76k3plus   | 3 or more          |  61000 to 76000|
 | HH76to106k1to2   | 1 to 2             |  76000 to 106000|
 | HH76to106k3plus  | 3 or more          |  76000 to 106000|
 | HH106kUp1to2     | 1 to 2             |  More than 106000|
 | HH106kUp3plus    | 3 or more          |  More than 106000 |
 |------------------|--------------------|---------------------------|

**‘split industry ID’ variable**

In SWIM, the number of households generated in the region is driven by
the demand for labor in any given simulation year. The model attempts to
generate the right kinds of workers by controlling the synthetic
population on a combination of workers industry and occupation.
Furthermore, SWIM attempts to control the number and location of labor
by also considering the type of land-use that a worker might work in.
For example, workers in the construction industry could be tradesman,
designers, or persons engaged in marketing, accounting, or several other
occupations. Each has a different likelihood of working on a
construction site, working in an office, etc. To address this issue, the
New Economic Development (NED) module uses four definitions of
construction (CNST), which is differentiated by main, nres
(non-residential), offc (office), res (residential), and other. Office
is further identified as only available to work in office land-use
types. For example CNST\_main\_xxx versus CNST\_offc\_off.

SPG1 and SPG2 use ‘Workers by Split Industry’ as a region level control,
which requires the person seed data to contain the split\_industry\_id
field. Since the same industry and occupation id can be split into
multiple split\_industries, this step draws a random number for a
worker, and assigns the split industry id according to an input
distribution of split industries. Table 1 provides an example of how the
assignment is done. The pums\_to\_split\_industry.csv file provides
proportions of different jobs within an industry and is denoted by the
‘proportion’ field in the table. The random number drawn for each worker
is denoted by the ‘draw’ field. Cumulative proportion is calculated to
create ranges of proportions needed for assignment and is denoted by
‘cumprop’ field. This field is shifted down one row to create the range
of proportions and is denoted by the ‘prev\_cumprop’ field. The worker
is assigned to the split industry whose range contains the random draw
and is identified in the ‘select’ field in the table.

**Table 2 SPLIT INDUSTRY ASSIGNMENT TO WORKERS**

  INDP   OCCP   split\_ind\_id   split\_industry   proportion   draw     cumprop   prev\_cumprop   select
  ------ ------ ---------------- ----------------- ------------ -------- --------- --------------- --------
  770    6600   8                CNST\_main\_xxx   0.1176       0.0773   0.1176    0.0000          1
  770    6600   9                CNST\_nres\_xxx   0.2941       0.0773   0.4118    0.1176          0
  770    6600   10               CNST\_othr\_xxx   0.4705       0.0773   0.8824    0.4118          0
  770    6600   11               CNST\_res\_xxx    0.1176       0.0773   1.0000    0.8824          0

The modified seed data contains these new fields, ‘Category’ in the
household seed and ‘split\_industry\_id’ in the person seed.

## Create Controls:

**SPG1 Controls:**

SPG1 is run at the regional level, meaning synthetic population is
generated for only 1 geography, i.e. the region. This raises issues in
running PopulationSim which requires at least one sub-seed geography,
i.e. a geography smaller than the seed geography (PUMA). This issue was
averted by creating fake sub-seed and seed geography ids to allow
PopulationSim to run. Instead of using the PUMA field in the seed file
to identify seed geography, a new field named ‘SEED’ was created and the
value was set to 1 for all records in the seed data. This helped
PopulationSim understand that there is only one geography in the entire
region. In the geo\_cross\_walk.csv file, a fake cross walk was created
between the subseed, seed and region level geographies and all of them
were set to 1.

Controls for SPG1 was created at the sub-seed level, although in
practice, these are region level controls. This was done because
PopulationSim requires at least one sub-seed level control to run. Also,
a region level control is required for which, total population of the
region was used. In summary, the controls for SPG1 are as follows, along
with a description of how these are calculated and a table listing all
the controls for SPG1.

**Total Households**

The total number of households is obtained by dividing the total NED
employment by average number of workers per household. The latter is
calculated using the workers by household marginals distribution.

**Total Population**

Total population is calculated by multiplying the total households
calculated above by the average household size, which is obtained from
the households by household size distribution created from census data.

**Households by household size**

Households by household size obtained from census data is scaled up/down
to match the total households calculated using NED employment to create
household size controls.

**Households by number of workers**

Households by number of workers is obtained from the workers per
household marginals file and scaled up/down to match the total
households.

**Population by age group**

Population by age group is obtained from the population forecast file
and scaled up/down to match the total population calculated above.

**Workers by split industry**

Workers by split industry is retrieved from the activity forecast file
and scaled to match the total number of workers. The latter is
calculated by multiplying employment by the jobs to workers factor and
summing the number of workers.

**Table 3 SPG1 CONTROLS**

  **type**                          **target**              **geography**   **seed\_table**   **importance**   **control\_field**
  --------------------------------- ----------------------- --------------- ----------------- ---------------- -----------------------
  Total Households                  num\_hh                 SUBSEED         households        1000000000       HHS
  Households by Household Size      hh\_size\_1             SUBSEED         households        5000             HH\_SIZE1
                                    hh\_size\_2             SUBSEED         households        5000             HH\_SIZE2
                                    hh\_size\_3             SUBSEED         households        5000             HH\_SIZE3
                                    hh\_size\_4             SUBSEED         households        5000             HH\_SIZE4M
  Households by Number of Workers   hh\_wrks\_0             SUBSEED         households        5000             HH\_WRKR0
                                    hh\_wrks\_1             SUBSEED         households        5000             HH\_WRKR1
                                    hh\_wrks\_2             SUBSEED         households        5000             HH\_WRKR2
                                    hh\_wrks\_3             SUBSEED         households        5000             HH\_WRKR3
                                    hh\_wrks\_4             SUBSEED         households        5000             HH\_WRKR4
                                    hh\_wrks\_5m            SUBSEED         households        5000             HH\_WRKR5M
  Population by Age Group           person\_age0to4         SUBSEED         persons           10000            P\_AGE0
                                    person\_age5to9         SUBSEED         persons           10000            P\_AGE5
                                    person\_age10to14       SUBSEED         persons           10000            P\_AGE10
                                    person\_age15to19       SUBSEED         persons           10000            P\_AGE15
                                    person\_age20to24       SUBSEED         persons           10000            P\_AGE20
                                    person\_age25to29       SUBSEED         persons           10000            P\_AGE25
                                    person\_age30to34       SUBSEED         persons           10000            P\_AGE30
                                    person\_age35to39       SUBSEED         persons           10000            P\_AGE35
                                    person\_age40to44       SUBSEED         persons           10000            P\_AGE40
                                    person\_age45to49       SUBSEED         persons           10000            P\_AGE45
                                    person\_age50to54       SUBSEED         persons           10000            P\_AGE50
                                    person\_age55to59       SUBSEED         persons           10000            P\_AGE55
                                    person\_age60to64       SUBSEED         persons           10000            P\_AGE60
                                    person\_age65to69       SUBSEED         persons           10000            P\_AGE65
                                    person\_age70to74       SUBSEED         persons           10000            P\_AGE70
                                    person\_age75to79       SUBSEED         persons           10000            P\_AGE75
                                    person\_age80to84       SUBSEED         persons           10000            P\_AGE80
                                    person\_age85m          SUBSEED         persons           10000            P\_AGE85
  Workers by Split Industry         FIRE\_fnin\_off         SUBSEED         persons           100000           FIRE\_fnin\_off
                                    INFO\_info\_off\_li     SUBSEED         persons           100000           INFO\_info\_off\_li
                                    ENGY\_elec\_hi          SUBSEED         persons           100000           ENGY\_elec\_hi
                                    GOV\_admn\_gov          SUBSEED         persons           100000           GOV\_admn\_gov
                                    HOSP\_acc\_acc          SUBSEED         persons           100000           HOSP\_acc\_acc
                                    HLTH\_hosp\_hosp        SUBSEED         persons           100000           HLTH\_hosp\_hosp
                                    RES\_agmin\_ag          SUBSEED         persons           100000           RES\_agmin\_ag
                                    ENGY\_ptrl\_hi          SUBSEED         persons           100000           ENGY\_ptrl\_hi
                                    RET\_stor\_off          SUBSEED         persons           100000           RET\_stor\_off
                                    SERV\_stor\_ret         SUBSEED         persons           100000           SERV\_stor\_ret
                                    RES\_forst\_log         SUBSEED         persons           100000           RES\_forst\_log
                                    RET\_nstor\_off         SUBSEED         persons           100000           RET\_nstor\_off
                                    ENGY\_offc\_off         SUBSEED         persons           100000           ENGY\_offc\_off
                                    RET\_stor\_ret          SUBSEED         persons           100000           RET\_stor\_ret
                                    MFG\_hvtw\_li           SUBSEED         persons           100000           MFG\_hvtw\_li
                                    GOV\_offc\_off          SUBSEED         persons           100000           GOV\_offc\_off
                                    RET\_auto\_ret          SUBSEED         persons           100000           RET\_auto\_ret
                                    MFG\_htec\_hi           SUBSEED         persons           100000           MFG\_htec\_hi
                                    SERV\_home\_xxx         SUBSEED         persons           100000           SERV\_home\_xxx
                                    MFG\_hvtw\_hi           SUBSEED         persons           100000           MFG\_hvtw\_hi
                                    HLTH\_othr\_off\_li     SUBSEED         persons           100000           HLTH\_othr\_off\_li
                                    ENGY\_ngas\_hi          SUBSEED         persons           100000           ENGY\_ngas\_hi
                                    ENT\_ent\_ret           SUBSEED         persons           100000           ENT\_ent\_ret
                                    MFG\_lvtw\_hi           SUBSEED         persons           100000           MFG\_lvtw\_hi
                                    MFG\_htec\_li           SUBSEED         persons           100000           MFG\_htec\_li
                                    UTL\_othr\_off          SUBSEED         persons           100000           UTL\_othr\_off
                                    HIED\_hied\_off\_inst   SUBSEED         persons           100000           HIED\_hied\_off\_inst
                                    CNST\_offc\_off         SUBSEED         persons           100000           CNST\_offc\_off
                                    FIRE\_real\_off         SUBSEED         persons           100000           FIRE\_real\_off
                                    HLTH\_care\_inst        SUBSEED         persons           100000           HLTH\_care\_inst
                                    CNST\_othr\_xxx         SUBSEED         persons           100000           CNST\_othr\_xxx
                                    SERV\_nonp\_off\_inst   SUBSEED         persons           100000           SERV\_nonp\_off\_inst
                                    UTL\_othr\_off\_li      SUBSEED         persons           100000           UTL\_othr\_off\_li
                                    TRNS\_trns\_ware        SUBSEED         persons           100000           TRNS\_trns\_ware
                                    SERV\_bus\_off          SUBSEED         persons           100000           SERV\_bus\_off
                                    MFG\_offc\_off          SUBSEED         persons           100000           MFG\_offc\_off
                                    SERV\_tech\_off         SUBSEED         persons           100000           SERV\_tech\_off
                                    CNST\_res\_xxx          SUBSEED         persons           100000           CNST\_res\_xxx
                                    K12\_k12\_k12           SUBSEED         persons           100000           K12\_k12\_k12
                                    WHSL\_offc\_off         SUBSEED         persons           100000           WHSL\_offc\_off
                                    CNST\_main\_xxx         SUBSEED         persons           100000           CNST\_main\_xxx
                                    K12\_k12\_off           SUBSEED         persons           100000           K12\_k12\_off
                                    RES\_offc\_off          SUBSEED         persons           100000           RES\_offc\_off
                                    TRNS\_trns\_off         SUBSEED         persons           100000           TRNS\_trns\_off
                                    HOSP\_eat\_ret\_acc     SUBSEED         persons           100000           HOSP\_eat\_ret\_acc
                                    MFG\_food\_li           SUBSEED         persons           100000           MFG\_food\_li
                                    INFO\_info\_off         SUBSEED         persons           100000           INFO\_info\_off
                                    MFG\_wdppr\_hi          SUBSEED         persons           100000           MFG\_wdppr\_hi
                                    SERV\_site\_li          SUBSEED         persons           100000           SERV\_site\_li
                                    WHSL\_whsl\_ware        SUBSEED         persons           100000           WHSL\_whsl\_ware
                                    MFG\_food\_hi           SUBSEED         persons           100000           MFG\_food\_hi
                                    CNST\_nres\_xxx         SUBSEED         persons           100000           CNST\_nres\_xxx
  Total Population                  TOTAL\_POP              REGION          persons           100000           POPULATION

**SPG2 Controls:**

SPG2 is run with controls at both alpha zone level and the region level.
The region level controls are the same as SPG1 and two new controls are
added at the alpha zone level. The alpha zone level controls are
households by size and income categories and workers by occupation.
Households by size and income categories are obtained from an AA output,
the ActivityLocations2.csv file. Workers by occupation at the alpha zone
level are created using the total labor dollar production by alpha zone
and household category, from the laborDollarProduction.csv file (also
from AA). First, the data in the file are aggregated across all alpha
zones to get region level labor dollars by occupation and household
category. Second, region level workers by occupation and household
category is created from SPG1 output. Region level labor dollars is
divided by region level workers to get per-worker-labor-dollar by
occupation and household category. This rate is then used to divide
alpha zone level labor dollars to obtain alpha zone level workers by
occupation and household category. The resulting worker count is then
aggregated across all household categories to obtain alpha zone workers
by occupation. In summary, SPG2 controls are as follows, along with a
description of how these are calculated and a table listing all the
controls for SPG2.

**Households by Size and Income (Alpha)**

Households by size and income categories are retrieved from the activity
locations2 file which is an output of the Activity Allocation (AA)
module. Since AA uses SPG1 outputs, the outputs of AA are ensures that
controls are consistent across SPG1 and SPG2.

**Workers by Occupation (Alpha)**

The total labor dollars by zone output from AA are read in
(spg.labor.dollars.by.zone =
/scenario/outputs/tYEAR/laborDollarProduction.csv). These are by
occupation and have been mapped to PUMS workers by occupation.

a.  These are summed across the region and divided by workers by
    occupation and household category (SPG1 output) to calculate labor
    dollars per worker.

b.  Alpha zone total workers by occupation is calculated by dividing the
    alpha zone level total labor dollars by occupation and household
    category by the dollars per worker calculated in step a.

c.  Household category is collapsed and workers by occupation and alpha
    zone is retained as a control.

**Table 4 pSIM2 CONTROLS (in addition to psim1 controls)**

  **Type**                        **target**                           **geography**   **seed\_table**   **importance**   **control\_field**
  ------------------------------- ------------------------------------ --------------- ----------------- ---------------- ---------------------------------
  Households by Size and Income   HH0to8k1to2                          AZONE           households        5000             HH0to8k1to2
                                  HH0to8k3plus                         AZONE           households        5000             HH0to8k3plus
                                  HH106kUp1to2                         AZONE           households        5000             HH106kUp1to2
                                  HH106kUp3plus                        AZONE           households        5000             HH106kUp3plus
                                  HH15to23k1to2                        AZONE           households        5000             HH15to23k1to2
                                  HH15to23k3plus                       AZONE           households        5000             HH15to23k3plus
                                  HH23to32k1to2                        AZONE           households        5000             HH23to32k1to2
                                  HH23to32k3plus                       AZONE           households        5000             HH23to32k3plus
                                  HH32to46k1to2                        AZONE           households        5000             HH32to46k1to2
                                  HH32to46k3plus                       AZONE           households        5000             HH32to46k3plus
                                  HH46to61k1to2                        AZONE           households        5000             HH46to61k1to2
                                  HH46to61k3plus                       AZONE           households        5000             HH46to61k3plus
                                  HH61to76k1to2                        AZONE           households        5000             HH61to76k1to2
                                  HH61to76k3plus                       AZONE           households        5000             HH61to76k3plus
                                  HH76to106k1to2                       AZONE           households        5000             HH76to106k1to2
                                  HH76to106k3plus                      AZONE           households        5000             HH76to106k3plus
                                  HH8to15k1to2                         AZONE           households        5000             HH8to15k1to2
                                  HH8to15k3plus                        AZONE           households        5000             HH8to15k3plus
  Workers by Occupation           A1\_Mgmt\_Bus                        AZONE           persons           10000            A1-Mgmt Bus
                                  B1\_Prof\_Specialty                  AZONE           persons           10000            B1-Prof Specialty
                                  B2\_Education                        AZONE           persons           10000            B2-Education
                                  B3\_Health                           AZONE           persons           10000            B3-Health
                                  B4\_Technical\_Unskilled             AZONE           persons           10000            B4-Technical Unskilled
                                  C1\_Sales\_Clerical\_Professionals   AZONE           persons           10000            C1-Sales Clerical Professionals
                                  C2\_Sales\_Service                   AZONE           persons           10000            C2-Sales Service
                                  C3\_Clerical                         AZONE           persons           10000            C3-Clerical
                                  C4\_Sales\_Clerical\_Unskilled       AZONE           persons           10000            C4-Sales Clerical Unskilled
                                  D1\_Production\_Specialists          AZONE           persons           10000            D1-Production Specialists
                                  D2\_MaintConstRepair\_Specialists    AZONE           persons           10000            D2-MaintConstRepair Specialists
                                  D3\_ProtectTrans\_Specialists        AZONE           persons           10000            D3-ProtectTrans Specialists
                                  D4\_Blue\_Collar\_Unskilled          AZONE           persons           10000            D4-Blue Collar Unskilled

# Inputs:

+-----------------+-----------------+-----------------+-----------------+
| **Input File**  | **Description** | **Address**     | **Modules**     |
+=================+=================+=================+=================+
| Properties File | Module-specific | /outputs/t*year | createDirectori |
|                 | properties from | /*popsimspg1.pr | es              |
|                 | current model   | operties        |                 |
|                 | run. All        |                 | createSeed      |
|                 | functions in    | /outputs/t*year |                 |
|                 | the             | /*popsimspg2.pr | spg1Controls    |
|                 | PopulationSim   | operties        |                 |
|                 | script use      |                 | run\_spg1       |
|                 | these files to  |                 |                 |
|                 | retrieve file   |                 | spg1PostProcess |
|                 | input/output    |                 |                 |
|                 | file locations  |                 | spg2Controls    |
|                 | and other model |                 |                 |
|                 | properties.     |                 | spg2PostProcess |
+-----------------+-----------------+-----------------+-----------------+
| PUMS Household  | Input household | root/census/psa | createSeed      |
| (h) and Person  | and person data | m\_h06.csv      |                 |
| (p) data for    | by PUMA         |                 |                 |
| Oregon (41),    | downloaded from | root/census/psa |                 |
| California (06) | the American    | m\_h41.csv      |                 |
| and Washington  | Community       |                 |                 |
| (53).           | Survey website. | root/census/psa |                 |
|                 |                 | m\_h53.csv      |                 |
|                 |                 |                 |                 |
|                 |                 | root/census/psa |                 |
|                 |                 | m\_p06.csv      |                 |
|                 |                 |                 |                 |
|                 |                 | root/census/psa |                 |
|                 |                 | m\_p41.csv      |                 |
|                 |                 |                 |                 |
|                 |                 | root/census/psa |                 |
|                 |                 | m\_p53.csv      |                 |
+-----------------+-----------------+-----------------+-----------------+
| PUMA to         | Xwalk file      | outputs/t20/pum | createSeed      |
| Alpha-Beta      | created by      | a\_beta\_alpha\ |                 |
| xwalk           | [SWIM\_VISUM\_M | _xwalk.csv      | spg2Controls    |
|                 | ain.py](https:/ |                 |                 |
|                 | /github.com/tlu |                 | spg2PostProcess |
|                 | mip/tlumip/blob |                 |                 |
|                 | /master/root/sc |                 |                 |
|                 | enario/model/co |                 |                 |
|                 | de/visum/SWIM_V |                 |                 |
|                 | ISUM_Main.py)   |                 |                 |
+-----------------+-----------------+-----------------+-----------------+
| pums\_to\_split | Correspondence  | inputs/paramete | createSeed      |
| \_industry      | between pums    | rs/pums\_to\_sp |                 |
| xwalk           | occupation and  | lit\_industry.c |                 |
|                 | industry codes  | sv              |                 |
|                 | to split        |                 |                 |
|                 | industries      |                 |                 |
+-----------------+-----------------+-----------------+-----------------+
| ACS occupation  | Updated ACS     | inputs/paramete | createSeed      |
| categories      | occupation      | rs/             |                 |
|                 | categories      | acs\_occupation |                 |
|                 | including       | \_2005\_2009\_f |                 |
|                 | missing codes   | orPopSim.csv    |                 |
+-----------------+-----------------+-----------------+-----------------+
| Jobs to Workers | Jobs to workers | inputs/paramete | spg1Controls    |
| Factor          | factor file     | rs/             |                 |
|                 |                 | JobsToWorkersFa |                 |
|                 |                 | ctor.csv        |                 |
+-----------------+-----------------+-----------------+-----------------+
| Workers per HH  | Workers per     | inputs/paramete | spg1Controls    |
|                 | household       | rs/             |                 |
|                 | distribution    | workersPerHouse |                 |
|                 | file            | holdMarginalxYE |                 |
|                 |                 | AR.csv          |                 |
+-----------------+-----------------+-----------------+-----------------+
| HH by HH Size   | Household Size  | inputs/paramete | spg1Controls    |
| Distribution    | distribution    | rs/             |                 |
|                 | from the input  | hh\_dist.csv    |                 |
|                 | PUMS data.      |                 |                 |
+-----------------+-----------------+-----------------+-----------------+
| NED Employment  | Forecast of the | /outputs/t*year | spg1Controls    |
|                 | total amounts   | /*activity\_for |                 |
|                 | of production   | ecast.csv       |                 |
|                 | by activity,    |                 |                 |
|                 | used to update  |                 |                 |
|                 | TechnologyOptio |                 |                 |
|                 | nsW             |                 |                 |
|                 | and             |                 |                 |
|                 | ActivityTotalW  |                 |                 |
|                 | (see \[Working  |                 |                 |
|                 | Files\]\[Workin |                 |                 |
|                 | g               |                 |                 |
|                 | Files\])        |                 |                 |
+-----------------+-----------------+-----------------+-----------------+
| NED Population  | Population      | /outputs/t*year | spg1Controls    |
|                 | forecast from   | /*population\_f |                 |
|                 | the NED module  | orecast.csv     |                 |
+-----------------+-----------------+-----------------+-----------------+
| Household Seed  | Seed household  | inputs/paramete | spg1Controls    |
|                 | file            | rs/PopulationSi |                 |
|                 |                 | mBase/data/\    | run\_spg1       |
|                 |                 | seed\_household |                 |
|                 |                 | s.csv           | run\_spg2       |
+-----------------+-----------------+-----------------+-----------------+
| Controls        | Control file    | outputs/        | run\_spg1       |
| Configuration   | for running     | t*year/*Populat |                 |
|                 | populationsim,  | ionSim/SPG1/con | run\_spg2       |
|                 | contains        | figs/\          |                 |
|                 | information     | controls.csv    |                 |
|                 | about household |                 |                 |
|                 | and person      | outputs/        |                 |
|                 | level control   | t*year/*Populat |                 |
|                 | variables for   | ionSim/SPG2/con |                 |
|                 | generating      | figs/\          |                 |
|                 | synthetic       | controls.csv    |                 |
|                 | population      |                 |                 |
+-----------------+-----------------+-----------------+-----------------+
| PopulationSim   | Software        | outputs/        | run\_spg1       |
| Settings        | settings for    | t*year/*Populat |                 |
|                 | PopulationSim   | ionSim/SPG1/con | run\_spg2       |
|                 |                 | figs/\          |                 |
|                 |                 | settings.yaml   |                 |
|                 |                 |                 |                 |
|                 |                 | outputs/        |                 |
|                 |                 | t*year/*Populat |                 |
|                 |                 | ionSim/SPG2/con |                 |
|                 |                 | figs/\          |                 |
|                 |                 | settings.yaml   |                 |
+-----------------+-----------------+-----------------+-----------------+
| PopulationSim   | PopulationSim   | outputs/        | run\_spg1       |
| Log             | log file        | t*year/*Populat |                 |
|                 |                 | ionSim/SPG1/con | run\_spg2       |
|                 |                 | figs/\          |                 |
|                 |                 | logging.yaml    |                 |
|                 |                 |                 |                 |
|                 |                 | outputs/        |                 |
|                 |                 | t*year/*Populat |                 |
|                 |                 | ionSim/SPG1/con |                 |
|                 |                 | figs/\          |                 |
|                 |                 | logging.yaml    |                 |
+-----------------+-----------------+-----------------+-----------------+
| SPG1 Synthetic  | Synthetic       | outputs/        | spg1PostProcess |
| Households      | Households file | t*year/*Populat |                 |
|                 |                 | ionSim/SPG1/out | spg2Controls    |
|                 |                 | put/\           |                 |
|                 |                 | synthetic\_hous |                 |
|                 |                 | eholds.csv      |                 |
+-----------------+-----------------+-----------------+-----------------+
| SPG1 Synthetic  | Synthetic       | outputs/        | spg2Controls    |
| Households      | Households file | t*year/*Populat |                 |
|                 |                 | ionSim/SPG1/out |                 |
|                 |                 | put/\           |                 |
|                 |                 | synthetic\_hous |                 |
|                 |                 | eholds.csv      |                 |
+-----------------+-----------------+-----------------+-----------------+
| SPG1 Synthetic  | Synthetic       | outputs/        | spg2Controls    |
| Persons         | Persons file    | t*year*/Populat |                 |
|                 |                 | ionSim/SPG1/out |                 |
|                 |                 | put/\           |                 |
|                 |                 | synthetic\_pers |                 |
|                 |                 | ons.csv         |                 |
+-----------------+-----------------+-----------------+-----------------+
| HH by HH        | SPG1 modelwide  | /outputs/t*year | spg2Controls    |
| Category        | summary of      | /*HouseholdsByH |                 |
|                 | households by   | HCategory.csv   |                 |
|                 | category        |                 |                 |
+-----------------+-----------------+-----------------+-----------------+
| Activity        | Activity        | /outputs/t*year | spg2Controls    |
| Locations2      | quantities by   | /*ActivityLocat |                 |
|                 | TAZ (alpha      | ions2.csv       |                 |
|                 | zone)           |                 |                 |
+-----------------+-----------------+-----------------+-----------------+
| Labor Dollar    | Total amount of | /outputs/t*year | spg2Controls    |
| Production      | each type of    | /*laborDollarPr |                 |
|                 | labor produced  | oduction.csv    |                 |
|                 | by each         |                 |                 |
|                 | household       |                 |                 |
|                 | category in     |                 |                 |
|                 | each zone       |                 |                 |
+-----------------+-----------------+-----------------+-----------------+
| SPG1 Region     | Region Level    | outputs/        | spg2Controls    |
| Control         | control for     | t*year/*Populat |                 |
|                 | SPG1            | ionSim/SPG1/dat |                 |
|                 |                 | a/\             |                 |
|                 |                 | control\_region |                 |
|                 |                 | .csv            |                 |
+-----------------+-----------------+-----------------+-----------------+
| SGP2 Synthetic  | Synthetic       | outputs/        | spg2PostProcess |
| Households      | Households file | t*year/*Populat |                 |
|                 |                 | ionSim/SPG2/out |                 |
|                 |                 | put/\           |                 |
|                 |                 | synthetic\_hous |                 |
|                 |                 | eholds.csv      |                 |
+-----------------+-----------------+-----------------+-----------------+
| SPG2 Synthetic  | Synthetic       | outputs/        | spg2PostProcess |
| Persons         | Persons file    | t*year*/Populat |                 |
|                 |                 | ionSim/SPG2/out |                 |
|                 |                 | put/\           |                 |
|                 |                 | synthetic\_pers |                 |
|                 |                 | ons.csv         |                 |
+-----------------+-----------------+-----------------+-----------------+

# Outputs:

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Output File**              **Description**                                                                                                                                                                                    **Address**                                    **Module**
  ---------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- ---------------------------------------------- -----------------
  Seed Households              Seed household file                                                                                                                                                                                outputs/ t*year*/PopulationSim/SPG/data/\      createSeed
                                                                                                                                                                                                                                  seed\_households.csv                           

  Seed Persons                 Seed persons file                                                                                                                                                                                  outputs/ t*year*/PopulationSim/SPG/data/\      createSeed
                                                                                                                                                                                                                                  seed\_persons.csv                              

  HH by HH Size Distribution   SPG1 modelwide summary of households by category                                                                                                                                                   inputs/parameters/ hh\_dist.csv                createSeed

  SPG1 Subseed Control         Controls at the subseed (sub-PUMA) geography. PopulationSim requires at least one geography smaller than the seed geography to run. This geography is fake and has a value of 1 for all entries.   outputs/ t*year*/PopulationSim/SPG1/data/\     spg1Controls
                                                                                                                                                                                                                                  control\_subseed.csv                           

  SPG1 Region Control          Region Level control for SPG1                                                                                                                                                                      outputs/ t*year*/PopulationSim/SPG1/data/\     spg1Controls
                                                                                                                                                                                                                                  control\_region.csv                            

  SPG1 Geo xwalk               xwalk between various geographies in seed and control data                                                                                                                                         outputs/ t*year*/PopulationSim/SPG1/data/\     spg1Controls
                                                                                                                                                                                                                                  geo\_cross\_walk.csv                           

  SGP1 Synthetic Households    Synthetic Households file                                                                                                                                                                          outputs/ t*year/*PopulationSim/SPG1/output/\   run\_spg1
                                                                                                                                                                                                                                  synthetic\_households.csv                      

  SPG1 Synthetic Persons       Synthetic Persons file                                                                                                                                                                             outputs/ t*year*/PopulationSim/SPG1/output/\   run\_spg1
                                                                                                                                                                                                                                  synthetic\_persons.csv                         

  HH by HH Category            SPG1 modelwide summary of households by category                                                                                                                                                   /outputs/t*year/*HouseholdsByHHCategory.csv    spg1PostProcess

  SPG2 Alpha Zone Control      Alpha zone level controls for SPG2                                                                                                                                                                 outputs/ t*year*/PopulationSim/SPG2/data/\     spg2Controls
                                                                                                                                                                                                                                  control\_alpha.csv                             

  SPG2 Region Control          Region level controls for SPG2                                                                                                                                                                     outputs/ t*year*/PopulationSim/SPG2/data/\     spg2Controls
                                                                                                                                                                                                                                  control\_region.csv                            

  SPG2 Geo xwalk               xwalk between various geographies in seed and control data                                                                                                                                         outputs/ t*year*/PopulationSim/SPG2/data/\     spg2Controls
                                                                                                                                                                                                                                  geo\_cross\_walk.csv                           

  SGP2 Synthetic Households    Synthetic Households file                                                                                                                                                                          outputs/ t*year*/PopulationSim/SPG2/output/\   run\_spg2
                                                                                                                                                                                                                                  synthetic\_households.csv                      

  SPG2 Synthetic Persons       Synthetic Persons file                                                                                                                                                                             outputs/ t*year*/PopulationSim/SPG2/output/\   run\_spg2
                                                                                                                                                                                                                                  synthetic\_persons.csv                         

  SGP2 SynPopH                 SWIM format synthetic households                                                                                                                                                                   /outputs/t*year/*SynPopH.csv                   spg2PostProcess

  SPG2 SynPopP                 SWIM format synthetic persons                                                                                                                                                                      /outputs/t*year/*SynPopP.csv                   spg2PostProcess

  SynPop TAZ Summary           SWIM format TAZ summary of synthetic population                                                                                                                                                    /outputs/t*year* /SynPop\_Taz\_Summary.csv     spg2PostProcess
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Output Files:

This section contains the output files and defines the fields within
them.

**filename: spg2\_synthetic\_households.csv**

  -----------------------------------------------------------------------------------------------------
  Field       Description                            Values
  ----------- -------------------------------------- --------------------------------------------------
  NP          Number of persons in household         0 to max number of persons

  BLD         Number of units in structure           01 .Mobile home or trailer
                                                     
                                                     02 .One-family house detached
                                                     
                                                     03 .One-family house attached
                                                     
                                                     04 .2 Apartments
                                                     
                                                     05 .3-4 Apartments
                                                     
                                                     06 .5-9 Apartments
                                                     
                                                     07 .10-19 Apartments
                                                     
                                                     08 .20-49 Apartments
                                                     
                                                     09 .50 or more apartments
                                                     
                                                     10 .Boat, RV, van, etc.

  NWESR       Number of workers                      0 .N/A (less than 16 years old)
                                                     
                                                     1 .Civilian employed, at work
                                                     
                                                     2 .Civilian employed, with a job but not at work
                                                     
                                                     3 .Unemployed
                                                     
                                                     4 .Armed forces, at work
                                                     
                                                     5 .Armed forces, with a job but not at work
                                                     
                                                     6 .Not in labor force

  VEH         Number of vehicles                     0 .No vehicles
                                                     
                                                     1 .1 vehicle
                                                     
                                                     2 .2 vehicles
                                                     
                                                     3 .3 vehicles
                                                     
                                                     4 .4 vehicles
                                                     
                                                     5 .5 vehicles
                                                     
                                                     6 .6 or more vehicles

  hh\_id      Household ID                           1 to max ID

  HHINC2009   Household income in dollars (\$2009)   -999 to max income

  AZONE       Alpha zone                             1 to max zone number
  -----------------------------------------------------------------------------------------------------

**filename: spg2\_synthetic\_persons.csv**

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Field                 Description                  Values
  --------------------- ---------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------
  per\_num              Person ID                    

  AGEP                  Age                          00 .Under 1 year
                                                     
                                                     01..99 .1 to 99 years (Top-coded\*\*\*)

  SEX                   Gender                       1 .Male
                                                     
                                                     2 .Female

  Hh\_id                Household ID                 

  ESR                   Work status                  0 .N/A (less than 16 years old)
                                                     
                                                     1 .Civilian employed, at work
                                                     
                                                     2 .Civilian employed, with a job but not at work
                                                     
                                                     3 .Unemployed
                                                     
                                                     4 .Armed forces, at work
                                                     
                                                     5 .Armed forces, with a job but not at work
                                                     
                                                     6 .Not in labor force

  SCH                   School enrollment            b .N/A (less than 3 years old)
                                                     
                                                     1 .No, has not attended in the last 3 months
                                                     
                                                     2 .Yes, public school or public college
                                                     
                                                     3 .Yes, private school or college or home school

  INDP                  Census Industry code         Industry recode for 2013 and later based on 2012 IND codes, see <https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMSDataDict13.txt>

  OCCP                  Census Occupation code       Occupation recode for 2012 and later based on 2010 OCC codes, see <https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMSDataDict13.txt>

  Occupation            PECAS Occupation ID          Occupation categories consistent with INSERT LINK

  occupationLabel       PECAS Occupation label       Labels for occupation categories

  split\_industry\_id   PECAS Split industry ID      Split industry codes consistent with INSERT LINK

  split\_industry       PECAS Split industry label   Labels for split industry codes
  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

**filename: SynPopH.csv**

  --------------------------------------------------------------------------------
  Field     Description                            Values
  --------- -------------------------------------- -------------------------------
  HHID      Household ID                           

  Persons   Number of persons in household         0 to max persons

  UNITS1    Number of units in structure           01 .Mobile home or trailer
                                                   
                                                   02 .One-family house detached
                                                   
                                                   03 .One-family house attached
                                                   
                                                   04 .2 Apartments
                                                   
                                                   05 .3-4 Apartments
                                                   
                                                   06 .5-9 Apartments
                                                   
                                                   07 .10-19 Apartments
                                                   
                                                   08 .20-49 Apartments
                                                   
                                                   09 .50 or more apartments
                                                   
                                                   10 .Boat, RV, van, etc.

  AUTOS     Number of autos owned                  0 .No vehicles
                                                   
                                                   1 .1 vehicle
                                                   
                                                   2 .2 vehicles
                                                   
                                                   3 .3 vehicles
                                                   
                                                   4 .4 vehicles
                                                   
                                                   5 .5 vehicles
                                                   
                                                   6 .6 or more vehicles

  RHHINC    Household income in dollars (\$2009)   -999 to max income

  AZONE     Alpha zone                             1 to max zone number
  --------------------------------------------------------------------------------

**filename: SynPopP.csv**

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Field              Description           Values
  ------------------ --------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------
  HH\_ID             Household ID          Household ID

  PERS\_ID           Person ID             Person ID

  AGE                Age                   00 .Under 1 year
                                           
                                           01..99 .1 to 99 years (Top-coded\*\*\*)

  SEX                Gender                1 .Male
                                           
                                           2 .Female

  RLABOR             Worker status         0 .N/A (less than 16 years old)
                                           
                                           1 .Civilian employed, at work
                                           
                                           2 .Civilian employed, with a job but not at work
                                           
                                           3 .Unemployed
                                           
                                           4 .Armed forces, at work
                                           
                                           5 .Armed forces, with a job but not at work
                                           
                                           6 .Not in labor force

  SCHOOL             Student status        b .N/A (less than 3 years old)
                                           
                                           1 .No, has not attended in the last 3 months
                                           
                                           2 .Yes, public school or public college
                                           
                                           3 .Yes, private school or college or home school

  INDUSTRY           Industry code         Industry recode for 2013 and later based on 2012 IND codes, see <https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMSDataDict13.txt>

  OCCUP              Occupation            Occupation recode for 2012 and later based on 2010 OCC codes, see <https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMSDataDict13.txt>

  SW\_UNSPLIT\_IND   Unsplit Industry ID   

  SW\_OCCUP          Split Occupation ID   

  SW\_SPLIT\_IND     Split Industry ID     
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------


