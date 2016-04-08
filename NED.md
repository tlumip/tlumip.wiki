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

