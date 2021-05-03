The CO<sub>2</sub> saturation (var=satuco2)
======

This variable is a 4-D field, corresponding to the saturation of carbon dioxide in the Martian atmosphere.

view_mode | axis-x    | axis-y    | information                                                                 | requirement
:-        | :-        | :-        | :-                                                                          | :-
1         | ls        | altitude  | zonal mean of saturation, for 3 latitudes, with co2 ice mmr                 | co2_ice 
2         | lt        | altitude  | [TODO] saturation in localtime                                              |
3         | longitude | altitude  | saturation with co2ice mmr in polar regions, [0:30]°ls SP, [270-300]°ls NP  |
4         | ls        | thickness | Thickness atmosphere layer in polar regions [Fig 9, Hu2019]                 |
5         | longitude | altitude  | Saturation at 0°N along longitude                                           |
6         | ls        | l-time    | Saturation at 0°N, 0.5 Pa                                                   |

