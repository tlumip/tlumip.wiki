# NED
The NED module is a Python program located in [`scenario_name/model/code/NED.py`](https://github.com/pbsag/tlumip/blob/master/root/scenario/model/code/NED.py). The ModelEntry NED instance calls the `com.pb.tlumip.ed.NEDModel` class, which initiates the Python program as a process, redirects its console output to the appropriate loggers, and indicates if the module finished normally or not. The specifics of how the process commands are formed come from the following property file keys:

  -	`python.executable` - the path to the Python program
  - `ned.python.command` - the path to the NED.py program file
  - `ned.property` - the path to the NED-specific property file


| Location                  | File Name                 | Description                                       |
|---------------------------|---------------------------|---------------------------------------------------|
| `scenario_name\outputs\t*` | `ned.properties`            | Module-specific properties from current model run |
| `scenario_name\outputs\t*` | `activity_forecast.csv`     | NED forecast file                                 |
| `scenario_name\outputs\t*` | `construction_forecast.csv` | NED forecast file                                 |
| `scenario_name\outputs\t*` | `population_forecast.csv`   | NED forecast file                                 |
| `scenario_name\outputs\t*` | `trade_forecast.csv`        | NED forecast file                                 |
| `scenario_name\outputs\t*` | `government_forecast.csv`   | NED forecast file                                 |
