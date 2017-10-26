PyDAQ.onlyAquire(inputChannels, plot=True, saveData=True, samplerate=1000, maxMeasure=[10,10], minMeasure=[-10,-10])

Configures the mydaq to aquire signal(s) only.

***
**Parameters**

**inputChannels** : _string_ or _list of strings_

Channels to acquire data from, as either a single string or a python list of strings. For the mydaq the available input channels are: _myDAQ1/ai1_ and _myDAQ1/ai0_

**plot** : _bool_

Whether to show a live updating plot of the signal(s), use [[setCustomPlot()|setCustomPlot()]] to pass a custom plot function for the live plot. Defaults to true.

**saveData** : _bool_

Whether to save the data to a file, use [[setFileOptions()|setFileOptions()]] to specify where the plot is saved and in what format it is saved. Defaults to true.

**samplerate** : _number_

The sample-rate or frequency in number of measurements per second. Defaults to 1000.

**maxMeasure** : _number_ or two _lists of #channels numbers_

The maximum value expected to measure and generate. You can always pass a single number or specify the value for each channel. When specifying for all channels give a list of lists 

do so by The order of the numbers corresponds with the order of the channels in the first argument. A smaller range between min and max-measure gives more accurate readings. Defaults to 10. 

**minMeasure** : _number_ or two _lists of #channels numbers_

The minimum value expected to measure. You can always pass a single number however if acquiring from 2 channels a list of two numbers can be passed. The order of the numbers corresponds with the order of the channels in the first argument. Defaults to -10. 

Optionally the samplerate, maxMeasurable voltage and minMeasurable
voltage van be set as keyword arguments. MaxMeasure and minMeasure 
can be passed as a single number, in which case the value is applied 
to both all if there are multiple. 
Or (when there are multiple input channels) as a list.
		
A closer range between max and min measurable voltages gives a smaller error in the measurements.

***

### Example usage:
using a list of inputchannels: `pd.onlyAquire(["myDAQ1/ai1", "myDAQ1/ai0"])`

using a string for one inputchannels: `pd.onlyAquire("myDAQ1/ai1")`

using optional arguments:
```
pd.onlyAquire("myDAQ1/ai1", samplerate=500, maxMeasure=[2,5], minMeasure=[-5,-8])
pd.onlyAquire("myDAQ1/ai1", samplerate=800, maxMeasure=2, minMeasure=-3, plot=False, saveData=False)
```

Note: specifying False for both _plot_ and _saveData_ makes the function give no output and thus effectively useless.

### Complete example
```
import pydaq
import numpy as np

if __name__ == '__main__':

    pd = pydaq.PyDAQ()

    #configure
    pd.onlyAquire(["myDAQ1/ai0", "myDAQ1/ai1"], 
                  samplerate=800, maxMeasure=2, minMeasure=-2,
                  plot=True, saveData=True)

    pd.begin()
    pd.menu()
    pd.end()
```