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
        local_time     = the local
```

```
def :
----------------------------------------
purpose:

inputs:

return:
```

```
def :
----------------------------------------
purpose:

inputs:

return:
```

```
def :
----------------------------------------
purpose:

inputs:

return:
```

```
def :
----------------------------------------
purpose:

inputs:

return:
```

```
def :
----------------------------------------
purpose:

inputs:

return:
```

```
def :
----------------------------------------
purpose:

inputs:

return:
```

```
def :
----------------------------------------
purpose:

inputs:

return:
```

```
def :
----------------------------------------
purpose:

inputs:

return:
```

```
def :
----------------------------------------
purpose:

inputs:

return:
```

```
def :
----------------------------------------
purpose:

inputs:

return:
```

```
def :
----------------------------------------
purpose:

inputs:

return:
```

```
def :
----------------------------------------
purpose:

inputs:

return:
```

```
def :
----------------------------------------
purpose:

inputs:

return:
```

```
def :
----------------------------------------
purpose:

inputs:

return:
```

```
def :
----------------------------------------
purpose:

inputs:

return:
```

```
def :
----------------------------------------
purpose:

inputs:

return:
```

```
def :
----------------------------------------
purpose:

inputs:

return:
```

```
def :
----------------------------------------
purpose:

inputs:

return:
```
