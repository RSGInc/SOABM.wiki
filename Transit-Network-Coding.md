### Introduction to Transit in SOABM

There are several inter-related components that are used to represent transit accessibility and level-of-service in SOABM.

 - Line Routes: The transit routes that are coded on the auto network to represent the transit route alignment, stop locations, frequency, and fare.
 - Lines: Transit lines, with no required attributes. The line name is currently set to the Google transit operator and route number. The available Transport Systems for transit lines are Bus, Commuter Rail, Express Bus, and Light Rail.
 - Stop Points: Used to represent the boarding and alighting points for each transit route. No required attributes.
 - Stop Areas (TAPs): Transit Access Points (TAPs). Centroids that are used to represent the location of transit stops in the SOABM software (see description below)
 - Non-motorized (walk) network: Used to find the walk path from each MAZ to each TAP
 - Auto network: Used for the calculation of travel times for non-fixed guideway transit routes, based on the congested auto speed.
 
Before attempting to edit transit networks, it is important to understand how transit skimming and assignment works in the SOABM. Unlike many trip-based models, the SOABM uses Transit Access Points (TAPs) as 'dummy' zone centroids for transit skims. TAPs are centroids that represent one or more transit stops. For the SOABM model, all stops were used as TAPs since there were less than 500 total stops in the transit network. However, TAPs do not necessarily have to be coded uniquely for each stop; one TAP can be connected to multiple stops.

The VISUM stop model (shown below) is used as follows: 1) stop points – transit stop locations, 2) stop areas – TAPs, and 3) stops – groups of stop areas for virtual transferring.  

Transit walk transferring is also allowed by the assignment and skimming procedures if desired.  

Since Stop Areas are converted to VISUM zones for TAP skimming and assignment, a stop area to nearest network node connector is built on-the-fly.  

![](wiki_images/figure12.jpg)
FIGURE 4 - VISUM STOP MODEL

Transit skims are built between TAPs instead of TAZs, and transit walk and drive times are automatically calculated by Python scripts between each MAZ and TAP within a certain distance. Three sets of transit skims are built:

 - Set 1: 'Local only': This TAP set only includes local bus
 - Set 2: 'Premium only': This TAP set only includes premium (express bus, Bus Rapid Transit, Light Rail Transit, Commuter Rail) modes.
 - Set 3: 'Local plus premium': This TAP set includes both local and premium modes. Any TAP pair without both local bus and premium (at least one transfer between the two modes) is zeroed out.
 
The three TAP skim sets are skimmed in order to maximize the variation in transit paths found between each TAP pair. The SOABM software reads the three sets of TAP skims and the distances and times between each MAZ and each TAP it is accessible to. The accessibility, tour, and trip mode choice components of the software use this data to calculate the transit mode choice logsum, and if transit is chosen at the trip level, the boarding and alighting TAP pair is selected from one of the three skim sets. See the figure below for a graphical depiction of 'virtual path building' in the model.

### Transit Virtual Path Building
![](wiki_images/figure2.jpg)

There are three steps to calculating transit utility in tour and trip mode choice models:

 - Step 1: TAP-Pair Ranking: The transit utility is calculated for each boarding TAP and alighting TAP within walk or drive access of the origin and destination MAZ. The access and egress utilities are calculated based on the walk and drive times between the MAZs and the TAPs, while the TAP-to-TAP utility from the first boarding TAP to the last alighting TAP are calculated from the skims. The access, egress, and TAP-to-TAP utilities are added together to calculate the total transit utility for each TAP-pair. The four best TAP-pairs are retained for each trip, regardless of which TAP skim they are in. The ranking procedure uses generic coefficients that do not vary by person or purpose.
 - Step 2: Transit Utility Calculation: The transit utility is recalculated based on person and/or model-specific coefficients. For example, tour coefficients are used to calculate a transit utility for each TAP-pair to be used in the logsum calculation for the tour mode choice models, while trip mode choice coefficients are used to calculate utilities for the trip mode choice models.
 - Step 3: Transit Logsum Calculation: A transit logsum is calculated across the best TAP pairs and used in mode choice models.

If transit is chosen in the trip mode choice model, a TAP pair is selected from the best TAP pairs according to the probability of selection of each TAP Pair. The first boarding\last alighting TAP and the skim set that the TAP pair was selected from is written out to the trip file, and the trip is added to the appropriate matrix for transit assignment.

### Adding a new transit route
To code a new route in the transit network, follow these steps:
  - Open your scenario version file
  - Select Lines from the Network Table of Contents and Insert object (i.e. the plus sign) in the Network Editor
  - Click on the map to create a Line, set the Name, and set the Transport System (probably Bus)
  - Click on the map to create a Line Route, select the new Line, and set the Name.  Currently all routes are coded as round-trip; if coding a new route using this convention, use default Direction.
  - Edit the course of the line route by clicking-and-dragging from the start node to intermediate nodes to the final node.  Make sure to check the Parameters for settings related to routing through closed links, turns, not active stops, etc.  Remember that Line Routes are coded through Stop Points, which are connected to Stop Areas, which are connected to Nodes.  The model TAPs are VISUM Stop Areas.  
  - After editing the line route, switch to select mode (i.e. the arrow) in the Network Editor and select the new line route.
    - Click on the Items and Time Profile tab and make sure there is a Time Profile (i.e. this tab is populated with run and dwell times between stops).  These should be calculated based on link travel times for the transit mode and can be updated as needed.
    - Click on the User-defined attributes: Line route and set the headway for each time period in seconds.

### Modifying an existing route

To modify an existing route, use the network editing tools described above to change the route alignment, add or remove stop points, update the run and dwell times, and/or change the headway.  After selecting the line route and entering the line route dialog, click Edit Course to revise the route.

### Deleting a route

To delete a transit route, use the select mode (i.e. the arrow) in the Network Editor, select the line in the line select dialog, and right click and choose Delete. 

### Transit Route Coding

Line routes code the sequence of links and stop points for each line.  The lines are currently coded as round trip line routes due to the Google transit import.  Line routes can be coded by direction if desired.

The user must code the Transport System for each route. The available Transport Systems for transit lines are Bus (Bus), Commuter Rail (ComRail), Express Bus (ExpBus), and Light Rail (LightRail).

Line routes must be coded with a headway attribute for each time period. The headway needs to be coded in seconds. If the line is not available in a time period, then set the headway to a very large number such as 99999. 

Transit line run and dwell times are set automatically using congested link travel times.  **In cases where the transit line is coded on a non-auto link (e.g. fixed-guideway transit)**, the run and dwell time must be set manually for the line route.  To check, or set, the transit route run and dwell times, do the following:

1. Set Lines as the active network objects
2. Switch the dialog to Line Routes and double click the line route of interest
3. Switch to the Items and time profiles tab as shown in the figure below.  
4. Make sure the Board, Alight, Stop time, and Run time values are as expected.  It is important to do this after the Set Run and Dwell Times procedure is run by the TAP skimming and assignment procedures since it updates these values.  

### Line Route Run and Dwell Times
![](wiki_images/figure28.jpg)
### Transit TAP Coding

### Stop Area (TAP) Coding

TAPs must be coded with the attributes listed in [TAP (STOPAREA) Attributes](Networks-and-Zone-Data#tap-stoparea-attributes). TAPs must be numbered sequentially from 1 to X, with X equal to the number of TAPs. The Stop area ID is used as the TAP ID in SOABM. There can be multiple stop points per stop area in VISUM.  Note that the SOABM has multiple cases where stop points for different lines are at the same point, and these duplicate stop points are captured in a single stop area (TAP).

TAPs must be coded by the user in addition to the transit route, according to the following guidelines:

1) Every stop in the transit network must be connected to one (and only one) TAP. 
2) Multiple stops can be connected to the same TAP, but the analyst should differentiate TAPs serving 'premium' transit services (express bus, bus rapid transit, light rail, etc.) from other services.
3) TAPs should be coded relatively close to actual stop locations, in order to accurately represent walk access from the MAZ to the transit stop.
4) Line Routes should be reviewed to ensure that they correctly cross (access) the Stops (TAPs) along their route.  Riders can only access the transit line at the TAP, so if the line misses the TAP, that area won't have access to the line, even if it goes through there area.
5) When adding new Stops (TAPs), special care is needed to ensure that the sequential numbering of the Stop Areas is retained (no gaps in the numbering; 454 Stop Areas, means that the next Stop Area is numbered 455, not 456, 500, or some other number).

The Grants Pass and Medford transit networks are shown below.  

![](wiki_images/figure13.jpg)
GRANTS PASS TRANSIT NETWORK

![](wiki_images/figure14.jpg)
MEDFORD TRANSIT NETWORK
