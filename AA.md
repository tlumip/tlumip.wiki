~Two-sentence summary of the AA module~

# Table of Contents
(no contents yet)

# Overview

~Geraldine's stuff goes here~

# Running AA
To run the AA module, the user needs to perform two steps:

1. Set up AA
1. Run AA

## Set up AA
The AA module is set up through the tSteps.csv (under “/[scenario_name]/model/config”) file by turning on the “AA” property in the desired year.

To enable the property, edit the tsteps.csv file to contain a ‘1’ in the AA column for each year where the user would like to run AA. Usually AA is run every year between the base year and the scenario end year. For example, the following setup runs  AA in the years 19 to 25. The [NED](https://github.com/pbsag/tlumip/wiki/NED), [ALD](https://github.com/pbsag/tlumip/wiki/ALD), and [SPG1](https://github.com/pbsag/tlumip/wiki/SPG) modules for a given year need to be run before running AA in that year.

![Example tsteps.csv file](images/tsteps_pt.png)

## Run AA
To run the AA module, first run the “/[scenario name]/build_run.bat” script. The script creates all of the necessary output folders and configuration files, as well as the batch files “/[scenario name]/run_model.bat” and “/[scenario name]/run_model_python.bat”.

Next, run the “run_model.bat” to start a model run. Running either of the two batch files will start the model run. Both batch files have identical functionality, only one is purely in batch form and the other runs through a Python layer. The reason both exist is that the former is simpler, but the latter may be needed if certain use cases arise in the future.

# Inputs

## Model Settings

|Parameter|Value|Description|
|-|-|-|
|local.market.world.zone|6006|The "world" external zone|
|port.of.portland.zone|5012|The Port of Portland zone|
|world.to.external.distances|@ROOT.DIR@/@SCENARIO.NAME@/ @SCENARIO.INPUTS@/t0/ WorldZoneExternalStationDistances.csv|the external zone distances file
|aa.09.productivity.rate|0.120753428|Base year conversion factor from dollars of labor to number of jobs|
|aa.automaticTechnologySizeTerms|TRUE|Whether to calculate size terms from floorspace quantities; actually unnecessary because it defaults to TRUE and should never be FALSE|
|aa.base.data|@ROOT.DIR@/@SCENARIO.NAME@/ @SCENARIO.INPUTS@/parameters/|Path for AA inputs applicable to all years (commodity properties, technology options etc.)|
|aa.calculateAveragePrices|TRUE|Whether to use a newer method for adjusting prices in AA; actually unnecessary because it defaults to TRUE and should never be FALSE|
|aa.command.class|com.hbaspecto.oregon.pecas.aa.OregonAAControl|Specifies which class to use to start running AA (used to customize PECAS for Oregon)|
|aa.command.classpath|@ROOT.DIR@/@SCENARIO.NAME@/ model/code/aa/PecasV2.7_r3650.jar; @ROOT.DIR@/@SCENARIO.NAME@/ model/code/aa/censusdata_r2348.jar; @ROOT.DIR@/@SCENARIO.NAME@/ model/code/aa/common-base_r2753.jar; @ROOT.DIR@/@SCENARIO.NAME@/ model/code/aa/or124.jar;  @ROOT.DIR@/@SCENAR|AA java classpath - contains the pathnames for all the necessary JAR files, must be updated when JAR file versions change|
|aa.command.java|@ROOT.DIR@/model/lib/java7/jre/bin/java.exe|AA java executable, parts of the system were not yet Java 7 compatible but AA requires Java 7|
|aa.command.log4j.config.file|info_log4j_aa.xml|XML definitions for Log4j, here you can configure logging to your heart's content|
|aa.command.max.heap.size|3000m|Amount of memory to allow Java to take up (e.g. 3000m = 3000 megabytes)|
|aa.ConFac|0.01|Changes the denominator in the calculation of percentage specific error; e.g. 0.01 means 1% of the global amount of a commodity is added to each denominator when calculating the zone percentage error, with aa.maxSpecificClearance; should be larger than zero otherwise very small zones receive too much importance in the convergence criteria|
|aa.createCompressedFlowVisuals|FALSE|Whether AA should cluster flow matrices into a GML file showing desire lines.  |
|aa.current.data|@ROOT.DIR@/@SCENARIO.NAME@/ @SCENARIO.OUTPUTS@/t@CURRENT.INTERVAL@/|Path for miscellaneous inputs to AA for the current year|
|aa.detailedCommodities|A1-Mgmt Bus, B1-Prof Specialty, B2-Education, B3-Health, B4-Technical Unskilled, C1-Sales Clerical Professionals, C2-Sales Service, C3-Clerical, C4-Sales Clerical Unskilled, D1-Production Specialists, D2-MaintConstRepair Specialists, D3-ProtectTrans Specialists, D4-Blue Collar Unskilled|List of commodities for which make and use values are needed at the alpha zone level; currently lists the occupation commodities|
|aa.directExcelInputs|FALSE|Not used, can remove (There used to be a way to have AA read excel files, but this has been deprecated due to bugs in the underlying library)|
|aa.externalZonesInHistogram|FALSE|Whether to include the external (gateway, rest-of-world) zones in the calculations of trip length distributions in Histograms.csv; usually leave as false so flow distances can be compared with intra-regional trip distances|
|aa.floorspace.data|@ROOT.DIR@/@SCENARIO.NAME@/ @SCENARIO.OUTPUTS@/t@CURRENT.INTERVAL@/|Path for AA floor space inputs|
|aa.initialStepSize|0.002|Step size to start the price search process in AA; normally we start conservative, e.g. .0002, and let AA gradually increase the step-size; 1.0 is full Newton's Method but that is usually too agressive at the beginning of a new year|
|aa.localPriceStepSizeAdjustment|1|Whether to scale the "local" price search separately from the global price search; this is rarely used (i.e. it's usually set to 1.0 so local and global price search use the same step size)|
|aa.logFrequency|25|How often to write the minimum/maximum/average price and total surplus information by commodity to the log file.  It's difficult to debug AA if this is less than 25, usually it's set to 10 during debug runs and 25 during production runs.  Users often like to try a higher number (e.g. 100) to reduce log file sizes, but sooner or later John ends up turning it back down to 25 or 10 because he needs that level of information to debug convergence issues.|
|aa.makeTripMatrices|FALSE|Whether to divide economic flows in AA into truck/passenger trips as a trip list and trip matrices, not used in Oregon as PT and CT generate the trips|
|aa.maximumStepSize|2.5|Biggest allowable step size in price search; AA will not go above this even if many consecutive iterations are successful|
|aa.maxIterations|1200|Maximum number of iterations that AA will try to run; if not converged within this many iterations, AA will write whatever it has so far as outputs and stop (in the constrained base year, it will crash instead)|
|aa.maxSpecificClearance|0.02|AA convergence criterion; convergence reached when the largest surplus in any exchange (as a fraction of the exchange "size") is smaller than aa.maxSpecificClearance|
|aa.maxTotalClearance|0.00005|AA convergence criterion; convergence reached when the root-mean-square of surpluses in all exchanges (as a fraction of the exchange "size") is smaller than aa.maxTotalClearance; both aa.maxTotalClearance and aa.maxSpecificClearance must be met for convergence; aa.maxTotalClearance is always set smaller than aa.maxSpecificClearance, since one exchange that fails to clear is less of a problem than an overall lack of market clearing|
|aa.minimumStepSize|0.025|Smallest allowable step size in price search; AA will not go below this even if many consecutive iterations fail (overflow or regress to a worse total error)|
|aa.NEDandALDInputs|TRUE|Whether to integrate outputs from NED and ALD into AA's inputs|
|aa.oregonHHtypes|HH0to8k1to2, HH0to8k3plus, HH8to15k1to2, HH8to15k3plus, HH15to23k1to2, HH15to23k3plus, HH23to32k1to2, HH23to32k3plus, HH32to46k1to2, HH32to46k3plus, HH46to61k1to2, HH46to61k3plus, HH61to76k1to2, HH61to76k3plus, HH76to106k1to2, HH76to106k3plus, HH106kUp1to2, HH106kUp3plus|Activities that are household types, for alpha zone level detailed make and use|
|aa.oregonOccupations|A1-Mgmt Bus, B1-Prof Specialty, B2-Education, B3-Health, B4-Technical Unskilled, C1-Sales Clerical Professionals, C2-Sales Service, C3-Clerical, C4-Sales Clerical Unskilled, D1-Production Specialists, D2-MaintConstRepair Specialists, D3-ProtectTrans Specialists, D4-Blue Collar Unskilled|Occupation commodities for Oregon-specific make/use files (laborDollarProductionSum etc.)|
|aa.previous.data|@ROOT.DIR@/@SCENARIO.NAME@/ @SCENARIO.OUTPUTS@/t@AA.LAST.RUN@/|Path for AA inputs that were written by AA itself in the previous year|
|aa.readActivityDollarDataForPI|TRUE|Whether to read forecast activity from NED|
|aa.readHouseholdsByHHCategory|FALSE (flips to TRUE after the bootstrap year)|Whether to read updated household counts from SPG|
|aa.reference.data|@ROOT.DIR@/@SCENARIO.NAME@/ @SCENARIO.INPUTS@/parameters/|Path for AA zone system inputs|
|aa.splitOutputToFloorspaceZones|TRUE|Whether AA should write the ActivityLocations2 file detailing activities by alpha zone|
|aa.stringsInZonalMakeUse|FALSE|Whether to include the commodity and activity names directly in the ZonalMakeUse file, rather than their ID numbers|
|aa.updateImportsAndExports|FALSE (flips to TRUE after the bootstrap year)|Whether to read forecast trade amounts from NED to update imports and exports|
|aa.useFloorspaceZones|TRUE|Whether floor space zones (alpha zones) are distinct from PECAS zones (beta zones)|
|aa.useLogitProduction|TRUE|Not used, can remove|
|aa.useLogitTechnologyChoice|TRUE|Not used, can remove|
|aa.useSQLInputs|FALSE|Whether to have AA read its inputs from an SQL database instead of CSV files; always false for Oregon|
|aa.visum|TRUE|Whether AA is integrated with VISUM (needed because some files are in different locations and VISUM mangles the AA activity names)|
|aa.writeAsciiZonalMakeUse|TRUE|Whether AA should create a plaintext ZonalMakeUse.csv file|
|aa.writeBinaryZonalMakeUse|FALSE|Whether AA should create a binary ZonalMakeUse.bin file|
|aa.writeExchangeDerivatives|TRUE|Whether AA should write the derivatives of surplus with respect to price to the ExchangeResults file|
|aa.writeFlowMatrices|TRUE|Whether AA should write out commodity flow matrices and histograms|
|aa.writeUtilityComponents|TRUE|Whether AA should write out to CommodityZUtilites a breakdown of how the commodity buy/sell utilities were calculated|
|ald.input.data|@ROOT.DIR@/@SCENARIO.NAME@/ @SCENARIO.OUTPUTS@/t@ALD.LAST.RUN@/|Path for inputs to AA that are written by ALD.|
|calculateExchangeSizes|TRUE|Whether AA should use exchange size terms|
|constrained|@AA.CONSTRAINED@|Whether to run AA constrained; this is set automatically by the run script according to constrained.years|
|constrained.years|19|Years in which to run AA constrained to a specific activity distribution; usually only the bootstrap year|
|constraint.iterations|2|Not used, can remove|
|constraint.maxConstantChange|2.5|Not used, can remove|
|constraint.smoothing|1|Controls how quickly AA adjusts zone constants for zones containing no activity of a given type during constrained runs|
|constraint.tolerance|0.02|How closely AA needs to meet its constraints in constrained runs; AA will report an error if it doesn't satisfy the tolerance|
|industry.occupation.to.split.industry.correspondence|@ROOT.DIR@/@SCENARIO.NAME@/ @SCENARIO.OUTPUTS@/t@CURRENT.INTERVAL@/ zzIndustryOccupationSplitIndustryCorrespondence.csv|~Who knows?~|
|Model.skimFormat|zmx|AA skim input file format - a single CSV file, a bunch of CSV files, or a bunch of ZMX files?|
|ned.activity_forecast.path|@ROOT.DIR@/@SCENARIO.NAME@/ @SCENARIO.OUTPUTS@/t@CURRENT.INTERVAL@/ activity_forecast.csv|NED input|
|ned.construction_forecast.path|@ROOT.DIR@/@SCENARIO.NAME@/ @SCENARIO.OUTPUTS@/t@CURRENT.INTERVAL@/ construction_forecast.csv|NED input|
|ned.government_forecast.path|@ROOT.DIR@/@SCENARIO.NAME@/ @SCENARIO.OUTPUTS@/t@CURRENT.INTERVAL@/ government_forecast.csv|NED input|
|ned.population_forecast.path|@ROOT.DIR@/@SCENARIO.NAME@/ @SCENARIO.OUTPUTS@/t@CURRENT.INTERVAL@/ population_forecast.csv|NED input|
|ned.trade_forecast.path|@ROOT.DIR@/@SCENARIO.NAME@/ @SCENARIO.OUTPUTS@/t@CURRENT.INTERVAL@/ trade_forecast.csv|NED input|
|output.data|@ROOT.DIR@/@SCENARIO.NAME@/ @SCENARIO.OUTPUTS@/t@CURRENT.INTERVAL@/|AA output directory|
|pi.oregonOutputs|TRUE|Whether to write Oregon-specific make/use files (laborDollarProductionSum etc.)|
|pprocessor.class|com.hbaspecto.oregon.pecas.aa.OregonAAPProcessor|Specifies which class to use to preprocess inputs for AA (used to customize PECAS for Oregon)|
|skim.data|@ROOT.DIR@/@SCENARIO.NAME@/ @SCENARIO.OUTPUTS@/t@TA.LAST.RUN@/|Path for AA skim inputs|
|spg.income.size.conversion.factor|1|factor used to convert PUMS incomes to base year dollars|
|spg.income.size.hh.size.upper.bounds|2|~Who knows?~|
|spg.income.size.income.upper.bounds|8000,15000,23000,32000,46000,61000,76000,106000|the upper bounds for the SPG income categories|
|spg.input.data|@ROOT.DIR@/@SCENARIO.NAME@/ @SCENARIO.OUTPUTS@/t@SPG1.LAST.RUN@/|Path for inputs to AA that are written by SPG|
|zip.extension|.zmx|File extension that AA should use when it writes ZipMatrix files|

### Input Files

In the inputs/parameters directory

|File|Description|
|-|-|
|ActivitySizeTermsI.csv|~Who knows?~|
|ActivityTotalsI.csv|Total amount of each activity in the entire model region|
|AgForestFloorspace.csv|Amounts of land dedicated to agriculture and forestry (since ALD does not update these each year)|
|CommoditiesI.csv|List of AA commodities and their attributes (dispersion parameters, transport characteristics, etc.)|
|ExchangeImportExportI.csv|Controls the import and export functions, and can also specify certain exchanges that should produce additional logging information to diagnose trade imbalances in the model (using the MonitorExchange column)|
|ExchangeSizeTermTypes.csv|Indicates which space types are used as exchange locations for commodities that can be exchanged anywhere; used to control the probability of exchanging those commodities in each zone. The current model considers retail and warehouse space to be suitable exchange locations.|
|FloorspaceSupplyI.csv|Specifies the "landlord functions" that control how vacancy varies with space rent|
|FloorspaceZonesI.csv|Lists the floorspace zones (alpha zones)|
|HistogramsI.csv|Defines the distance ranges into which commodity flows are grouped when producing the Histograms output file (see [Output Files][Output files])|
|PECASZonesI.csv|Lists the LUZs (beta zones)|
|TechnologyOptionsI.csv|Defines the "technology vectors" - combinations of inputs and outputs that each activity consumes and produces|
|ActivitiesI.csv|List of AA activities and their attributes (dispersion parameters, and whether the activity is an importer, exporter, or neither)|
|ActivityConstraintsIWorldMarkets.csv|Constraints on the amount of importers and exporters in each external zone|

In the outputs/tXX directory, where tXX is the current year

|File|Description|
|-|-|
|aa.properties|Properties file that contains the [model settings][Model Settings]
|activity_forecast.csv|Forecast of the total amounts of production by activity, used to update TechnologyOptionsW and ActivityTotalW (see [Working Files][Working Files])
|alpha2beta.csv|Correspondence between the TAZs (alpha zones) and LUZs (beta zones)
|b4mcls_beta.zmx|Logsums for work-based trips, $15K-$30K income, autos < persons in household
|b5mcls_beta.zmx|Logsums for work-based trips, $15K-$30K income, autos ≥ persons in household
|b8mcls_beta.zmx|Logsums for work-based trips, ≥ $30K income, autos ≥ persons in household
|betantautodist.zmx|Night auto distance skims
|betantautofftime.zmx|Night auto free-flow time skims
|betantautotime.zmx|Night auto congested time skims
|betantautotoll.zmx|Night auto toll skims
|betanttrk1dist.zmx|Night medium truck distance skims
|betanttrk1fftime.zmx|Night medium truck free-flow time skims
|betanttrk1time.zmx|Night medium truck congested time skims 
|betanttrk1toll.zmx|Night medium truck toll skims
|betaopautodist.zmx|Off-peak auto distance skims
|betaopautofftime.zmx|Off-peak auto free-flow time skims
|betaopautotime.zmx|Off-peak auto congested time skims
|betaopautotoll.zmx|Off-peak auto toll skims
|betaoptrk1dist.zmx|Off-peak medium truck distance skims
|betaoptrk1fftime.zmx|Off-peak medium truck free-flow time skims
|betaoptrk1time.zmx|Off-peak medium truck congested time skims
|betaoptrk1toll.zmx|Off-peak medium truck toll skims
|betapkautodist.zmx|AM peak auto distance skims
|betapkautofftime.zmx|AM peak auto free-flow time skims
|betapkautotime.zmx|AM peak auto congested time skims
|betapkautotoll.zmx|AM peak auto toll skims
|betapktrk1dist.zmx|AM peak medium truck distance skims
|betapktrk1fftime.zmx|AM peak medium truck free-flow time skims
|betapktrk1time.zmx|AM peak medium truck congested time skims
|betapktrk1toll.zmx|AM peak medium truck toll skims
|betapmautodist.zmx|PM peak auto distance skims
|betapmautofftime.zmx|PM peak auto free-flow time skims
|betapmautotime.zmx|PM peak auto congested time skims
|betapmautotoll.zmx|PM peak auto toll skims
|betapmtrk1dist.zmx|PM peak medium truck distance skims
|betapmtrk1fftime.zmx|PM peak medium truck free-flow time skims
|betapmtrk1time.zmx|PM peak medium truck congested time skims
|betapmtrk1toll.zmx|PM peak medium truck toll skims
|c4mcls_beta.zmx|Logsums for school trips, $15K-$30K income, autos < persons in household
|FloorspaceI.csv|Quantity of floorspace by floorspace zone (alpha zone) as produced by ALD|
|government_forecast.csv|Forecast of the total amounts of government activity (FGOV_acct_gov, SLGOV_acct_gov, CAP_acct_gov)|
|householdsByHHCategory.csv|Number of households in each category as produced by SPG|
|Increments.csv|Amounts of space constructed by ALD in each zone, used to modify zone constants for construction activities in AA|
|o4mcls_beta.zmx|Logsums for "other" purpose trips, $15K-$30K income, autos < persons in household
|s4mcls_beta.zmx|Logsums for shopping trips, $15K-$30K income, autos < persons in household
|w1mcls_beta.zmx|Logsums for work trips, < $15K income, no autos
|w4mcls_beta.zmx|Logsums for work trips, $15K-$30K income, autos < persons in household
|w7mcls_beta.zmx|Logsums for work trips, ≥ $30K income, autos < persons in household
|w8mcls_beta.zmx|Logsums for work trips, ≥ $30K income, autos ≥ persons in household
|zzIndustryOccupationSplitIndustryCorrespondence.csv| ~Who knows?~

### Working Files

These are generated by the AA pre-processor based on the input files. The pre-processor ensures that data from the other modules is in a format that AA understands.

|File|Description|
|-|-|
|ActivityTotalsW.csv|Derived from ActivityTotalsI, modified by: the household counts from SPG; the activity/government forecast from NED; the updated import and export amounts based on the previous year's total production and consumption; and the office support amounts required for production activities according to TechnologyOptionsI|
|FloorspaceW.csv|Derived from FloorspaceI, modified by AgForestFloorspace|
|TechnologyOptionsW.csv|Derived from TechnologyOptionsI, modified based on the average wages paid in the forecast year versus the base year according to the activity forecast from NED|
|ActivitiesZonalValuesW.csv|Derived from ActivitiesZonalValuesI and the previous year's ActivityLocations, modified by the amounts of construction activity reported in the Increments file as well as an optional decay of the zone constants over time|
|ExchangeImportExportI.csv|Derived from the input file ExchangeImportExportI, with exchange size terms for certain commodities modified by the retexchange.py script (found in the model/code directory) to reflect the location of retail and warehouse space|

### Output Files

|File|Description|
|-|-|
|ActivityLocations.csv|Activity quantities by LUZ (beta zone)|
|ActivityLocations2.csv|Activity quantities by TAZ (alpha zone)|
|ActivityNumbers.csv|Lists the numbers that AA has assigned to each activity; some output files report activities by number rather than by name|
|ActivitySummary.csv|Top-level composite utility for each activity|
|buying_XXX.zmx|Matrices of flows of each commodity from the exchange location to the consumer|
|CommodityNumbers.csv|Lists the numbers that AA has assigned to each commodity; some output files report commodities by number rather than by name|
|CommodityZUtilities.csv|Shows the components of the utility function for buying and selling each commodity in each zone|
|ExchangeResults.csv|Shows the amounts of each commodity exchanged in each zone and their prices|
|ExchangeResultsTotals.csv|ExchangeResults aggregated to the entire region (total quantities, average prices, etc.)|
|FloorspaceZoneTotalMakeUse.csv|Total amount of each commodity produced and consumed in each floorspace zone (alpha zone)|
|Histograms.csv|For each distance range defined by HistogramsI (see [Input Files][Input Files]), shows how much of each commodity travels a distance within that range|
|laborDollarConsumptionSum.csv|Total amount of each type of labor consumed in each zone|
|laborDollarProduction.csv|Total amount of each type of labor produced by each household category in each zone|
|laborDollarProductionSum.csv|Total amount of each type of labor produced in each zone|
|MakeUse.csv|Total amount of each commodity produced and consumed by each activity in the model region|
|PctIntrazonalxCommodityxBzone.csv|For each zone, the amount of each commodity that is both bought and sold in that zone (i.e. is an intrazonal flow)|
|selling_XXX.zmx|Matrices of flows of each commodity from the producer to the exchange location|
|TAZDetailedMake.csv|Amount of labor production by household category in each TAZ (alpha zone)|
|TAZDetailedUse.csv|Amount of labor consumption by activity in each TAZ (alpha zone)|
|TechnologyChoice.csv|Amount of activity that chooses each technology option (from TechnologyOptionsI)|
|ZonalMakeUse.csv|Total amount of each commodity produced and consumed by each activity in each zone|