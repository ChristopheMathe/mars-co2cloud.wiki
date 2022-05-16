In this module, definition name is build as follow: the variable name (if it is specific to it, if not we use vars) and what we do.
 
# 1. CO2 ice at the surface
```
def co2ice_at_viking_lander_site(info_netcdf):
----------------------------------------------
Purpose: Select the CO2 ice at the surface at Viking landers location  
         # Viking 1: (22.27°N, 312.05°E so -48°E) near Chryse Planitia  
         # https://nssdc.gsfc.nasa.gov/planetary/viking.html  
         # Viking 2:  (47.67°N, 134.28°E) near Utopia Planitia  

Inputs: info_netcdf = the object info_netcdf  

Return: data_at_viking1 = CO2 ice at the surface at Vikin lander 1 site  
        data_at_viking2 = CO2 ice at the surface at Vikin lander 2 site  
        data_time       = the time axis  
```

# 2. CO2 ice in the atmosphere
```
def co2ice_polar_cloud_distribution(info_netcdf, normalization):
----------------------------------------------------------------
Purpose: polar CO2 cloud distribution to compare with Fig.8 of Neumann et al. (2003)   

Inputs: info_netcdf = the object info_netcdf  
        normalization = normalize results to 2000 counts like Fig.8 of Neumann  

Return: distribution_north = CO<sub>2</sub> ice cloud distribution in the northern polar region  
        distribution_south = CO<sub>2</sub> ice cloud distribution in the southern polar region  
        latitude_north     = northern latitudes selected  
        latitude_south     = southern latitudes selected  
```

```
def co2ice_cloud_evolution(info_netcdf):
----------------------------------------
Purpose: cloud evolution with CO2 saturation, temperature, CO2 ice radius particles, CCN used,
         and water ice for each time, mean over latitudes 15°S and 15°N

Inputs: info_netcdf = the object info_netcdf

Return: data_satuco2 = CO2 saturation data
        data_temp    = temperature data
        data_riceco2 = CO2 ice radius particles data
        data_ccnco2  = CCN used data
        data_h2o_ice = water ice data
        latitudes    = latitudes selected
```

```
def co2ice_cloud_localtime_along_ls(info_netcdf):
-------------------------------------------------
Purpose: compute the zonal mean and latitudinal mean (if boundaries given) of CO2 ice
         [mass mixing ratio/column density] for each local time along the year.

view_mode: [co2_ice: 9, 901]

Inputs: info_netcdf = the object info_netcdf

Return: altitude_min = minimum altitude given
        latitude_min = latitude bottom boundary
        latitude_max = latitude top boundary
```

```
def co2ice_cumulative_masses_polar_cap(info_netcdf):
----------------------------------------------------
Purpose: CO2 ice cumulative masses at the surface in polar cap region, in order to compare with
         fig.10 of Hu et al. (2012). It works for a Mars PCM simulation configuration: iphy=10
         and ecritphy=80. Change the parameter `ptimestep` in `constant_parameter.py` if your
         simulation was performed with a different configuration.

View mode: [co2ice: 2]

Inputs: info_netcdf = the object info_netcdf

Return: accumulation_co2ice_north = total amount of CO2 ice at the surface in the northern polar region
        accumulation_co2ice_south = total amount of CO2 ice at the surface in the southern polar region
        accumulation_precip_co2_ice_north = precipitation deposit of CO2 ice at the surface in the northern polar region
        accumulation_precip_co2_ice_south = precipitation deposit of CO2 ice at the surface in the southern polar region
        accumulation_direct_condco2_north = direct condensation of CO2 ice at the surface in the northern polar region
        accumulation_direct_condco2_south = direct condensation of CO2 ice at the surface in the southern polar region
```


```
def co2ice_time_mean(info_netcdf, duration, column=None):
---------------------------------------------------------
Purpose: Polar plot every 30° ls mean, column density, lat=60°-90°

View mode: [co2_ice: 14] [co2ice: 3]

Inputs: info_netcdf = the object info_netcdf
        duration    = the time binning
        column      = if you want to compute the CO2 ice column density

Return: time = axis time binning
```


```
def co2ice_density_column_evolution(info_netcdf):
-------------------------------------------------
Purpose: Column density evolution in polar region, polar projection

View mode: [co2_ice: 7]

Inputs: info_netcdf = the object info_netcdf

Return: time_range = the time axis selected
        latitudes  = latitudes selected
```

```
def co2ice_coverage(info_netcdf):
---------------------------------
Purpose: Compute the percentage of year covered by CO2 ice in the atmosphere.

View mode: [co2_ice: 3]

Inputs: info_netcdf = the object info_netcdf

Return: data_co2ice_coverage      = CO2 ice coverage data
        data_co2ice_coverage_meso = CO2 ice coverage above 10 Pa data
```

# 3. Emissivity (integrated)
```
def emis_polar_winter_gg2020_fig13(info_netcdf):
------------------------------------------------
Purpose: Polar plot time mean during winter, to compare with fig. 13 of Gary-Bicas et al. (2020)

View mode: [emis: 3]

Inputs: info_netcdf = the object info_netcdf

Return: data_mean_np = emissivity data in the northern polar region
        data_mean_sp = emissivity data in the southern polar region
```

# 4. Radiative fluxes
```
def flux_lw_apparent_temperature_zonal_mean(info_netcdf):
---------------------------------------------------------
Purpose: Compute the apparent temperature using the equation Flux = sigma T^4

View mode: [fluxtop_lw: 3]

Inputs: info_netcdf = the object info_netcdf

Return: temperature_apparent
```

# 5. Water ice in the atmosphere
```
def h2o_ice_alt_ls_with_co2_ice(info_netcdf, directory, files):
---------------------------------------------------------------
Purpose: Water ice profiles with CO2 ice profiles

View mode: [h2o_ice: 8]

Inputs: info_netcdf = the object info_netcdf  
        directory   = path where filename was found 
        files       = list of netCDF files available in `directory`

Return: zonal_mean         = zonal mean of water ice data
        zonal_mean_co2_ice = zonal mean of CO2 ice data
        latitude_out       = latitude selected
```

# 6. Surface pressure 
```
def ps_at_viking(info_netcdf):
------------------------------
Purpose: zonal mean at viking land site
    # https://nssdc.gsfc.nasa.gov/planetary/viking.html
    # Viking 1: (22.27°N, 312.05°E so -48°E) near Chryse Planitia
    # Viking 2:  (47.67°N, 134.28°E) near Utopia Planitia

View mode: [ps: 2]

Inputs: info_netcdf = the object info_netcdf  

Return: data_pressure_at_viking1 = zonal mean of surface pressure at Viking lander 1 site
        latitude1                = latitude of the cell at Viking lander 1 site
        longitude1               = longitude of the cell at Viking lander 1 site
        data_pressure_at_viking2 = zonal mean of surface pressure at Viking lander 2 site
        latitude2                = latitude of the cell at Viking lander 2 site
        longitude2               = longitude of the cell at Viking lander 2 site
        data_ls                  = the time axis
```

# 7. CO2 ice radius particles
```
def riceco2_local_time_evolution(info_netcdf, latitude):
--------------------------------------------------------
Purpose: radius local time evolution at a latitude

View mode: [riceco2: 8]

Inputs: info_netcdf = the object info_netcdf  
        latitude    = the latitude choose by the user 

Return: data_mean * 1e6 = the radius mean and convert to µm
        data_std        = the standard deviation of the mean
        latitude        = the closest latitude on the Mars PCM grid
```


```
def riceco2_mean_local_time_evolution(info_netcdf):
---------------------------------------------------
Purpose: mean radius local time evolution at latitude, compute the zonal mean

View mode: [riceco2: 9]

Inputs: info_netcdf = the object info_netcdf  

Return: data_min_radius  = minimum radius found
        data_max_radius  = maximum radius found
        data_mean_radius = mean radius
        data_mean_alt    = roughly mean altitude where radius were found
        data_std_radius  = standard deviation of the mean radius
        data_min_alt     = minimum altitude where radius were found
        data_max_alt     = maximum altitude where radius were found
        latitudes        = latitudes selected
```


```
def riceco2_top_cloud_altitude(info_netcdf):
--------------------------------------------
Purpose: altitude of top clouds using equation 22 from Tobie et al. (2003), in order to
         compare with MOLA observations.

View mode: [riceco2: 3, 301]

Inputs: info_netcdf = the object info_netcdf  

Return: top_cloud = altitude of top cloud as seen by MOLA
```


```
def riceco2_polar_latitudes(info_netcdf):
-----------------------------------------
Purpose: radius structure in polar regions for each latitudes, diurnal and zonal mean

View mode: [riceco2: 7]

Inputs: info_netcdf = the object info_netcdf  

Return: data_zonal_mean_north.T = radius mean in the northern polar region (transposed for display)
        data_zonal_mean_south.T = radius mean in the southern polar region
        stddev_north.T          = standard deviation attached in the northern polar region   
        stddev_south.T          = standard deviation attached in the southern polar region 
```

# 8. Saturation of CO2
```
def satuco2_zonal_mean_with_co2_ice(info_netcdf):
-------------------------------------------------
Purpose: zonal mean of saturation, for 3 latitudes, with co2ice mmr

View mode: [satuco2: 1]

Inputs: info_netcdf = the object info_netcdf  

Return: data_satuco2_north      = zonal mean of CO2 saturation close to 80°N
        data_satuco2_eq         = zonal mean of CO2 saturation close to 0°N
        data_satuco2_south      = zonal mean of CO2 saturation close to 80°S
        data_co2ice_north       = zonal mean of CO2 ice column density close to 80°N
        data_co2ice_eq          = zonal mean of CO2 ice column density close to 0°N
        data_co2ice_south       = zonal mean of CO2 ice column density close to 80°S
        north_latitude_selected = latitude close to 80°N
        eq_latitude_selected    = latitude close to 0°N
        south_latitude_selected = latitude close to 80°S
        binned                  = True/False data binned
```


```
def satuco2_time_mean_with_co2_ice(info_netcdf):
------------------------------------------------
Purpose: saturation with co2ice mmr: [0:30]°ls SP, [0:30] EQ, [270-300]°ls NP 

View mode: [satuco2: 3]

Inputs: info_netcdf = the object info_netcdf 

Return: data_satuco2_north = CO2 saturation in the northern polar region 
        data_satuco2_eq    = CO2 saturation in the equatorial region
        data_satuco2_south = CO2 saturation in the southern polar region
        data_co2ice_north  = CO2 ice in the northern polar region
        data_co2ice_eq     = CO2 ice in the equatorial region
        data_co2ice_south  = CO2 ice in the southern polar region
        north              = 80°N
        equator            = 0°N
        south              = 80°S
```


```
def satuco2_hu2012_fig9(info_netcdf):
-------------------------------------
Purpose: Thickness atmosphere layer in polar regions, in order to compare to
         Fig. 9 from Hu et al. (2012)

View mode: [satuco2: 4]

Inputs: info_netcdf = the object info_netcdf 

Return: data_icelayer     = mean thickness layer
        data_icelayer_std = standard deviation of the thickness layer
```


```
def satuco2_altitude_longitude(info_netcdf):
--------------------------------------------
Purpose: Saturation at 0°N along longitude

View mode: [satuco2, 5]

Inputs: info_netcdf = the object info_netcdf 

Return: data = time mean of CO2 saturation
```

```
def satuco2_maxvalue_with_maxalt(info_netcdf):
----------------------------------------------
Purpose: Max saturation with its location

View mode: [satuco2, 7]

Inputs: info_netcdf = the object info_netcdf 

Return: data_maxval.T = max value of CO2 saturation data (transposed for display)
        data_altval.T = altitude of these max values
```

# 9. Temperature
```
def temp_gg2011_fig6(info_netcdf):
----------------------------------
Purpose: temperature - CO2 condensation temperature between Ls=120–150° at
         longitude 0°E and latitude 0°N, in order to compare to Fig. 6 from
         Gonzalez-Galindo et al. (2011)

View mode: [temp: 1]

Inputs: info_netcdf = the object info_netcdf 

Return: data = data processed
        data_local_time = local time axis
```


```
def temp_gg2011_fig7(info_netcdf):
----------------------------------
Purpose: temperature - CO2 condensation temperature between Ls=0–30°, at 16h local time,
         in order to compare to Fig. 7 from Gonzalez-Galindo (2011)

View mode: [temp: 2]

Inputs: info_netcdf = the object info_netcdf 

Return: data_final = data processed
        data_surface_local = altitude axis
```

```
def temp_gg2011_fig8(info_netcdf):
----------------------------------
Purpose: zonal mean of temperature at LT=16h between Ls=0-30°, and difference
         temperature between 12h and 00h, in order to compare to Fig. 8 from
         Gonzalez-Galindo et al. (2011)

View mode: [temp: 3]

Inputs: info_netcdf = the object info_netcdf 

Return: data_zonal_mean_16h = temperature at 16h
        data_thermal_tide = temperature difference midday-midnight
```

```
def temp_gg2011_fig9(info_netcdf):
----------------------------------
Purpose: Temperature - CO2 condensation temperature at 16h local time, between Ls=0–30°,
         at latitude 0°N, in order to compare to Fig.9 G-G2011

View mode: [temp: 4]

Inputs: info_netcdf = the object info_netcdf

Return: data_final         = delta temperature
        data_surface_local =  altitude axis
```

```
def temp_stationary_wave(info_netcdf):
--------------------------------------
Purpose: stationary wave, year mean at 0°N

View mode: [temp: 8]

Inputs: info_netcdf = the object info_netcdf

Return: data_final = data processed
        diff_temp  = True/False if user chose to compute temperature difference
                     between temperature and CO2 condensation temperature
```


```
def temp_thermal_structure_polar_region(info_netcdf):
-----------------------------------------------------
Purpose: Thermal structure in winter polar regions at 60°N/S

View mode: [temp: 6, 601]

Inputs: info_netcdf = the object info_netcdf

Return: data_north = zonal mean temperature at 60°N
        data_south = zonal mean temperature at 60°S
```


```
def temp_cold_pocket(info_netcdf):
----------------------------------
Purpose: zonal mean of temperature - CO2 condensation temperature, and
         altitude of cold pockets, in order to compared to SPICAM data

View mode: [temp: 7]

Inputs: info_netcdf = the object info_netcdf

Return:
```

# 10. Any variables
```
def vars_altitude_ls(info_netcdf, latitude):
--------------------------------------------
Purpose: diurnal mean and latitudinal mean of variable, in order to
         plot figure in x=solar longitude, y=altitude.

View mode: [co2_ice: 6], [temp: 14]

Inputs: info_netcdf = the object info_netcdf
        latitude    = selected latitude

Return:
```

```
def vars_extract_at_grid_point(info_netcdf, latitude, longitude):
-----------------------------------------------------------------
Purpose: follow variable profile evolution at a grid cell, in order to plot
         figure in x=time, y=altitude

View mode: [co2_ice: 13], [temp: 9]

Inputs: info_netcdf = the object info_netcdf
        latitude    = selected latitude
        longitude   = selected longitude

Return: data.T = variable data (transposed for display)
```


```
def vars_max_value_with_others(info_netcdf):
--------------------------------------------
Purpose: maximum in altitude and longitude, with others variables at these places

View mode: [co2_ice: 1]

Inputs: info_netcdf = the object info_netcdf

Return: max_mmr          = max value of mass mixing ratio (CO2 ice, water ice, etc)
        max_temp         = temperature at max_mmr location
        max_satu         = CO2 saturation at max_mmr location
        max_radius * 1e6 = CO2 ice radius at max_mmr location, and converted to µm
        max_ccn_n        = CCN used for CO2 ice at max_mmr location
        max_alt          = altitude at max_mmr location
```

```
def vars_time_mean(info_netcdf, duration):
------------------------------------------
Purpose: compute time mean, or by binning with a 'duration' set 

View mode: [emis: 2, 201], [h2o_ice_s: 1], [radflux: 2], [tsurf: 2] and
           those in def co2ice_time_mean

Inputs: info_netcdf = the object info_netcdf

Return: data_mean = data processed
        time_bin  = time axis
```

```
def vars_zonal_mean(data_input, local_time=None, layer=None, flip=None):
------------------------------------------------------------------------
Purpose: compute the zonal mean, at an altitude layer or not

View mode: [co2ice: 1], [emis: 1],  [ps: 1], [radflux: 1], [riceco2: 5], [tau: 1],
           [tau1mic: 1], [tauTES: 1], [temp: 5], [tsurf: 1]

Inputs: data_input = can be either info_file object or an array data
        local_time = if more than 1 local time, compute diurnal mean 
        layer      = compute the zonal mean at the layer level, otherwise save the altitude dimension
        flip       = flip data (for display)

Return: zonal_mean     = zonal mean of variable
        layer_selected = index of layer in altitude axis
```

```
def vars_zonal_mean_column_density(info_netcdf):
------------------------------------------------
Purpose: zonal mean column density of variable

View mode: [co2_ice: 2, 201, 202]

Inputs: info_netcdf = the object info_netcdf

Return: idx_altitude_min = bottom altitude index
        idx_altitude_max = top altitude index
```

```
def vars_zonal_mean_where_co2ice_exists(info_netcdf, polar_region):
-------------------------------------------------------------------
Purpose: mean radius profile along year, with global mean radius 

View mode: [riceco2: 6]

Inputs: info_netcdf  = the object info_netcdf
        polar_region = if True, compute only in polar region 45°-90° N/S

Return: list_data = list of mean radius profiles data
```

```
def vars_zonal_mean_in_time_co2ice_exists(info_netcdf):
-------------------------------------------------------
Purpose: zonal mean variable at a latitude where co2_ice exists. Time binning is possible

View mode: [riceco2: 1], [ccnNco2: 1]

Inputs: info_netcdf = the object info_netcdf 

Return: list_data          = list data if binning is asked by user
        filenames          = list of save name attached to data
        latitude_selected  = selected latitude
        list_time_selected = time axis
```

```
def vars_localtime_longitude(info_netcdf, latitude, altitude, density=None):
----------------------------------------------------------------------------
Purpose: variable along longitude and local time, latitudinal mean (if more than one latitude),
         altitude mean (if more than one altitude).

View mode: [co2_ice: 10, 101, 102], [temp: 10, 101, 102]

Inputs: info_netcdf = the object info_netcdf
        latitude    = latitude selected
        altitude    = altitude selected
        density     = True/False compute column density

Return: data_mean = data processed
```

```
def vars_ls_longitude(info_netcdf, latitude, altitude, density=None):
---------------------------------------------------------------------
Purpose: variable along longitude and solar longitude, latitudinal mean (if more than two latitude),
         altitude mean (if more than one altitude), diurnal mean (if more than one local time).

View mode: [co2_ice: 11, 111, 112], [co2ice: 5], [temp: 11, 111, 112]

Inputs: info_netcdf = the object info_netcdf
        latitude    = latitude selected
        altitude    = altitude selected
        density     = True/False compute column density

Return:
```

```
def vars_localtime_ls(info_netcdf, latitude, altitude):
-------------------------------------------------------
Purpose: zonal mean evolution of variable at a latitude and altitude location, in order to
         plot figure x=solar longitude, y=local time
         
View mode: [co2_ice: 9, 901], [satuco2: 6], [temp: 12]

Inputs: info_netcdf = the object info_netcdf
        latitude    = latitude selected
        altitude    = altitude selected

Return: data.T = data processed (transposed for display)
```

```
def vars_min_mean_max(info_netcdf, latitude, altitude):
-------------------------------------------------------
Purpose: min, mean, max temperature, zonal mean, above 1 Pa, [-15:15]N (.dat)

View mode: [temp: 13]

Inputs: info_netcdf = the object info_netcdf
        latitude    = latitude selected
        altitude    = altitude selected

Return:
```

```
def vars_select_profile(info_netcdf):
    print('To be done')
    print('Select latitude, longitude, altitude, time to extract profile')
    print('Perform a list of extracted profile')
    print(info_netcdf.data_target)
    exit()
```