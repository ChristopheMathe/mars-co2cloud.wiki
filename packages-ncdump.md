This file open the netCDF file and extract all information needed. This files contains following definitions:

```
def get_argument(*argv, info_netcdf):
-------------------------------------
purpose: read parameters given in the command line (if exist), search the directory where netcdf file are
         (by a key name ['occigen' or the current directory]) and give the list of all netCDF files
          available.

inputs: *argv = input argument given during the call of ncplot.py
        info_netcdf = the object info_netcdf

return: files = list of netCDF4 files found
        directory_store = the path of the directory
        arg_view_mode = the selected view mode by the user
```

```
def get_filename(files, selection=None):
----------------------------------------
purpose: select the netCDF file chose by the user

inputs: files     = list of netCDF files available
        selection = ID file chose, if None ask the user to choose one

return: filename = store in the object info_netcdf, it is the file name chose by the user
```

```
get_data(filename, target=None):
--------------------------------
purpose: read `target` data in `filename` netCDF file

inputs: filename = the file name chose by the user
        target   = the variable chose by the user

return: data_target = data extracted from the netCDF file
        list_var = list of others variables available from the netCDF file
```

```
nc_extract(filename, nc_fid, verb=True)
purpose: read all the content of the netCDF file, and displays it if verb is True

inputs: filename = the file name chose by the user
        nc_fid   = the content of the netCDF file chose
        verb     = display result or not

return: nc_vars  = list of all variables available from the netCDF file
```
