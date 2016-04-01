# Select Link
The Select Link (SL) Module was created for appending route information to microsimulated SWIM trips in order to create subarea external matrices for MPO models. 

The only input to the Select Link module is located in the [scenario name]\inputs\t0 directory and is selectLinks.csv.  This file is a mapping of SWIM network links to subarea network zones.  For each link in the file, a select link analysis is run on the saved VISUM assignment paths.  The outputs from the process are stored in the [scenario name]\outputs\tn directory and are:
  - sl_subarea_demand_matrix.csv - Volumes by time period and purpose for all origins and destinations (SWIM zone numbers) in the subarea
  - selectLinkResults.csv - Full mapping of select links to model station numbers

The assignment paths required for Select Link are generated during the SWIM TA module since VISUM saves paths.  If TA was not run, then the user will need to re-run the TA module in the desired year.

# Running SL
The Select Link module is run through the tSteps.csv file by turning on the:
  - SL - Generate Select Link Data
  - SL - Append Select Link To Trips

## Inputs Files
1. inputs\t0\selectLinks.csv 

| FROMNODE | TONODE | DIRECTION | STATIONNUMBER |
|----------|--------|-----------|---------------|
| 15801	| 16091	| OUT	| 1| 
| 16091	| 15801	| IN	| 1| 
| 15980	| 16014	| IN	| 4| 
| 16014	| 15980	| OUT| 	4| 

FROMNODE and TONODE are SWIM links. The DIRECTION field means that the link is going into (IN) or out of (OUT) the selected area. The STATIONNUMBER is the external station of the subarea.

There may be subarea external stations that do not map to a SWIM zone. This may occur because SWIM statewide model has a coarser network and zone density than many urban models. Those links can be left out of the SWIM file. However, all SWIM links that enter/exit the subarea must be mapped to an external station or else trips will be lost.

## Output Files
Select link output is put in the scenario year-specific folder (\[scenario name]\outputs\tstep).  The module outputs the following files, with the key addition being the attributes in the table below.  The resulting files can then be used to inform urban area external models.
  1. Trips_CTTruck_select_link.csv – subarea CT trips
  1. Trips_ETTruck_select_link.csv – subarea ET trips
  1. Trips_LDTPerson_select_link.csv – subarea LDT person trips
  1. Trips_SDTPerson_select_link.csv  – subarea SDT trips
  1. SynPop_Taz_Summary.csv – SWIM zonal household and population data
  1. Employment.csv – SWIM zonal employment data by type

Attributes Added to the Trip List Files by Select Link
| Field	| Description| 
| ------| -----------| 
| HOME_ZONE | Home location zone |
| EXTERNAL_ZONE_ORIGIN | External station if the trip is inbound to the subarea, else origin zone |
| EXTERNAL_ZONE_DESTINATION | External station if the trip is outbound to the subarea, else destination zone |
| SELECT_LINK_PERCENT | Percent of assigned traffic volume between the OD pair on the selected link (i.e. an external station) |


