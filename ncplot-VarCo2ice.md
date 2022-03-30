#### 1.1.1 The CO<sub>2</sub> ice mass mixing ratio (var=co2_ice)
This variable is a 4-D field, corresponding the mass mixing ratio of carbon dioxide ice (eqv to cloud).


view_mode | axis-x    | axis-y   | information                                                              | zrecast | variables
:-        | :-        | :-       | :-                                                                       |  :-     | :- 
1         | ls        | latitude | maximum in altitude and longitude, with other variables at these places  | |
2         | ls        | latitude | display the zonal mean                                                   | |
201       |           |          | special display for DARI report (compare to MOLA obs)                    | | 
202       |           |          | adapted for Anni paper                                                   | | 
3         | longitude | latitude | CO2 ice coverage                                                         | |
4         | latitude  | #clouds  | polar cloud distribution to compare with Fig.8 of Neumann+2003           | Above the areoid |
5         | latitude  | altitude | cloud evolution with satuco2/temperature/radius/CCNCO2/H2o_ice for each  | | satuco2, temp, riceco2
          |           |          | time, lat [-15:15]°N                                                     | | ccnNco2, h2o_ice 
6         | ls        | altitude | MMR structure in winter polar regions at a given latitude                | |
7         | longitude | latitude | Density column evolution in polar regions, polar projection              | |
8         | ls        | altitude | h2o_ice profile with co2_ice presence                                    | | h2o_ice 
9         | ls        | l-time   | local time co2_ice column density, zonal mean, [XX:YY]°N                 | |
901       | ls        | l-time   | local time co2_ice at 0.5 Pa, 0°N, zonal mean                            | |
10        | longitude | l-time   | co2_ice column density along longitude and local time at 0.5 Pa, 0°N     | |
11        | longitude | ls       | co2_ice column density along longitude solar longitude at 0.5 Pa, 0°N    | |
12        | longitude | altitude | co2_ice structure along longitude at 0°N, year mean                      | |
13        | ls        | altitude | stationary wave, at 0°N and -45°E                                        | |
14        | ls        | latitude | polar plot every 30° ls mean, column density, lat=60°-90°                | |