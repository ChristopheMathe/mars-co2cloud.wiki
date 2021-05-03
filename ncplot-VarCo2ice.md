#### 1.1.1 The CO<sub>2</sub> ice mass mixing ratio (var=co2_ice)
This variable is a 4-D field, corresponding the mass mixing ratio of carbon dioxide ice (eqv to cloud).


view_mode | axis-x    | axis-y   | information                                                              | zrecast | variables
:-        | :-        | :-       | :-                                                                       |  :-     | :- 
1         | ls        | latitude | maximum in altitude and longitude, with other variables at these places  | |
2         | ls        | latitude | display the zonal mean                                                   | |
201       |           |          | special display for DARI report (compare to MOLA obs)                    | | 
3         | longitude | latitude | percentage of the years when co2 ice is in the atmosphere                | |
4         | latitude  | #clouds  | polar cloud distribution to compare with Fig.8 of Neumann+2003           | |
5         | latitude  | altitude | cloud evolution with satuco2/temperature/radius                          | | satuco2, temp, riceco2
6         | ls        | altitude | MMR structure in winter polar regions at 60°N/S                          | |
7         | longitude | latitude | Density column evolution in polar regions, polar projection              | |
8         | ls        | altitude | h2o_ice profile with co2_ice presence                                    | | h2o_ice 
9         | ls        | l-time   | local time co2_ice column density, at 0°N, zonal mean                    | |
901       | ls        | l-time   | same as 9 but at 0.5 Pa instead of column density                        | |
10        | longitude | l-time   | co2_ice column density along the longitude and local time at 0.5 Pa, 0°N | |
11        | longitude | ls       | co2_ice column density along longitude solar longitude at 0.5 Pa, 0°N    | |
