The various costs input into the model are summarized in below. All costs are for year 2010; model users can use a CPI adjustment for translating costs from other years to 2010 values for consistency.

| Cost (Year 2010)     | File      | Current Settings     |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------|
|    Value-of-time for assignment     | Assignment and skimming procedure file + General Procedure Settings + PrT Settings +   Impedance + Impedance function by demand segment    | 25 dollars per hour      144 seconds per dollar = 3600 / 25    |
| Transit fare matrix    | VISUM Python script SOABM.py createTapFareMatrix()    |    100,   200 cents (GP, RV)    |
| Parking costs    | VISUM master version file SOABM.ver MAZ attributes HPARKCOST, DPARKCOST, MPARKCOST    | 0 dollars    |
| Link toll    | VISUM master version file SOABM.ver link attributes Toll_PrTSys(Dseg)    | 0 dollars    |
| Auto operating cost    | [Orramp.properties](https://github.com/RSGInc/SOABM/wiki/Activity-Based-Model#properties-file---scenario-properties) file for reference in the OR-RAMP UECs    | aoc.fuel =13.5   aoc.maintenance =6.3    |