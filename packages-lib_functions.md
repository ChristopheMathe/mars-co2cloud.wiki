The routine contains a list of functions.

```
def correction_value(data, operator, value=None):
-------------------------------------------------
purpose: mask values in data array, in order to be not treat by
         following mathematical operations.
         Ex: mask if data operator value is True.

inputs: data     = the array 
        operator = can be {'sup': >, 'inf':< , 'inf_strict': <=, 'eq': ==,
                   'invalide': NaN}
        value    = the selected threshold

return: data = a masked array
```

```
def check_local_time(data_time, selected_time=None):
----------------------------------------
purpose: check the time axis how many local time are available if
         your netCDF file has not be post-processed with the 
         localtime.e tool from the Mars PCM. Also, infer is the
         netCDF file is a stats.nc file from Mars PCM.

inputs: data_time     = time dimension array 
        selected_time = if you select a specific local time

return: data_local_time = all local time available
        idx             = index of the first apparition of the selected_time
        stats_file      = True/False if filename is a stats.nc file
```

```
def create_gif(filenames):
--------------------------
purpose: create a GIF from several figures.

inputs: filenames = list of name figure

return:
```

```
def compute_column_density(info_netcdf, altitude=None):
-------------------------------------------------------
purpose: compute the species column density.

inputs: info_netcdf = the info_netcdf object
        altitude    = altitude range to compute column density 

return: idx_altitude_min = minimum altitude index
        idx_altitude_max = maximum altitude index
```

```
def compute_diurnal_mean(info_netcdf, data):
--------------------------------------------
purpose: compute diurnal mean.

inputs: info_netcdf = the info_netcdf object
        data        = array to compute the diurnal mean

return: data
```

```
def extract_at_a_local_time(info_netcdf, data=None):
----------------------------------------------------
purpose: extract data at a given local time store in the info_netcdf object. Can take
         info_netcdf object if data is None or take is data if it's not None.
 
inputs: info_netcdf = the info_netcdf object
        data        = deal with data instead of info_netcdf object

return: data_processed = data processed
        local_time     = save the local time if it has been asked during the def
```

```
def extract_at_max_co2_ice(data, x, y, shape_big_data):
-------------------------------------------------------
purpose: extract a variable data from the location where the amount of CO2 ice is maximal along longitude
         and altitude.

inputs: data           = data array
        x              = 2-D array altitude index where CO2 ice is maximal
        y              = 2-D array longitude index where CO2 ice is maximal
        shape_big_data = shape of the initial CO2 ice array

return: data_max = [time, latitude] 2-D array
```

```
def extract_where_co2_ice(info_netcdf):
---------------------------------------
purpose: extract data only where CO2 ice in the atmosphere exist.

inputs: info_netcdf = the info_netcdf object

return: data_where_co2_ice = [time, altitude, latitude, longitude] 4-D array
```

```
def gcm_area():
---------------
purpose: extract area for each lat-lon grid cell.

inputs: 

return: data_aire
```

```
def gcm_surface_local(data_zareoid=None):
-----------------------------------------
purpose: extract the altitude of the surface local above the areoid.

inputs: data_zareoid = if the netCDF file was post-processed with the zrecast.e tool from
                       the Mars PCM in mode altitude above areoid, then the equation is 
                       different.

return: data_surface_local
```

```
def  get_extrema_in_alt_lon(data, extrema):
----------------------------------------
purpose: extract the maximum/minimum value of data along altitude and longitude dimension.
         This definition works in conjunction with the definition `extract_at_max_co2_ice()`.

inputs: data    = [time, altitude, latitude, longitude] 4-D array
        extrema = can be 'min' or 'max'

return: data_max = [time, latitude] 2-D array data
        x        = [time, latitude] 2-D array altitude index
        y        = [time, latitude] 2-D array longitude index
```

```
def get_nearest_clouds_observed(data_obs, dim, data_dim, value):
----------------------------------------------------------------
purpose: extract observational data nearest CO2 clouds at the 
         `value` `dim` dimension.

inputs: data_obs = observational data
        dim      = only 'latitude' at date
        data_dim = array of the dimension
        value    = can be a float or boundaries

return: data_ls       = solar longitude array where CO2 clouds are nearest to the value
        data_latitude = latitude array where CO2 clouds are nearest to the value
```

```
def get_ls_index(data_time, tab_ls=None):
-----------------------------------------
purpose: find the index of solar longitude for values [0, 90, 180, 270, 360]. Also,
         infer if solar longitude linearization need to done.

inputs: data_time = the time dimension data
        tab_ls    = give specific values of solar longitude to search for the corresponding
                    indices

return: idx     = index of values are
        axis_ls = solar longitude axis
        ls_lin  = True/False solar longitude linearization
```

```
def get_mean_index_altitude(data_altitude, value, dimension):
-------------------------------------------------------------
purpose: find the mean index where `value` altitude above the surface local is along the `dimension`.

inputs: data_altitude = surface local 3-D array
        value         = float
        dimension     = can be 'Time', 'latitude', 'longitude'

return: mean_idx = 1-D array along the `dimension` where `value` is
```

```
def linearize_ls(data, data_ls):
--------------------------------
purpose: linearize `data` for figure with solar longitude axis.

inputs: data    = 2-D array 
        data_ls = the previous solar longitude axis not linearized

return: data        = 2-D array linearized
        interp_time = solar longitude axis linearized
```

```
def rotate_data(*list_data, do_flip):
-------------------------------------
purpose: transpose data in `list_data` for display. And if necessary, reverse the first axis to
         get the north pole on top of the figure.

inputs: *list_data = list of arrays
        do_flip    = True/False

return: list_data 
```

```
def save_figure_data(list_dict_var, savename):
----------------------------------------------
purpose: save data plotted on figure on netCDF file. This file will be stored in the 
         directory `figure_data/` located where you run `ncplot.py` script.
         The dictionary is built as follow:
         dict_var = [{'data': data, 'varname': 'Time in sols', 'units': 'sols', 'shortname': 'TIME',
                      "dimension":True}, {...}]
         Dimension works only for 1-D array in order to know which are "dimension" or not.

inputs: list_dict_var = dictionary of variable to save
        savename      = the name of the netCDF file to save

return:
```

```
def  slice_data(data, dimension_slice, idx_dim_slice, value):
-------------------------------------------------------------
purpose: select a part of `data` along the `dimension_slice` in the `value` range or
         at the `value`. 

inputs: data            = data to slice
        dimension_slice = data of the dimension to slice
        idx_dim_slice   = index of the dimension to slice
        value           = can be float or boundaries

return: data         = data sliced
        selected_idx = index where `value` is in `dimension_slice`
```

```
def tcond_co2(data_pressure=None, data_temperature=None, data_rho=None):
------------------------------------------------------------------------
purpose: compute the CO2 condensation temperature from either pressure or temperature environment.
         If temperature used then need rho density data.

inputs: data_pressure    = 1-D array pressure 
        data_temperature = 4-D array temperature
        data_rho         = 4-D array density

return: t_sat = CO2 condensation temperature 
```
