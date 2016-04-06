# Aggregate Land Development

The ALD module is an R program located in /[scenario_name]/model/code/ and consists of the following programs:
  - ALD.R
  - ALD_Inputs.R
  - ALD_Functions.R

The input files for ALD are listed in the following table.  The properties for ALD are fully listed in the last table.

| Location                  | File Name                 | Description                                                       |
|---------------------------|---------------------------|-------------------------------------------------------------------|
| `scenario_name\inputs\parameters\` | [`ALDAsc1.RgFn.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/parameters/ALDAsc1.RgFn.csv) | Non Residential Alternative Specific Constants to Allocate Regional Construction Dollars to Floorspace Types Increases |
| `scenario_name\inputs\parameters\` | [`ALDAsc1.RgFr.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/parameters/ALDAsc1.RgFn.csv) | Residential Alternative Specific Constants to Allocate Regional Construction Dollars to Floorspace Types Increases |
| `scenario_name\inputs\parameters\` | [`ALDAsc2.RgFn.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/parameters/ALDAsc1.RgFn.csv) | Non Residential Alternative Specific Constants to Allocate Regional Construction Dollars to Floorspace Types Decreases |
| `scenario_name\inputs\parameters\` | [`ALDAsc2.RgFr.csv`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/parameters/ALDAsc1.RgFn.csv) | Residential Alternative Specific Constants to Allocate Regional Construction Dollars to Floorspace Types Decreases |

The ModelEntry ALD instance calls the com.pb.tlumip.ald.ALDModel class, which
initiates the R program as a process, redirects its console output to the
appropriate loggers, and indicates if the module finished normally or not. The
specifics of how the process commands are formed come from the following
property file keys which are all found in the [`globalTemplate.properties`](https://github.com/pbsag/tlumip/blob/master/root/scenario/inputs/globalTemplate.properties) file :

| Property                  | Value                 | Description                                                       |
|---------------------------|-----------------------|-------------------------------------------------------------------|
| r.executable | @ROOT.DIR@/model/lib/R-3.1.2/bin/x64/R.exe | the full path to the R program executable    |
| ald.AlphaBetaCorrespondence | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/t@CURRENT.INTERVAL@/alpha2beta.csv        | ALD input                                      |
| ald.Asc1.RgFn               | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/ALDAsc1.RgFn.csv                | ALD input                                      |
| ald.Asc1.RgFr               | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/ALDAsc1.RgFr.csv                | ALD input                                      |
| ald.Asc2.RgFn               | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/ALDAsc2.RgFn.csv                | ALD input                                      |
| ald.Asc2.RgFr               | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/ALDAsc2.RgFr.csv                | ALD input                                      |
| ald.Asc3.RgFc               | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/ALDAsc3.RgFc.csv                | ALD input                                      |
| ald.Asc4.RgFc               | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/ALDAsc4.RgFc.csv                | ALD input                                      |
| ald.basePath                | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/t@AA.LAST.RUN@/                           | ALD base path                                  |
| ald.codePath                | @ROOT.DIR@/@SCENARIO.NAME@/model/code/                                                  | the path to the ALD model code                 |
| ald.ConstructionCosts       | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/ConstructionCosts.csv           | ALD input                                      |
| ald.CurrentActivity         | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/t@AA.LAST.RUN@/ActivityLocations.csv      | ALD input                                      |
| ald.ExchangeResults         | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/t@AA.LAST.RUN@/ExchangeResults.csv        | ALD input                                      |
| ald.filePath                | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/                                          | the ALD model outputs path                     |
| ald.FloorAreaRatios         | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/t0/far.csv                                 | ALD input                                      |
| ald.FloorQuantities         | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/t@ALD.LAST.RUN@/FloorspaceInventory.csv   | ALD input                                      |
| ald.FloorspaceDefinitions   | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/floorspace_definitions.csv      | ALD input                                      |
| ald.LandSqft                | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/LandSQFTxFLR.csv                | ALD input                                      |
| ald.NivqData                | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/t@NED.LAST.RUN@/construction_forecast.csv | ALD input                                      |
| ald.NresCoefficients        | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/ALDNresCoefficients.csv         | ALD input                                      |
| ald.PreviousActivity        | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/t@AA.PRIOR.RUN@/ActivityLocations.csv     | ALD input                                      |
| ald.property                | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/t@CURRENT.INTERVAL@/ald.properties        | the ALD model properties file                  |
| ald.ResCoefficients         | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/ALDResCoefficients.csv          | ALD input                                      |
| ald.UsingAA                 | TRUE                                                                                    | Whether ALD is Using AA - pretty sure ALD no longer uses this property, should review code and then remove if possible.            |
| ald.ZoningCompatibility     | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/t0/zoning_compatibility.csv                | ALD input                                      |
| ald.ZoningDefinitions       | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.INPUTS@/parameters/zoning_definitions.csv          | ALD input                                      |
| ald.ZoningQuantities        | @ROOT.DIR@/@SCENARIO.NAME@/@SCENARIO.OUTPUTS@/t@CURRENT.INTERVAL@/LandSQFTxZoning.csv   | ALD input                                      |
  
  
