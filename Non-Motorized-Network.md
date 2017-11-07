## 12.1  |	NON-MOTORIZED NETWORK

The non-motorized network is managed in the VISUM network as well.  The Bike and Walk transport systems are used for generating bike and walk network impedances.  The TransitWalk transport system is used for walk access to transit.  

In order to code a link for walk, set the TSysSet to include Walk.  The walk distance and time between MAZs is calculated using link length at the user-defined walk speed.  

In order to code a link for bike, set the TSysSet to include Bike.  The bike distance and time between MAZs is calculated using link length at the user-defined bike speed.

Walk access/egress to transit is modeled with the TransitWalk transport system, which is available to the Transit mode when generating skims and assigning trips.  Since skimming and assignment is done from TAP to TAP, the actual walk access/egress transit connectors are quite short.  Short little connectors are created from each TAP zone centroid, which started as a StopArea centroid, to each StopArea’s network access node.  These connectors are automatically created by the skimming and assignment procedures and the travel time is calculated using the user defined walk speed.  
