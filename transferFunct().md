transferFunct(buffer, lastFeedback)

This is a special function created by the user and passed to the [[onlyFeedback()|onlyFeedback()]]. It is executed in a loop directly after a new measurements is complete. The output of this function is then directly written to the DAQ. Due to latency added by the DAQ driver and usb system the frequency of the feedback is around 100 hertz. When multiple output or input channels are in the frequency goes as 100/N with N the number of output or input channels. Increasing the measurement sample rate will not increase the feedback frequency. 

***
**Parameters**

**buffer** : _numpy array_

An array containing the last 10 000 measured data points, this is useful when integrating feedback is needed.

**lastFeedback** : _numpy array_

A numpy array containing the previous feedback, if multiple channels are in use the feedback is in order of the channels.

**Return** : _numpy array_

A numpy array of the current feedback, length is equal to the number of channels to output the feedback to. If multiple channels are in use order the feedback to the order the channels were in in the second paramater of  [[onlyFeedback()|onlyFeedback()]].


### Examples of transfer functions:
A useless but simple transfer function
```
def transferFunct(buffer,lastFeedback):
	if buffer[-1]<4: return np.array([6])
	if buffer[-1]>6: return np.array([4])
	return np.array([3])
```
A transfer function that increases the feedback if we are under the target and decreases below the target (this is a really bad but simple way of doing feedback)
```
def transferFunct(buffer, lastFeedback):
	V = buffer[-1]
	R = V/((5-V)/1000)
	print("V: ",V,"R: ",R)
	if(R > 822.5):
		feedbackSig = lastFeedback + 0.1
	else:
		feedbackSig = lastFeedback - 0.1
	print("feedbackSig:",feedbackSig)
	return feedbackSig
```

### Complete examples
```
import pyMyDAQ as pd
import numpy as np

def transferFunct(buffer,lastFeedback):
	if buffer[-1]<4: return np.array([6])
	if buffer[-1]>6: return np.array([4])
	return np.array([3])
	
if __name__ == '__main__':
	pd = pd.PyDAQ()

	#configure
	pd.setFileOptions(name="testData", format="csv")
	pd.onlyFeedback("myDAQ1/ai0","myDAQ1/ao0",transferFunct,samplerate=100)

	pd.begin()
	pd.menu()
	pd.end()	
```
```
import pyMyDAQ as pd
import numpy as np

def transferFunct(buffer, feedbackSig):
	V = buffer.access()[-1]
	R = V/((5-V)/1000)
	print("V: ",V,"R: ",R)
	if(R > 822.5):
		feedbackSig += 0.1
	else:
		feedbackSig -= 0.1
	print("feedbackSig:",feedbackSig)
	return feedbackSig
	
if __name__ == '__main__':
	pd = pd.PyDAQ()

	#configure
	pd.setFileOptions(name="testData", format="csv")
	pd.onlyFeedback("myDAQ1/ai0","myDAQ1/ao0",transferFunct,samplerate=100)

	pd.begin()
	pd.menu()
	pd.end()	
```