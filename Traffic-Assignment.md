The Traffic Assignment process reads demand data created by the previously run SWIM modules and assigns it to the highway network. In the process, travel time, distance, and cost skims are created, as well as assignment results and reports. If a path-based assignment algorithm is chosen, then a version file holding the assignment paths is also saved, which can be used in later analyses (such as a select link analysis).  The assignment is run for time periods PK, OP, PM, NT and then a daily is summed up from the results.

# Inputs
The inputs to this process are:
  1. swimNetworkAttributes.ver – SWIM network version file, which includes zone (i.e. alpha zones) data and main zones (i.e. beta zones) data.
  1. inpZMXFileNames.csv –SWIM demand matrices to be imported into VISUM.
  1. worldZoneDistances.csv – Provides distance between external stations and world markets.
  1. hwySkimMatrixNames.csv – Skim matrices to be exported to *.zmx files after running assignment 
  1. pathBasedAssignmentSettings_Full.xml – VISUM procedures and settings to initialize the assignment, run a multi-class (auto and truck) path based highway assignment for all four time periods, and calculate required skim matrices for both time period assignments.  Note that "use paths from assignment" is turned off in skimming in order to produce more stable and consistent skims, especially for toll cost.  
  1. Demand matrix ZMX files – Eight demand matrix files in *.zmx format for running highway assignment - demand_matrix_|user class|_|time period|.zmx
  1. ta.properties – the property file specific to the TA module.

# Outputs
The outputs of this process are:
  1. swimNetworkAttributes.ver – VISUM version file which includes link assignment volumes for each time period + daily as user-defined attributes.
  1. |TimePeriod|_PATHS.ver – VISUM version file which includes time period assignment paths.
  1. Highway skim matrix ZMX files – Highway skim matrices in *.zmx format at alpha zone level, named as |time period|auto|matrix name|.zmx where matrix names are one of {
    time - congested auto time (minutes)
    dist - auto distance (miles)
    fftime - free-flow auto time (minutes)
    toll - auto toll cost (dollars)}

# Scripts
The scripts used in this process are:
  1. SWIM_VISUM_Main.py

# Assignment Settings

## Volume Delay Functions
The VDFs are defined in the VISUM assignment procedure (par) files under General Procedure Settings + PrT Settings + Volume delay functions.  See the [VDFs table] (https://github.com/tlumip/tlumip/wiki/Coding-Network-Revisions#vdfs) for more info. 

## Link Impedance
The link impedances are also specified in the VISUM assignment procedure (par) files under General Procedure Settings + PrT Settings + Impedances.  The link impedances are:
  1. a = 1 * tCur + 1 * AUTO_COST (in seconds)
  2. d = 1 * tCur + 1 * TRUCK_COST (in seconds)

AUTO_COST and TRUCK_COST are calculated by the procedures as follows:

1. TRUCK_COST = Floor(92.21*[TOLL_PRTSYS(D)]+11.07*[LENGTH])
1. AUTO_COST (Peak) = Floor(186.63*[TOLL_PRTSYS(A)]+22.40*[LENGTH])
1. AUTO_COST (Off Peak) = Floor(280.59*[TOLL_PRTSYS(A)]+33.67*[LENGTH])

where:
 1. 92.21 = 3600 (sec/hr) / 39.04 ($/hr)
 1. 11.07 = 0.12 ($/mi) / 39.04 ($/hr) * 3600 (sec/hr)
 1. 186.63 = 3600 (sec/hr) / 19.29 ($/hr)
 1. 22.40 = 0.12 ($/mi) / 19.29 ($/hr) * 3600 (sec/hr)
 1. 280.59 = 3600 (sec/hr) / 12.83 ($/hr)
 1. 33.67 = 0.12 ($/mi) / 12.83 ($/hr) * 3600 (sec/hr) 

The above calculations use Metro VOT assumptions (2010 dollars): $39.04/hr for trucks, $19.29/hr for auto peak, and $12.83/hr for auto off-peak.

## Time Period Capacity
The link CapPrT field is used by VISUM for assignment period total link capacity.  The field is calculated in the procedure files as follows: |TimePeriod|_VOL_FACTOR * CAP_PER_HR * NUMLANES

## Connector travel times
Connector travel times are calculated by the procedures as 3600 * Length / 25.

## Assignment methods settings
The path-based assignment is set to 50 iterations with a relative gap of 0.0001.

## Intrazonal skims
Intrazonal skims are set to 0.5 * row minimum 

## Other Assignment Settings
  1. truckPCU = 1 #set in `SWIM_VISUM_Main.py`
  2. truckDemandClass = "d" #set in `SWIM_VISUM_Main.py`
  3. speed = 50.0/60.0 #speed (mi/min) to compute skims between world markets and external stations
