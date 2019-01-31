This example shows a full reconstruction cycle for simulated CoREAS events. The full cycle consists out of event generation, event selection and event reconstruction. The full python code of this example is available (HERE). 




## CoREAS reader and event writer 
Several CoREAS reader modules are provided, reading the hdf5 simulation files of CoREAS events. The readCoREAS module is used, which will generate a number of core positions randomly distributed and determines the closest simulated station and the corresponding event object. In this way, a realistic distribution of cosmic-ray events is obtained and it allows to repeatedly use the same CoREAS simulation. 

```python
readCoREAS.begin(input_files, station_id, n_cores=10, max_distance=None)
for iE, evt in enumerate(readCoREAS.run(det)):
```
For each event in the CoREAS files the reconstruction cycle is run. All the data of events that pass the selection are written in NuRadioReco format by the event writer at the end of the cycle, by:
```python
eventWriter.run(evt)
```

## Event generation
The electric-field from the CoREAS simulations is upsampled in order to improve accuracy and the voltage traces produced in each channel by the electric-field are calculated. The resulting traces are written into the channel. The phase and gain of the ARIANNA hardware are taken into account and noise is added to the voltage traces. A filter is applied to the channels and the simulated electric-field is downsampled in order to reduce file size.  

The corresponding code is given by:
```python
electricFieldResampler.run(evt, station.get_sim_station(), det, sampling_rate=100 * units.GHz)
efieldToVoltageConverter.run(evt, station, det)
channelResampler.run(evt, station, det, sampling_rate=1 * units.GHz)
hardwareResponseIncorporator.run(evt, station, det, sim_to_data=True)
channelGenericNoiseAdder.run(evt, station, det, type = "perfect_white", amplitude = 20* units.mV)
channelBandPassFilter.run(evt, station, det, passband=[80 * units.MHz, 300 * units.MHz], filter_type='butter', order = 10)
electricFieldResampler.run(evt, station.get_sim_station(), det, sampling_rate=1 * units.GHz)
```



## Event selection
For the event selection a trigger is simulated, i.e., if a certain event is recorded by the detector. Only the events marked as triggered are selected. To distinguish signal from background noise, the voltage traces are correlated with beforehand calculated templates. Generating the templates is done by the script [calculateCRTemplate.py](https://github.com/cg-laser/ARIANNAreco/blob/master/analysis/templateGeneration/calculateCRTemplate.py).
The corresponding correlation is stored as a station parameter and is used to cut on the events with a low correlation. Documentation for the parameter storage is given [here](https://github.com/nu-radio/NuRadioReco/wiki/Parameter-storage).

The corresponding code is given below: 
```python
triggerSimulator.run(evt, station,det)
channelTemplateCorrelation.run(evt, station, det, cosmic_ray=True, channels_to_use=used_channels_fit, n_templates = 1)
channelSignalReconstructor.run(evt,station, det)
cosmicRayIdentifier.run(evt, station, "forced")
```

## Event reconstruction
An additional filter is applied to the channel traces, to get rid of the amplitudes in the small frequencies. In order to reconstruct the fully simulated and selected events, there is corrected for the ARIANNA hardware. The direction of the event is fitted and used for the reconstruction of the electric-field. The electric-field is reconstructed using the forward folding technique, which fits an analytic model of the electric-field pulse to voltage traces. The voltage- and electric-field traces are downsampled to reduce the file size. 

```python
channelBandPassFilter.run(evt, station, det, passband=[60 * units.MHz, 400 * units.MHz], filter_type='rectangular')
hardwareResponseIncorporator.run(evt, station, det)
templateDirectionFitter.run(evt, station, det, cosmic_ray=True, channels_to_use=used_channels_fit)
correlationDirectionFitter.run(evt, station, det, n_index=1., channel_pairs=channel_pairs)
voltageToAnalyticEfieldConverter.run(evt, station, det, use_channels=used_channels_efield, bandpass=[80*units.MHz, 500*units.MHz], useMCdirection=False)
channelResampler.run(evt, station, det, sampling_rate=1 * units.GHz)
electricFieldResampler.run(evt, station, det, sampling_rate=1 * units.GHz)

```


