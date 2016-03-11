The Transit Assignment process reads transit demand data created by the previously run SWIM modules and assigns it to the transit network managed in the version file. In the process, various skims are created (time, wait, cost, etc.), as well as assignment results and reports.

The module does not have a local transit network.  Instead, it calculates local transit in-vehicle time and out-of-vehicle time skims according to the [California Statewide Travel Demand Model Local Transit Functions (LTF)](https://github.com/pbsag/tlumip/wiki/Transit-Assignment#documents).  This step also builds transit connectors to the premium network using the LTF in-vehicle time and out-of-vehicle time matrices from the zone centroid to the zone of the nearest X transit stops.  Finally, it adjusts the intracity skims so only the skimmed skims or the LTF skims are available for an OD pair.

# Inputs
The inputs to this process are:
  1. swimNetworkAttrributes.ver – SWIM network version file, which includes zone (i.e. alpha zones) data and main zones (i.e. beta zones) data.  It also contains the highway network and simplified transit network (i.e. no local bus lines).
  1. transitSkimMatrixNames.csv –Skim matrices to be exported to *.zmx files after running transit assignment.
  1. losInfo.csv – Population and annual vehicle revenue miles available for each service area that are used to compute the transit level of service measure for the LTFs. 
  1. intercityrailAssignmentSettings.par – VISUM procedures and settings to initialize the assignment, run a transit assignment for the intercity (long distance travel – LDT) mode for both peak and off-peak periods and calculate required skim matrices for both time period assignments. 
  1. intracityrailAssignmentSettings.par – VISUM procedures and settings to initialize the assignment, run a transit assignment for intracity (short distance travel – SDT) mode for both peak and off-peak periods and calculate required skim matrices for both time period assignments.
  1. Demand matrix ZMX files – Eight demand matrix files in *.zmx format for running highway and transit assignment - demand_matrix_<user class>_<time period>.zmx
  1. tr.properties – the property file specific to the TR module.
  1. IntraCityTransitFares.csv – intracity district to district transit fares.
  1. SynPop_Taz_Summary.csv – TAZ level population and employment for calculating transit service areas

# Scripts
The SWIM_VISUM_Main.py script does all the work.

# Outputs
The outputs of this process are:
  1. Transit skim matrix ZMX files – Four LTF skims, 14 LDT skims and 16 SDT skims - <time period> <user class><skim type>.zmx

# Transit Connectors
Transit access connectors for assignment are built that represent the local bus network.  The connectors are built from each zone to the nearest X transit stops and the connector travel time is set to the min of walk time or LTF time (IVTcoeff * IVTLTF + OVTcoeff * OVTLTF).  The procedure skips stops that serve air mode.

#Local Transit Functions

The LTFs require a P2E variable for calculating the out-of-vehicle time.  The method aggregates population and employment by service area to create the variable P2E density (Population + 2*Employment). It reads the SPG2 TAZ level summary data file for the current year.

The LTFs require transit service area LOS, which is computed as the Population Served / Annual Vehicle Service Miles (in thousands).  A higher value of LOS reflects poorer transit service. The max LOS value for an OD pair is specified by the maxLOS parameter, which is currently set to the highest value for an urban area with transit service.

The LTFs are only calculated for OD pairs with an auto travel time less than the specified max (currently 100 minutes).

Only the skimmed SDT skims or the LTF skims are available for an OD pair.  The method compares the skimmed SDT utility and the LTF utility and takes the best.  The output IVT skim is set to either the skimmed IVT or the LTF IVT.  The remaining skimmed skims (OWT, TWT, WKT, ACT, EGT, and NTR) are set to zero if the OVT skim is used, or vice versa if the skimmed option is the best.  The coefficients for the IVT and OVT time components are specified by the user supplied IVTcoeff and OVTcoeff.  Note that the OVT coefficient in SDT was set equal to the coefficient for first wait time by purpose.

Intracity transit fares are calculated using the zone Fare attribute and the zone OD pair transit fares specified in IntraCityTransitFares.csv.  Intercity fares are calculated based on the following distance function: fareij = tripDistij * (a * tripDistij ^ b). 

# Skims
When the skims are written, the script converts the NTR (number of transfers) skim to number of boardings.  It also sets OD pairs with the NA value to 0 for reading into SWIM.

## Other Files Used by TR
The TR module saves VIZ DB link input table.  The fields to save are specified in inputs\parameters\linkFieldNames.csv.

# Assignment Settings
There are various assignment and skimming settings, including:
  1. transferEqMin = 10 #number of minutes per transfer for calculating transit utility when comparing to LTF utility
  1. numTransitConnectors = 2 #number of transit connectors per zone
  1. walkSpeed = 3 #connector walk speed in mph

## LTF settings
  1. ivtParameters = [[2.8921, -0.0174, 0.0057],[2.7813, -0.0029, 0.0046]] #peak, offpeak
  1. ovtParameters = [[3.2197,  0.0061,-0.0167],[3.0879,  0.0072,-0.0076]] #peak, offpeak
  1. ivt_coeff = 1 #IVT coefficient for comparing LTF IVT to skimmed total utility
  1. ovt_coeff = 2 #OVT coefficient for comparing LTF OVT to skimmed total utility
  1. maxLOS = 300 #max transit service LOS
  1. maxAutoTimeForLTF = 100 #cap on OD pairs to create a local transit option based on max auto time
  1. NA = 999999 #OD not available value in skim

## intercity transit fare settings
  1. intercityTransitFareFuncParams = [1.969,-0.4994] #a, b

# Documents 
[California Statewide Travel Demand Model Local Transit Functions](documents/CSTDM09_Local_Transit_Functions.pdf)
