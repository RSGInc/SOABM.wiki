## 5.6  |	ASSIGNMENTS

The TAZ and TAP level assignment results are stored in VISUM version files.  The version files store the assignment paths so select-link, select-line, and other on-the-fly analyses can be performed.  The assigned version files are:
* TAZ - taz_skim_<tod>_speed.ver (see Figure 23)
* TAP - tap_skim_<tod>_speed_set<setid>.ver (see Figure 24)
Table 5.23 lists commonly used VISUM assignment attributes.

![](wiki_images/figure23.jpg)
FIGURE 23 - TAZ ASSIGNMENT RESULTS

![](wiki_images/figure24.jpg)

FIGURE 24 - TAP ASSIGNMENT RESULTS

TABLE 5.23 COMMON ASSIGNMENT OUTPUTS - TAZ_SKIM_<TOD>_SPEED.VER, TAP_SKIM_<TOD>_SPEED_SET<SETID>.VER

| Field | Description |
|-------------------------------------|-----------------------------------------------|
| Link\VolVehPrT | Total assigned link volume |
| Link\VCur-PrTSys(Tsys) | Link speed by mode |
| Link\VolVeh_TSys(TSys) | Link volume by mode |
| Link\TCur_PrTSys(TSys) | Link travel time by mode |
| Zone\OTraffic(DSeg) | Zone trips origins by demand   segment |
| Zone\DTraffic(DSeg) | Zone trips destinations by   demand segment |
| LineRoute\PTripsUnlinked | Line route unlinked trips |
| LineRoute\PTripsUnlinked_Dseg(Dseg) | Line route unlinked trips by   demand segment |
| StopPoint\PassBoard | Stop point total boardings |
| StopPoint\PassAlight | Stop point total alighting |
| StopPoint\PassOrigin | Stop point boardings at origin |
| StopPoint\PassDestination | Stop point alighting at   destination |
| StopPoint\PassTransTotal | Stop point total transfers |
| StopPoint\PassThroughStop | Stop point through with stop |
| StopPoint\PassThroughNoStop | Stop point through without   stop |
| StopPoint\PassBoard_TSys(TSys) | Stop point total boardings by   sub-mode |

