Configure the mydaq to generate signals only, it will loop over the provided samples. This function requires two arguments:
1. either a list of outputChannels as strings or a string of the outputChannels
1. a numpy array of dtype np.float64 of samples that should be generated. If more then one channel is controlled still one array needs to be passed however it should contain the data for all the channels after each other. For example: [ 0, 0, 0, 1, 1, 1, 2, 2, 2] while using 3 channels would mean that only zeros would be written to the first channel, only ones to the second and only two's to the third channel.

For the mydaq the available output channels are: _myDAQ1/ao1_ and _myDAQ1/ao0_

Optionally the samplerate, maxMeasurable voltage and minMeasurable
voltage van be set as keyword arguments. MaxMeasure and minMeasure 
can be passed as a single number, in which case the value is applied 
to both all if there are multiple. 
Or (when there are multiple input channels) as a list.
		
A closer range between max and min measurable voltages gives a smaller error in the measurements.

### Examples:
using a list: `pd.onlyGen(["myDAQ1/ai1", "myDAQ1/ao0"], outputShape)`

or a string of inputchannels: `pd.onlyGen("myDAQ1/ao1", outputShape)`

or optional arguments, (these are their default values):
```
pd.onlyGen("myDAQ1/ao1", outputPattern , samplerate=1000, maxMeasure=[10,10], minMeasure=[-10,-10])
pd.onlyGen("myDAQ1/ao1", outputPattern , samplerate=1000, maxMeasure=10, minMeasure=-10, plot=True, saveData=True)
```

### Complete example
```
outputChannel1 = np.sin(np.linspace(0, 2*np.pi, num =1000, endpoint=False, dtype=np.float64))
outputChannel2 = np.cos(np.linspace(0, 2*np.pi, num =1000, endpoint=False, dtype=np.float64))
outputPattern = outputChannel1 + outputChannel2 

pd = pd.PyDAQ()

#configure
pd.setFileOptions(name="testData", format="csv")
pd.onlyGen(["myDAQ1/ao0", "myDAQ1/ao0"], outputPattern , samplerate=1000, maxMeasure=10, minMeasure=-10, plot=True, saveData=True)

pd.begin()
pd.menu()
pd.end()	
```