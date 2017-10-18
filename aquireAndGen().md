PyDAQ.aquireAndGen(inputChannels, outputChannels, outputShape, plot=True, saveData=True, samplerate=1000, maxMeasure=10, minMeasure=-10)

Configures the mydaq to aquire signal(s) while generating signal(s).

***
**Parameters**

**inputChannels** : _string_ or _list of strings_

Channels to acquire data from, as either a single string or a python list of strings. For the mydaq the available input channels are: _myDAQ1/ai1_ and _myDAQ1/ai0_

**outputChannels** : _string_ or _list of strings_

Channels to generate signal(s) on, as either a single string or a python list of strings. For the mydaq the available input channels are: _myDAQ1/ao1_ and _myDAQ1/ao0_

**outputShape** : _numpy array_

Signal to generate on the outputChannel(s). When all the data from the array has been output by the daq it starts again at the beginning. When using multiple channels take care that the array is divided over the channels For example passing the array: [ 0, 0, 0, 1, 1, 1, 2, 2, 2] while using 3 channels would mean that only zeros would be written to the first channel, only ones to the second and only two's to the third channel.

**plot** : _bool_

Whether to show a live updating plot of the input signal(s), use [[setCustomPlot()|setCustomPlot()]] to pass a custom plot function for the live plot. Defaults to true.

**saveData** : _bool_

Whether to save the data to a file, use [[setFileOptions()|setFileOptions()]] to specify where the plot is saved and in what format it is saved. Defaults to true.

**samplerate** : _number_

The sample-rate or frequency in number of measurements per second. Defaults to 1000.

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

### Example usage:
using a list of input channels and one output channel: `pd.aquireAndGen(["myDAQ1/ai1", "myDAQ1/ai0"], "myDAQ1/ao0", outputPattern)`

using a string for one input channels and output channel : `pd.aquireAndGen("myDAQ1/ai1", "myDAQ1/ai0", outputPattern )`

using optional arguments:
```
pd.aquireAndGen("myDAQ1/ai1", ["myDAQ1/ao1", "myDAQ1/ao0"], outputPattern , samplerate=500, maxMeasure=[2,5], minMeasure=[-5,-8])
```

Note: specifying False for both _plot_ and _saveData_ makes the function give no output and thus effectively useless.

### Complete example
```
outputChannel1 = np.sin(np.linspace(0, 2*np.pi, num =1000, endpoint=False, dtype=np.float64))
outputChannel2 = np.cos(np.linspace(0, 2*np.pi, num =1000, endpoint=False, dtype=np.float64))
outputPattern = outputChannel1 + outputChannel2 

pd = pd.PyDAQ()

#configure
pd.setFileOptions(name="test", format="csv")
pd.aquireAndGen(["myDAQ1/ai0", "myDAQ1/ai0"], ["myDAQ1/ao1", "myDAQ1/ao0"], outputPattern , samplerate=800, maxMeasure=2, minMeasure=-2, plot=False, saveData=True)

pd.begin()
pd.menu()
pd.end()	
```