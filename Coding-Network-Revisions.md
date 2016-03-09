# Master Network File

All network related inputs are stored in a master VISUM version file by year - inputs\t0\swimNetworkAttributes.ver.  

There can be multiple versions of this file in the inputs because the networks can vary be year.  The base network input file is in `t0` and any additional year specific input files are stored in their respective `tyear` folders.  

When SWIM runs, the `SI` module calls `SWIM_VISUM_Main.py`, which looks in the current year input folder for a VISUM version file, and if it does not find one, then it looks in the next earlier year input folder, and continues to do so until t0.  

# Highway

## Steps to Code a Highway Network Revision
1. Copy the base year input version file to the input folder for the year of the network change.
2. Load the version file into VISUM and start editing the network.
3. Make sure to edit the following link attributes:
    1. TSys Set - allowed user classes (see below)
    2. Length (auto populated by VISUM) - link length in miles
    3. Speed (v0-Prt) - free flow speed
    4. Lanes - number of lanes
    5. Capacity PrT - capacity for shortest path tests (will be overridden by assignment preparation procedures)
    6. Plan no. - functional class 
    7. Toll_PrTSys(A) - a class toll
    8. Toll_PrTSys(E) - e class toll
    8. TEMP_CAPACITY - hourly link capacity per lane; used to calculated CapacityPrT
    9. VDF - link VDF code - see VDF lookup coding in `SWIM_VISUM_Main.py`

## Transport Systems

| Transport System | Description       | Status |
|------------------|-------------------|----------|
| a                | personal car      |          |
| b                | intracity bus (local) | not modeled         |
| d                | truck 1 | not used |
| e                | truck 2 | only truck class used |
| f                | truck 3 | not used |
| g                | truck 4 | not used |
| h                | truck 5 | not used |
| i                | intercity bus (greyhound)     |          |
| l                | light rail        |          |
| m                | amtrak            |          |
| n                | air               | in network but not used         |
| r                | other rail        |          |
| t                | intercity rail    |          |
| x                | eXpress bus,  BRT |          |
| w                | transit walk      |          |


## Other Input Files
1. inputs\parameters\hwySkimMatrixNames.csv - names of the highway skims that are export to ZMX for use by PT and other models.  This does not need to be changed.
2. inputs\parameters\inpZMXFileNames.csv - names of the demand matrices read into VISUM for assignment.  This does not need to be changed.
3. inputs\parameters\linkFieldNames.csv - names of link fields saved to AllLinks.csv for input into the VIZ database.

# Transit

## Other Inputs Files
1. inputs\t0\IntraCityTransitFares.csv - district to district transit fares 
2. inputs\parameters\losInfo.csv - Local Transit Function (LTF) transit service area level-of-service definition file.
3. inputs\parameters\transitSkimMatrixNames.csv - names of the transit skims that are export to ZMX for use by PT and other models.  This does not need to be changed.

# Other Network Related Input Files
1. inputs\parameters\air_inputs.csv - Air network skims (such as travel time, distance, fare)
2. inputs\parameters\zoneFieldNames.csv - names of the zone fields that are export to alpha2beta.csv, ActivityConstraintsI.csv, FloorspaceInventory.csv, FloorspaceI.csv, AllZones.csv, AgForestFloorspace.csv, ActivityTotalsI.csv, LandSQFTxZoning.csv for use by other models.  This does not need to be changed.

# Select Link

## Inputs Files
1. inputs\t0\selectLinks.csv 