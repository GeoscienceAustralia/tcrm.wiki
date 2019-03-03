TCRM generates catalogues of synthetic TC tracks, which are stored in netCDF format. We make use of the hierarchical functionality in netCDF-4 to store all tracks from a simulated year in a single file. 

## Basic structure of a track file

Below is the [CDL syntax](https://www.unidata.ucar.edu/software/netcdf/netcdf/CDL-Syntax.html) that describes the structure of the track files. Each track is stored in it's own unique group within the file, with the label `tracks-XXXX`, where `XXXX` represents the event number for that simulated year (starting from event zero).

```
netcdf tracks.00000 {

// global attributes:
                :_NCProperties = "version=1|netcdflibversion=4.4.1.1|hdf5libversion=1.8.18" ;
                :created_on = "2018-09-17 11:37:21" ;
                :created_by = "cxa547" ;

group: tracks {

  group: tracks-0000 {
    types:
      compound track_dtype {
        int CycloneNumber ;
        double Datetime ;
        float TimeElapsed ;
        double Longitude ;
        double Latitude ;
        double Speed ;
        double Bearing ;
        double CentralPressure ;
        double EnvPressure ;
        double rMax ;
      }; // track_dtype
    dimensions:
        time = UNLIMITED ; // (22 currently)
    variables:
        double time(time) ;
                time:units = "hours since 1900-01-01 00:00" ;
                time:calendar = "julian" ;
        track_dtype track(time) ;
                track:long_name = "Tropical cyclone track data" ;
                track:time_units = "hours since 1900-01-01 00:00" ;
                track:calendar = "julian" ;
                track:lon_units = "degrees east" ;
                track:lat_units = "degrees north" ;
                track:pressure_units = "hPa" ;
                track:speed_units = "m/s" ;
                track:length_units = "km" ;
                track:trackId = "(0, 0)" ;
    } // group tracks-0000

  group: tracks-0001 {
    types:
      compound track_dtype {
        int CycloneNumber ;
        double Datetime ;
        float TimeElapsed ;
        double Longitude ;
        double Latitude ;
        double Speed ;
        double Bearing ;
        double CentralPressure ;
        double EnvPressure ;
        double rMax ;
      }; // track_dtype
    dimensions:
        time = UNLIMITED ; // (13 currently)
    variables:
        double time(time) ;
                time:units = "hours since 1900-01-01 00:00" ;
                time:calendar = "julian" ;
        track_dtype track(time) ;
                track:long_name = "Tropical cyclone track data" ;
                track:time_units = "hours since 1900-01-01 00:00" ;
                track:calendar = "julian" ;
                track:lon_units = "degrees east" ;
                track:lat_units = "degrees north" ;
                track:pressure_units = "hPa" ;
                track:speed_units = "m/s" ;
                track:length_units = "km" ;
                track:trackId = "(1, 0)" ;
    } // group tracks-0001
}
```


Track variables are a one-dimensional, with time the unlimited (and only) dimension. The track details are stored in a [compound type](http://unidata.github.io/netcdf4-python/#netCDF4.CompoundType), which have different data types for each variable (e.g. integer for the cyclone number, double precision float for latitude, longitude, etc.). See the `compound track_dtype` section in the CDL syntax above

## Reading track data

Track data can be dumped to raw text (in CDL syntax) using `ncdump`, though this includes a lot of other attributes and is not readily transformed to (for example) csv format.

The [Utilities.track](https://github.com/GeoscienceAustralia/tcrm/blob/v2.1/Utilities/track.py) module contains the definition of the `Track` object, as well as functions to read TCRM netcdf track files using Python. 

### The `Track` object

The track data for TC events is passed around TCRM using `Track` objects. These contain a `data` attribute, that is a `numpy.recarray` containing the values of the variables for defining the track. 

A `Track` object contains the following fields:

'Indicator', 'CycloneNumber', 'Year', 'Month', 'Day', 'Hour', 'Minute', 'TimeElapsed', 'Datetime', 'Longitude', 'Latitude', 'Speed', 'Bearing', 'CentralPressure', 'WindSpeed', 'rMax', 'EnvPressure'

Data for a track can be accessed using the `Track.data` attribute, or the named attribute::

```
t = Track(data)
print(t.CentralPressure)
```

will print the central pressure data for the track

The [`ncReadTrackData`](https://github.com/GeoscienceAustralia/tcrm/blob/880b059d4cdfbc0e7126d0ab5e880857c023c1a7/Utilities/track.py#L177) function allows users to read a netcdf track file into a collection of `Track` objects. 