PyDAQ.onlyFeedback(inputChannels, outputChannels, transferFunct, plot=True, saveData=True, samplerate=1000, maxMeasure=10, minMeasure=-10)

Continuously execute a user specified function on measured samples and output the results.

***
**Parameters**

**inputChannels** : _string_ or _list of strings_

Channel(s) to acquire data from, as either a single string or a python list of strings. For the mydaq the available input channels are: _myDAQ1/ai1_ and _myDAQ1/ai0_.

**outputChannels** : _string_ or _list of strings_

Channel(s) to generate feedback signal(s) on, as either a single string or a python list of strings. For the mydaq the available input channels are: _myDAQ1/ao1_ and _myDAQ1/ao0_.

**transferFunct** : _function name_

The name of the transfer function. The transfer function is ran every time a new data point is available. See [[transferFunct()|transferFunct()]]  on how to create a transfere function. The transfere function needs to be defined in a scope accessible from where you call the onlyFeedback() function.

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

***

### Example usage:
using a list of inputchannels: `pd.onlyFeedback(["myDAQ1/ai0", "myDAQ1/ai1"], "myDAQ1/ao1", transferFunct)`

using a list of outputchannels: `pd.onlyFeedback("myDAQ1/ai0", ["myDAQ1/ao1", "myDAQ1/ao0"], transferFunct)`

using optional arguments:
```
pd.onlyFeedback("myDAQ1/ai1", "myDAQ1/ao1",samplerate=500, maxMeasure=[2,5], minMeasure=[-5,-8])
pd.onlyFeedback("myDAQ1/ai1", "myDAQ1/ao0", samplerate=800, maxMeasure=2, minMeasure=-3, plot=False, saveData=False)
```

### Complete examples
```
import pydaq
import numpy as np

def transferFunct(buffer,lastFeedback):
    if buffer[-1]<4: return np.array([6])
    if buffer[-1]>6: return np.array([4])
    return np.array([3])

if __name__ == '__main__':
    pd = pydaq.PyDAQ()

    #configure
    pd.setFileOptions(name="testData", format="csv")
    pd.onlyFeedback("myDAQ1/ai0","myDAQ1/ao0",transferFunct,samplerate=100)

    pd.begin()
    pd.menu()
    pd.end()	
```
```
import pydaq
import numpy as np

def transferFunct(buffer, feedbackSig):
    lenEven = len(buffer)//2*2
    V = buffer.access()[lenEven-2]
    R = V/((5-V)/1000)
    if(R > 822.5):
        feedbackSig[0] += 0.1
    else:
         feedbackSig[0] += 0.1
    feedbackSig = np.clip(feedbackSig, -10, 10)
    return feedbackSig

if __name__ == '__main__':
    pd = pydaq.PyDAQ()

    #configure
    pd.setFileOptions(name="testData", format="csv")
    pd.onlyFeedback("myDAQ1/ai0","myDAQ1/ao0",transferFunct,samplerate=100)

    pd.begin()
    pd.menu()
    pd.end()
```
