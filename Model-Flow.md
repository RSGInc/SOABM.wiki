## 3.1  |	MODEL FLOW

The SOABM is run via the RunModel.bat DOS batch file.  The model system has been developed as a ‘turnkey’ system; the user has only to code the model inputs and run the model through the batch file. It will run all model components, iterate the system, and write all outputs. The batch file performs the following sequential steps:

0. Set properties
1. Build networks for skimming in VISUM + Python
   1. TAZ
   1. MAZ
   1. TAP
2.	Create skims using TomTom speeds in VISUM + Python
a.	TAZ
b.	MAZ
c.	TAP
3.	Run the CVM in R
4.	Run the external model in R
5.	Start a feedback loop up to max iterations
a.	Run OR-RAMP ABM in Java
b.	Build TAZ and TAP trip demand matrices for assignment in Python
c.	Create skims and assignments using congested speeds in VISUM + Python
i.	TAZ
ii.	TAP
d.	Check for completion and repeat feedback loop if needed
The subsequent sections describe these steps in detail.
