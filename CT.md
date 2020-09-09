The commercial travel (CT) module simulates freight flows within the SWIM modeled area, pivoting off of the production-consumption and input-output coefficients created by the activity allocation (AA) module run from the same period. Because AA focuses primarily upon Oregon and the halo the FHWA [Freight Analysis Framework (FAF)](http://ops.fhwa.dot.gov/FREIGHT/freight_analysis/faf/index.htm) data are used to depict inter-regional freight flows in both the base and forecast years. A detailed description of the model and its derivation can be found in the _SWIM v2.5 Model Development Guide_. The discussion in this section focuses upon the conceptual basis of the CT model, recommended uses, input and output data, and a discussion of how trucker values of time (VOT) might be considered when using the SWIM models.

### Conceptual basis and history

The AA and CT modules have evolved with varying degrees of integration and consistency over the years. AA is similar in many respects to classical multi-region input-output models in formulation and output data, although with higher level of spatial and temporal resolution than similar approaches such as the [TRANUS model](http://www.tranus.com/tranus-english), used in the first generation TLUMIP work, and [MEPLAN](https://www.tandfonline.com/doi/abs/10.1080/01441649008716764). From a freight modeling standpoint AA produces several useful outputs, to include production-consumption (PC) matrices by commodity and make and use coefficients. These represent state of the art inputs to commodity flow modeling even today, and have been used in one form or another throughout the evolution of the CT model.

The original CT prototype pre-dated AA and focused mostly on intercity truck flows. It munged aggregate data from the 1997 and 2003 [Commodity Flow Survey](https://www.bts.gov/cfs) (CFS) and microdata from the 2002 [Vehicle Inventory and Use Survey](https://www.census.gov/econ/overview/se0501.html) (VIUS). When AA came online CT was overhauled to directly use the PC matrices to depict OD flows at the beta zone level and the make and use coefficients to allocate flows to specific alpha zones within the betas. Truckload equivalents (tons to trucks) were derived from early release 2007 CFS data. This model validated poorly to truck counts and OD patterns gleaned from truck intercept surveys at ODOT weigh stations that conducted in 1997-98 while developing the first generation statewide model in TRANUS. It was thought at the time that further calibration of AA would likely improve the results, and various ways of allocating flows to external markets to specific external stations were explored.

The later availability of the FAF was a game-changer, although Versions 1 and 2 did not compare well with the truck intercept surveys, either. The quality of the data appeared to improve dramatically starting in V3.2, and V4.5 appears to provide robust commodity OD tonnage and value data by primary mode of transport and commodity. When V3.2 was released CT was updated to fuse the FAF data with PC matrices from AA, but the inconsistencies between them were so great that efforts were suspended, again assuming that further calibration of AA would resolve the inconsistencies. After experimenting with several different approaches we found that using the AA make and use coefficients to allocate the FAF flows directly to alpha zones validated the best.

In TLUMIP5 lining up the PC flows from AA with the FAF was again attempted. Large discrepancies remained, transforming PC flows to truckload equivalents validated poorly, and that instead FAF flows allocated to alpha zones using AA make and use coefficients continued to work best. At this writing the two models remain only loosely integrated, and reveal inconsistent patterns as a result. However, directly comparing the two models is difficult for several reasons. Validating CT to truck intercept surveys and counts makes sense, but it only demonstrates that CT is generating the correct number of trucks by type (light, medium, heavy) and in plausible OD patterns. There is a lot of entropy in the latter, and of course the counts reveal nothing about what is carried inside the trucks. It is conceivable that the AA commodity flow patterns are more robust than the FAF flows, which have never been validated at regional or national levels.

A long-term solution that would improve both models would use the FAF and CFS 2012 microdata as constraints (or maybe targets) in NED and AA. That's not a simple upgrade, for there are bound to be inconsistencies between NED aggregate production, consumption, and trade levels and those depicted in FAF. But short of such reconciliation, coupled with the subjective nature and assessment of calibration in AA, it is doubtful that the results of these three models can be closely reconciled.

### Recommended uses

The continued dissonance between the AA and CT models calls into question how the latter might be used and interpreted. The following recommendations are offered:

+ When conducting _economic analyses_ the output from AA is probably more definitive, for it will ensures consistency across the several SWIM models that use AA signals. The evolution of the SWIM simulation through time ("feed-forward") is largely driven by AA, which can impose constraints and embody assumptions for a given scenario that the static FAF is wholly insensitive to. Moreover, the growth in the Oregon economy simulated by NED and AA follows a different trajectory than the FAF low, midrange, and high FAF forecasts. A [summary of the latter](http://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/tlumip/tlumip/documents/compare_hi_lo1.html) (**this page is slow to load**), which runs from 2020 to 2045 in five-year increments, suggests they used simplistic linear growth rates rather than following trends likely to be seen in Oregon and the Pacific Northwest. 

+ Relying on the CT outputs is advised if looking at _inter-regional trade_ or _flows between Oregon and other megaregions_. AA represents external markets in a far more aggregate manner, and appears to use shadow pricing adjustments in them to tun internal (Oregon) markets. The FAF likely depicts flows to and from Oregon better by virtue of its incorporation of OD data from several freight data sources, none of which were used in AA development or application.

+ It remains an open question whether to use AA or CT data for _project or corridor analyses_. CT and FAF are completely consistent in both base and forecast years with respect to flows between FAF regions, so it is safe to consider them interchangeable at this level. Because CT based on FAF validates so much better than CT based on AA flows the former is recommended for this level of analyses. It is additionally possible to scale the CT truck value and tonnage estimates to match the AA totals for the same OD pairs to represent a range of values rather than a single estimate.

### CT inputs

The user must specify several input files and run-time properties, which are discussed in this section. Unless other noted the inputs are coded in comma-separated value (CSV) text format. The definition of the modes of transport is a key consideration in input data coding. The following freight transport modes and vehicle types are currently represented in CT:

| Variable | Description           | Weight                        |
|----------|-----------------------|:-----------------------------:|
| SU       | Single Unit      | <34,000 lbs.                       |
| TT       | SU with trailer  | 34,000 - 64,000 lbs.               |
| CS       | Combination Semi-Tractor-Trailer | 64,000 - 80,000lbs.|
| DBL      | CS with 2 trailers | 80,000 - 105,500 lbs.            |
| TPT      | CS with 3 trailers | >105,500 lbs.                    |
| SAA      | Air Freight      | (not assigned)                     |
| SRR      | Rail Freight     | (not assigned)                     |
| SWA      | Marine Freight   | (not assigned)                     |

The CT module uses data produced by the AA module and skim matrices produced by the VISUM modeling platform, as well as data unique to the CT module defined by the user. The first three files listed are produced by other SWIM components, and only require mapping to their location in a given scenario run. The remaining input files contain calibrated or synthesized inputs that the CT models either sample from or use as constraints at runtime. They typically would not be changed by the user. Their contents are described in the _Model Development and Delivery Report_.

+ `scenario_name\inputs\outputs\t19\`:[`opautodist.zmx`](https://github.com/tlumip/tlumip/blob/master/root/scenario/outputs/t19/opautodist.zmx) Off-peak skim matrices at the alpha zone level, created by the traffic assignment module in the bootstrap (t0) or previous period (year) the model was run in, are used to specify interzonal distances. It is thought that businesses are less likely to relocate simply because of increased congestion, making distance a more temporally stable measure of separation than travel time. Indeed, many firms prefer to be close to "where the traffic is" rather than avoiding it.
+ The production-consumption flows and input-output coefficients by industry, created by AA earlier in the same simulation year, are used in location choice models.
+ `scenario_name\outputs\t19\`:[`Employment.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/outputs/t19/Employment.csv) Socioeconomic activity levels by SWIM industry sector by alpha zone are used as size variables in several models.
+ `scenario_name\inputs\parameters\`:[`ct-destination-utility-parameters.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/ct-destination-utility-parameters.csv) A set if calibrated coefficient describing the relative weights place on density of activity at each candidate destination versus difference between interzonal distance and sampled target trip distance for any given trip. 
+ `scenario_name\inputs\parameters\`:[`ct-external-station-equivalencies.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/ct-external-station-equivalencies.csv) A table of SWIM2 external stations that are associated with FAF regions outside of Oregon. All flows between Oregon FAF regions and each external FAF region is assumed to flow through the external station(s) specified. More than one external station can be specified, so long as the weights assigned to each sum to unity.
+ `scenario_name\inputs\parameters\`:[`ct-idealized-trip-length-distribution.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/ct-idealized-trip-length-distribution.csv) A table of observed or asserted trip distance frequency distributions by truck type is sampled to determine the desired trip length for each internal truck trip.
+ `scenario_name\inputs\parameters\`:[`ct-local-generation-probabilities.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/ct-local-generation-probabilities.csv) A table of observed or asserted trip rates by industry used to constrain the number of daily truck tours created by the model.
+ `scenario_name\inputs\parameters\`:[`ct-truck-temporal-distributions.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/ct-truck-temporal-distributions.csv) A table of observed or asserted truck trips by tour type (local versus inter-regional) and truck type, by hour of the day.

The model also requires inputs from the FHWA Freight Analysis Framework (FAF). The most recent regional flow database from the [FAF website](https://www.bts.gov/faf) can used be substituted for the version included in the delivered model system. The remaining files are used to generate truckload equivalencies from commodity flows, following a process [developed for FHWA](https://faf.ornl.gov/fafweb/data/Final%20Report_FAF4_August_2016_BP.pdf) by an Oak Ridge National Laboratory contractor. Their report describes the contents of the truck allocation, truck equivalency, and empty truck factors used in those calculations.

+ `scenario_name\inputs\parameters\`:[`FAF4.5.1_csv.zip`](https://www.bts.gov/sites/bts.dot.gov/files/legacy/AdditionalAttachmentFiles/FAF4.5.1_csv.zip) The FAF regional database contains data on freight flows between FAF region (and foreign market area, if applicable) by mode of transport and commodity are used to represent inter-regional commodity flows. The fields<a href="https://faf.ornl.gov/fafweb/data/FAF4%20User%20Guide.pdf" id="faf4userguide"><sup>1</sup></a> expected by the model are listed below. Updates to future FAF data can be made by ensuring that following fields exist in the data.

  | Field      | Description                 | Comment                                                      |
  | ---------- | --------------------------- | ------------------------------------------------------------ |
  | fr_orig    | Foreign region origin       | Imports: Foreign origin                                      |
  | dms_org    | Domestic region origin      | Domestic: Origin Zone, Imports: Zone of entry, Exports: Origin Zone |
  | dms_dest   | Domestic region destination | Domestic: Destination Zone, Imports: Destination Zone, Exports: Zone of  exit |
  | fr_dest    | Foreign region destination  | Exports: Foreign destination                                 |
  | fr_inmode  | Foreign inbound mode        | Imports: Mode from foreign origin to zone of entry           |
  | dms_mode   | Domestic mode               | Domestic: Mode, Imports: Mode from Zone of entry to destination, Exports:  Mode from origin to zone of exit |
  | fr_outmode | Foreign outbound mode       | Exports: Mode from zone of exit to foreign destination       |
  | sctg2      | Commodity                   | --                                                           |
  | trade_type | Type of trade               | --                                                           |
  | value_2012 | Value in $million           | Value in 2012 nominal dollars                                |
  | tons_2012  | Weight in thousand tons     | --                                                           |
  | value_XXXX | Value in $million           | Value for year XXXX in 2012 nominal dollars                  |
  | tons_XXXX  | Weight in thousand tons     | --                                                           |

+ `scenario_name\inputs\parameters\`:[`faf45-empty-truck-factors.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/faf35-empty-truck-factors.csv) Factors defining the proportion of empty inter-regional trucks, by flow type (domestic versus cross-border) and commodity. These factors can be found in `Table 3-5` of [FAF<sup>4</sup> Freight Traffic Assignment](https://faf.ornl.gov/fafweb/data/Final%20Report_FAF4_August_2016_BP.pdf) document. The format expected by the model:

  | crossing_type | body_type | SU   | TT   | CS   | DBL  | TPT  |
  | ------------- | --------- | ---- | ---- | ---- | ---- | ---- |
  | domestic      | auto      | 0    | 0    | 0.14 | 0    | 0    |
  | domestic      | livestock | 0    | 0    | 0.2  | 0.16 | 0    |
  | ⋮             | ⋮         | ⋮    | ⋮    | ⋮    | ⋮    | ⋮    |
  | border        | logging   | 0.48 | 0.42 | 0.4  | 0.26 | 0    |
  | border        | other     | 0.2  | 0.12 | 0.5  | 0    | 0    |

+ `scenario_name\inputs\parameters\`:[`faf45-truck-allocation-factors.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/faf35-truck-allocation-factors.csv) Factors defining the type of trucks used in inter-regional freight distribution. These factors can be found in `Table 3-3` of [FAF<sup>4</sup> Freight Traffic Assignment](https://faf.ornl.gov/fafweb/data/Final%20Report_FAF4_August_2016_BP.pdf) document. The format expected by the model:

  | minimum_range | maximum_range | vehicle_type | allocation_factor |
  | ------------- | ------------- | ------------ | ----------------- |
  | 0             | 50            | SU           | 0.793201          |
  | 0             | 50            | TT           | 0.070139          |
  | 0             | 50            | CS           | 0.130465          |
  | 0             | 50            | DBL          | 0.006179          |
  | 0             | 50            | TPT          | 1.67E-05          |
  | ⋮             | ⋮             | ⋮            | ⋮                 |
  | 501           | 10000         | SU           | 0.06466           |
  | 501           | 10000         | TT           | 0.0149            |
  | 501           | 10000         | CS           | 0.879727          |
  | 501           | 10000         | DBL          | 0.034143          |
  | 501           | 10000         | TPT          | 0.004225          |

+ `scenario_name\inputs\parameters\`:[`faf45-truck-equivalency-factors.csv`](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/parameters/faf35-truck-equivalency-factors.csv) Factors defining the relationship between tonnage and truckload equivalents. These factors can be found in `Table 3-3` of [FAF<sup>4</sup> Freight Traffic Assignment](https://faf.ornl.gov/fafweb/data/Final%20Report_FAF4_August_2016_BP.pdf) document. The format expected by the model:

  | vehicle_type | sctg2 | auto | livestock | bulk    | flatbed | tank    | dry_van | reefer  | logging | other   |
  | ------------ | ----- | ---- | --------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
  | SU           | 1     | 0    | 0         | 0.0066  | 0.04922 | 0.00111 | 0.00419 | 0.00173 | 0       | 0       |
  | SU           | 2     | 0    | 0         | 0.02675 | 0.0086  | 0.00103 | 0.00032 | 0.00003 | 0       | 0.00003 |
  | SU           | 3     | 0    | 0         | 0.01069 | 0.01981 | 0.00102 | 0.00996 | 0.00942 | 0       | 0.00147 |
  | ⋮            | ⋮     | ⋮    | ⋮         | ⋮       | ⋮       | ⋮       | ⋮       | ⋮       | ⋮       | ⋮       |
  | TPT          | 41    | 0    | 0         | 0       | 0       | 0       | 0       | 0       | 0       | 0       |
  | TPT          | 42    | 0    | 0         | 0       | 0       | 0       | 0       | 0       | 0       | 0       |
  | TPT          | 43    | 0    | 0         | 0       | 0       | 0       | 0.02557 | 0       | 0       | 0       |

### CT outputs

The output of the CT model is a single truck tour file with the following attributes:

| Field         | Description                                                                                                                                                                                                                                                                                                                                                                                                                                              |
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| truckID       | An identifier created within `swimctr` used for debugging purposes, as the state of specific synthetic trucks can be traced through several intermediate files.                                                                                                                                                                                                                                                                                          |
| origin        | SWIM2 zone the trip originated in                                                                                                                                                                                                                                                                                                                                                                                                                        |
| destination   | SWIM2 zone the trip was destined to                                                                                                                                                                                                                                                                                                                                                                                                                      |
| tripStartTime | Trip start time expressed in decimals hours (e.g., 6.5 corresponds to 0630) for trips originating within Oregon. A value is coded for trips originating outside of the halo, but the values are based upon observed Oregon distributions.                                                                                                                                                                                                                 |
| tourMode      | String describing the primary mode used for the tour this trip is part of                                                                                                                                                                                                                                                                                                                                                                                |
| tripMode      | String denoting the mode of travel used for this trip (should be the same as tourMode for truck trips, but can be truck for this trip on tour by other mode (e.g., truck drayage to or from a rail node when the primary mode is rail)                                                                                                                                                                                                                   |
| truckType     | String denoting type of truck, currently the five categories used in the FAF: single-unit (SU), truck-trailer (TT, consisting of SU with trailer), combination semi (CS, corresponds to typical tractor-trailer configuration), double-trailer (DBL), and triple-trailer (TPT).                                                                                                                                                                          |
| sctg2         | Two-digit [Standard Classification of Transported Goods](https://www.bts.gov/archive/publications/commodity_flow_survey/hierarchical_features) (SCTG) code of the primary cargo carried on the truck. This is derived from the FAF interregional flow database for long-distance trips. The value is derived from AA make-use coefficients for internal trips (i.e., those with both trip ends within Oregon). A value of zero signifies an empty truck. |
| value         | Value (in dollars) of the shipment for long-distance trucks, unknown for internal truck flows                                                                                                                                                                                                                                                                                                                                                                         |
| tons          | Tonnage (in tons) of the shipment for long-distance trucks, unknown for internal truck flows                                                                                                                                                                                                                                                                                                                                                                       |
| travel_time   | The trip travel time obtained from the PT skim matrix for internal trips and the FAF flow data for long-distance trips. Note that in the latter case the travel time includes the portion of the trip to or from points beyond the halo.                                                                                                                                                                                                                 |
| distance      | The trip distance obtained from the PT skim matrix for internal trips and the FAF flow data for long-distance trips. Note that in the latter case the distance includes the portion of the trip to or from points beyond the halo.                                                                                                                                                                                                                       |
| dataset       | String denoting the dataset the trip was originally generated from (CT for internal trips, FAF for long-distance trips)                                                                                                                                                                                                                                                                                                                                  |

### CT Run

The CT model is run in R using [swimctr](https://github.com/tlumip/swimctr) package. More to come here:

### Observations on truck value of time (VOT)

The value of time (VOT) is often used in route choice and project economic appraisal calculations. The concept is relatively straightforward when considering commuters, but is significantly more complicated and difficult to interpret with respect to commercial vehicles. The VOT is tied to an average or median wage rate of the traveler, which corresponds to the driver of a commercial vehicle. There are considerable difference between reported VOT of salaried versus for-hire drivers, especially in cases where the latter are paid by the mile or number of pickups and deliveries during their shift. Moreover, the shipper's VOT may dictate both mode and route choice rather than that of the driver, especially for high-value shipments where the driver's salary is only a small portion of the value of the shipment(s) or services associated with the CV trips.

The literature abounds with studies that report driver VOT. Different methods and definitions are used to estimate the VOT, ranging from empirical derivations to stated preference surveys to econometric models. Most of the estimates presented are from North American studies published over the past two decades. Note that in most cases the VOT was pegged to a different year than publication, as shown in the Table below. Most only report values for all trucks combined, although some provided separate estimates for medium and heavy trucks.

| category | document              | $ year | medium | heavy | all trucks |
|----------|-----------------------|:------:|-------:|------:|-----------:|
| Study | [Halse et al 2010](https://www.toi.no/getfile.php/1314972/Publikasjoner/T%C3%98I%20rapporter/2010/1083-2010/sum-1083-2010.pdf) | 2010 |  | | 11.30 |
| Academic | [Sadabadi et al 2015](http://www.trb.org/Publications/Blurbs/171444.aspx) | 2012 | | | 22.43 |
| Academic | [Rudel 2005](https://ideas.repec.org/a/sot/journl/y2004i25-26p52-60.html) | 2000 | | | 26.84 |
| Guidance | [NYSDOT 2018](https://www.dot.ny.gov/divisions/engineering/design/dqab/hdm/hdm-repository/Recommended%20Value%20of%20Time.pdf) | 2012 | | | 29.68 |
| Guidance | [Apex 2018](https://www.th.gov.bc.ca/publications/planning/Guidelines/Business%20Case%20Guidelines/DefaultValues-BenefitCostAnalysis.pdf) | 2018 | | | 31.25 |
| Academic | [Wang & Hensher 2016](http://sydney.edu.au/business/__data/assets/pdf_file/0020/262631/ITLS-WP-16-07.pdf) | 2014 | | | 31.88 |
| Guidance | [Oregon DOT 2014](https://www.oregon.gov/ODOT/Data/Documents/The-Value-of-Travel-Time-2015.pdf) | 2013 | 24.17 | 34.22 | 32.21 |
| Academic | [Yoko et al 2014](https://www.rieti.go.jp/en/publications/rd/010.html) | 2014 | | | 33.04 |
| Guidance | HERS | 2000 | | | 33.72 |
| Academic | [Rudra 2014](https://www.sciencedirect.com/science/article/pii/S1877042814014955) | 2010 | | | 33.86 |
| Guidance | [TxDOT 2018](https://www.txdot.gov/inside-txdot/division/construction/road-user-costs.html) | 2017 | | | 33.88 |
| Guidance | [BITRE 2015](https://bitre.gov.au/publications/2015/files/is_074.pdf) | 2010 | 23.33 | 37.27 | 34.48 |
| Academic | [Toledo et al 2013](https://www.emeraldinsight.com/doi/abs/10.1108/9781781902868-012) | 2010 | | | 34.83 |
| Study    | [Miao et al 2014](https://www.sciencedirect.com/science/article/pii/S1665642314700811) | 2010 | | | 38.61 |
| Academic | [Shams 2016](http://digitalcommons.fiu.edu/cgi/viewcontent.cgi?article=4013&context=etd) | 2016 | | | 39.29 |
| Study    | [Wilbur Smith 2014](https://www.wsdot.wa.gov/sites/default/files/2012/05/04/SR520BridgeInvestmentGradeTrafficandRevenueStudyUpdate_April14.pdf) | 2010 | 34.83 | 41.80 | 40.41 |
| Academic | [Kawamura 2000](https://trrjournalonline.trb.org/doi/abs/10.3141/1725-05) | 1998 | | | 46.39 |
| Academic | [de Jong 2009](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.475.9488&rep=rep1&type=pdf) | 2002 | | | 51.01 |
| Academic | [de Jong et al 2014](https://www.sciencedirect.com/science/article/pii/S1366554514000155) | 2010 | | | 54.38 |
| Study    | [Ellis 2017](https://static.tti.tamu.edu/tti.tamu.edu/documents/TTI-2017-10.pdf) | 2016 | | | 57.01 |
| Academic | [Smalkoski & Levinson 2005](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1091828) | 2005 | | | 65.20 |
| Study    | [I-93 SEIS Appendix B 2009](https://books.google.ca/books?id=lrQ1AQAAMAAJ&pg=RA2-PA23) | 2008 | 45.89  | 90.59 | 81.65 |
| | Mean | | 32.06 | 50.97 | 39.24 |
| | Median | | 29.50 | 39.54 | 34.18 |

The values shown have been scaled to 2018 dollars using a [consumer price index (CPI) calculator](https://data.bls.gov/cgi-bin/cpicalc.pl) provided by the Bureau of Labor Statistics. The use of CPI deflators is appropriate in this case, as the values of time were expressed either wholly or mostly in terms of driver wage rates or assumed annual income levels. Data in other currencies were covered to U.S. dollars using the annual average of the corresponding year using historical [currency exchange rate data](https://xe.com/currencytables/).

The mean and median values shown ($39.25 and $34.48, respectively) appear in line with the majority of the data points. However, these values omit the value of reliability (VOR) and value of shipment (VOS). The former is considered important in route choice behavior, while the latter affects both it and economic evaluations. The VOR is typically estimated at 80-90 percent of VOT, but is not reflected in the SWIM model. The latter is attributed to long-distance travel, although approaches for how to incorporate VOS into route choice have yet to emerge. Finally, it is worth noting that context matters, as suggested by [Ellis (2017)](https://static.tti.tamu.edu/tti.tamu.edu/documents/TTI-2017-10.pdf). Drivers on tight schedules or operating in congested areas have a higher willingness to pay for tolls, suggesting that VOT might increase faster than wages over the next two decades. [Miao et al. (2014)](https://www.sciencedirect.com/science/article/pii/S1665642314700811) also found that long-distance drivers were willing to pay twice that of urban drivers for tolls. Thus, it might be appropriate to use twice the mean VOT reported above for long-distance truck travel. 
