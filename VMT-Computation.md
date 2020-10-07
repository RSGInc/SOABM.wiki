
## VMT Computation

Vehicle Miles Traveled (VMT) is computed at the end of SOABM run and is reported in the [SOABM Visualizer](Analyzing-Model-Outputs). Typically, VMT is computed at link level using final link volumes from an assignment run. The link level VMT cannot be segmented by resident vs non-resident markets. Market specific aggregate VMTs are computed using trip tables for each market and distance skim. The VMT computed using trip tables and distance skims are approximation of link level VMT and its value depends on how the distance skims were calculated. The details of link and aggregate VMT calculation are described below:

### Link-level VMT
The link-level VMT by time of day and Transport System (TSys) is reported in the *Assignment/VMT* tab of the SOABM Visualizer. The link-level VMT is computed by the *generate_html_inputs* entry point of the [Master_Runner.py](https://github.com/RSGInc/SOABM/blob/master/template/scripts/Master_Runner.py#L2553) script [look for *compute VMT* comment header on line 2553]. The script reads link lengths and link volumes by time of day and TSys from the highway assignment version file. VMT is computed as sum-product of link volumes and link distances.

### Aggregate VMT
Aggregate VMT is computed for the following markets 

#### Resident travel
The total residential VMT is computed by the [SummarizeABM.R script](https://github.com/RSGInc/SOABM/blob/master/template/visualizer/scripts/SummarizeABM.R#L2264) [look for *Compute aggregate resident VMT* comment header on line 2264] from the CTRAMP trip list. The final period-wise distance skims are appended to the trips lists. Only auto trips are used to compute the VMT as follows:
```
Total Resident VMT = Sum(Auto Trip Distance/Vehicle Occupancy)
```
where, a vehicle occupancy of 3.33 is assumed for Shared Ride 3+ mode. The auto legs of the transit trips are also incorporated in the total resident VMT. For school escorting trips, since members of the same household travel in a household vehicle, only the driver's trip is counted towards VMT calculation to avoid double counting. The resident VMT is reported on the *Overview* page of the SOABM Visualizer.

#### Commercial travel
The total VMT from the commercial travel is also computed by the [SummarizeABM.R script](https://github.com/RSGInc/SOABM/blob/master/template/visualizer/scripts/SummarizeABM.R#L72) [look for *CVM trips and VMT* comment header on line 72] using the trips tables from the [Commercial Vehicle Model](CVM) and period-wise distance skims. The commercial VMT is computed by vehicle type and time of day period as follows:
```
Total Commercial VMT [mode, tod] = Matrix Dot Product(CVM Trip Table[mode, tod], Distance Skim[tod])
```
The commercial VMT is reported on the *Aggregate/CVM VMT* tab of the SOABM Visualizer.

#### External-internal travel
The total VMT from the external-internal travel is also computed by the [SummarizeABM.R script](https://github.com/RSGInc/SOABM/blob/master/template/visualizer/scripts/SummarizeABM.R#L124) [look for *Ext trips and VMT* comment header on line 124] using the trips tables from the [External Model](External-Model) and period-wise distance skims. The external VMT is computed by vehicle type and time of day period as follows:
```
Total External VMT [mode, tod] = Matrix Dot Product(External Trip Table[mode, tod], Distance Skim[tod])
```
The external VMT is reported on the *Aggregate/External VMT* tab of the SOABM Visualizer.
