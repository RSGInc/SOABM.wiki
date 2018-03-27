## |	NETWORKS IMAGES

The highway network is shown in Figure 1, with a detailed view of Medford in Figure 2 and Grants Pass in Figure 3.  

![](wiki_images/figure9.jpg)
FIGURE 1 - VISUM HIGHWAY NETWORK

![](wiki_images/figure10.jpg)
FIGURE 2 - MEDFORD HIGHWAY NETWORK

![](wiki_images/figure11.jpg)
FIGURE 3 - GRANTS PASS HIGHWAY NETWORK

The version file also contains the transit networks.  Each transit line route has a headway by time-of-day and each line route is currently coded roundtrip.  Line routes could be coded by direction if desired.  

The VISUM stop model (shown in Figure 4) is used as follows: 1) stop points – transit stop locations, 2) stop areas – TAPs, and 3) stops – groups of stop areas for virtual transferring.  

Transit walk transferring is also allowed by the assignment and skimming procedures if desired.  

Since Stop Areas are converted to VISUM zones for TAP skimming and assignment, a stop area to nearest network node connector is built on-the-fly.  


![](wiki_images/figure12.jpg)
FIGURE 4 - VISUM STOP MODEL

The Grants Pass transit network is shown in Figure 5, whereas the Medford transit network is shown in Figure 6.  

![](wiki_images/figure13.jpg)
FIGURE 5 - GRANTS PASS TRANSIT NETWORK

![](wiki_images/figure14.jpg)
FIGURE 6 - MEDFORD TRANSIT NETWORK
