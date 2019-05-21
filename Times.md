# overview of times
Time delays are introduced by several hardware components. These time delays are often corrected for by folding/unfolding the complex transfer function (for an amp e.g. the measurement of the S12 parameter). The unfolding is typically done in the frequency domain where a convolution becomes a simple multiplication. 
As a consequence of the short trace length of the ARIANNA setup (256 samples) and because a Fourier transform implies implicitly a periodic signal, a pulse being at the beginning of the trace can end up being at the end of the trace. To avoid this behavior we use the following procedure:
1. Our hardware produces an artifact (a glitch) at the STOP position (i.e. the physical beginning of the trace). Because of the way the hardware works, the STOP position is not at the beginning of the trace but can be anywhere. During read in of the snowshovel calibrated data files, the trace is _rolled_ such that the physical beginning (the STOP position) is at sample zero of the trace. 
2. To remove the glitch, we smoothly filter the first 5% and last 5% of the trace using a Tukey window function. This is a function that goes smoothly from 0 to 1.
3. To avoid rollover of the pulse, we add 128ns of zeros to the beginning and end of the trace. Steps 2) and 3) are performed by the _channelStopFilter_ module

Both electric fields and channels have a _trace_start_time_ variable. The `get_times()` function will automatically add the _trace_start_time_ to the time array. 
### Station time
The trace_start_times are all given relative to the station_time of the station the E-field or channel belongs to. The station_time is stored in an astopy.time.Time object.

### Trace start times in channels
Specify when the trace starts relative to the station time. Effects that change the pulse time for all frequencies equally (for example cable delays) are most often taken into account by changing the trace_start_time.

### Trace start times in E-fields
Work similar to trace_start_time in channels, but with a caveat: Since EM-waves move, electric_field objects hold a position (relative to the station they are associated with). The E-field is therefore defined as the field an observer would measure at the given position. Note that this position does not necessarily have to coincide with the position of a channel the E-field is associated with.


## overview of modules that alter time
We list all relevant modules that is used for a MC simulation and reconstruction. For a pure data reconstruction, the first few modules are just not used
* _readCoREAS_: CoREAS reader prepends n samples to the simulated trace. This is done so that the trace does not directly start with the pulse and to have a good frequency resolution. 
* _efieldToVoltageConverter_: the traces are rolled (rotated) according to the time delay due to the geometric separation of the antennas and cable delays. 
* _hardwareResponseIncorporator_ (sim to data): 
   * the channel traces are folded with the amplifier response which also includes some time delay
   * note that the hardwareResponseIncorporator does not take cable delays into account, as this is done by the efieldToVoltageConverter
* _triggerTimeAdjuster_ This modules also cuts the trace to the correct length (typically 256 samples at 1GHz sampling = 256ns). The default settings are 50ns pre trigger time. The time that is cut away at the beginning of the trace is added to the trace start time of the simulated trace
* _channelStopFilter_: this module prepends and appends all channels with a fixed length (128ns by default). The 'prepend' time is subtracted from the station start time (because all channels get the same time delay)
* _hardwareResponseIncorporator_ (data reconstruction): 
   * unfolds amplifier -> also implies a time delay in the channel trace
   * cable delay is subtracted from the trace start time (due to the limited trace length, the trace is not rolled to account for cable delays)
* _voltageToEfieldConverter_:
  * the traces from all used channels are cut to the overlapping region (including delays due to geometry and differences in delays due to different hardware components, e.g. cables of different length's)
   * the E-field trace_start_time is set accordingly
