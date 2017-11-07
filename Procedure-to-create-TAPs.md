## 10.1  |	PROCEDURE TO CREATE TAPS

The procedure selects stops to become TAPs through a series of sampling and buffering routines by mode. This procedure has been previously used to automate the TAP creation for MTC and Oregon Statewide network. For the SOABM model, all stops were used as TAPs since there were less than 500, which avoids runtime and data management issues.  The procedure can be described in the following steps:  

1. Calculate or retrieve the following stop attributes:

* a. Number
* b. Number of lines served
* c. X coordinate
* d. Y coordinate
* e. Modes served
* f. Is beginning or end of a line
* g. Number of stops within a user specified buffer distance (currently ½ mile)
* h. Best mode served (Express service if available; if not then bus)

2. Label each stop that is the beginning or ending of a line as a TAP.  
3. Labels each stop that serves a premium (fixed-guideway transit such as bus rapid transit or light-rail) mode as a TAP.
4. By bus line, iterate through stops and calculate a dynamic buffer that is a function of the number of lines served and stops within the base buffer.  

![](wiki_images/eq.JPG)

Table 10.1 shows the buffer thresholds used when processing the Oregon statewide network. These thresholds should be customized by the analyst to better represent TAP coverage in the region. 
This buffer is used to identify candidate stops to become TAPs.  Essentially it is used to sample stops along routes and is sensitive to stop density to ensure more TAPs are created in more stop dense areas.
