Land-use inputs to the model (households, employment estimates, school enrollment, park space, etc) is stored in the [MAZ (Mainzone) Attributes](Networks-and-Zone-Data#maz-mainzone-attributes) table. Editing this table is fairly straightforward; simply replace the existing value with a new value for the MAZs that you want to change.

However, you should be aware of several requirements:

1) If you edit either the grade school or high school district fields (ECH_DIST and HCH_DIST respectively), you must make sure that there is at least some grade school and high school enrollment in each district. If not, students in those districts will not have any available school locations for their school tours, and the SOABM will throw an error in school location choice.
2) If you modify the number of households in an MAZ, you will need to run the population synthesizer to create a new or updated synthetic population. The population synthesizer is described [[Running the Population Synthesizer]].
