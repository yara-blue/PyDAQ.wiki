begin()

Checks configured actions and parameters for often made mistakes then start them. Everything started is executed parallel to the current code. Thus if the started action is aquireAndGen() with paramaters plot=False, saveData=False. The only thing that is started is the data aquisition and the signal generation. However if plot=True and saveData=True or these are not specified it starts the plot function and save function parallel the code in the current code.

**Parameters**

None