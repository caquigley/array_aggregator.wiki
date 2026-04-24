This page goes over the input_parameters.yaml file, and the different options for each section.

## Network

This section describes the stations that will be used for array analysis. It follows the general FDSN format.

### net (_str_)
* network of seismic data.
* _Examples:_ "9C", "AK", "IU"
### sta (_str_)
*  station to be used. If similar name, use *. 
* _Examples:_ "POM*", "KD*", "2A*"
### loc (_str_)
* location to be used. If unsure, use *.
* _Examples:_ "*", "10"
### chan (_str_)
* channel to do analysis on. 
* _Examples:_ "SHZ", "DHZ", "BHZ"
### client (_str_)
* obspy client to use.  
* _Examples:_ "IRIS", "EARTHSCOPE", "GEOFON"

## Stations
### min_stations (_int_)
* minimum number of stations needed for array analysis. If there are not enough stations available for an earthquake, it will skip that event. 
* _Examples:_ 10, 3
### remove_stations (_list_)
* list of stations to remove. If no stations to remove, leave as empty list.
* _Examples:_ ["POM06", "POM07", "POM18"], []
### keep_stations (_list_)
* list of stations to keep, removes all other stations not specified. Will keep all stations if empty list.
* _Examples:_ ["POM02", "POM09","POM04"], []
### array_name (_str_)
* array name for use in saving data and reference in the future
* _Examples:_ "POM", "Kodiak"
### use_full_deployment (_bool_)
* whether or not to use events for the entire length of the deployment, based on data availability from inventory. If false, will use specified starttime and endtime in the Earthquakes section.
* _Examples:_ true, false
### path_to_inventory (_str_)
* path to inventory if it is stored locally. If not on local machine, use nan
* _Examples:_ './path_to_inv', nan
### save_events (_bool_)
* whether or not to save the data at the end of the script. If true, will save to working directory. If false, will not save.
* _Examples:_ true, false
### save_stations (_bool_)
* whether or not to save the station information (lat, lon, elev) for all stations.
* _Examples:_ true, false

## Mseed
### save_mseed (_bool_)
* whether to save mseed data to local machine. If true, will save to mseed path.
* _Examples:_ true, false
### mseed_path (_str_)
* path for previously stored .mseed files or where to save new mseeds.
* _Examples:_ './path_to_mseeds'
### mseed_length (_float_)
* length of the mseed (in seconds) to be used for analysis. The mseed will be centered on the expected arrival time of the p-wave. For example, if you specified 120, this will be a 120 second record with the expected p-arrival 60 seconds into the record.
* _Examples:_ 120, 60

## Earthquakes
### min_mag (_float_)
* minimum magnitude of earthquakes to search for in USGS catalog.
* _Examples:_ 3.0, 6.0
### max_rad (_float_)
* max radius of search area from array in kilometers.
* _Examples:_ 300, 600
### velocity_model (_str_)
* velocity model to be used for catalog slowness calculation. Uses TauP notation and preloaded examples. Can also use a local velocity model, but need to add to your conda environment directly.
* _Examples:_ 'ak135', 'iasp91'
### starttime (_str_)
* start time of time-range to search for earthquakes and station data in UTC format. Dictates time range for earthquake seach if use_full_deployment = false
* _Examples:_ "2025-10-01T01:00:00", "2014-03-08"
### endtime (_str_)
* end time of time-range to search for earthquakes and station data in UTC format.
* _Examples:_ "2025-10-01T01:00:00",  "2014-03-20"

## Array_processing
### processing (_str_)
* specifies what array algorithm to use options are: "ls", "lts", "fk".
* _Examples:_ "LS", "LTS", "FK"
### freq_min (_float_)
* minimum frequency used for bandpass filter prior to array analysis (Hz).
* _Examples:_ 2, 8.6
### freq_max (_float_)
* maximum frequency used for bandpass filter prior to array analysis (Hz).
* _Examples:_ 10, 20
### window_length (_float_)
* length of window to do array analysis over (seconds).
* _Examples:_ 0.5, 4
### window_step (_float_)
* step between array analysis windows (seconds). Value should be less than the window length to allow for overlap.
* _Examples:_ 0.25, 0.5
### window_start (_float_)
* time relative to the trigger time to start the array analysis window (seconds). If the window should start before the STA/LTA trigger, the value should be negative. If after, it should be positive.
* _Examples:_ -1, 1

## Trigger
### timing (_str_)
* how to determine where to do array analysis. Options: 'trigger', 'power' (power is not working right now.)
* _Examples:_
### ptolerance (_float_)
* seconds around the expected p-arrival to try and associate groups of STA/LTA triggers. The value input is a +/- value. For example, a value of 5 will mean trigger groups will be search in a 10s window centered on the expected p-arrival.
* _Examples:_
### multiple_triggers (_str_)
*
* _Examples:_
### no_triggers (_str_)
*
* _Examples:_
### trig_freq_min (_float_)
*
* _Examples:_
### trig_freq_max (_float_)
*
* _Examples:_
### short_window (_float_)
*
* _Examples:_
### long_window (_float_)
*
* _Examples:_
### on_threshold (_float_)
*
* _Examples:_
### off_threshold (_float_)
*
* _Examples:_

## FK
### sll_x (_float_)
* 
* _Examples:_
### slm_x (_float_)
*
* _Examples:_
### sll_y (_float_)
*
* _Examples:_
### slm_y (_float_)
*
* _Examples:_
### sl_s (_float_)
*
* _Examples:_
### semb_thres (_float_)
*
* _Examples:_
### vel_thres (_float_)
*
* _Examples:_
### timestamp (_str_)
*
* _Examples:_
### prewhiten (_float_)
*
* _Examples:_

## Plots
### earthquake_map (_bool_)
* whether or not to plot the earthquake map of events used.
* _Examples:_ true, false
### baz_error (_bool_)
* whether or not to plot the backazimuth error as a function of source azimuth.
* _Examples:_ true, false
### slow_error (_bool_)
* whether or not to plot the slowness error as a function of source azimuth.
* _Examples:_ true, false
### baz_error_map (_bool_)
* whether or not to plot the backazimuth errors on a map. Dots are catalog earthquake locations and vectors show the direction of the array measured backazimuth. The length of the vector corresponds to the amount of error.
* _Examples:_ true, false
### slow_error_map (_bool_)
* whether or not to plot the slowness errors on a map. Vectors pointing up are a positive error, vectors pointing down are a negative error. The length of vector corresponds to the amount of error.
* _Examples:_ true, false
### save_fig (_bool_)
* whether or not to save figures once plotted.
* _Examples:_ true, false
### fig_path (_str_)
* path to put the figures that are being saved.
* _Examples:_ './path_to_save_figures/'
