## 5.4  |	TRIP LISTS

OR-RAMP produces the following tour and trip microsimulation trip lists for both individual and joint travel.  The files output are listed below.  The modes are defined in Table 5.21 below.  
* Individual tours - Outputs/indivTourData_<iteration>.csv
* Individual trips - Outputs/indivTripData_<iteration>.csv
* Joint tours - Outputs/jointTourData_<iteration>.csv
* Joint trips - Outputs/jointTripData_<iteration>.csv

![](wiki_images/figure18.jpg)
FIGURE 18 - INDIVTOUR DATA EXAMPLE

TABLE 5.17 INDIVIDUAL TOURS FILE - INDIVTOURDATA_<ITERATION>.CSV

|    Field    |    Description    |
|-----------------------|------------------------------------------------------------------------------------------------------|
|    hh_id    |    Household ID    |
|    person_id    |    Person ID    |
|    person_num    |    Person number in HH    |
|    person_type    |    Person type    |
|    tour_id    |    Tour ID    |
|    tour_category    |    Tour category    |
|    tour_purpose    |    Tour purpose    |
|    orig_maz    |    Origin MAZ    |
|    dest_maz    |    Destination MAZ    |
|    start_period    |    Tour start period (30min   periods starting at 4:30)    |
|    end_period    |    Tour end period (30min   periods starting at 4:30)    |
|    tour_mode    |    Tour mode (see Table 5.21)    |
|    tour_distance    |    Tour distance    |
|    tour_time    |    Tour time    |
|    atWork_freq    |    At work stop frequency    |
|    num_ob_stops    |    Number of outbound stops    |
|    num_ib_stops    |    Number of inbound stops    |
|    escort_type_out    |    Escort type outbound (0 =   no escorting; 1 = ride-share, 2 = pure escort)    |
|    escort_type_in    |    Escort type inbound (0 =   no escorting; 1 = ride-share, 2 = pure escort)    |
|    driver_num_out    |    Escort driver number   outbound (person number of driver on outbound direction if escort tour)    |
|    driver_num_in    |    Escort driver number   inbound (person number of driver on inbound direction if escort tour)    |
|    out_btap    |    Outbound boarding tap    |
|    out_atap    |    Outbound alighting tap    |
|    in_btap    |    Inbound boarding tap    |
|    in_atap    |    Inbound alighting tap    |
|    out_set    |    Outbound transit set    |
|    in_set    |    Inbound transit set    |
|    Util_<1-14>    |    Utility for each tour mode   (see Table 5.21)    |
|    Prob_<1-14>    |    Probabilities for each tour   mode (see Table 5.21)    |

![](wiki_images/figure19.jpg)
FIGURE 19 - INDIVTRIP DATA EXAMPLE

TABLE 5.18 INDVIDUAL TRIPS FILE - INDIVTRIPDATA_<ITERATION>.CSV

|    Field    |    Description    |
|----------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
|    hh_id    |    Household ID    |
|    person_id    |    Person ID    |
|    person_num    |    Person number in HH    |
|    person_type    |    Person type    |
|    tour_id    |    Tour ID    |
|    Stop_id    |    Trip ID    |
|    Inbound    |    Inbound or outbound trip    |
|    Tour_purpose    |    Tour purpose    |
|    orig_purpose    |    Trip origin purpose    |
|    dest_purpose    |    Trip destination purpose    |
|    orig_maz    |    Origin MAZ    |
|    dest_maz    |    Destination MAZ    |
|    universityParking    |    University parking (1 for   true)    |
|    Parking_maz    |    Parking MAZ    |
|    stop_period    |    Trip period (30min   periods starting at 4:30)    |
|    trip_mode    |    Trip mode (see Table 5.21)    |
|    Trip_board_tap    |    Trip boarding tap    |
|    Trip_alight_tap    |    Trip alighting tap    |
|    Tour_mode    |    Tour mode (see Table 5.21)    |
|    Driver_pnum    |    The person_num of the   driver if the trip origin or destination is escort; else 0 if neither end of   the trip is part of the escort model.          |
|    Orig_escort_stoptype    |    Origin escort trip stop   type (0 = no escorting; 1 = dropped-off, 2 = picked-up)    |
|    orig_escortee_pnum    |    The person_num of the   child being picked-up or dropped off at the origin end of the trip    |
|    dest_escort_stoptype    |    Destination escort trip   stop type (0 = no escorting; 1 = dropped-off, 2 = picked-up)    |
|    dest_escortee_pnum    |    The person_num of the   child being picked-up or dropped off at the destination end of the trip    |
|    Set    |    Transit set ID    |

![](wiki_images/figure20.jpg)
FIGURE 20 - JOINTTOUR DATA EXAMPLE

TABLE 5.19 JOINT TOURS FILE - JOINTTOURDATA_<ITERATION>.CSV

|    Field    |    Description    |
|-------------------------|------------------------------------------------------------|
|    hh_id    |    Household ID    |
|    tour_id    |    Tour ID    |
|    tour_category    |    Tour category    |
|    tour_purpose    |    Tour purpose    |
|    tour_composition    |    Tour composition code    |
|    tour_participants    |    Household person numbers    |
|    orig_maz    |    Origin MAZ    |
|    dest_maz    |    Destination MAZ    |
|    start_period    |    Tour start period (30min   periods starting at 4:30)    |
|    end_period    |    Tour end period (30min   periods starting at 4:30)    |
|    tour_mode    |    Tour mode (see Table 5.21)    |
|    tour_distance    |    Tour distance    |
|    tour_time    |    Tour time    |
|    num_ob_stops    |    Number of outbound stops    |
|    num_ib_stops    |    Number of inbound stops    |
|    out_btap    |    Outbound boarding tap    |
|    out_atap    |    Outbound alighting tap    |
|    in_btap    |    Inbound boarding tap    |
|    in_atap    |    Inbound alighting tap    |
|    out_set    |    Outbound transit set    |
|    in_set    |    Inbound transit set    |
|    Util_<1-14>    |    Utility for each mode     |
|    Prob_<1-14>    |    Probabilities for each   mode    |

![](wiki_images/figure21.jpg)
FIGURE 21 - JOINTTRIP DATA EXAMPLE

TABLE 5.20 JOINT TRIPS FILE - JOINTTRIPDATA_<ITERATION>.CSV

|    Field    |    Description    |
|-------------------------|------------------------------------------------------|
|    hh_id    |    Household ID    |
|    tour_id    |    Tour ID    |
|    Stop_id    |    Trip ID    |
|    Inbound    |    Inbound or outbound trip    |
|    tour_purpose    |    Tour purpose    |
|    orig_purpose    |    Trip origin purpose    |
|    dest_purpose    |    Trip destination purpose    |
|    orig_maz    |    Origin MAZ    |
|    dest_maz    |    Destination MAZ    |
|    Parking_maz    |    Parking MAZ    |
|    universityParking    |    University parking (1 for   true)    |
|    stop_period    |    Trip period (30min   periods starting at 4:30)    |
|    trip_mode    |    Trip mode (see Table 5.21)    |
|    Num_participants    |    Number of participants    |
|    Trip_board_tap    |    Trip boarding tap    |
|    Trip_alight_tap    |    Trip alighting tap    |
|    Tour_mode    |    Tour mode (see Table 5.21)    |
|    Set    |    Transit set ID    |

TABLE 5.21 TOUR AND TRIP MODES CODES

| Code | Mode | Description |
|------|----------------|------------------------------------------------------------------------------------------------------|
| 1 | DRIVEALONEFREE | Drive alone free (non-toll) |
| 2 | DRIVEALONEPAY | Drive alone pay (toll   eligible) |
| 3 | SHARED2GP | Shared-2 general purpose lanes   (non-toll, non-HOV) |
| 4 | SHARED2HOV | Shared-2 HOV-eligible   (non-toll) |
| 5 | SHARED2PAY | Shared-2 pay (HOV and toll   eligible) |
| 6 | SHARED3GP | Shared 3+ general purpose   lanes (non-toll, non-HOV) |
| 7 | SHARED3HOV | Shared 3+ HOV-eligible   (non-toll) |
| 8 | SHARED3PAY | Shared 3+ pay (HOV and toll   eligible) |
| 9 | WALK | Walk |
| 10 | BIKE | Bike |
| 11 | WALK_SET | Walk-transit tour, or   walk-transit-walk trip |
| 12 | PNR_SET | Park and Ride transit tour, or   PNR-transit-walk if outbound trip, walk-transit-PNR if inbound trip |
| 13 | KNR_SET | Kiss and Ride transit tour, or   KNR-transit-walk if outbound trip, walk-transit-KNR if inbound trip |
| 14 | SCHBUS | School bus |

