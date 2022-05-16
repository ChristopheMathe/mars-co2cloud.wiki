This file open the netCDF file and extract all information needed. This files contains following definitions:
```
def get_argument(*argv, info_netcdf):
-------------------------------------
purpose: 

inputs: *argv = input argument given during the call of ncplot.py
        info_netcdf = the object info_netcdf

return: files = list of netCDF4 files found
        directory_store = the path of the directory
        arg_view_mode =
```

```
def get_filename(files, selection=None):
----------------------------------------
purpose:

inputs:

return:
```

```
get_data(filename, target=None)
purpose:

inputs:

return:
```

```
nc_extract(filename, nc_fid, verb=True)
purpose:

inputs:

return:
```
