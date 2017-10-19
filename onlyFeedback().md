PyDAQ.onlyFeedback(inputChannels, outputChannels, transferFunct, plot=True, saveData=True, samplerate=1000, maxMeasure=10, minMeasure=-10)

Continuously execute a user specified function on measured samples and output the results.

***
**Parameters**

**inputChannels** : _string_ or _list of strings_

Channels to acquire data from, as either a single string or a python list of strings. For the mydaq the available input channels are: _myDAQ1/ai1_ and _myDAQ1/ai0_

**outputChannels** : _string_ or _list of strings_

Channels to generate feedback signal(s) on, as either a single string or a python list of strings. For the mydaq the available input channels are: _myDAQ1/ao1_ and _myDAQ1/ao0_

**transferFunct** : _function name_

The name of the transfer function. The transfer function is ran every time a new data point is available. See  on how to create a transferefunction.

This function needs The function needs to be defined in a scope accessible from the line where this 'onlyFeedback()' is. The function needs to have two arguments the first the 

**plot** : _bool_

Whether to show a live updating plot of the input signal(s), use [[setCustomPlot()|setCustomPlot()]] to pass a custom plot function for the live plot. Defaults to true.

**saveData** : _bool_

Whether to save the input data to a file, use [[setFileOptions()|setFileOptions()]] to specify where the plot is saved and in what format it is saved. Defaults to true.

**samplerate** : _number_

The sample-rate or frequency of the measurements in number of measurements per second. The last data of a measurement is used for the feedback. The latency of the feedback (time between measuring and output) is not decreased by increasing the samplerate. Defaults to 1000.

**maxMeasure** : _number_ or _list of 2 numbers_

The maximum value expected to measure. You can always pass a single number however if acquiring from 2 channels a list of two numbers can be passed. The order of the numbers corresponds with the order of the channels in the first argument. A smaller range between min and max-measure gives more accurate readings. Defaults to 10. 

**minMeasure** : _number_ or _list of 2 numbers_

The minimum value expected to measure. You can always pass a single number however if acquiring from 2 channels a list of two numbers can be passed. The order of the numbers corresponds with the order of the channels in the first argument. Defaults to -10. 

Optionally the samplerate, maxMeasurable voltage and minMeasurable
voltage van be set as keyword arguments. MaxMeasure and minMeasure 
can be passed as a single number, in which case the value is applied 
to both all if there are multiple. 
Or (when there are multiple input channels) as a list.
		
A closer range between max and min measurable voltages gives a smaller error in the measurements.

***
