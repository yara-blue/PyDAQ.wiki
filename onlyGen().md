PyDAQ.onlyGen(outputChannels, outputShape, samplerate=1000, maxGen=[10,10], minGen=[-10,-10])

Configure the mydaq to generate signal(s) only.

***
**Parameters**

**outputChannels** : _string_ or _list of strings_

Channels to generate signal(s) on, as either a single string or a python list of strings. For the mydaq the available input channels are: _myDAQ1/ao1_ and _myDAQ1/ao0_

**outputShape** : _numpy array_

Signal to generate on the outputChannel(s). When all the data from the array has been output by the daq it starts again at the beginning. When using multiple channels take care that the array is divided over the channels For example passing the array: [ 0, 0, 0, 1, 1, 1, 2, 2, 2] while using 3 channels would mean that only zeros would be written to the first channel, only ones to the second and only two's to the third channel.

**samplerate** : _number_

The sample-rate or frequency in number of data points to generate per second. Defaults to 1000.

**maxGen** : _number_ or _list of 2 numbers_

The maximum value to generate. You can always pass a single number however if acquiring from 2 channels a list of two numbers can be passed. The order of the numbers corresponds with the order of the channels in the first argument. A smaller range between min and max-Gen gives more accurate signal generation. Defaults to 10. 

**minGen** : _number_ or _list of 2 numbers_

The minimum value to generate. You can always pass a single number however if acquiring from 2 channels a list of two numbers can be passed. The order of the numbers corresponds with the order of the channels in the first argument. Defaults to -10. 
***

### Example Usage:
using a list of outputchannels: `pd.onlyGen(["myDAQ1/ai1", "myDAQ1/ao0"], outputShape)`

using a string for one outputchannel: `pd.onlyGen("myDAQ1/ao1", outputShape)`

using optional arguments:
```
pd.onlyGen("myDAQ1/ao1", outputShape, samplerate=400, maxGen=[2,8], minGen=[-1,5])
pd.onlyGen("myDAQ1/ao1", outputShape, samplerate=900, maxGen=3, minGen=0)
```

### Complete example
```
import pydaq
import numpy as np

if __name__ == '__main__':

    outputChannel1 = np.sin(np.linspace(0, 2*np.pi, num =1000,
                     endpoint=False))
    outputChannel2 = np.cos(np.linspace(0, 2*np.pi, num =1000,
                     endpoint=False))
    outputPattern = outputChannel1 + outputChannel2 

    pd = pydaq.PyDAQ()

     #configure
    pd.onlyGen(["myDAQ1/ao0", "myDAQ1/ao1"], outputPattern,
                samplerate=1000, maxGen=10, minGen=-10)

    pd.begin()
    pd.menu()
    pd.end()
```