Configure the mydaq to acquire and generate signals, this function requires three arguments: 
1. the input channels as either list of strings or when only using one channel a strings.
1. the output channels as either list of strings or when only using one channel a strings.
1. a numpy array of dtype np.float64 of samples that should be generated. If more then one channel is controlled still one array needs to be passed however it should contain the data for all the channels after each other. For example: [ 0, 0, 0, 1, 1, 1, 2, 2, 2] while using 3 channels would mean that only zeros would be written to the first channel, only ones to the second and only two's to the third channel.

* For the mydaq the available input channels are: _myDAQ1/ai1_ and _myDAQ1/ai0_ 
* For the mydaq the available output channels are: _myDAQ1/ao1_ and _myDAQ1/ao0_

Optionally the samplerate, maxMeasurable voltage and minMeasurable
voltage van be set as keyword arguments. 

MaxMeasure and minMeasure can be passed as a single number, in which case their values are applied 
to all channels. Or (when there are multiple input or output channels) as a list of lists where the first list contains the values for the input channels and the second list the values for the output channels.
		
Note: a closer range between max and min measurable voltages gives a smaller error in the measurements.