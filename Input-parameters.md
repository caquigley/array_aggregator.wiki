This page goes over the input_parameters.yaml file, and the different options for each section.

## Network

This section describes the stations that will be used for array analysis. It follows the general FDSN format.

### net (_str_)
* network of seismic data. _Examples:_ "9C", "AK", "IU"
* _Examples:_
### sta (_str_)
*  station to be used. If similar name, use *. Examples: "POM*", "KD*", "2A*"
* _Examples:_
### loc (_str_)
* location to be used. If unsure, use *. Examples: "*", "10"
* _Examples:_
### chan (_str_)
* channel to do analysis on. Examples: "SHZ", "DHZ", "BHZ"
* _Examples:_
### client (_str_)
* obspy client to use. _Examples: "IRIS", "EARTHSCOPE", "GEOFON"_
* _Examples:_

## Stations
### min_stations (_int_)
* minimum number of stations needed for array analysis. If there are not enough stations available for an earthquake, it will skip that event. _Example_: 10
* _Examples:_
### remove_stations (_list_)
* list of stations to remove. If no stations to remove, leave as empty list. _Example_: ["POM06", "POM07", "POM18"]
* _Examples:_
### keep_stations (_list_)
* 
* _Examples:_
### array_name (_str_)
* 
* _Examples:_
### use_full_deployment (_bool_)
* 
* _Examples:_
### path_to_inventory (_str_)
* 
* _Examples:_
### save_events (_bool_)
* 
* _Examples:_
### save_stations (_bool_)
* 
* _Examples:_

## Mseed
### save_mseed (_bool_)
*
* _Examples:_
### mseed_path (_str_)
*
* _Examples:_
### mseed_length (_float_)
*
* _Examples:_

## Earthquakes
### min_mag (_float_)
*
* _Examples:_
### max_rad (_float_)
*
* _Examples:_
### velocity_model (_str_)
*
* _Examples:_
### starttime (_str_)
*
* _Examples:_
### endtime (_str_)
*
* _Examples:_

## Array_processing
### processing (_str_)
*
* _Examples:_
### freq_min (_float_)
*
* _Examples:_
### freq_max (_float_)
*
* _Examples:_
### window_length (_float_)
*
* _Examples:_
### window_step (_float_)
*
* _Examples:_
### window_start (_float_)
*
* _Examples:_

## Trigger
### timing (_str_)
*
* _Examples:_
### ptolerance (_float_)
*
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
* 
* _Examples:_
### baz_error (_bool_)
* 
* _Examples:_
### slow_error (_bool_)
* 
* _Examples:_
### baz_error_map (_bool_)
* 
* _Examples:_
### slow_error_map (_bool_)
* 
* _Examples:_
### save_fig (_bool_)
* 
* _Examples:_
### fig_path (_str_)
* 
* _Examples:_
