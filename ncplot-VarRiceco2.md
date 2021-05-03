The CO<sub>2</sub> ice particle radius (var=riceco2)
===========
This variable is a 4-D field, corresponding to the radius of carbon dioxide particles.

view_mode | axis-x    | axis-y    | information                                                           | requirement
:-        | :-        | :-        | :-                                                                    | :-
1         | ls        | µm        | mean radius at a latitude where co2_ice exists                        | co2_ice 
2         | ls        | lat       | [TODO] max radius day-night                                           |
3         | ls        | lat       | altitude of top clouds                                                |
4         | longitude | latitude  | radius/co2ice/temp/satu in polar projection (not working)             | co2_ice, temp, satuco2
5         | ls        | latitude  | zonal mean of mean radius where co2_ice exists in the 15°N-15°S       |
6         | ls        | altitude  | mean radius profile along year, with global mean radius (x=alt, y=µm) |
7         |           |           | radius structure                                                      |
8         | µm        | altitude  | radius local time evolution at a latitude                             |
9         | l-time    |µm         | max radius local time evolution at 0°N                                |