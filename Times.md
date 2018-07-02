# overview of times
Time delays are introduced by several hardware components. These time delays are often corrected for by folding/unfolding the complex transfer function (for an amp e.g. the measurement of the S12 parameter). The unfolding is typically done in the frequency domain where a convolution becomes a simple multiplication. 
As a consequence of the short trace length of the ARIANNA setup (256 samples) and because a Fourier transform implies implicitly a periodic signal, a pulse being at the beginning of the trace can end up being at the end of the trace. To avoid this behavior we use the following procedure:
1. Our hardware produces an artifact (a glitch) at the STOP position (i.e. the physical beginning of the trace). Because of the way the hardware works, the STOP position is not at the beginning of the trace but can be anywhere. During read in of the snowshovel calibrated data files, the trace is _rolled_ such that the physical beginning (the STOP position) is at sample zero of the trace. 
2. To remove the glitch, we smoothly filter the first 5% and last 5% of the trace using a Tukey window function. This is a function that goes smoothly from 0 to 1.
3. To avoid rollover of the pulse, we add 128ns of zeros to the beginning and end of the trace. Steps 2) and 3) are performed by the _channelStopFilter_ module

Both stations and channels have a _trace_start_time_ variable. The `get_times()` function will automatically add the _trace_start_time_ to the time array. 
## purpose of channel _trace_start_time_
* to account for overall time delays that are different for different channels
* e.g., the time delay introduced by a cable is just added/subtracted from the _trace_start_time_
## purpose of station _trace_start_time_
* to account for overall time delays of a station (which is the same for all channels)

## overview of modules that alter time
We list all relevant modules that is used for a MC simulation and reconstruction. For a pure data reconstruction, the first few modules are just not used
* _readCoREAS_: CoREAS reader prepends n samples to the simulated trace. This is done so that the trace does not directly start with the pulse and to have a good frequency resolution. 
* _efieldToVoltageConverter_: the traces are rolled (rotated) according to the time delay due to the geometric separation of the antennas. 
* _hardwareResponseIncorporator_ (sim to data): 
   * traces are rolled according to cable delays (this is possible because simulated traces are long enough)
   * the channel traces are folded with the amplifier response which also includes some time delay
* _triggerSimulator_: Besides simulating the trigger, this modules also cuts the trace to the correct length (typically 256 samples at 1GHz sampling = 256ns). The default settings are 50ns pre trigger time. The time that is cut away at the beginning of the trace is added to the trace start time of the simulated trace (sim_station::add_trace_start_time)
* _channelStopFilter_: this module prepends and appends all channels with a fixed length (128ns by default). The 'prepend' time is subtracted from the station start time (because all channels get the same time delay)
* _hardwareResponseIncorporator_ (data reconstruction): 
   * unfolds amplifier -> also implies a time delay in the channel trace
   * cable delay is subtracted from the trace start time (channel::add_trace_start_time) (due to the limited trace length, the trace is not rolled to account for cable delays)
* _voltageToEfieldConverter_:
  * the traces from all used channels are cut to the overlapping region (including delays due to geometry and differences in delays due to different hardware components, e.g. cables of different length's)
   * the station start time is adjusted accordingly
