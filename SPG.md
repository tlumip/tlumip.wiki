# Synthetic Population Generator


| Location                 | File Name                  | Description                                                                                   |
|--------------------------|----------------------------|-----------------------------------------------------------------------------------------------|
| `scenario_name\outputs\t*` | `householdsByHHCategory.csv` | SPG1  modelwide summary of households by category                                             |
| `scenario_name\outputs\t*` | `spg2out_hh.csv`             | SPG2 Synthetic Population Household temporary  (selected location fields for all HH Ids)      |
| `scenario_name\outputs\t*` | `SynPopH.csv`                | SPG2  Synthetic Population household attributes (current year study area resident households) |
| `scenario_name\outputs\t*` | `SynPopP.csv`                | SPG2  Synthetic Population person attributes (current year study area resident persons)       |
| `scenario_name\outputs\t*` | `spg1.properties`            | Module-specific properties from current model run                                             |
| `scenario_name\outputs\t*` | `spg2.properties`            | Module-specific properties from current model run                                             |

## SPG1
The SPG1 module is called via the com.pb.tlumip.spg.SPGnew class’s spg1 method.
This method is actually called twice, once without the person-age constraint
enabled to get an estimate for the total regional population (the module
requires households be forecast, but not the actual population), and then a
second time with the person-age constraint using the estimated population from
the first run.

## SPG2
The SPG2 module is called via the com.pb.tlumip.spg.SPGnew class’s spg2 method.
