This page briefly lists and describes the ["helper functions"](https://github.com/tlumip/tlumip/tree/master/root/scenario/model/helper_scripts) (or scripts) that have been developed for reviewing SWIM runs and output.  Below is a list of the functions to-date with a brief description:

* [VolumePull.R](#volumePullr)
* [PopEmpPull.R](#PopEmpPullr)
* [AA_Converge_Check.R](#aa_converge_checkr)
* [RunRestart.R](#runrestartr)
* [t29FileCopy.R](#t29FileCopyr)
* [t19FileCopy.R](#t19FileCopyr)
* [check_SWIM_Skims.R](#check_swim_skimsr)
* [zmx](#zmx)
* [Average_Viz_DB.R](#average_viz_dbr)

## VolumePull.R
This script is designed to quickly pull and summarize volume information from "selectLinks.csv" files. Select Link files are used to pull trip tables and external model information from SWIM, and this function lets a user quickly evaluate the traffic conditions on those pre-identified links though time.  The script pulls, summarizes and plots:
* Total (daily) Volumes
* Auto Volumes
* Truck Volumes
* Along with pre-calculating growth rate information for each link (which can be used for quick information for informing external station growth rates, when the selectLinks.csv file is being used for an urban area's external model).

The user updates the head of the script to point to the pre-run SWIM scenario databases of interest;
* Names the scenarios, with a short easily read names,
* Picks colors for each scenario,
* And points the script to naming fields in the selectLinks.csv file.

The user needs to point the script to the following fields in selectLinks.csv:
* Route - a field of the route that the link is on (should be the same name for both directions of the link).
* Direction - a field specifying the direction of the link (NB / SB or In / Out).
* Description - (optional) an optional field that is appended to Route (blank if NA is coded).  The purpose is that if the route is common (like I-5 crosses through an area twice, the description can help add further detail (like MP, or bridge location, or cross road).  As with Route, this description should be the same for both directions.  A unique label of both Route and Direction is used to group common links for plotting the results for a cross section of the road (both directions).

After the user provides descriptions of the scenarios / databases, and the fields to use in selectLinks.csv, then the script is ready to run.  The script should run in under a minute, when complete three files will be output into the working directory:
* CompleteVolumeData.csv - a table copy of all the volume data pulled from all scenarios used in the plots,
* VolumeTrends_byDirection.pdf - a plot of the total, auto and truck volume and growth rates over time for each scenario and each link,
* VolumeTrends.pdf - a plot of the total, auto and truck volume and growth rates over time for each scenario where both directions for a given set of links have been added together (as opposed to plotted separately).

## PopEmpPull.R
This script is designed to quickly pull and summarize zonal population and employment information from a user defined file ["selectedRegions.csv"](https://github.com/tlumip/tlumip/blob/master/root/scenario/model/helper_scripts/selectedRegions.csv). The script pulls, summarizes, and plots Population and employment by scenario across time.  Additionally annual growth rates for both Population and employment are provided.

The user updates the head of the script to point to the pre-run SWIM scenario databases of interest;
* Names the scenarios, with a short easily read names, and
* Picks colors for each scenario.

In addition to editing the the header of the script, the user will also need to populate the 'selectedRegions.csv' file.  The link above provides an example of what this might look like for the Salem-Keizer area.  In that example is a case where a user might want to review SWIM population and employment growth for the model region, for the surrounding counties, and maybe a select set (list) of zones, like the zones that make up the West Salem section of the Salem-Keizer model.

There are three fields in this file:
* Region_Name - a pretty name for plotting and referencing the region of interest
* AggField - the name of what zone categorization field should be used to aggregate the data
* Identifier - the indexing field of which zones should be summarized based on the AggField

Region Name is just as simple as a user defined name; it can be any shorthand name that is meaningful to the user.  AggField is limited to the zone categories available in the SWIM database, those are:
- BZONE
- STATE
- COUNTY
- MPO
- ACT
- MPOmodeledzones

The user must be familiar enough with SWIM to know what options (categories) have been coded for any of these fields.  As an example, if a user chooses "MPOmodeledzones" as the AggField, they have to go into the SWIM version file, review that zone attribute and see that "SKATS" is a viable "Identifier" for that field.  So the AggField and the Identifier field are used together and the Identifier has to be a valid selection within the chosen AggField.  As an example "Marion" would not show up in the "MPO" field, but is available in the "COUNTY" field.

The example also as the "AggField" of "None".  If "None" is called the code will not use an aggregation field.  Instead the region named in that row will be aggregated based on a list of Alpha zones (separated by spaces) provided in the "Identifier" field.  When the three fields for all Regions of interest have been populated, the "selectedRegions.csv" is complete.

After the user provides descriptions of the scenarios / databases in the header of the script, and has populated the selectedRegions.csv file, then the script is ready to run.  The script should run in a few seconds; when complete two files will be output into the working directory:
* CompletePopEmpData.csv - a table copy of all the population and employment data pulled from all scenarios for all the regions used in the plots, and
* PopEmp_Growth.pdf - a plot of the population and employment growth over time for each scenario for each region identified in selectedRegions.csv


## AA_Converge_Check.R 
This is a short set of lines that helps a user determine if any AA years in a given run did not converge.  For several years, SWIM was having an issue with final SWIM years not converging.  This script was developed to quickly point to an "main_event.log" file and pull out any "FATAL" errors that identified a flag from AA where it did not converge.  To operate simply drag into an open R window and point to the "main_event.log" file in the root directory of the scenario of interest.  The script will report the time stamp of any AA runs that failed to converge.  More than one time-stamp means that AA failed more than one time.  To figure out specifically which years failed, compare the time-stamp reported by R to the time-stamps in the scenarios "model_report.txt" record.  This quick manual step will allow the user to determine which AA years failed to converge.

## RunRestart.R
This script automates the manual restart process listed out here - [`Restarting failed run`](https://github.com/tlumip/tlumip/wiki/running-scenarios#restarting-a-failed-model-run). To operate, the user simply drags this helper file into an open R window and then navigates to the "model_report.txt" file in the root directory of the scenario of interest.  The help file reads that model report, determines where the model died and then generates a "run_restart.bat" file in the root directory for the scenario selected.  The "run_restart.bat" file is a file generated by completed the steps listed in the link above.  To restart the run the users simply types "run_restart.bat" into the command window instead of "build_run.bat" or "run_model.bat".  Note that running either of those two files after run as failed mid-step will typically destroy a persons ability to restart the run and to use the "RunRestart.R" script.

## t29FileCopy.R
SWIM has been in development for roughly 2 decades now.  The current SWIM 2.5/2.6 implementation has a base year of 2010, with land use start years of 2009 and 2008 (t19, t18).  The unintended benefit of these older base years is that SWIM runs ~10 years of historic years to compare observed data against.  Given that the years from 2008 to the present have already occurred, there's no reason to run these years for every scenario.  A one time run of these years is sufficient and then all future scenarios can build off of the run of the historic years.  The t29FileCopy.R script copies over all the output files needed to do run a scenario starting in 2020 (with a land use run in 2019, t29).  As additional years pass, this script could be updated (along with the [historic run](https://github.com/tlumip/tlumip/blob/master/root/scenario/model/config/tsteps_Historic.csv)) to have the start year continue to move into the future; 2021, 2022, 2023...

To run this file the user needs to first setup a new scenario (where the start year will be post-historic, like 2020) with the model and inputs folder (and build_run.bat).  Then this script can be used to point to a scenario where the historic years have been run (specifically where transport, PT, has been run in the year prior to the new start year, in this case that means 2019, t29).  Running the script as currently written will build the outputs folder in the new setup scenario (where 2020 is the start year) along with the t28 and t29 folders and populate those two folders with all the files needed to run SWIM where 2019 is a re-run of the land use model (AA) and 2020 is the first full year in the new scenario.  Again, these years are flexible, the user would just need to modify the year pointers in this file and ensure the historic scenario run being references was run properly.  After this file copy script is run, and the input and model folder have been properly moved to the new scenario to be run (at 2020), the new scenario can be started at 2020 with a TSTEP file like [this example](https://github.com/tlumip/tlumip/blob/master/root/scenario/model/config/tsteps_Mid.csv).  

## t19FileCopy.R
This script was written to copy over only required t19 starting matrices.  There are a variety of different occasions when t19 skims will need to be updated.  With no better information, usually t20 is the best source of information (assuming that skims in t19 - 2009 - will be close enough to equal to t20).  Examples of when t19 skims may need to be updated are when the zone system has changed or assumptions around the costs of travel have been revised.  In both cases (and in other situations) this likely change the time / cost / accessibility matrices enough, such that they should be updated.  Again, the best source of new information is t20 assuming that the skims in t19 should be almost identical to t20.  A brute force method to complete the copy, is to select the 400+ zmx (matrix) files from t20 and copy them to t19.  This method works of course, however; a) it takes longer, and b) it creates a mess.  That's because t19 [(as seen in the repo)](https://github.com/tlumip/tlumip/tree/master/root/scenario/outputs/t19) only has 86 files that need to be updated from t20.  Therefore this script was created which is easy to run and only copies over the specific files of interest.  Making it a great tool for selecting just the files that would be needed to update the repo (if the work involves updating the t19 skims in the repo).  

## check_SWIM_Skims.R
This script provide R functions and examples for how to read in swim skims and pull out skim specific data for analyzing and understanding the trends and detail inside the many SWIM skims that are produced by a given run.  This script is not a "drag and run" like the examples "helpers" above.  This script serves as an example.  The user is meant to open the script, modify based on the needs of the specific question or analysis and operate likely in a line-by-line, or command prompt type of fashion.

## zmx
This folder, [`zmx`](https://github.com/tlumip/tlumip/tree/master/root/scenario/model/helper_scripts/zmx), contains four scripts all related to reading and writing SWIM matrix files, which are in ZMX.  
  - readZMXFile.R
  - writeZMXFile.R
  - convertZMXtoOMX.R
  - omx.r  

The long term plan is to move SWIM from ZMX to OMX.  [OMX](https://github.com/osplanning/omx) is a more universal format (in the cases where the SWIM skims need to be analyzed in additional software like VISUM), and so it can be helpful to convert SWIM ZMX matrices to OMX format in some cases for additional analysis.

## Average_Viz_DB.R
This script creates a single database with specified data fields averaged from multiple SWIM VIZ databases. The data fields to average are specified in a ".csv" file (input to the script). The script also provides an option to write a list of tables and fields from the databases, from which the above ".csv" file is created.

The script works in two parts and at any given time only one part is run. The **first part** is run by setting `masterTable = T`, this  writes out the contents of the databases to a ".csv" file. Then the user would need to edit the file and specify the fields to query in "key_fld" column with values "KEYS", "FLDS" and "NULL" (the fields are described under [methodology](https://github.com/tlumip/tlumip/wiki/Helper-Scripts#methodology) section). The **second part** is run by setting `masterTable = F`, this outputs a database with averaged values of the data fields specified in the ".csv" file from the first part. The script also checks and compares the contents of the databases and writes out an indicator field with TRUE or FALSE indicating whether the structure of the tables and content of the fields are of the same dimensions between the databases.

### Required Packages
“RSQLite” libraries (3.11.1 or higher) are required to read SQL databases in R.  To install this package:

* Open programs and then select R 
* Enter >  utils:::menuInstallPkgs() , this will open a list of mirror sites from which libraries can be downloaded
* Select a mirror site and click OK, this will open a list of packages to choose from
* Select “RSQLite” package to install 

### Script Settings
The user needs to specify the path and file names for the following settings:

* `dbFileNames`: List of all the input databases (full path) to be averaged 
* `outputDbFileName`: Output averaged database file
* `masterTable`:  A flag (T or F) to write out contents of the database (list of tables and fields)
* `outMasterTable`: Output file for masterTable
* `onlyCommonTstep`: A flag (T or F) to only compare common TSTEPs across databases
* `outCheckFile`: Output file for the database checker

![User Settings](images/user_options.png)

### Methodology
The script performs three tasks:

1. Checker
1. Master Table
1. Average Databases

**Checker**

In this task, the script checks and compares the contents of the databases. It also writes out an indicator field with TRUE or FALSE indicating whether the structure of the tables and content of the fields are of the same dimensions between the databases. All of the databases are compared with the first database specified in the dbFileNames list. The contents of the checker file are as shown below. 

![Checker File](images/checker_file.png)

The fields in the output checker file are described in table below.

|Field Name|	Description|	Example|
|:-----------|:-----------|:----------------|
|dbname_\<n>|	nth database file name|	SCEN_ned_test_t20.db|
|tnum_\<n>|	table number in the nth database|	1
|tname_\<n>|	table name in the nth database|	ALLZONES
|fnum_\<n>|	field number in the nth database|	1
|fname_\<n>|	field name in the nth database|	AZONE
|records_\<n>|	length of fields of fname_\<n> in table tname_\<n> of the nth database|	2966
|id_\<n>|	tnum + fnum; a concatenated index number for the field|	1-1
|flgTname_\<n>|	table nth database matches the table in the first database|	 TRUE
|flgFrecords_\<n>|	field contents nth database matches the field contents in the first database|	 TRUE

If the number of tables is different between the databases then the script stops here and prints out the following statement:

` [1] "Database files 1 C:\\projects\\Tlumip\\swimviz\\SCEN_2006to2036FrtPlanHiCost.db  and 2 C:\\projects\\Tlumip\\swimviz\\SCEN_2006to2036FrtPlanHiCost.db have different tables"`

**Master Table**

This step is run only when the user specifies the option `masterTable = T`. During this step, the script outputs the structure and contents of the first database in `dbFileNames` to the user specified `outMasterTable.csv` file. A field called “key_fld” with value “NULL” is also written out the the output. The user needs to edit the output file to specify data fields to  average by editing the “key_fld" column to be one of the following:

1. KEYS: Fields that are unique to the table and that will be used to select fields to average
2. FLDS: Value fields to average
3. NULL: Fields not used in the averaging process

An example setup is shown below, where the ActivityLocations fields QUANTITY, LABORUSEQTY, and EMPLOYMENT are averaged by BZONE, ACTIVITY, and TSTEP.  When this option, masterTable = T, is selected the script ends here after writing the outMasterTable.csv file. 

![Master Table](images/master_table.png)

Description of the fields in the master file are provided below:

|Field Name|	Description|	Example
|:-------|:------------|:--------------|
|tnum|	table number in the first database|	1
|tname|	table name in the first database|	ALLZONES
|fnum|	field number in the first database|	1
|fname|	field name in the first database|	AZONE
|KEYS_FLDS|	Key fields and value fields to use in the averaging process|	KEYS, FLDS, or NULL

**Average Databases**

After the user has specified the data fields in the output master table produced by the script, the script can be run by setting `masterTable = F`. The script reads the user specified master table to query the data tables according to the key fields. Some example queries for averaging are shown below. 

![Example Average Queries](images/example_average_queries.png)

The script loops through each query and collects the data to a temporary file. As the scripts loops through the list of queries, the temporary file is constantly updated with the corresponding table and field values from the other databases. Once all of the listed databases have been read, the temporary file contains all the required fields and values to average.  

The script then averages the values and writes the output database as below.

![Averaging Databases](images/averaging_databases.png)


