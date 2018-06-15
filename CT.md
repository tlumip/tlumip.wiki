The commercial travel (CT) module generates freight flows within the modeled area, pivoting off of the production-consumption and input-output coefficients created by the activity allocation (AA) module run from the same period. Because AA focuses primarily upon Oregon and the halo the FHWA [Freight Analysis Framework (FAF)](http://ops.fhwa.dot.gov/FREIGHT/freight_analysis/faf/index.htm) data are used to depict inter-regional freight flows in both the base and forecast years. A detailed description of the model and its derivation can be found in the _SWIM v2.5 Model Development Guide_. The user must specify several input files and run-time properties, which are discussed in this section. Unless other noted the inputs are coded in comma-separated value (CSV) text format.

### Input files

The CT module uses data produced by the AA module and skim matrices produced by the VISUM modeling platform, as well as data unique to the CT module defined by the user:

+ `scenario_name\inputs\outputs\t19\`:[`opautodist.zmx`](https://github.com/tlumip/tlumip/blob/master/root/scenario/outputs/t19/opautodist.zmx) Off-peak skim matrices at the alpha zone level, created by the traffic assignment module in the bootstrap (t0) or previous period (year) the model was run in, are used to specify interzonal distances. It is thought that businesses are less likely to relocate simply because of increased congestion, making distance a more temporally stable measure of separation than travel time. Indeed, many firms prefer to be close to "where the traffic is" rather than avoiding it.
+ The production-consumption flows and input-output coefficients by industry, created by AA earlier in the same simulation year, are used in location choice models.
+ `scenario_name\outputs\t19\`:[`Employment.csv`] (https://github.com/tlumip/tlumip/blob/master/root/scenario/outputs/t19/Employment.csv) Socioeconomic activity levels by SWIM industry sector by alpha zone are used as size variables in several models.
+ `scenario_name\inputs\parameters\`:[`faf35-empty-truck-factors.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/faf35-empty-truck-factors.csv) Factors defining the proportion of empty inter-regional trucks, by flow type (domestic versus cross-border) and commodity, from the _FAF3 Freight Traffic Analysis_ report.
+ `scenario_name\inputs\parameters\`:[`faf35-interzonal-distances.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/faf35-empty-truck-faf35-interzonal-distances.csv) The road distance between each FAF region within the USA and all others.
+ `scenario_name\inputs\parameters\`:[`faf35-oregon.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/faf35-oregon.csv) The FAF regional database contains data on freight flows between FAF region (and foreign market area, if applicable) by mode of transport and commodity are used to represent inter-regional commodity flows.
+ `scenario_name\inputs\parameters\`:[`faf35-truck-allocation-factors.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/faf35-truck-allocation-factors.csv) Factors defining the type of trucks used in inter-regional freight distribution, from the _FAF3 Freight Traffic Analysis_ report.
+ `scenario_name\inputs\parameters\`:[`faf35-truck-equivalency-factors.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/faf35-truck-equivalency-factors.csv) Factors defining the relationship between tonnage and truckload equivalents, from the _FAF3 Freight Traffic Analysis_ report.
+ `scenario_name\inputs\parameters\`:[`ct-destination-utility-parameters.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/ct-destination-utility-parameters.csv) A set if calibrated coefficient describing the relative weights place on density of activity at each candidate destination versus difference between interzonal distance and sampled target trip distance for any given trip. 
+ `scenario_name\inputs\parameters\`:[`ct-external-station-equivalencies.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/ct-external-station-equivalencies.csv) A table of SWIM2 external stations that are associated with FAF regions outside of Oregon. All flows between Oregon FAF regions and each external FAF region is assumed to flow through the external station(s) specified. More than one external station can be specified, so long as the weights assigned to each sum to unity.
+ `scenario_name\inputs\parameters\`:[`ct-idealized-trip-length-distribution.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/ct-idealized-trip-length-distribution.csv) A table of observed or asserted trip distance frequency distributions by truck type is sampled to determine the desired trip length for each internal truck trip.
+ `scenario_name\inputs\parameters\`:[`ct-local-generation-probabilities.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/ct-local-generation-probabilities.csv) A table of observed or asserted trip rates by industry used to constrain the number of daily truck tours created by the model.
+ `scenario_name\inputs\parameters\`:[`ct-truck-temporal-distributions.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/ct-truck-temporal-distributions.csv) A table of observed or asserted truck trips by tour type (local versus inter-regional) and truck type, by hour of the day.

### Truck value of time estimates

The value of time (VOT) is often used in route choice and project economic appraisal calculations. The concept is relatively straightforward when considering commuters, but is significantly more complicated and difficult to interpret with respect to commercial vehicles. The VOT is tied to an average or median wage rate of the traveler, which corresponds to the driver of a commercial vehicle. There are considerable difference between reported VOT of salaried versus for-hire drivers, especially in cases where the latter are paid by the mile or number of pickups and deliveries during their shift. Moreover, the shipper's VOT may dictate both mode and route choice rather than that of the driver, especially for high-value shipments where the driver's salary is only a small portion of the value of the shipment(s) or services associated with the CV trips.

The literature abounds with studies that report driver VOT. Different methods and definitions are used to estimate the VOT, ranging from empirical derivations to stated preference surveys to econometric models. Most of the estimates presented are from North America, and studies published over the past two decades. Note that in most cases the VOT was pegged to a different year than publication, as shown in the Table below. Most only report values for all trucks combined, although some provided separate estimates for medium and heavy trucks.

| category | document              | $ year | medium | heavy | all trucks |
|----------|-----------------------|:------:|-------:|------:|-----------:|
| Study    | Halse                 | 2010   |        |       | 11.30      |
| Academic | Sadabadi              | 2012   |        |       | 22.43      |
| Academic | Rudel                 | 2000   |        |       | 26.84      |
| Guidance | NYSDOT guidance       | 2012   |        |       | 29.68      |
| Guidance | [Apex 2018](https://www.th.gov.bc.ca/publications/planning/Guidelines/Business%20Case%20Guidelines/DefaultValues-BenefitCostAnalysis.pdf) | 2018   |        |       | 31.25      |
| Academic | Wang                  | 2014   |        |       | 31.88      |
| Guidance | Oregon DOT            | 2013   | 24.17  | 34.22 | 32.21      |
| Academic | [Yoko 2014](https://www.rieti.go.jp/en/publications/rd/010.html)                | 2014   |        |       | 33.04      |
| Guidance | HERS                  | 2000   |        |       | 33.72      |
| Academic | [Rudra 2014](https://www.sciencedirect.com/science/article/pii/S1877042814014955)                 | 2010   |        |       | 33.86      |
| Guidance | [TxDOT 2018](https://www.txdot.gov/inside-txdot/division/construction/road-user-costs.html)        | 2017   |        |       | 33.88      |
| Guidance | [BITRE 2015](https://bitre.gov.au/publications/2015/files/is_074.pdf)                 | 2010   | 23.33  | 37.27 | 34.48      |
| Academic | [Toledo 2013](https://www.emeraldinsight.com/doi/abs/10.1108/9781781902868-012)                | 2010   |        |       | 34.83      |
| Study    | Miao[^miao]           | 2010   |        |       | 38.61      |
| Academic | Shams                 | 2016   |        |       | 39.29      |
| Study    | Jin                   | 2016   |        |       | 39.29      |
| Study    | [Wilbur Smith 2014](https://www.wsdot.wa.gov/sites/default/files/2012/05/04/SR520BridgeInvestmentGradeTrafficandRevenueStudyUpdate_April14.pdf)         | 2010   | 34.83  | 41.8  | 40.41      |
| Academic | Kawamura              | 1998   |        |       | 46.39      |
| Academic | deJong09              | 2002   |        |       | 51.01      |
| Academic | deJong14              | 2010   |        |       | 54.38      |
| Study    | Ellis                 | 2016   |        |       | 57.01      |
| Academic | Smalkoski             | 2005   |        |       | 65.20      |
| Study    | I-93 SEIS toll        | 2008   | 45.89  | 90.59 | 81.65      |
|          | Mean                  |        | 32.06  | 50.97 | 39.25      |
|          | Median                |        | 29.50  | 39.54 | 34.48      |

The values shown have all been scaled to 2018 dollars using [consumer price index (CPI) calculator](https://data.bls.gov/cgi-bin/cpicalc.pl) provided by the Bureau of Labor Statistics. The use of CPI deflators is appropriate in this case, as the values of time were expressed either wholly or mostly in terms of driver wage rates or assumed annual income levels. Data in other currencies were covered to U.S. dollars using the annual average of the corresponding year using historical [currency exchange rate data](https://xe.com/currencytables/).

The mean and median values shown ($39.25 and $34.48, respectively) appear in line with the majority of the data points. However, these values omit the value of reliability (VOR) and value of shipment (VOS). The former is considered important in route choice behavior, while the latter affects both it and economic evaluations. The VOR is typically estimated at 80-90 percent of VOT, but is not reflected in the SWIM model. The latter is attributed to long-distance travel, although approaches for how to incorporate VOS into route choice have yet to emerge. Finally, it is worth noting that context matters, as suggested by Ellis. Drivers on tight schedules or operating in congested areas have a higher willingness to pay for tolls, suggesting that VOT might increase faster than wages over the next two decades. [Miao et al. (2014)](https://www.sciencedirect.com/science/article/pii/S1665642314700811) also found that long-distance drivers were willing to pay twice that of urban drivers for tolls. Thus, it might be appropriate to use twice the mean VOT reported above for long-distance truck travel. 

[^miao]: Miao, Q., Wang, B. and Adams, T. (2011), "Assessing the value of delay to short-haul carriers," _Journal of Applied Research and Technology_, vol. 12, issue 4, pages 642-653. 