## 3.9  |  STEP 6 – RUN OR-RAMP ABM 

OR-RAMP, the Oregon DOT version of CT-RAMP, is run in this model step.  The procedure starts by instantiating three Java processes:
1) Household data server to store all households and their persons, tours, and trips
2) Matrix data server to store all the TAZ and TAP matrices required for the model
3) The main model process that starts the model run, reads in the households, runs each household through the synthetic travel diary creation process, and then writes out tour and trip files for each household.

For SOABM, all three processes are run on the same machine.  OR-RAMP can be setup to run on multiple machines if required (i.e. faster runtimes and/or more RAM is required).

The OR-RAMP model flow chart is shown in Figure 6. The model starts with long-term and mobility choice models such as auto ownership and usual work and school location choice.  Next, the model simulates a typical day of travel for each individual in the region.  It starts with day pattern – whether a person stays at home on the simulation day, makes mandatory travel (work and/or school), and/or non-mandatory travel.  For each type of travel, it then generates tours and 

![](wiki_images/figure6.jpg)
FIGURE 6 - OR-RAMP MODEL FLOW

assigns all the required attributes – purpose, destination, time-of-day, and mode.  After generating tours, each tour is processed to assign the number of stops along the tour, their purpose, location, and time-of-day.  These stops are then processed as trips to assign mode and parking location.  Finally, trips are aggregated into demand matrices for assignment at the TAZ and TAP level in VISUM. Each model component is described briefly below.  

1. Population Synthesis  
A synthetic population is created that samples households and persons from Census Public Use Microdata Sample (PUMS) or American Community Survey (ACS) data.  
2. Long-Term Models
1. 1. Usual Workplace/School Location Choice:  This model component chooses the usual workplace for each worker in the synthetic population, and the school location for each student.  
3. Medium-Term Mobility Models
3.1 Free Parking Eligibility:  This model component determines the free parking eligibility status of each worker who works in a parking-constrained area (a zone with daily parking costs).  The choices are fully reimbursed, partially reimbursed, or not reimbursed.  Workers who are partially reimbursed draw the percent of daily parking reimbursement from a distribution.
3.2 Car Ownership: This model component chooses the number of autos owned by each household.
4. Daily Models
4.1. Coordinated Daily Activity Pattern Model:  This model chooses the main activity\travel pattern for each household member. The alternatives are Mandatory (at least one work\school tour), Non-mandatory (no mandatory tours but at least one non-mandatory tour) or Stay-at-Home.  The model also predicts the presence or absence of fully-joint tours.
4.2. Mandatory Tour Models
4.2.1. Mandatory Tour Frequency Model:  This model selects the number (1 or 2) and purpose of mandatory tours for each worker and student assigned a mandatory activity pattern from model 4.1.  
4.2.2.	 Mandatory Tour Time-of-Day Choice Model:  This model schedules work and school tours into half-hourly time periods.
4.2.3.	Mandatory Tour Escort Model: This model determines whether school children are escorted to/from school, and if so, which adult household member escorts the child.  It generates escort tours for non-working adult chauffeurs and inserts a stop on tours for working adult chauffeurs.
4.2.4.	Mandatory Tour Mode Choice Model:  This model selects the tour mode for each work, university and school tour. 
4.2.5.	
4.3.	Joint Tours 
4.3.1.	Joint Tour Frequency Model:  This model determines the exact number (1 or 2) of joint tours, the purpose of each joint tour, and the composition (adults, children, mixed) of each joint tour.
4.3.2.	Joint Tour Person Participation Model:  This model determines whether each household member participates in each joint tour.
4.3.3.	Joint Tour Destination Choice Model: This model selects the primary destination zone for each joint tour.
4.3.4.	Joint Tour Time-of-Day Choice Model:  This model selects the outbound and return time period for each joint tour.
4.3.5.	Joint Tour Mode Choice Model:  This model selects the tour mode for each joint tour. 
4.4.	Individual Non-Mandatory Tours 
4.4.1.	Individual Non-mandatory Tour Frequency:  This model predicts the number (0-3+) and purpose of non-mandatory tours for each individual with either a mandatory or non-mandatory daily activity pattern.
4.4.2.	Individual Non-Mandatory Tour Destination Choice Model: This model selects the primary destination zone for each individual non-mandatory tour.
4.4.3.	Individual Non-Mandatory Tour Time-of-Day Choice Model:  This model selects the outbound and return time period for each individual non-mandatory tour.
4.4.4.	Individual Non-Mandatory Tour Mode Choice Model:  This model selects the tour mode for each individual non-mandatory tour.
4.5.	At-Work Sub-Tour Models
4.5.1.	At-Work Sub-Tour Frequency Model:  This model selects the number (0-2) and purpose of at-work sub-tours (tours that begin and end at the workplace) for each work tour generated in model 4.2.1.
4.5.2.	At-Work Sub-Tour Time-of-Day Choice Model:  This model selects the outbound and return time period for each at-work sub-tour.
4.5.3.	At-Work Sub-Tour Mode Choice Model:  This model selects the tour mode for each at-work sub-tour. 
4.5.4.	 At-Work Sub-Tour Destination Choice Model: This model selects the primary destination zone for each at-work sub-tour.  The primary destination is the ‘main’ destination of the tour.
5.	Tour level: 
5.1.	Stop Frequency Model:  Predicts number of outbound (0-4) and inbound (0-4) stops on each tour
5.2.	Stop Purpose Model: Predicts purpose of each intermediate stop on tour.  Intermediate stops are stops that are made on the tour between the tour origin (home or work) and the tour primary destination.
5.3.	Stop Location Choice Model:  Predicts zone for each secondary stop on tour
5.4.	Stop Departure Time Choice Model:  Predicts half-hour departure time period for each intermediate stop
6.	Trip level:
6.1.	Trip Mode Choice Model:  Predicts mode of each trip on each tour
6.2.	Trip assignment:  Assignment of trips to network (VISUM)
7.	Emissions Calculator (not implemented):
7.1.	VMT Allocation Model:  Predicts vehicle-miles of travel on each household vehicle 
 
As shown in Figure 7, the CT-RAMP software for the microsimulation components of the model relies on the Common Modeling Framework (CMF), a collection of Java libraries specifically designed for the implementation of disaggregate travel demand models.  The OR-RAMP ABM utilizes the CT-RAMP Java package, which contains model logic, choice model structure, and model flow, while utility equations and model inputs and outputs specific to OR-RAMP are contained in Utility Expression Calculator (UEC) files.  These Excel-based files open up the models so the model parameters (in particular, all coefficients of choice utilities for each variable), input filenames with all population, employment, land-use, and level-of-service data, etc. can be easily accessed which helps prevent errors and makes the model equations more accessible.  The CT-RAMP package is in the ABM setup.

