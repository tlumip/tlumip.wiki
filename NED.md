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

###Employment Forecasts

The software implementation of the reference scenario generator allows for separate employment forecasts for each state and a national forecast that substitutes for state forecasts in years for which state forecasts are not available. Oregon provides an official forecast that goes out at least eight years. None of the halo states provide official forecasts more than two years out. Employment growth rates from the Oregon forecast currently are used for all states for the years for which they are available, and then employment growth rates from the national forecast are used. We expect that the actual growth rates in the halo region will more closely resemble Oregon’s than the rest of the nation. The national forecast is produced by Global Insight and purchased by the State of Oregon to drive its own forecasting models, including the state forecast we use of Oregon. We therefore expect that the Oregon forecast and the national forecast will be consistent with each other.

Employment is forecast by IMPLAN sector (440 sectors) using a crosswalk that matches one exogenous forecast sector to each IMPLAN sector. Exogenous forecasts have many fewer sectors than IMPLAN and each has its own set of sectors and its own crosswalk. Each year’s employment in each IMPLAN sector is forecasted by applying the ratio of that year’s employment to the prior year’s employment in the corresponding sector in the exogenous forecast to the prior year’s
employment in that IMPLAN sector.

Employment by state within the model region is aggregated over all states for each IMPLAN sector. Employment by IMPLAN sector is then aggregated to employment by AA activity (52 activities) using a crosswalk that allows IMPLAN sectors to be split among AA activities if necessary. 

###Output forecasts
