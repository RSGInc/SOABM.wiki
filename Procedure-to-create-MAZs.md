## 9.1  |	PROCEDURE TO CREATE MAZS

Creation of MAZ is a partially automated and a partially manual process. For creating a MAZ layer, the Census Block layer and the TAZ layer for the region are required.
1. The Census block layer needs to be reviewed for small and irregular polygons. These should either be dissolved into adjacent blocks or when necessary the boundaries should be edited.
2. Clip the edited block layer by the TAZ layer.
3. Calculate “sliverness” and “roundness” (add two fields if it’s first time):

  * SLIVERNESS= [Shape_Area]/[Shape_Length]
  * ROUNDNESS= ([Shape_Area]*4*3.14)/([Shape_Length]^2)

4. Identify the sliver polygons. The thresholds (S and R) for identifying the sliver polygons should be arrived at based on experimentation by the analyst (an example set of thresholds is shown in Table 9.1 for the Mid-Ohio Regional Planning Commission (MORPC) model). For each pass of elimination the analyst should judge if the selection rule identifies sliver polygon to a reasonable degree.

  * SLIVERNESS<=S AND ROUNDNESS <=R

TABLE 9.1 THRESHOLDS USED FOR CREATING MAZ SYSTEM FOR MORPC

|    Iteration    |    S    |    R    |
|-----------------|------------------|---------------|
|    1    |    <=30 feet    |    -    |
|    2    |    <=30 feet    |    -    |
|    3    |    <=120 feet    |    0.9-1.1    |
|    4    |    <=120 feet    |    <=0.1    |
|    5    |    <=50 feet    |    <=0.15    |
|    6    |    <=40 feet    |    -    |
|    7    |    <60 feet    |    <=0.40    |
|    8    |    <=42 feet    |         |
|    9    |         |    <=0.07    |


5. Apply “Eliminate” tool (Data Management/Generalization) to remove the sliver polygons (eliminating polygon by “LENGTH”). 
6. Intersect the resulted polygon in Step 5 with the TAZ layer to generate the preliminary MAZ layer 
7. Calculate “sliverness” and “roundness” for the preliminary MAZ layer polygons:

  * SLIVERNESS= [Shape_Area]/[Shape_Length]
  * ROUNDNESS= ([Shape_Area]*4*3.14)/([Shape_Length]^2)

8. Eliminate slivers TAZ by TAZ based on a selection criteria. (this can be automated using a script)
9. Determine how many slivers remain after Step 8 and repeat Step 8 if necessary.

The automated process just described should be accompanied by visual inspection of the resulting spatial system. The analyst should verify if the zone system makes intuitive sense and identify outliers (for example an “island zone” – a zone completely contained within another zone or zones that project into the ocean are some of the issues that were encountered in regions such as MORPC and MTC) that are missed in the cleanup process.

Please note that the approach just described assumes that the region has a finalized TAZ layer to work with. Another approach would be to start by creating a MAZ system from the Census block layer (applying steps 1, 3, 4 and 5) and then grouping MAZs to create TAZs. 

