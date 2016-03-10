The Transit Assignment process reads transit demand data created by the previously run SWIM modules and assigns it to the transit network managed in the version file. In the process, various skims are created (time, wait, cost, etc.), as well as assignment results and reports. When no previous runs are available, the model must use dummy demand matrices to bootstrap – the reason for this is that VISUM will not perform assignment if there is no demand.
It calculates the local transit in-vehicle time and out-of-vehicle time skims according to the California Statewide Travel Demand Model Local Transit Functions.  This step also builds transit connectors to the premium network using the LTF in-vehicle time and out-of-vehicle time matrices from the zone centroid to the zone of the nearest X transit stops.  Finally, it adjusts the intracity skims so only the skimmed skims or the LTF skims are available for an OD pair.
Inputs
The inputs to this process are:
1)	swimNetworkAttrributes.ver – SWIM network version file, which includes zone (i.e. alpha zones) data and main zones (i.e. beta zones) data.  It also contains the highway network and simplified transit network (i.e. no local bus lines).
2)	transitSkimMatrixNames.csv –Skim matrices to be exported to *.zmx files after running transit assignment.
3)	losInfo.csv – Population and annual vehicle revenue miles available for each service area that are used to compute the transit level of service measure for the Local Transit Functions. 
4)	intercityrailAssignmentSettings.par – VISUM procedures and settings to initialize the assignment, run a transit assignment for the intercity (long distance travel – LDT) mode for both peak and off-peak periods and calculate required skim matrices for both time period assignments. The set of operations available in this procedure are shown in Figure 3. 
Figure 3 – LDT transit assignment procedure file
 

5)	intracityrailAssignmentSettings.par – VISUM procedures and settings to initialize the assignment, run a transit assignment for intracity (short distance travel – SDT) mode for both peak and off-peak periods and calculate required skim matrices for both time period assignments. The set of operations available in this procedure are show in Figure 4.
Figure 4 – SDT transit assignment procedure
 

6)	Demand matrix ZMX files – Eight demand matrix files in *.zmx format for running highway and transit assignment - demand_matrix_<user class>_<time period>.zmx
where:
user class = (sdt – short distance (intracity), ldt – long distance (intercity)) 
time period = (ampeak, mdoffpeak, ntoffpeak, pmpeak)

7)	tr.properties – the property file specific to the TR module.
8)	IntraCityTransitFares.csv – intracity district to district transit fares.
9)	SynPop_Taz_Summary.csv – TAZ level population and employment for calculating transit service areas
Scripts
The scripts used in this task are:
1)	SWIM_VISUM_Main.py – includes the functions to calculate the local transit function skims and adjust the skimmed skims based on the LTF skims.
Outputs
The outputs of this process are:
1)	Transit skim matrix ZMX files – Four LTF skims, 14 LDT skims and 16 SDT skims - <time period> <user class><skim type>.zmx
where:
time period = (pk – peak, op - offpeak)
user class = (wlt – local transit function, wicr – intercity (LDT), wt – intracity (SDT))
skim type =  (ivt – in-vehicle time, fwt – first wait time, twt – transfer wait time, xwk – transfer walk time, awk – access time, ewk – egress time, brd – boardings, far – fare, ovt – out-of-vehicle time)

d)	Transit Assignment and Local Transit Functions
a.	writeTransitSkimZMX – Writes transit skim matrices for both time periods to *.zmx format files by calling writeZMX method.  Converts the NTR (number of transfers) skim to number of boardings.  Also sets OD pairs with NA value to 0 for reading into SWIM.
b.	zoneServiceLookup – This method assigns a level of service (LOS) to each alpha zone based on the service area of that particular alpha zone by calling losCompute method.
c.	calcServiceAreaData – This method aggregates population and employment by service area to create the variable P2E density (Population + 2*Employment) used in the regression equation for out-of vehicle functions for local bus. It reads the SPG2 TAZ level summary data file for the current year.
d.	losCompute – Computes level of service for transit service areas and is called by zoneServiceLookup. LOS is computed as the Population Served / Annual Vehicle Service Miles (in thousands).  A higher value of LOS reflects poorer transit service. The max LOS value for an OD pair is specified by the maxLOS parameter, which is currently set to the highest value for an urban area with transit service.
e.	buildTransitConnectors – This method builds transit access connectors for assignment that represent the local bus network.  The connectors are built from each zone to the nearest X transit stops and the connector travel time is set to the IVTcoeff * IVTLTF + OVTcoeff * OVTLTF.  The procedure skips stops that serve air mode.
f.	createLocalbusSkimmatrix – This method computes the IVT and OVT matrices by solving the regression functions using the input matrices.
g.	createLocalBusSkims– This method creates the local bus IVT and OVT skims by calling the createLocalBusSkimMatrix function, which does the actual calculations.  This method also specifies for which OD pairs to calculate the LTF IVT and OVTs based on the off peak auto travel time being less than the user specified maxAutoTimeForLTF.
h.	adjustSkimsDueToLTF – This method adjusts the SDT skims so only the skimmed SDT skims or the LTF skims are available for an OD pair.  It compares the skimmed SDT utility and the LTF utility and takes the best.  The output IVT skim is set to either the skimmed IVT or the LTF IVT.  The remaining skimmed skims (OWT, TWT, WKT, ACT, EGT, and NTR) are set to zero if the OVT skim is used, or vice versa if the skimmed option is the best.  The coefficients for the IVT and OVT time components are specified by the user supplied IVTcoeff and OVTcoeff.  Note that the OVT coefficient in SDT was set equal to the coefficient for first wait time by purpose.
i.	calcFareMatrices – This method calculates intracity and intercity transit fares.  Intracity transit fares are calculated using the zone Fare attribute and the zone OD pair transit fares specified in IntraCityTransitFares.csv.  Intercity fares are calculated based on the following distance function: fareij = tripDistij * (a * tripDistij ^ b). 



## Other Files Used by TR
1. inputs\t0\IntraCityTransitFares.csv - district to district transit fares 
2. inputs\parameters\losInfo.csv - Local Transit Function (LTF) transit service area level-of-service definition file.
3. inputs\parameters\transitSkimMatrixNames.csv - names of the transit skims that are export to ZMX for use by PT and other models.  This does not need to be changed.
4. inputs\parameters\linkFieldNames.csv - names of link fields saved to AllLinks.csv for input into the VIZ database.

# Assignment Settings
There are various assignment and skimming settings, including:

transferEqMin = 10
ivtPeakIntraSkimNum = 39
ivtOffpeakIntraSkimNum = 47
ivtPeakInterSkimNum = 25
ivtOffpeakInterSkimNum = 32

#highway skim matrix names
timeMatNames = ['pkautotime', 'opautotime']#'pmautotime','ntautotime']
distMatNames = ['pkautodist', 'opautodist']#,'pmautodist','ntautodist']

#LTF settings
ivtParameters = [[2.8921, -0.0174, 0.0057],[2.7813, -0.0029, 0.0046]] #peak, offpeak
ovtParameters = [[3.2197,  0.0061,-0.0167],[3.0879,  0.0072,-0.0076]]
ivtFileNames = ['pkwltfivt', 'opwltfivt']
ovtFileNames = ['pkwltfovt', 'opwltfovt']
ivtMatNums = [21,22] #pk,op
ovtMatNums = [23,24] #pk,op
ivt_coeff = 1
ovt_coeff = 2
maxLOS = 300
maxAutoTimeForLTF = 100
NA = 999999
numTransitConnectors = 2
walkSpeed = 3

#intercity transit fare function
intercityTransitFareFuncParams = [1.969,-0.4994]

# Documents 
[California Statewide Travel Demand Model Local Transit Functions](documents/CSTDM09_Local_Transit_Functions.pdf)
