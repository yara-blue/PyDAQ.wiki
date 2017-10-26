setFileOptions(name="data", format="csv")

sets the name and format for the file the acquired data is written to.

***
**Parameters**

**name** : _string_

Name you want the output file to have. Use a filename that is compatible with your OS (No special characters allowed on windows for example). If the file exists new data will be appended at the end. Defaults to "data".


**format** : _string_

Format of the data file, future versions of PyDAQ may expand the file types at the moment the only choice and default is "csv". You can specify a custom delimiter.

**overwrite** : _boolean_

Determines the behavior when a file with the given path already exists. If true the existing file is overwritten, if false it will be opened and new data will be appended to it. Default is "False".

**delimiter** : _string_

Character used to separate columns, Default is " ,".


***
### Complete example

```
import pydaq
import numpy as np

if __name__ == '__main__':

    pd = pydaq.PyDAQ()

    #configure
    pd.setFileOptions(name="test", format="csv")
    pd.onlyAquire(["myDAQ1/ai0", "myDAQ1/ai1"], 
                    samplerate=800, maxMeasure=2, minMeasure=-2,
                    plot=True, saveData=True)

    pd.begin()
    pd.menu()
    pd.end()
```
