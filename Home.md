Welcome to the PyDAQ wiki! This module provides a high level interface to the myDAQ. It can be used to aquire and/or generate signals on multiple channels or for feedback between channels, for this a custom feedback function needs to be passed. By default the aquired signals will be plotted and saved to file. If desired custom plot function can even be provided.

### Example
```
pd = pd.PyDAQ()

#configure
pd.setFileOptions(name="testData", format="csv")
pd.onlyAquire(["myDAQ1/ai1", "myDAQ1/ai0"])

pd.begin()
pd.menu()
pd.end()	
```
### Documentation
One of these functions is always needed
* [[onlyAquire()|onlyAquire()]]
* [[onlyGen()|onlyGen()]]
* [[AquireAndGen()|AquireAndGen()]]
* [[onlyFeedback()|onlyFeedback()]]

These functions are optional
* [[setCustomPlot()|setCustomPlot()]]
* [[setFileOptions()|setFileOptions()]]

Finally the functions below control the flow of the program
* [[begin()|begin()]]
* [[menu()|menu()]]
* [[end()|end()]]