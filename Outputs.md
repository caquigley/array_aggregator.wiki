## Station parameters dataframe/csv

Dataframe/.csv that is returned when `save_stations` in the `input_parameters.yaml` is set to `true`.

| Variable | Data type | Units | Description |
|----------|-----------|-------|-------------|
| `station` | _str_ | _none_ | Name of station. |
| `lat` | _float_ | _degrees_ | Latitude of the station. |
| `lon` | _float_ | _degrees_ | Longitude of the station. |
| `elevation` | _float_ | _meters_ | Elevation of the station. |



## Array processing dataframe/csv

Dataframe/.csv that is returned when `save_events` in the `input_parameters.yaml` is set to `true`.


| Variable | Data type | Units | Description |
|----------|-----------|-------|-------------|
| `time` | _str_ | _UTCDateTime_| Time of array processing. Time represents center of processing window. |
| `relpow` | _float_ | _?_| Relative power of incoming signal. FK only. |
| `abspow` | _float_ | _?_| Absolute power of incoming signal. FK only. |
| `baz_obspy` | _float_ | _degrees_| Array backazimuth returned by obspy (FK only). Backazimuth is in terms of degrees from north, but is -180 to 180 instead of 0-360. |
| `array_slow` | _float_ | _s/km_| Slowness returned from array processing. |
| `baz_error` | _float_ | _degrees_| Backazimuth error (catalog baz - array baz). |
| `array_baz` | _float_ | _degrees_| Backazimuth returned from array processing |
| `slow_error` | _float_ | _s/km_| Slowness error (catalog slow - array slow). |
| `array_vel` | _float_ | _km/s_| Trace velocity returned by array processing. Recall, trace velocity = 1/slow.  |
| `conf_int_vel` | _float_ | _km/s_| 95% confidence interval of trace velocity. LS/LTS only.  |
| `conf_int_baz` | _float_ | _degrees_| 95% confidence interval of backazimuth. LS/LTS only. |
| `mdccm` | _float_ | _?_| Median of cross correlation maxima. LS/LTS only.  |
| `max_freq` | _float_ | _Hz_| Max frequency used for bandpass filter. |
| `min_freq` | _float_ | _Hz_| Min frequency used for bandpass filter. |
| `window_length` | _float_ | _seconds_| Length of window for array processing. |
| `window_start` | _float_ | _seconds_| Start of window relative to the trigger time. |
| `multiple_triggers` | _str_ | _none_| Method chosen for handling multiple triggers in ptolerance window. |
| `no_triggers` | _str_ | _none_ | Method chosen for handling no_triggers. |
| `trigger_time` | _str_ | _none_ | Trigger time chosen in UTC Time. |
| `trigger_type` | _str_ | _none_ | Type of trigger. Either `Multiple triggers`,`Taup`, or `STA/LTA trigger`. |
| `sta/lta` | _float_ | _none_ | Median of signal to noise ratio peak next to trigger. |
| `trigger_length` | _float_ | _seconds_| How long the trigger was "On" before going below "Off" threshold. |
| `num_stations` | _int_ | _none_| Number of stations used for array processing. |
| `array_lat` | _float_ | _degrees_ | Latitude of center of array. |
| `array_lon` | _float_ | _degrees_ | Longitude of center of array. |
| `event_id` | _str_ | _none_| USGS event id of earthquake. |
| `velocity_model` | _str_ | _none_ | Velocity model used for slowness calculation. |
| `array_processing` | _str_ | _none_ | Array processing method used (FK, LS, LTS) |
| `min_triggers` | _int_ | _none_| Minimum number of stations needed to pick a phase to associate into a trigger. |
| `depth` | _float_ | _kilometers_| Depth of earthquake in kilometers. |
| `magnitude` | _float_ | _meters_| Magnitude of earthquake. |
| `latitude` | _float_ | _degrees_| Latitude of earthquake |
| `longitude` | _float_ | _degrees_| Longitude of earthquake |
| `time_utc` | _str_ | _none_| Origin time of earthquake in UTC. |
| `time_ak` | _str_ | _none_| Origin time of earthquake in AKST. |
| `distance` | _float_ | _kilometers_| Distance from array to earthquake epicenter. |
| `backazimuth` | _float_ | _degrees_| Backazimuth to catalog location. |
| `array` | _str_ | _none_| Name of array. |
| `slowness` | _float_ | _s/km_ | Catalog slowness calculated from 1D velocity model and catalog location. |
| `trace_vel` | _float_ | _km/s_| Catalog trace velocity. Recall trace velocity = 1/slowness |
| `incident_angle` | _float_ | _degrees_| Incident angle of incoming wave as calculated by 1D velocity model. |
| `p_arrival` | _float_ | _seconds_ | Expected p-arrival at station from 1D velocity model. Time is in seconds since earthquake origin time. |
