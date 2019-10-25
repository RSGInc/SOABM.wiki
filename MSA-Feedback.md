
### Background

ABMs generally follow a sequential travel forecasting process wherein, person travel demand is generated first and then this demand is assigned to the network with a fixed capacity. The sequential processing ignores the interaction between these two steps and cannot predict changes in travel demand owing to network conditions. A generally accepted solution to solve this problem is to introduce feedback between demand generation and network assignment. After network assignment, new travel time matrices are generated, the person travel models are re-run and new destination, modes, etc. are chosen and the trips are re-loaded onto the network. This process is repeated until an acceptable level of convergence is achieved.

The feedback process has to deal with complicated relationships between speed and volume and jointly handle the demand-generation/assignment problem. The Method of Successive Averages (MSA) is a popular method used for implementing feedback for complex models and achieve convergence. The MSA method computes a new solution at every iteration as a function of the number of iterations being carried out. The function is of the form as shown below:
```
New Solution = Previous Solution * (1 - 1/N) + Current Solution * (1/N)
```
where, N is the iteration count.

For travel demand models, the MSA feedback is implemented either on link volumes, link times or travel time matrices. The actual choice depends on the options available for a given travel modeling software. Visum's user manual recommends using the warm start assignment method as a substitute for feedback. However, this method is not guaranteed to converge to a stable set of travel times in feedback under conditions where the demand changed significantly from one iteration to the next. The Visum's modeling framework does not provide a straightforward method to implement MSA on link volumes. The next best choice is to implement MSA for link travel times. For the Visum-based SOABM, MSA feedback was implemented on link times. The details of the implementation are provided in next section.


### MSA Implementation in SOABM