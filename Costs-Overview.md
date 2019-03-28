## Cost Assumptions

SWIM is a very complex model and part of that complexity is all of the cost information that is input to SWIM.  This page captures and summarizes all the cost information in SWIM. These various costs input into the model are summarized in the table below. All costs are for year 2009; model users can use a CPI adjustment for translating costs from other years to 2009 values for consistency.

| Cost (Year 2009)     | File      | Current Settings     |
|------------------|---------------|------------------------|
| NED - Modelwide Economic Input by Sector | A series of [NED](NED#required-inputs-for-ned) [t0 input files](https://github.com/tlumip/tlumip/tree/master/root/scenario/inputs/t0) | A complex series of inputs developed from IMPLAN input-output data and the IHS Global Insight economic forecast, see the [NED](NED) page for more information |
| Employment Activity Dollars by Zone |  VISUM master version file by year, see [52 Industry Activity Categories](Coding-Network-Revisions#zone-fields) | Base year (2009) employment data was converted to dollars as starting point activity information for [AA](AA) |
|    Value-of-time for assignment     | Assignment and skimming procedure file + General Procedure Settings + PrT Settings +   Impedance + Impedance function by demand segment    | $39.04/hr for trucks dollars per hour;<br>$19.29/hr for auto peak;<br>$12.83/hr for auto off-peak.  See [Traffic Assignment](https://github.com/tlumip/tlumip/wiki/Traffic-Assignment#link-impedance) for more information   |
| Link toll    | VISUM master version file by year link attributes Toll_PrTSys(Dseg)    | For current years, most links have zero values for tolls, however there are two bridges in Oregon (SWIM) with Tolls coded; Bridge of the Gods in Cascade Locks and the Hood River Bridge.  Both bridges are set at $1.30 for autos and $10 for trucks (both directions)   |
| Transit fares    | See [IntraCityTransitFares.csv](https://github.com/tlumip/tlumip/blob/master/root/scenario/inputs/t0/IntraCityTransitFares.csv) additionally, long distance fares are described [here](Transit-Assignment#fares)    |    Varies by region, by distance and by year    |
| Parking costs    | VISUM master version file SOABM.ver MAZ attributes HPARKCOST, DPARKCOST, MPARKCOST    | 0 dollars   |
| Auto operating cost    | [Orramp.properties](https://github.com/RSGInc/SOABM/wiki/Activity-Based-Model#properties-file---scenario-properties) file for reference in the OR-RAMP UECs    | aoc.fuel =13.5   aoc.maintenance =6.3    |
