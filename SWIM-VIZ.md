The SWIM reporting and visualization database provides a consistent and central approach to SWIM outputs.  The SWIM visualization database is a subset of common model outputs for each  scenario.  It consists of the significant and most often used outputs in various summary forms.  The resulting output tables are summarized below.

# Technology
The SWIM VIZ database is implemented in [SQLite](https://www.sqlite.org/).  SQLite was chosen as the database platform since it is easy to use, open source, fast, familiar to ODOT, and has both an R and Adobe Flex interface.

R was chosen as the programming language for the database creation process since R is a high level language for data manipulation with many built-in features useful for this task, is familiar to ODOT, is interpreted so the script can be more easily modified/updated in the future, and because the performance is acceptable for the task.  There are two R scripts:
  - build_Viz_DB.R - run to create a SQLite database for each year for each scenario
  - all_Viz_DBs.R - calls the first script to generate a SQLite database for each year of a scenario.  The script runs the build_Viz.DB.R script for each year and then merges all the databases into one database with a table for each year.  For example, the table Trips_SDT_t16 represents the Trips_SDT time step 16 table (2006).

In addition, the AllZones.csv file is required and defines the ALLZONES table, which is a comprehensive list of all zones in the model, including some additional attributes.  Refer to the ALLZONES table for more information.

# Executing the Scripts
To execute the scripts do the following:
  - Copy the two R scripts and the additional input file (AllZones.csv) to a folder such as Z:/viz.
  - To run the build_Viz_DB.R script, run the script in the scenario year folder of interest – for example on the SDC cluster for year 2006: Z:/viz/SCEN_2006_to_2024_Reference_08Nov/t16.  The script assumes all files to process are in the current working directory, except for the additional input files, which are identified in the script parameters.  The output database is named <scenario name>_t<timestep>.db - for example: SCEN_2006_to_2024_Reference_08Nov_t16.db.  The script can be run at the command line (assuming R is in the system %PATH% environment variable) with:
```
R --no-save < “Z:/viz/build_viz_db.R” > log.txt ALLZONESFILENAME="Z:/viz/allzones.csv" SPATIALONLY=F
```
  - To run the all_Viz_DBs.R script, run the script in the scenario root folder – for example: Z:/models/oregon2tm/SCEN_2006_to_2024_Reference_08Nov.  The script will output a database named <scenario name>.db – for example: SCEN_2006_to_2024_Reference_08Nov.db in the scenario root folder.  This database contains a table for each table in the year databases.  The script can be run at the command line (assuming R is in the system %PATH% environment variable) with:
```
R --no-save < “Z:/viz/all_viz_db.R” > log.txt BUILDDBS=T	BUILDSCRIPTFILENAME="Z:/viz/build_Viz_DB.R"
ALLZONESFILENAME="Z:/viz/allzones.csv" SPATIALONLY=F
```
  - The following script parameters are defined:
      - BUILDDBS – T/F to run build_viz_db.R for each year
      - BUILDSCRIPTFILENAME – filename to the build_Viz_DB.R script
      - ALLZONESFILENAME – filename to the all zones file
      - SPATIALONLY – T/F to generate only spatial tables (not transport tables)

# Tables
  - The ALLZONES table represents all the zones in the model.  
  - The BZONE (land use beta zones) table is created from the ALLZONES table.
  - The ACTIVITYLOCATIONS table represents the quantity of activity generated in the BZONE.  The quantities are in 1990$ except for Household activities which are in Households.  It also contains the quantity of labor used by activity and the employment.
  - The BUYSELLMATRIX table stores the relevant Buy or Sell matrix from PI for each BZONE OD pair for each COMMODITY.  The Sell matrix is stored for labor and the Buy matrix is stored for goods and services.  If an entire column is retrieved from the table and converted to a matrix, then it is important to know that the table is ordered in row major order.
  - The EXCHANGERESULTS table stores demand, supply, price, etc, results from PI by BZONE and COMMODITY.  It also stores the transport component of the utility.
  - The FLR_INVENTORY table stores the sum of the floorspace inventory results from ALD by BZONE and COMMODITY.  It also includes the capacity by BZONE and COMMODITY and the increment change by BZONE and COMMODITY from the last time step.
  - The AZONE table contains the population and employment at the alpha zone level for each travel model (TS) year.
  - The DC_LOGSUM table stores average logsums by BZONE, trip PURPOSE, and market SEGMENT.
  - The TRIPS_SDT table stores aggregated trips and trip distances by trip origin BZONE from SDT by BZONE, HHINC, TRIPPURPOSE, and TRIPMODE.  There is a column of trips for each time period.
  - The TRIPS_LDT table stores aggregated trips and trip distances by trip origin BZONE from LDT by BZONE, HHINC, TRIPPURPOSE, TRIP MODE.  There is a column of trips for each time period.  LDT includes non-commute trips over 50 miles as well.
  - The TRIPS_CT table stores aggregated trips, trip distances, and commodity weights by trip origin BZONE, TRUCKCLASS and COMMODITY.  There is a column of trips for each time period.  There is a column of weights for each time period.  
  - The TRIPS_ET table stores the aggregate trips and trip distances by trip origin BZONE and TRUCKCLASS.  There is a column of trips for each time period.  ET includes EE truck trips and import/export trips within 75 miles of the study area border.
  - Unlike TRIPS_SDT, the TRIPS_SDT_Home table stores aggregated trips and trip distances by HH home BZONE from SDT by BZONE, HHINC, TRIPPURPOSE, and TRIPMODE.  There is a column of trips for each time period.  
  - Unlike TRIPS_LDT, the TRIPS_LDT_Home table stores aggregated trips and trip distances by HH home BZONE from LDT by BZONE, HHINC, TRIPPURPOSE, TRIP MODE.  There is a column of trips for each time period.  LDT includes non-commute trips over 50 miles as well.
  - Unlike TRIPS_CT, the TRIPS_CT_Home table stores aggregated trips, trip distances, and commodity weights by tour production BZONE, TRUCKCLASS and COMMODITY.  There is a column of trips for each time period.  There is a column of weights for each time period.  
  - The TRIPMATRIX table stores total vehicle trip OD matrices for each BZONE OD pair for each time period and mode from SDT, LDT, CT, and ET.  Note that the SR2 and SR3P modes are vehicle trips not person trips.  Common modes/truck classes across SWIM2 modules are aggregated.  The <TOD> parameter means there is a field for each time-of-day: [“am”,”md”,”pm”,”nt”].  If an entire column is retrieved from the table and converted to a matrix, then it is important to know that the table is ordered in row major order.
  - The SKIM table stores for each BZONE OD pair the following network indicator skim matrices: distance, travel time, and toll for peak and offpeak for auto and truck.  The skims are collapsed from AZONES to BZONES by a weighted average of drive alone or truck trips for each OD pair for the time period.  If an entire column is retrieved from the table and converted to a matrix, then it is important to know that the table is ordered in row major order.
  - The LINK_DATA table contains all of the link-level variables kept in Visum.
  - The MODELWIDE table contains various data points such as composite utilities and size by activity and total construction dollars.  
  - The TSTEP table contains information on the time steps modeled in the scenario.