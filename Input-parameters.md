This page goes over the input_parameters.yaml file, and the different options for each section.

## Network

This section describes the stations that will be used for array analysis. It follows the general FDSN format.

### net (_str_)
* Network of seismic data.
* _Examples:_ "9C", "AK", "IU"
### sta (_str_)
*  Station to be used. If similar name, use *. 
* _Examples:_ "POM*", "KD*", "2A*"
### loc (_str_)
* Location to be used. If unsure, use *.
* _Examples:_ "*", "10"
### chan (_str_)
* Channel to do analysis on. 
* _Examples:_ "SHZ", "DHZ", "BHZ"
### client (_str_)
* Obspy client to use.  
* _Examples:_ "IRIS", "EARTHSCOPE", "GEOFON"

## Stations
This section goes over station specific attributes that can be tuned for specific use cases.
### min_stations (_int_)
* Minimum number of stations needed for array analysis. If there are not enough stations available for an earthquake, it will skip that event. 
* _Examples:_ 10, 3
### remove_stations (_list_)
* List of stations to remove. If no stations to remove, leave as empty list.
* _Examples:_ ["POM06", "POM07", "POM18"], []
### keep_stations (_list_)
* List of stations to keep, removes all other stations not specified. Will keep all stations if empty list.
* _Examples:_ ["POM02", "POM09","POM04"], []
### array_name (_str_)
* Array name for use in saving data and reference in the future.
* _Examples:_ "POM", "Kodiak"
### use_full_deployment (_bool_)
* Whether or not to use events for the entire length of the deployment, based on data availability from inventory. If false, will use specified starttime and endtime in the Earthquakes section.
* _Examples:_ true, false
### path_to_inventory (_str_)
* Path to inventory if it is stored locally. If not on local machine, use nan
* _Examples:_ './path_to_inv', nan
### save_events (_bool_)
* Whether or not to save the data at the end of the script. If true, will save to working directory. If false, will not save.
* _Examples:_ true, false
### save_stations (_bool_)
* Whether or not to save the station information (lat, lon, elev) for all stations.
* _Examples:_ true, false

## Mseed
This section goes over pulling waveforms locally, how to save mseeds locally, and how to specify the length of the data file.
### save_mseed (_bool_)
* Whether to save mseed data to local machine. If true, will save to mseed path.
* _Examples:_ true, false
### mseed_path (_str_)
* Path for previously stored .mseed files or where to save new mseeds.
* _Examples:_ './path_to_mseeds'
### mseed_length (_float_)
* Length of the mseed (in seconds) to be used for analysis. The mseed will be centered on the expected arrival time of the p-wave. For example, if you specified 120, this will be a 120 second record with the expected p-arrival 60 seconds into the record. The length of the mseed should be long enough to allow for the specified STA/LTA method to stabilize before the earthquake arrival.
* _Examples:_ 120, 60

## Earthquakes
This section helps specify what earthquakes to do array analysis over and the velocity model for doing slowness analysis.
### min_mag (_float_)
* Minimum magnitude of earthquakes to search for in USGS catalog.
* _Examples:_ 3.0, 6.0
### max_rad (_float_)
* Max radius of search area from array in kilometers.
* _Examples:_ 300, 600
### velocity_model (_str_)
* Velocity model to be used for catalog slowness calculation. Uses TauP notation and preloaded examples. Can also use a local velocity model, but need to add to your conda environment directly.
* _Examples:_ 'ak135', 'iasp91'
### starttime (_str_)
* Start time of time-range to search for earthquakes and station data in UTC format. Dictates time range for earthquake seach if use_full_deployment = false.
* _Examples:_ "2025-10-01T01:00:00", "2014-03-08"
### endtime (_str_)
* End time of time-range to search for earthquakes and station data in UTC format.
* _Examples:_ "2025-10-01T01:00:00",  "2014-03-20"

## Array_processing
This section specifies aspects of the array analysis to be performed.
### processing (_str_)
* Specifies what array algorithm to use options are: "ls", "lts", "fk".
* _Examples:_ "LS", "LTS", "FK"
### freq_min (_float_)
* Minimum frequency used for bandpass filter prior to array analysis (Hz). If wanting to test several frequency bands at once, use a list. List should be same length as freq_max.
* _Examples:_ 2, 8.6, [0.1,0.5,1]
### freq_max (_float_)
* Maximum frequency used for bandpass filter prior to array analysis (Hz). If wanting to test multiple frequency bands at once, use a list. List should be same length as freq_min.
* _Examples:_ 10, 20,  [10,15,20]
### window_length (_float_)
* Length of window to do array analysis over (seconds). If wanting to test multiple window lengths at once, use a list.
* _Examples:_ 0.5, 4, [0.5, 1, 2]
### window_step (_float_)
* Step between array analysis windows (seconds). Value should be less than the window length to allow for overlap.
* _Examples:_ 0.25, 0.5
### window_start (_float_)
* Time relative to the trigger time to start the array analysis window (seconds). If the window should start before the STA/LTA trigger, the value should be negative. If after, it should be positive.
* _Examples:_ -1, 1

## Trigger
This section defines aspects of the STA/LTA trigger used for determining array analysis window.
### timing (_str_)
* How to determine where to do array analysis. Options: 'trigger': uses STA/LTA trigger as indicator to start array analysis window; 'power': picks out the max mdccm/absolute power from the p-tolerance window.
* _Examples:_ 'trigger', 'power'
### ptolerance (_float_)
* Seconds around the expected p-arrival to try and associate groups of STA/LTA triggers. The value input is a +/- value. For example, a value of 5 will mean trigger groups will be searched in a 10s window centered on the expected p-arrival.
* _Examples:_ 5, 10
### multiple_triggers (_str_)
* Specifies how to handle instance where there are multiple trigger times in the ptolerance window. Options: 'closest': picks the trigger time that is closest to the expected p-arrival; 'peak': picks the trigger time that has the highest signal-to-noise ratio in the p-tolerance window; 'first': picks the first trigger time in the p-tolerance window.
* _Examples:_ 'closest', 'peak', 'first'
### no_triggers (_str_)
* Specifies how to handle case where there are no triggers in the first p-tolerance window. Options: 'max mdccm': picks out the value with the highest beam power/cross-correlation coefficient; 'taup': picks out the expected p-arrival time from the 1D travel time module TauP in Obspy.
* _Examples:_ 'max mdccm', 'taup'
### trig_freq_min (_float_)
* Minimum frequency of bandpass filter prior to STA/LTA trigger. 
* _Examples:_ 2, 0.5
### trig_freq_max (_float_)
* Maximum frequency of bandpass filter prior to STA/LTA trigger.
* _Examples:_ 10, 20
### short_window (_float_)
* Length of the short-term-average window (STA) of the STA/LTA in seconds. 
* _Examples:_ 2.5, 0.05
### long_window (_float_)
* Length of the long-term-average window (LTA) of the STA/LTA in seconds. Needs to be longer than the short window.
* _Examples:_ 5, 30
### on_threshold (_float_)
* STA/LTA ratio threshold to label a 'trigger'. If exceeded, the trigger window will be turned on.
* _Examples:_ 2.5, 20
### off_threshold (_float_)
* STA/LTA ratio threshold to turn off a trigger window if it is already on. Helps give sense of longevity of a signal.
* _Examples:_ 1, 5

## FK
This section goes over FK specific input parameters. This parameters follow the [Obspy](https://docs.obspy.org/packages/autogen/obspy.signal.array_analysis.array_processing.html#obspy.signal.array_analysis.array_processing) FK array processing routine. 
### sll_x (_float_)
* Lower limit of the slowness grid in x.
* _Examples:_ -1.0
### slm_x (_float_)
* Upper limit of the slowness grid in x.
* _Examples:_ 1.0
### sll_y (_float_)
* Lower limit of the slowness grid in y.
* _Examples:_ -1.0
### slm_y (_float_)
* Upper limit of the slowness grid in y.
* _Examples:_ 1.0
### sl_s (_float_)
* Slowness step (grid size).
* _Examples:_ 0.03
### semb_thres (_float_)
* Threshold for semblance.
* _Examples:_ -1e9
### vel_thres (_float_)
* Threshold for velocity.
* _Examples:_ -1e9
### timestamp (_str_)
* Type of timestamp to use.
* _Examples:_ 'mlabday', 'julsec'
### prewhiten (_float_)
* Do prewhitening. Options: 1, 0
* _Examples:_ 0

## Plots
Different plots for viewing the data. The maps are made using [Pygmt](https://www.pygmt.org/latest/).
### earthquake_map (_bool_)
* Whether or not to plot the earthquake map of events used.
* _Examples:_ true, false
### baz_error (_bool_)
* Whether or not to plot the backazimuth error as a function of source azimuth.
* _Examples:_ true, false
### slow_error (_bool_)
* Whether or not to plot the slowness error as a function of source azimuth.
* _Examples:_ true, false
### baz_error_map (_bool_)
* Whether or not to plot the backazimuth errors on a map. Dots are catalog earthquake locations and vectors show the direction of the array measured backazimuth. The length of the vector corresponds to the amount of error.
* _Examples:_ true, false
### slow_error_map (_bool_)
* Whether or not to plot the slowness errors on a map. Vectors pointing up are a positive error, vectors pointing down are a negative error. The length of vector corresponds to the amount of error.
* _Examples:_ true, false
### save_fig (_bool_)
* Whether or not to save figures once plotted.
* _Examples:_ true, false
### fig_path (_str_)
* Path to put the figures that are being saved.
* _Examples:_ './path_to_save_figures/'
