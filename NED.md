# NED
The NED module is a Python program located in [`scenario_name/model/code/NED.py`](https://github.com/pbsag/tlumip/blob/master/root/scenario/model/code/NED.py). The ModelEntry NED instance calls the `com.pb.tlumip.ed.NEDModel` class, which initiates the Python program as a process, redirects its console output to the appropriate loggers, and indicates if the module finished normally or not. The specifics of how the process commands are formed come from the following property file keys:

  - `python.executable` - the path to the Python program
  - `ned.python.command` - the path to the NED.py program file
  - `ned.property` - the path to the NED-specific property file


| Location                   | File Name                   | Description                                       |
|----------------------------|-----------------------------|---------------------------------------------------|

| `scenario_name\outputs\t*` | `ned.properties`            | Module-specific properties from current model run |
| `scenario_name\outputs\t*` | `activity_forecast.csv`     | NED forecast file                                 |
| `scenario_name\outputs\t*` | `construction_forecast.csv` | NED forecast file                                 |
| `scenario_name\outputs\t*` | `population_forecast.csv`   | NED forecast file                                 |
| `scenario_name\outputs\t*` | `trade_forecast.csv`        | NED forecast file                                 |
| `scenario_name\outputs\t*` | `government_forecast.csv`   | NED forecast file                                 |

The New Economics and Demographics (NED) Module replaces the original Economics and Demographics
(ED) module. The initial ED module provided annual predictions of industry activity
(output) for the PI module (now replaced with the AA module), employment for the SPG module,
and final demand by aggregated industry category for Oregon and scaled those to the full model
area using fixed factors. The ED module also reported region-wide construction activity dollars to
the ALD module. The demographic portions of the ED module were not used by other modules in
the Oregon Statewide Integrated Model. An optional EPF module (no longer used) modified the
ED outputs in response to PI model-wide industry location utility trends.

The ED module produced forecasts that were internally consistent, but not necessarily consistent
with forecasts from any other model. As a result, a lot of effort went into overriding ED
forecasts to develop reference scenarios that were consistent with official state forecasts, which
changed every quarter.

The NED module is organized around the concept of scenarios. A scenario is a complete set of
NED output that is intended to represent the economic and demographic aspects of a particular future
to be modeled. NED outputs are all at the model-region-wide level include forecast output and
employment by AA activity, imports and exports by AA commodity, and population by five-year
age category. Construction activity and government investment forecasts are reported separately
as well. All units are in 2009 dollars, consistent with the rest of SWIM2. 

The NED module has three main components:

1. An exogenously-defined reference scenario that is consistent with assumptions that drive ongoing
planning efforts in Oregon.

2. An optional feedback mechanism that allows transportation and land-use policy changes to
drive deviations from the way a scenario would progress over time under the policy assumptions
that underlie the reference scenario.

3. A scenario generator to allow the definition of alternative economic scenarios to be evaluated.

The NED module does not include an economic or demographic model of its own. It consists
instead of a representation of the output from exogenous economic and demographic models
and the ability to modify those values in appropriate and consistent ways in response to
deviations from the reference case in the scenario being evaluated.

A proposed Economic Feedback model (if used) will allow prior year AA modelwide industry
location utility trends among other factors to influence NED forecasts, prior to use by other
modules. Other NED outputs could also be used to improve consistency and scenario policies,
such as SPG to use as constraints the unemployment rate and absolute (rather than distributions of)
population by age.

##Theoretical Basis

The change in thinking that led to the replacement of the original economics and demographics module
(ED) also removed the theoretical basis for having an independent macroeconomic model within
SWIM. There remain theoretical bases for the feedback and scenario generation components of
NED.

Feedback modifies current-year NED output in response to deviations from reference-scenario levels in prior year(s) output from other model components. The feedback module operates using elasticities, which define a fixed, linear relationship between proportional change in another module’s output and proportional change in a NED quantity. Economic demand and supply functions are almost never linear, but do tend to exhibit fairly constant elasticities, especially over observed ranges of price and quantity. One drawback to relying on elasticities is that when one quantity goes to zero, the other becomes undefined.

If a variable to be fed back is a logsum, it is important that the elasticity to be applied be estimated from logsum data produced using all the same logit-model coefficients that produced the logsum being fed back. Logsum values have no absolute meaning; they have meaning only in relation to other logsums produced from the same logit-model coefficients.

The elasticity parameters to be used in the feedback mechanisms have not yet been estimated. They will be estimated from empirical data and validated against theoretical expectations for their sign and magnitude. 

Scenario generation modifies reference-case NED output in future years in advance of running the model based on specifications supplied by the analyst running the model. There is no necessary theoretical basis for the scenarios to be evaluated, but there is a theoretical basis for the translation from the changes in policy variables that the user will have control over and the internal NED variables that the scenario generator will change. The mechanism for translation, which has not yet been implemented, will rely on parameters estimated from empirical data, including input-output model data, and validated against theoretical expectations for their sign and relative magnitude. 

##Quantity Definitions and Categories

NED operates exclusively at the model-wide level. NED produces estimates of employment and output by aggregate unsplit AA activity, of imports and exports by commodity (commodities are defined in Table XX), of residential and nonresidential construction activity, and of government investment in three categories (federal, state, and capital government accounts). The unsplit AA activity set noted below is further disaggregated by space usage (heavy/light industries and office/non-office) in AA to arrive at the full AA activities noted earlier in the Activities by Industry Table. 

##Component Models

The NED model involves the following components, described in more detail in the remainder of
this section:
- Reference scenario (exogenously-defined)
- Feedback mechanism (optional)
- Scenario generator (optional)

Each of these are discussed in the following sections.

###Reference Scenario

The reference scenario is built from external data and forecasts. It starts with IMPLAN data for the model region for 2009 for output, employment, imports, exports, and population. IMPLAN populations are subdivided into five-year age groups using Census data. The 2009 data is kept separate for Oregon and for each of the portions of Washington, Idaho, Nevada, and California that are in the halo.

####Employment Forecasts

The software implementation of the reference scenario generator allows for separate employment forecasts for each state and a national forecast that substitutes for state forecasts in years for which state forecasts are not available. Oregon provides an official forecast that goes out at least eight years. None of the halo states provide official forecasts more than two years out. Employment growth rates from the Oregon forecast currently are used for all states for the years for which they are available, and then employment growth rates from the national forecast are used. We expect that the actual growth rates in the halo region will more closely resemble Oregon’s than the rest of the nation. The national forecast is produced by Global Insight and purchased by the State of Oregon to drive its own forecasting models, including the state forecast we use of Oregon. We therefore expect that the Oregon forecast and the national forecast will be consistent with each other.

Employment is forecast by IMPLAN sector (440 sectors) using a crosswalk that matches one exogenous forecast sector to each IMPLAN sector. Exogenous forecasts have many fewer sectors than IMPLAN and each has its own set of sectors and its own crosswalk. Each year’s employment in each IMPLAN sector is forecasted by applying the ratio of that year’s employment to the prior year’s employment in the corresponding sector in the exogenous forecast to the prior year’s
employment in that IMPLAN sector.

Employment by state within the model region is aggregated over all states for each IMPLAN sector. Employment by IMPLAN sector is then aggregated to employment by AA activity (52 activities) using a crosswalk that allows IMPLAN sectors to be split among AA activities if necessary. 

####Output forecasts

For each sector in the national forecast, the ratio of labor productivity (output per employee) in the current year to labor productivity in the prior year is calculated. For each IMPLAN sector in the employment forecast, the minimum of this ratio or 1.05 is applied to the prior years labor productivity within the model region and the resulting, updated labor productivity is multiplied by the forecast of employment for the current year in the model region, yielding forecasted output for that IMPLAN sector in the model region in the current year. Output by IMPLAN sector is then aggregated to output by AA activity (52 activities) using a crosswalk that allows IMPLAN sectors to be split among AA activities if necessary. The splits may be different for output than for employment. 

####Trade forecasts

For each IMPLAN sector, the ratio of the current year’s output to the base year’s output is calculated.
Each industry’s make of each export commodity from the base-year IMPLAN structural matrices is then scaled by that sector’s ratio to get exports by that industry. Each industry’s use of each import commodity from the base-year IMPLAN structural matrices is scaled by that sector’s ratio to get imports by that industry. 

The ratio of current-year population to base-year population is calculated and applied to institutional imports and exports by commodity from the base-year IMPLAN structural matrices to get current year imports and exports by institutions. 

Industry and institution imports and exports are aggregated by IMPALN commodity (440 commodities) and then aggregated to AA commodities (52 commodities) using a crosswalk that allows IMPLAN commodities to be split among AA commodities if necessary.

####Construction Forecasts

Construction forecasts are a re-arrangement of the construction output dollars into residential and
non-residential structures construction dollars and the exclusion of other non-residential construction
activity, such as road building.

####Government forecasts 

Government forecasts use elasticities of government revenue with respect to total employment to estimate state and local government revenue, federal revenues from corporate taxes, and federal revenues from other taxes.

##Software Implementation

The NED module and its sub-components are implemented in the Java programming language, and uses Python scripts to execute most NED functions. 

###Reference Scenario 

The software implementation of the NED module is a Python script. Each time it is run, it is given a pointer to a parameters file, which it reads to obtain the following parameters:
- ned.input.directory (where baseline scenario files are read from)
- ned.activity forecast.path (where model-year activity forecast is written)
- ned.trade forecast.path (where model-year trade forecast is written)
- ned.construction forecast.path (where model-year trade forecast is written)
- ned.population forecast.path (where model-year population forecast is written)
- ned.government forecast.path (where model-year government forecast is written)
- ned.prior activity forecast.path (where prior-year activity forecast is read from)
- ned.prior trade forecast.path (where prior-year trade forecast is read from)
- ned.prior construction forecast.path (where prior-year construction forecast is read from)
- ned.prior population forecast.path (where prior-year population forecast is read from)
- ned.prior government forecast.path (where prior-year government forecast is read from)
- ned.base.year (e.g., 2009)
- ned.model.year (an integer value; not a calendar year)
- ned.base.year.model.year (the model year identifier for the base year)
- ned.allow.feedback (currently always false)

In the base year, the NED module reads values for that year from the Baseline Scenario files and writes them to that year’s NED model files. In subsequent model years, it reads that year’s and the prior year’s baseline forecast from the Baseline Scenario files, the prior year’s model-run forecast, and the prior-year values of feedback variables from other modules. 

For each variable in each forecast, the NED module calculates the ratio of this year’s value to last year’s in the Baseline Scenario. If feedback is enabled, it then adjusts those ratios using the fed-back values from other modules (This adjustment is not yet implemented because the variables to be fed back and the elasticities relating change in fed-back variables to changes in NED variables have not yet been identified.) If feedback is not enabled (as is currently always the case), the adjustment factor is 1.0.

The NED module then applies the adjusted ratios to its prior-year forecast to obtain the model year forecast. The model-year forecasts are then written to the appropriate directories.

Files that NED generates for other modules are written to the appropriate directories as specified in the 
ned.*_forecast.path parameters. However, the baseline forecast data that NED uses over time resides in a single directory, specified by the ned.input.directory parameter. The files in that directory are in the same format as the output files except that they have an extra column on the left, in which the year is specified. All NED inputs and outputs represent the entire model region (including Oregon and the halo) and all dollar values are in 2009 dollars.

###Baseline Scenario Generator
The NED Baseline Scenario Generator runs outside of the SWIM2 modeling framework and produces the NED input files that must exist before the SWIM2 model is run. It gathers data from several IMPLAN output files, from state economic forecast files, from the Global Insight national long-run economic forecast files, and from files containing crosswalks and sector mappings. The IMPLAN and forecast files are in their original format, so the Baseline Scenario can be updated by substituting newer copies of the forecast files and then rerunning the Baseline Scenario Generator, without any need to modify the new forecast files. Significant changes in the format of the forecast files by the entity that produces them would require either modifying the code or reformatting the input file. In anticipation of likely changes to forecast files (such as dropping historical years), the code uses named constants to make adjusting the code easy (e.g., a named constant to identify the column in which base-year data are found).

The scenario starts by building internal data structures to hold input values and the results of intermediate calculations. It then reads from various input files and puts their data into the internal data structures. 

Base year results for the Baseline Scenario are calculated by aggregating IMPLAN data to the categories used in SWIM2. IMPLAN population for the model region is attributed to five-year age groups based on 2010 census data proportions. Each subsequent year is then forecasted by applying the appropriate growth rate from each state’s forecast to the prior year’s employment within that state. If there is no forecast for that state, or if the model year is beyond the end of the state’s forecast, the appropriate growth rate from the national forecast is used. Employment is then aggregated over IMPLAN sectors to SWIM2 categories and over states to model region totals.

The states do not forecast output. To forecast output, the ratios of output per employee in each sector in the current year to that in the prior year from the national model is calculated and applied to the prior year’s output per employee for the region. The adjusted output per employee is then multiplied by forecasted employment to obtain a forecast of output. 

Population in forecasted by applying growth rates by five-year age group from the Oregon population forecast to the prior year’s model region population. We do not have population forecasts specific to the halo portions of neighboring states, and assumed that population growth in those counties would be more similar to that in Oregon than to the rest of their states or the nation.

For the trade forecast, industry imports and exports are forecasted separately from institution imports and exports. Industry exports are forecasted by taking the ratio of output for each industry in the model year and the base year and applying it to the exports of each commodity made by that industry in the base year. Industry imports are forecasted by taking the ratio of output for each industry in the model year and the base year and applying it to the imports of each commodity used by that industry in the base year. Imports and exports by institutions (e.g., households and governments) are calculated similarly, but using population ratios rather than output ratios.

The construction forecast used by ALD is constructed by aggregating output dollars from IMPLAN construction sectors.

The government forecast uses estimated elasticities relating change in government revenues to change in employment, which are applied to the change in forecasted employment to get change in government revenue, which is then applied to the prior year’s government. The estimated elasticities used are stored in named constants near the top of the script. 

##S1 and S2 Module Parameters
 
NED as currently implemented is primarily an exogenous forecast. As such, the Reference Scenario has no estimated parameters, and makes just a few assumptions noted below. In the future the to-be-developed NED Feedback and Scenario Generator model will increase the number of parameters and assumptions.

The estimated elasticities used in the Reference Scenario government forecast are:
- FED TAX ELASTICITY = 1.214

|                               Table 3.1: Required Inputs for NED                                  |
|---------------------------------------------------------------------------------------------------|

|   Data Element                             | File(s)                             |  Source        |
|--------------------------------------------|-------------------------------------|----------------|

| Reference scenario Forecasts for all years | activity_forecast.csv,              |  Exogenous     |
|                                            | trade_forecast.csv                  |                |
|                                            | government_forecast.csv             |                |
|                                            | construction_forecast.csv           |                |
|                                            | population_forecast.csv             |                |
|                                            |                                     |                |
| Modelwide composite utilities of           | ActivitySummary.csv                 | AA (future)    |
| production activity                        |                                     |                |
|---------------------------------------------------------------------------------------------------|


