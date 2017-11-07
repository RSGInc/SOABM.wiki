# 10.0	METHODOLOGY FOR DEVELOPING TAPS

TAPs represents transit access points in the region – a TAP can be a single transit stop or an abstract location representing a collection of stops. TAPs serve as the origins and destinations of transit trips for network assignment purposes.
• TAPs should nest within MAZs and they should be coded with the ID of the TAZ it nests in (the coding is achieved programmatically).
• Stops served by express service should be coded as an individual TAP.
• When multiple stops are collapsed into a TAP, the location of the TAP should be closest to the stop that experiences maximum foot falls. This is done to accurately capture the relative competition of the stops within a TAP.
• Transfer points should be represented by a TAP as more often than not these also serve as major access points.
• Again, TAP to MAZ and TAP to stop connectors are generated on the fly.
