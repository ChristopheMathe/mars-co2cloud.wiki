This routine contains all definitions to displays results. Definition name is build in two ways:
 * displays_ + 'specific variable' + 'what we want to plot'
 * displays_ + 'vars' + 'ydimension of the figure' + 'xdimension of the figure' 
 
# X. Miscellaneous 
```
def colormap_idl_rainbow_plus_white():
--------------------------------------
Purpose: create the colorbar used in Gonzalez-Galindo et al. (2011)

View mode: [riceco2: 3, 301], [temp: 1, 2, 3, 4]

return: test_cm = the colormap
```

# 1. CO2 ice at the surface
```
def display_co2ice_at_viking_lander_site(data_at_vk1, data_at_vk2, data_time):
------------------------------------------------------------------------------
View mode: [co2ice: 4]

Input: data_at_vk1 = CO2 ice at Viking Lander site 1
       data_at_vk2 = CO2 ice at Viking Lander site 2
       data_time   = time axis
```

```
def display_co2ice_cumulative_mass_polar_region(info_netcdf, data_co2_ice_north, data_co2_ice_south,
                                                data_precip_co2_ice_north, data_precip_co2_ice_south,
                                                data_direct_condco2_north, data_direct_condco2_south):
------------------------------------------------------------------------------------------------------
View mode: [co2ice: 2]

Input: info_netcdf = the info_netcdf object
       data_co2_ice_north = total amount of CO2 ice at the surface in the northern polar region
       data_co2_ice_south = total amount of CO2 ice at the surface in the southern polar region
       data_precip_co2_ice_north = amount of CO2 ice precipitation to the surface in the NPR
       data_precip_co2_ice_south = amount of CO2 ice precipitation to the surface in the SPR
       data_direct_condco2_north = amount of direct condensation of CO2 in the NPR
       data_direct_condco2_south = amount of direct condensation of CO2 in the SPR
```

# 2. CO2 ice in the atmosphere
```
def display_co2_ice_mola(info_netcdf):
--------------------------------------
View mode: [co2_ice: 201]

Input: info_netcdf = the info_netcdf object
```

```
def display_co2_ice_distribution_altitude_latitude_polar(info_netcdf, distribution_north,
                                                         distribution_south, north_latitude,
                                                         south_latitude, save_name):
--------------------------------------------------------------------------------------------
View mode: [co2_ice: 4]

Input: info_netcdf = the info_netcdf object
       distribution_north =
       distrbition_south =
```

```
def :
-----
View mode:

Input:

```

```
def :
-----
View mode:

Input:

```

```
def :
-----
View mode:

Input:

```

```
def :
-----
View mode:

Input:
```

```
def :
-----
View mode:

Input:
``````

````
def :
-----
View mode:

Input:
```