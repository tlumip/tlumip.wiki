To create a new model scenario:

  1. Pull recent changes from the git repository.
  2. Make a copy of the `scenario` folder, and name it something meaningful to the Scenario.
  3. Ensure the model files in [`tlumip/root/model/`](https://github.com/pbsag/tlumip/tree/master/root/model) are unpacked. See the `tlumip/root/model/` README file for instructions.
  4. Make all scenario specific changes (editing network and land use in Visum, ALD and AA inputs in `parameters`,...)
  5. Ensure the [`tsteps.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/model/config/tsteps.csv) file is configured to run the modules and years that are intended for the new scenario.
  6. Build the run_model files by running [`build_run.bat`](https://github.com/pbsag/tlumip/blob/master/root/scenario/build_run.bat), this creates `run_model.bat`
  7. Run the model using the `run_model.bat` that the `build_run.bat` creates

## Adjusting Scenario Attributes

You could create a new scenario by copying another scenario’s entire directory and renaming it, then going through and deleting t20+ year output folders, as they will be re-created in the new scenario. 
Scenario-Specific Modifications
If there are code updates or other structural changes to the model, then the files in the scenario’s /model/... directories may need to be changed. In general, the files which are changed to make a scenario unique are contained in the scenario’s /inputs/... directories. The /inputs/parameters/ and /inputs/t[year]/ directories contain various files that can be used to customize a scenario, and the descriptions of these files can be found in SWIM_file_descriptions.xlsx.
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
