# Select Link
The Select Link (SL) Module was created for appending route information to microsimulated SWIM trips in order to create subarea external matrices for MPO models.

The only input to the Select Link module is located in the [scenario name]\inputs\t0 directory and is selectLinks.csv. This file is a mapping of SWIM network links to subarea network zones. For each link in the file, a select link analysis is run on the saved VISUM assignment paths. The outputs from the process are stored in the [scenario name]\outputs\tn directory and are:

  - selectLinkResults.csv - Full mapping of select links to model station numbers

The assignment paths required for Select Link are generated during the SWIM TA module since VISUM saves paths. If TA was not run, then the user will need to re-run the TA module in the desired year.

The figure below illustrates how the SL module works. The example shows seven external stations that select a sub-area for the Grants Pass, Medford, and Ashland area. SWIM OD pair 3175 to 1735 has peak period truck demand of 1.0 in year 2010. Origin zone 3175 is located NE of the sub-area and destination zone 1735 is in Medford .  For the OD pair, the SL module reports that 91.3% of the demand is entered through station 3 and the remaining (8.7%) through station 4.

| ASSIGNCLASS | FROMNODETONODE | DIRECTION | FROMZONE | TOZONE | PERCENT | STATIONNUMBER | SELECT_LINK_DEMAND | TOTAL_DEMAND |
| ----------- | ---------------| --------- | -------- | ------ | ------- | ------------- | ------------------ | ------------ |
| d_peak | 11555 11554 | IN | 3175 | 1735 | 0.913 | 3 | 0.913 | 1
| d_peak | 15066 15065 | IN | 3175 | 1735 | 0.087 | 4 | 0.087 | 1

[[https://github.com/pbsag/tlumip/blob/master/figure1.png]]

**Figure 1. Select Link Example**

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
Select link output is put in the scenario year-specific folder ([scenario name]\outputs\tstep). The module outputs the following files, with the key addition to the trip files being the attributes in the table below. The resulting files can then be used to inform urban area external models.
  1. Trips_CTTruck_select_link.csv – subarea CT trips
  1. Trips_ETTruck_select_link.csv – subarea ET trips
  1. Trips_LDTPerson_select_link.csv – subarea LDT person trips
  1. Trips_SDTPerson_select_link.csv  – subarea SDT trips
  1. SynPop_Taz_Summary.csv – SWIM zonal household and population data
  1. Employment.csv – SWIM zonal employment data by type
  1. Alpha2beta.csv – Alpha zone to beta zone correspondence 

| Field	| Description | 
| ------ | ----------- | 
| HOME_ZONE | Home location zone |
| EXTERNAL_ZONE_ORIGIN | External station if the trip is inbound to the subarea, else origin zone |
| EXTERNAL_ZONE_DESTINATION | External station if the trip is outbound to the subarea, else destination zone |
| SELECT_LINK_PERCENT | Percent of assigned traffic volume between the OD pair on the selected link (i.e. an external station) |
| FROM_TRIP_TYPE | Purpose of the previous trip in the tour (COLLEGE, GRADESCHOOL, HOME, OTHER, RECREATE, SHOP, WORK, WORK_BASED |

# Validation
The outputs of the SL module can be used to identify the pattern of trips entering and exiting the sub-area. Desire line plots are a nice way to quickly visualize directionality and magnitude of trips using the sub-area. To demonstrate, six desire line plots of auto trips and truck trips are presented here. Figure 2 to figure 5 are plots of auto trips using Station 1 and Station 7. Figure 6 and Figure 7 are plots of truck trips using Station 1. The plots also show populated places in the sub-area. Darker gray color represents more population. The desire lines are labeled with the number of trips for the OD pair.

[[https://github.com/pbsag/tlumip/blob/master/figure2.png]]

**Figure 2. Auto Trips Entering (IN) at Station 1**

[[https://github.com/pbsag/tlumip/blob/master/figure3.png]]

**Figure 3. Auto Trips Exiting (OUT) at Station 1**

[[https://github.com/pbsag/tlumip/blob/master/figure4.png]]

**Figure 4. Auto Trips Entering (IN) at Station 7**

[[https://github.com/pbsag/tlumip/blob/master/figure5.png]]

**Figure 5. Auto Trips Exiting (OUT) at Station 7**

In general, the patterns of auto trips appear reasonable. The trips are travelling to/from populated places and the urban areas (Medford and Grants Pass) are getting a larger share of the trips. The plots show the importance of the interstate (I-5) in the sub-area. The trips are predominantly using the interstate to travel between towns and external places.

[[https://github.com/pbsag/tlumip/blob/master/figure6.png]]

**Figure 6. Truck Trips Entering (IN) at Station 1**

[[https://github.com/pbsag/tlumip/blob/master/figure7.png]]

**Figure 7. Truck Trips Leaving (OUT) at Station 1**

Truck trips at station 1 use the interstate to enter or exit the sub-area. The interstate runs through the sub-area and connects station 1 and station 6. A large portion of the truck trips are using the interstate to travel between the two stations, which shows how significant external-external truck trips are in the region.