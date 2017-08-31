Welcome to the PyDAQ wiki! This module provides a high level interface to the myDAQ. It can be used to aquire and/or generate signals on multiple channels or for feedback between channels, for this a custom feedback function needs to be passed. By default the aquired signals will be plotted and saved to file. If desired custom plot function can even be provided.

### Documentation
Every program always requires 4 functions and 5 lines. You always need to create a new PyDAQ object, then you need to set what operation or combination of operation you want to do with the mydaq (aquire, gen, feedback).

For this one of the functions below is used to configure what operation or combination of operations will be executed after begin has ran. _You may only use one of these functions_.
* [[onlyAquire()|onlyAquire()]]
* [[onlyGen()|onlyGen()]]
* [[AquireAndGen()|AquireAndGen()]]
* [[onlyFeedback()|onlyFeedback()]]

Optionally these functions can be ran before begin:
* [[setCustomPlot()|setCustomPlot()]]
* [[setFileOptions()|setFileOptions()]]

Finally all these functions are needed to start, keep it running and stop the program. you must run these functions after the above.
* [[begin()|begin()]]
* [[menu()|menu()]]
* [[end()|end()]]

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