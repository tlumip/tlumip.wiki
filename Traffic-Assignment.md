The Traffic Assignment process reads demand data created by the previously run SWIM modules and assigns it to the highway network. In the process, travel time, distance, and cost skims are created, as well as assignment results and reports. If a path-based assignment algorithm is chosen, then a version file holding the assignment paths is also saved, which can be used in later analyses (such as a select link analysis).  The assignment is run for time periods PK, OP, PM, NT and then a daily is summed up from the results.

# Inputs
The inputs to this process are:
  1. swimNetworkAttributes.ver – SWIM network version file, which includes zone (i.e. alpha zones) data and main zones (i.e. beta zones) data.
  1. inpZMXFileNames.csv –SWIM demand matrices to be imported into VISUM.
  1. worldZoneDistances.csv – Provides distance between external stations and world markets.
  1. hwySkimMatrixNames.csv – Skim matrices to be exported to *.zmx files after running assignment - |time period|mode name|matrix name|.zmx; alpha-zone format. Modes are one of {auto, trn - transit}. Matrix names are one of {
    time - congested auto time (minutes)
    dist - auto distance (miles)
    fftime - free-flow auto time (minutes)
    toll - auto toll cost (dollars)
    Fwt - first wait time  (minutes)
    Twt - transfer wait time  (minutes)
    Ivt - in-vehicle travel time  (minutes)
    Brd - boardings (persons)
    Far - fare ($)
    Awk - access walk -- walk transit only
    Ewk - egress walk
    Xwk - transfer walk
    Ovt - out-of-vehicle time (LTF only) and is a surrogate for Fwt+Twt+Awk+Ewk+Xwk }

  1. pathBasedAssignmentSettings_Full.par – VISUM procedures and settings to initialize the assignment, run a multi-class (auto and truck) path based highway assignment for all four time periods, calculate required skim matrices for both time period assignments and run helper scripts to analyze the assignment quality.
  1. Demand matrix ZMX files – Eight demand matrix files in *.zmx format for running highway assignment - demand_matrix_|user class|_|time period|.zmx
  1. ta.properties – the property file specific to the TA module.

# Outputs
The outputs of this process are:
  1. swimNetworkAttributes.ver – VISUM version file which includes link assignment volumes for each time period + daily
  1. |TimePeriod|_PATHS.ver – VISUM version file which includes time period assignment paths.
  1. Highway skim matrix ZMX files – 32 highway skim matrices in *.zmx format at alpha and beta zone levels.
  1. |TimePeriod|_RelativeGap.png – Plot of relative gap by the number of iterations for time period assignment.
  1. |TimePeriod|_DualityGap.png – Plot of duality gap by the number of iterations for time period assignment.
  1. auto_|TimePeriod|.png – trip length frequency for auto mode for time period assignment.
  1. truck_|TimePeriod|.png – trip length frequency for truck mode for time period assignment.
  1. validateVolumes.png – scatter plot of assigned volumes versus traffic counts.

# Scripts
The scripts used in this process are:
  1. SWIM_VISUM_Main.py
  1. AssignmentQuality.py - Creates a plot of assignment convergence by number of iterations.
  1. TripLengthFrequency.py - Creates trip length frequency plots for auto and truck assignment as well as regression plots of assigned volumes and average annual daily traffic counts.
  1. VolumeStatistics.py - – Creates scatterplots of link assigned volume compared to user specified counts.
  1. PlotChart.py - The plotCharts class does the actual plotting of the highway validation plots

# Assignment Settings

## Volume Delay Functions
The VDFs are defined in the VISUM assignment procedure (par) files under General Procedure Settings + PrT Settings + Volume delay functions.  See the [VDFs table] (https://github.com/pbsag/tlumip/wiki/Coding-Network-Revisions#vdfs) for more info. 

## Link Impedance
The link impedances are also specified in the VISUM assignment procedure (par) files under General Procedure Settings + PrT Settings + Impedances.  The link impedances are:
  1. a = 1 * tCur + 1 * AUTO_COST (in seconds)
  2. d = 1 * tCur + 1 * TRUCK_COST (in seconds)

AUTO_COST and TRUCK_COST are calculated by the procedures as follows:

 1. AUTO_COST = Floor( 144 * TOLL_PrTSys(A) + 17.28 * Length ) 
 2. TRUCK_COST = Floor( 144 * TOLL_PrTSys(E) + 17.28 * Length )

where:
 1. 144 = 3600 (sec/hr) / 25 ($/hr)
 1. 17.28 = 0.12 (cent/mi) / 25 ($/hr) * 3600 (sec/hr) 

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

