The routine contains all definitions dealing with observations data.

```
def observation_mola(only_location=None):
-----------------------------------------
purpose: extract data from `obs_mola/MOLA_cloudaltis_1x1.nc` file. This data
         contains MOLA cloud top altitude above surface data (binned).

inputs: only_location = True/False if search only where clouds are

return: mola_latitude = latitude axis
        mola_ls       = solar longitude axis
        mola_altitude = altitude of clouds observed by MOLA
```


```
def observation_tes(target, year=None):
---------------------------------------
purpose: extract data from `data/obs_tes/` directory which contains
           TES.MappedClimatology.limb.MY24.nc # 25, 26, 27
           TES.SeasonalClimatology.nc

inputs: target = variable name chose
        year   = if year is not None, then data are extracted from
                 TES.MappedClimatology.limb.MY24.nc # 25, 26, 27   

return: data = data extracted
```

```
def observation_pfs(target, year=None):
---------------------------------------
purpose: extract data from `obs_pfs/PFS_dataset_20793.nc` file.

inputs: target = variable name chose
        year   = if year is not None, then data are extracted at the
                 year chose between 26 and 34

return: big_data = data extracted
```

```
def mesospheric_clouds_observed():
----------------------------------
purpose: extract data from `obs_mesoco2cloud/` directory which contains '.txt' files for
         which instruments observed CO2 mesospheric clouds. The first column is solar
         longitude, the second is latitude (°N), and the third is longitude (°E).

inputs: 

return: data_crism_limb  = data from MRO/CRISM in limb viewing mode
        data_crism_nadir = data from MRO/CIRSM in nadir viewing mode
        data_omega       = data from MEx/OMEGA
        data_pfs_eye     = data from MEx/PFS
        data_pfs_stats   = data from MEx/PFS
        data_hrsc        = data from MEx/HRSC
        data_iuvs        = data from MAVEN/IUVS
        data_maven_limb  = data from MAVEN
        data_spicam      = data from Mex/SPICAM
        data_tesmoc      = data from MGS/TESMOC
        data_themis      = data from Mars Odyssey/THEMIS
        data_nomad       = data from ExoMars/NOMAD
```

```
def mesospheric_clouds_altitude_localtime_observed(instrument):
-----------------------------------------
purpose: extract location and time of observed CO2 mesospheric clouds by the
         `instrument`. The instrument name can be HRSC, OMEGAlimb, OMEGAnadir,
          SPICAM, THEMIS, NOMAD.

inputs: instrument = the name of the selected instrument

return: data_ls = solar longitude of observed CO2 clouds
        data_lat = latitude of observed CO2 clouds
        data_lon = longitude of observed CO2 clouds
        data_lt  = local time of observed CO2 clouds
        data_alt = altitude of observed CO2 clouds
        data_alt_min = minimum altitude of observed CO2 clouds (depends of instrument)
        data_alt_max = maximum altitude of observed CO2 clouds (depends of instrument)
``` 

```
def simulation_mvals(target, localtime):
-----------------------------------------
purpose: extract data from M. Vals simulation on water cycle. There are two netCDF files: 
         one at 2h local time, one at 14H local time.

inputs: target = variable name chose
        localtime = select the netCDF file

return: get_data(filename=filename, target=target) = data extracted
```

```
def viking_lander(lander, mcd):
-------------------------------
purpose: extract surface pressure at Viking Lander site 1 or 2, either from the Mars
         Climate Database or from Viking Lander data.

inputs: lander = chose lander site
        mcd    = True we extract from MCD, False we extract from VL data

return: data_sols_unique     = time axis
        data_pressure_annual = surface pressure data
```

```
def boundaries_seasonal_caps():
-----------------------------------------
purpose: extract CO2 ice boundaries seasonal caps from Hu et al. (2012),
         inferred from MCS data.

inputs:

return: north_ls               = solar longitude axis in the northern polar region 
        north_boundaries       = boundaries data
        north_boundaries_error = error on boundaries data
        south_ls               = solar longitude axis in the southern polar region
        south_boundaries       = boundaries data
        south_boundaries_error = error on boundaries data
```

```
def get_polar_cap():
--------------------
purpose: extract polar CO$_2$ ice caps from TES data (Titus et al. (2005)).

inputs:

return: data_ls        = solar longitude axis
        data_latitude  = latitude axis
        data_longitude = longitude axis
        co2_ice_cover  = CO2 ice at the surface data
```