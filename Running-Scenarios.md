# Creating a New Scenario

To create a new model scenario:

  1. Pull recent changes from the git repository.
  2. Make a copy of the `scenario` folder, and name it something meaningful to the Scenario, for example `scenario_name`.
  3. Ensure the model files in [`tlumip/root/model/`](https://github.com/pbsag/tlumip/tree/master/root/model) are unpacked. See the `tlumip/root/model/` README file for instructions.
  4. Make all scenario specific changes (editing network and land use in Visum, ALD and AA inputs in `parameters`,...)
  5. Ensure the [`tsteps.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/model/config/tsteps.csv) file is configured to run the modules and years that are intended for the new scenario.
  6. Build the run_model files by running [`build_run.bat`](https://github.com/pbsag/tlumip/blob/master/root/scenario/build_run.bat), this creates `run_model.bat`
  7. Run the model using the `run_model.bat` that the `build_run.bat` creates

## Restarting a failed model run

To restart a failed model run, you 
  1. Copy `model/code/model_runner/model_runner_batch.bat` into the `scenario_name` directory.
  2. Delete all commands after the java startup prior to the fail point.
  3. Run the edited script.

For example, if you wanted to start the model in TA for year 23, your edited `model_runner_batch.bat` file would look like this:

```sh
@ECHO OFF
echo. 2>"E:\tlumip\root\transit_fix\model_report.txt"
cmd /C ""E:\tlumip\root\transit_fix\model\code\report.bat" *****Model run started*****>>"E:\tlumip\root\transit_fix\model_report.txt" 2>&1"
cmd /C ""E:\tlumip\root\transit_fix\model\code\report.bat" Starting file monitor>>"E:\tlumip\root\transit_fix\model_report.txt" 2>&1"
start "" "E:\tlumip\root\model\lib\java7\jre\bin\java.exe" -cp "E:\tlumip\root\transit_fix\model\code\tlumip.jar;E:\tlumip\root\transit_fix\model\code\xmlrpc-2.0.jar;E:\tlumip\root\transit_fix\model\code\commons-codec-1.3.jar;E:\tlumip\root\transit_fix\model\code;E:\tlumip\root\transit_fix\model\config" "-Dlog4j.configuration=info_log4j_fileMonitor.xml" -server com.pb.common.daf.admin.FileMonitor "E:/tlumip/root/transit_fix/model/config/commandFile.txt" "E:/tlumip/root/transit_fix/model/config/startnode0.properties"
cmd /C "ping 127.0.0.1 -n 31 > NUL"
IF %ERRORLEVEL% NEQ 0 GOTO MODEL_ERROR
# deleted lines #
cmd /C ""E:\tlumip\root\transit_fix\model\code\report.bat" Starting TA in year 23>>"E:\tlumip\root\transit_fix\model_report.txt" 2>&1"
"E:\tlumip\root\model\lib\java7\jre\bin\java.exe" -cp "E:\tlumip\root\transit_fix\model\code\tlumip.jar;E:\tlumip\root\transit_fix\model\code\xmlrpc-2.0.jar;E:\tlumip\root\transit_fix\model\code\commons-codec-1.3.jar;E:\tlumip\root\transit_fix\model\code;E:\tlumip\root\transit_fix\model\config" -Xmx3000m "-Dlog4j.configuration=info_log4j.xml" -server com.pb.tlumip.ao.ModelEntry NED "property_file=E:/tlumip/root/transit_fix/outputs/t22/ned.properties"
IF %ERRORLEVEL% NEQ 0 GOTO MODEL_ERROR
```

# Adjusting Scenario Attributes

Scenario-Specific Modifications
If there are code updates or other structural changes to the model, then the files in the `scenario_name/model/` directories may need to be changed. In general, the files which are changed to make a scenario unique are contained in the `scenario_name/inputs/` directory. The `scenario_name/inputs/parameters/` and `scenario_name/inputs/t[year]/` directories contain various files that can be used to customize a scenario, and the descriptions of these files can be found in each of the specific module sections, for instance input files for NED are described in NED.  Below is a list of general model inputs locations that are not module specific.  Each of the folders below contains a readme with more specific instructions on all of the individual files that are contained in each folder:

  - [`scenario_name/inputs`](https://github.com/pbsag/tlumip/tree/master/root/scenario/inputs)
  - [`scenario_name/inputs/parameters`](https://github.com/pbsag/tlumip/tree/master/root/scenario/inputs/parameters)

### Global Template Update Properties 

SWIM runs through time.  There are some inputs that are constant through-out the model run, and some that are only used for starting years.  There are also inputs that need to change over the course of a ~30 year SWIM run.  For example, the network that is modeled might change in future years, as new projects are added or removed, at future analysis years.  The `globalTemplateUpdate.properties` file is the way a user can specify specific inputs that change in future years.  The [`globalTemplate.properties`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/globalTemplate.properties) file sets a large number of pointers and single value parameters for all of the modules in SWIM.  To change any of those pointers or parameters, a user creates a new t* folder.  As an example, if a user wanted 2013 highway projects to be used for years 2013 and beyond, the user would have SWIM used the updated 2013 network, by:
  - creating a `scenario_name/inputs/t23` folder,
  - adding a new `globalTemplateUpdate.properties` text file to that new folder
  - in that new file adding the text `

| Location and File Name | Description |
|------------------------|-------------|
|`\scenario_name\inputs\GlobalTemplate.properties` | Template containing each module’s properties |
| \scenario_name\inputs\t*               | globalTemplateUpdate.properties  | Properties file for changes (i.e., future year networks)                                                                                                     |
| \scenario_name\model\code              | commons-codec-1.3.jar            | Java dependency                                                                                                                                              |
| \scenario_name\model\code              | tlumip.jar                       | SWIM2 java code                                                                                                                                              |
| \scenario_name\model\code              | xmlrpc-2.0.jar                   | Java dependency                                                                                                                                              |
| \scenario_name\model\code              | Info_log4j.xml.for_matrix_viewer | XML - Logging files                                                                                                                                          |
| \scenario_name\model\code\model_runner | build_daf_setup.py               | Python script used to build DAF configuration files for a   model run                                                                                        |
| \scenario_name\model\code\model_runner | build_log4j_config.py            | Python script used to build log4j configuration files for a   model run                                                                                      |
| \scenario_name\model\code\model_runner | build_run.py                     | Python script used to build the necessary inputs, directories,   and programs for a model run                                                                |
| \scenario_name\model\code\model_runner | module_commands.py               | Python script holding the information on what   programs/commands/processes need to be executed to run a model module                                        |
| \scenario_name\model\code\model_runner | properties.py                    | Python script used to parse properties files                                                                                                                 |
| \scenario_name\model\code\model_runner | properties_file_creator.py       | Python script used to build a “de-templified” property file   for a specific model module run                                                                |
| \scenario_name\model\code\model_runner | run_model.py                     | Python script used to run the model steps (in “Python” mode)   output by build_run.py                                                                        |
| \scenario_name\model\code\model_runner | save_run_history.bat             | Batch file program used to save the state of a run after it   has finished                                                                                   |
| \scenario_name\model\code\model_runner | setup_run.bat                    | Batch program that sets up the inputs and programs for a model   run based on tsteps.csv                                                                     |
| \scenario_name\model\code              | countRmse.py                     | Python script used to compare assignment results with known   traffic counts                                                                                 |
| \scenario_name\model\code              | Hard_coded_paths.txt             | Text file that lists places in the model where paths are   hard-coded                                                                                        |
| \scenario_name\model\code              | Make_base_scenario.py            | Produces a complete set of files describing the baseline   economic scenario for SWIM2                                                                       |
| \scenario_name\model\code              | Properties.py                    | Python script used to parse properties files                                                                                                                 |
| \scenario_name\model\code              | Report.bat                       | Batch program used to build timestamped report logs                                                                                                          |
| \scenario_name\model\code              | Stop_java.bat                    | Batch program which will stop all Java processes running on a   computer                                                                                     |
| \scenario_name\model\code              | Stop_run.bat                     | Batch program which will stop a model run (by stopping Java,   Python, and R processes)                                                                      |
| scenario_name \inputs\t0               | swimNetworkAttributes.ver        | SWIM zones and multi-year highway and transit networks; Exports alpha2beta.csv, ActivityConstraintsI.csv,   LandSQFTxZoning.csv, and FloorspaceInventory.csv |

Also in the scenario’s /inputs/ directory are properties files which are used to specify various things about a model run. The main model properties are specified in the /inputs/globalTemplate.properties file as described in SWIM_properties.xlsx. This file is “templated” with keywords that are replaced during the model build process and the “detemplified” file is saved in various (module-specific) properties files in the scenario’s /outputs/t[year]/ folders. The available template keywords are as follows:
•	@ROOT.DIR@ - the model install directory
•	@CURRENT.INTERVAL@ - the current “t” year
•	@SCENARIO.NAME@ - the scenario name
•	@SCENARIO.INPUTS@ - the scenario’s inputs directory (relative to the scenario directory)
•	@SCENARIO.OUTPUTS@ - the scenario’s outputs directory (relative to the scenario directory)
•	@[MODULE].LAST.RUN@ - the “t” year that a module last ran (or was initialized for bootstrapping purposes). The available module names are:
o	SI – Swim Inputs
o	NED - New regional Economics and Demographics
o	ALD - Aggregate Land Development
o	SPG1 - First phase of the Synthetic Population Generator
o	AA – Activity Allocation (aka PECAS)
o	SPG2 - Second phase of the Synthetic Population Generator
o	PT - Personal Transport
o	CT - Commercial Transport
o	ET - External Truck
o	TA – Traffic (highway) Assignment
o	TR – Transit Assignment
•	@AA.PRIOR.RUN@ - the second-to-last “t” year that the AA module last ran (or was initialized for bootstrapping purposes).
•	@SL.MODE@ - this will detemplify to the name of the SL mode that will be run.
•	@PT.LOGSUMS@ - if PT logsums will be calculated, then this will detemplify to “true”; otherwise it will detemplify to “false”
•	@PT.LDT@ - if PT LDT will be calculated, then this will detemplify to “true”; otherwise it will detemplify to “false”
•	@PT.SDT@ - if PT SDT will be calculated, then this will detemplify to “true”; otherwise it will detemplify to “false”
Additionally, it is sometimes necessary to update a property file at certain points in a model run’s multi-year sequence.  To allow for this, property file “updates” may be specified in /inputs/t[year]/globalTemplateUpdate.properties files. In any model run year starting at t[year], the properties in this update file supersede all of those that came before it.