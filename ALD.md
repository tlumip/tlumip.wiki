# Aggregate Land Development

The ALD module is an R program located in /[scenario_name]/model/code/ and consists of the following programs:
  - ALD.R
  - ALD_Inputs.R
  - ALD_Functions.R

The input files for ALD are listed in the following table.  The properties for ALD are fully listed in the last table.

| Location                  | File Name                 | Description                                                       |
|---------------------------|---------------------------|-------------------------------------------------------------------|
| `scenario_name\inputs\parameters\` | [`ALDAsc1.RgFn.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/parameters/ALDAsc1.RgFn.csv) | Non Residential Alternative Specific Constants to Allocate Regional Construction Dollars to Floorspace Types Increases |
| `scenario_name\inputs\parameters\` | [`ALDAsc1.RgFr.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/parameters/ALDAsc1.RgFr.csv) | Residential Alternative Specific Constants to Allocate Regional Construction Dollars to Floorspace Types Increases |
| `scenario_name\inputs\parameters\` | [`ALDAsc2.RgFn.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/parameters/ALDAsc2.RgFn.csv) | Non Residential Alternative Specific Constants to Allocate Regional Construction Dollars to Floorspace Types Decreases |
| `scenario_name\inputs\parameters\` | [`ALDAsc2.RgFr.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/parameters/ALDAsc2.RgFr.csv) | Residential Alternative Specific Constants to Allocate Regional Construction Dollars to Floorspace Types Decreases |
| `scenario_name\inputs\parameters\` | [`ALDAsc3.RgFc.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/parameters/ALDAsc3.RgFc.csv) | ALD Allocation to Floorspace Types Alternative Specific Constants for Increases|
| `scenario_name\inputs\parameters\` | [`ALDAsc4.RgFc.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/parameters/ALDAsc4.RgFc.csv) | ALD Allocation to Floorspace Types Alternative Specific Constants for Decreases|
| `scenario_name\inputs\parameters\` | [`ALDNresCoefficients.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/parameters/ALDNresCoefficients.csv) | ALD Parameters for Allocation to Non Residential Floorspace Types|
| `scenario_name\inputs\parameters\` | [`ALDResCoefficients.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/parameters/ALDResCoefficients.csv) | ALD Parameters for Allocation to Residential Floorspace Types|
| `scenario_name\inputs\parameters\` | [`ConstructionCosts.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/parameters/ConstructionCosts.csv) | Modelwide space construction costs by floorspace type |
| `scenario_name\inputs\parameters\` | [`LandSQFTxFLR.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/parameters/LandSQFTxFLR.csv) | Land Capacity Size term values |
| `scenario_name\inputs\parameters\` | [`zoning_definitions.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/parameters/zoning_definitions.csv) | A table (crosswalk) with a description of the 55 different zoning categories |
| `scenario_name\inputs\t0\` | [`far.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/t0/far.csv) | Matrix of floor to area ratios by floorspace type (rows) and zoning category (cols) |
| `scenario_name\inputs\t0\` | [`zoning_compatibility.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/t0/zoning_compatibility.csv) | Matrix of compatibility values (0 to 1=best) by floorspace type (row) and zoning category (col) |

For additional information on any of these inputs, please refer to chapter 5 of the full model documentation at: http://www.oregon.gov/ODOT/TD/TP/docs/statewide/swim2.pdf

The ModelEntry ALD instance calls the com.pb.tlumip.ald.ALDModel class, which
initiates the R program as a process, redirects its console output to the
appropriate loggers, and indicates if the module finished normally or not. The
specifics of how the process commands are formed come from the following
property file keys which are all found in the [`globalTemplate.properties`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/globalTemplate.properties) file :

| Property                  | Value                 | Description                                                       |
|---------------------------|-----------------------|-------------------------------------------------------------------|
| r.executable | @ROOT.DIR@/model/lib/R-3.1.2/bin/x64/R.exe | the full path to the R program executable    |
| ald.AlphaBetaCorrespondence | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/t@CURRENT.INTERVAL@/alpha2beta.csv        | ALD input from Visum, used to inform ALD on Counties, ALD regions, and other zonal groupings  |
| ald.Asc1.RgFn               | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/ALDAsc1.RgFn.csv                | Pointer to ALD input described in table above |
| ald.Asc1.RgFr               | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/ALDAsc1.RgFr.csv                | Pointer to ALD input described in table above |
| ald.Asc2.RgFn               | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/ALDAsc2.RgFn.csv                | Pointer to ALD input described in table above |
| ald.Asc2.RgFr               | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/ALDAsc2.RgFr.csv                | Pointer to ALD input described in table above |
| ald.Asc3.RgFc               | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/ALDAsc3.RgFc.csv                | Pointer to ALD input described in table above |
| ald.Asc4.RgFc               | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/ALDAsc4.RgFc.csv                | Pointer to ALD input described in table above |
| ald.basePath                | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/t@AA.LAST.RUN@/                           | ALD base path, where ALD looks for AA output files  |
| ald.codePath                | @ROOT.DIR@/@SCENARIO.NAME@/model/code/                                                  | the path to the ALD model code   |
| ald.ConstructionCosts       | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/ConstructionCosts.csv           | Pointer to ALD input described in table above |
| ald.copyToPreviousYear      | false | Only true for year t20, when the t19 AA results need to be copied to year t18 so that the t20 run has two years of history to compare (ALD requires two years of history)|
| ald.CurrentActivity         | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/t@AA.LAST.RUN@/ActivityLocations.csv      | Pointer to AA output which is read and used by ALD |
| ald.ExchangeResults         | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/t@AA.LAST.RUN@/ExchangeResults.csv        | Pointer to AA output which is read and used by ALD |
| ald.filePath                | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/                                          | The ALD model outputs path  |
| ald.FloorAreaRatios         | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/t0/far.csv                                 | Pointer to ALD input described in table above |
| ald.FloorQuantities         | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/t@ALD.LAST.RUN@/FloorspaceInventory.csv   | Current Floorspace Inventory - stored in Visum in the base year (t19), an ALD output for all other used, used by the next iteration of ALD  |
| ald.FloorspaceDefinitions   | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/floorspace_definitions.csv      | Pointer to ALD input described in table above |
| ald.LandSqft                | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/LandSQFTxFLR.csv                | Pointer to ALD input described in table above |
| ald.NivqData                | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/t@NED.LAST.RUN@/construction_forecast.csv | Pointer to NED output which is read and used in ALD  |
| ald.NresCoefficients        | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/ALDNresCoefficients.csv         | Pointer to ALD input described in table above |
| ald.PreviousActivity        | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/t@AA.PRIOR.RUN@/ActivityLocations.csv     | Pointer to AA output which is read and used by ALD |
| ald.property                | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/t@CURRENT.INTERVAL@/ald.properties        | The ALD model properties file  created by SI  |
| ald.ResCoefficients         | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/ALDResCoefficients.csv          | Pointer to ALD input described in table above |
| ald.UsingAA                 | TRUE                                                                                    | Whether ALD is Using AA - pretty sure ALD no longer uses this property, should review code and then remove if possible.            |
| ald.ZoningCompatibility     | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/t0/zoning_compatibility.csv                | Pointer to ALD input described in table above |
| ald.ZoningDefinitions       | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/zoning_definitions.csv          | Pointer to ALD input described in table above |
| ald.ZoningQuantities        | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/t@CURRENT.INTERVAL@/LandSQFTxZoning.csv   | Pointer to ALD input described in table above |
  
  
