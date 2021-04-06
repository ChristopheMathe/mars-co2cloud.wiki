#### 1.1.1 The CO<sub>2</sub> ice mass mixing ratio (var=co2_ice)
This variable is a 4-D field, corresponding the mass mixing ratio of carbon dioxide ice (eqv to cloud).


view_mode | axis-x    | axis-y   | information                                                              | zrecast | variables
:-        | :-        | :-       | :-                                                                       |  :-     | :- 
1         | ls        | latitude | maximum in altitude and longitude, with others variables at these places | |
2         | ls        | latitude | display the zonal mean                                                   | |
201       |           |          | special display for DARI report (compare to MOLA obs)                    | | 
4         | latitude  | #clouds  | polar cloud distribution to compare with Fig.8 of Neumann+2003           | |
5         | latitude  | altitude | cloud evolution with satuco2/temperature/radius                          | | satuco2, temp, riceco2
6         | ls        | altitude | mmr structure in winter polar regions at 60°N/S                          | |
7         | longitude | latitude | Density column evolution in polar region, polar projection               | |
8         | ls        | atitude  | TODO: h2o_ice profile with co2_ice presence                              | | h2o_ice 