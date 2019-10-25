
### Background

ABMs generally follow a sequential travel forecasting process wherein, person travel demand is generated first and then this demand is assigned to a network with fixed capacity. The sequential processing ignores the interaction between these two steps and cannot predict changes in travel demand owing to network level of service. A generally accepted solution to this problem is to introduce feedback between demand generation and network assignment. After network assignment, new travel time matrices are generated, the person travel models are re-run and new destination, modes, etc. are chosen and the trips are re-loaded onto the network. This process is repeated until an acceptable level of convergence is achieved.

The feedback process must deal with complicated relationships between speed and volume, and jointly handle the demand-generation/assignment problem. The Method of Successive Averages (MSA) is a popular method used for implementing feedback for complex models and achieve convergence. The MSA method computes a new solution at every iteration as a function of the number of iterations being carried out. The function is of the form as shown below:
```
New Solution = Previous Solution * (1 - 1/N) + Current Solution * (1/N)
```
where, N is the iteration count.

For travel demand models, the MSA feedback is implemented either on link volumes, link times or travel time matrices. The choice depends on the options available for a given travel modeling software. Visum's user manual recommends using the warm start assignment method as a substitute for feedback. However, this method is not guaranteed to converge to a stable set of travel times in feedback under conditions where the demand changes significantly from one iteration to the next. The Visum's modeling framework does not provide a straightforward method to implement MSA on link volumes. The next best choice is to implement MSA for link travel times. For the Visum-based SOABM, MSA feedback was implemented on link times. The details of the implementation are provided in next section.


### MSA Implementation in SOABM Feedback

The MSA averaging was implemented on link times for SOABM feedback. The main challenge was to work around the limitations of Visum modeling framework. The link volumes and link times are read-only variables in Visum. The link volumes are computed by the assignment module and the link times are computed using a volume-delay function. Therefore, direct averaging of link volumes or times is not possible in Visum. But MSA averaged travel time skims can be computed from a user-defined MSA link time variable. Based on this idea, the assignment-skimming process was updated to calculate MSA link times and compute shortest path skims. The implementation steps are as follows:

1.  Initial preparation
    - Create link-level user-defined-attributes (UDA) to store previous iteration link times for each demand segment (DSeg)
      e.g., tCur_SOV, tCur_HOV2, etc.
    - Initialize the travel time UDAs to zero for the first iteration
2. For each iteration
   - Perform assignment
   - Run the existing skimming process for each DSeg. Visum assigns a sequential matrix number to each skim. These same skim numbers are used in CT-RAMP UECs. Therefore, the existing skimming process is run to generate skims with the same matrix numbers.
   - For each DSeg:
     - Compute MSA link times as:<br/>
       `t_MSA = t_previous * (1-1/iteration) + t_current * (1/iteration)`
     - Compute MSA generalized cost using `t_MSA`
     - Compute shortest path skims using MSA generalized cost. Compute `t_MSA` skim in addition to all other skims
     - Since all other skims already exist, they get overwritten by the skimming process
     - Overwrite the `tCur` skim with the newly computed `t_MSA` skim to be used by person travel demand process in next iteration



