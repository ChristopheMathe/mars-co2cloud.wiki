In this module, definition name is build as follow: the variable name (if it is specific to it, if not we use vars) and what we do.
 
```
def co2ice_at_viking_lander_site(info_netcdf):
----------------------------------------------
Purpose: Select the CO<sub>2</sub> ice at the surface at Viking landers location
         # Viking 1: (22.27°N, 312.05°E so -48°E) near Chryse Planitia
         # https://nssdc.gsfc.nasa.gov/planetary/viking.html
         # Viking 2:  (47.67°N, 134.28°E) near Utopia Planitia

Inputs: info_netcdf = the object info_netcdf

Return: data_at_viking1 = CO<sub>2</sub> ice at the surface at Vikin lander 1 site
        data_at_viking2 = CO<sub>2</sub> ice at the surface at Vikin lander 2 site
        data_time       = the time axis
```

```
def co2ice_polar_cloud_distribution(info_netcdf, normalization):
----------------------------------------------------------------
    return distribution_north, distribution_south, latitude_north, latitude_south
```


```
def co2ice_cloud_evolution(info_netcdf):
    return data_satuco2, data_temp, data_riceco2, data_ccnco2, data_h2o_ice, latitudes
```

```
def co2ice_cloud_localtime_along_ls(info_netcdf):
    return altitude_min, latitude_min, latitude_max
```

```
def co2ice_cumulative_masses_polar_cap(info_netcdf):
    return [accumulation_co2ice_north, accumulation_co2ice_south, accumulation_precip_co2_ice_north,
            accumulation_precip_co2_ice_south, accumulation_direct_condco2_north, accumulation_direct_condco2_south]
```


```
def co2ice_time_mean(info_netcdf, duration, column=None):
    return time
```


```
def co2ice_density_column_evolution(info_netcdf):
    return time_range, latitudes
```


def co2ice_coverage(info_netcdf):
    return data_co2ice_coverage, data_co2ice_coverage_meso
```


```
def emis_polar_winter_gg2020_fig13(info_netcdf):
    return data_mean_np, data_mean_sp
```

```
def flux_lw_apparent_temperature_zonal_mean(info_netcdf):
    return temperature_apparent
```


```
def h2o_ice_alt_ls_with_co2_ice(info_netcdf, directory, files):
    return zonal_mean, zonal_mean_co2_ice, latitude_out
```


```
def ps_at_viking(info_netcdf):
    # Viking 1: (22.27°N, 312.05°E so -48°E) near Chryse Planitia
    # https://nssdc.gsfc.nasa.gov/planetary/viking.html
    # Viking 2:  (47.67°N, 134.28°E) near Utopia Planitia
    return data_pressure_at_viking1, latitude1, longitude1, data_pressure_at_viking2, latitude2, longitude2, data_ls
```

```
def riceco2_local_time_evolution(info_netcdf, latitude):
    return data_mean * 1e6, data_std, latitude
```


```
def riceco2_mean_local_time_evolution(info_netcdf):
    return data_min_radius, data_max_radius, data_mean_radius, data_mean_alt, data_std_radius, data_min_alt, \
           data_max_alt, latitudes
```


```
def riceco2_max_day_night(info_netcdf):
    return
```


```
def riceco2_top_cloud_altitude(info_netcdf):
    return top_cloud
```


```
def riceco2_zonal_mean_co2ice_exists(info_netcdf):
    return zonal_mean, latitude_selected
```


```
def riceco2_polar_latitudes(info_netcdf):
    return data_zonal_mean_north.T, data_zonal_mean_south.T, stddev_north.T, stddev_south.T
```


```
def satuco2_zonal_mean_with_co2_ice(info_netcdf):
    return [data_satuco2_north, data_satuco2_eq, data_satuco2_south, data_co2ice_north, data_co2ice_eq,
            data_co2ice_south, north_latitude_selected, eq_latitude_selected, south_latitude_selected, binned]
```


```
def satuco2_time_mean_with_co2_ice(info_netcdf):
    return data_satuco2_north, data_satuco2_eq, data_satuco2_south, data_co2ice_north, data_co2ice_eq, \
           data_co2ice_south, north, equator, south
```


```
def satuco2_hu2012_fig9(info_netcdf):
    return data_icelayer, data_icelayer_std
```


```
def satuco2_altitude_longitude(info_netcdf):
    return data
```

```
def satuco2_maxvalue_with_maxalt(info_netcdf):
    return data_maxval.T, data_altval.T
```

```
def temp_gg2011_fig6(info_netcdf):
    return data_p, data_local_time
```


```
def temp_gg2011_fig7(info_netcdf):
    return data_final, data_surface_local
```

```
def temp_gg2011_fig8(info_netcdf):
    return data_zonal_mean_16h, data_thermal_tide
```

```
def temp_gg2011_fig9(info_netcdf):
    return data_final, data_surface_local
```

```
def temp_stationary_wave(info_netcdf):
    return data_final, diff_temp
```


```
def temp_thermal_structure_polar_region(info_netcdf):
    return data_north, data_south
```


```
def temp_cold_pocket(info_netcdf):
    return
```


def vars_altitude_ls(info_netcdf, latitude):
    return
```


def vars_extract_at_grid_point(info_netcdf, latitude, longitude):
    return data.T
```


```
def vars_max_value_with_others(info_netcdf):
    return max_mmr, max_temp, max_satu, max_radius * 1e6, max_ccn_n, max_alt
```

```
def vars_time_mean(info_netcdf, duration):
    return data_mean, time_bin
```

```
def vars_zonal_mean(data_input, local_time=None, layer=None, flip=None):
    return zonal_mean, layer_selected
```

```
def vars_zonal_mean_column_density(info_netcdf):
    return idx_altitude_min, idx_altitude_max
```

```
def vars_zonal_mean_where_co2ice_exists(info_netcdf, polar_region):
    return list_data
```

```
def vars_zonal_mean_in_time_co2ice_exists(info_netcdf):
    return list_data, filenames, latitude_selected, list_time_selected
```

```
def vars_localtime_longitude(info_netcdf, latitude, altitude, density=None):
    return data_mean
```

```
def vars_ls_longitude(info_netcdf, latitude, altitude, density=None):
    return
```

```
def vars_localtime_ls(info_netcdf, latitude, altitude):
    return data.T
```

```
def vars_min_mean_max(info_netcdf, latitude, altitude):
    return
```

```
def vars_select_profile(info_netcdf):
    print('To be done')
    print('Select latitude, longitude, altitude, time to extract profile')
    print('Perform a list of extracted profile')
    print(info_netcdf.data_target)
    exit()
