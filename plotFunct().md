plotFunct(read_end, stop)

This is a function created by the user and passed to [[onlyFeedback()|onlyFeedback()]]. It is executed parallel to the rest of the program. It gets its data from a special data pipe from the data acquisition. If the pipe is not read by the custom plot function the data acquisition will fail when the pipe is full.

***
**Parameters**

**read_end** : _multiprocessing.Pipe_

The reading side of a special pipe used to send data to this function from data acquisition. The data can be read by using `read_end.recv()`, this returns a _numpy array_ of samples send here by the parallel running data acquisition code. You can check if data is available with `read_end.poll()` this returns _True_ if there is data. 

for more information on pipes see the python documentation  [[17.2.1.3. Exchanging objects between processes|https://docs.python.org/3.6/library/multiprocessing.html]]

**stop** : _multiprocessing.Event_

A special Boolean that is shared by all parallel functions in PyDAQ, if the program shuts down it is set to true. You can make your plot function close with the rest of the program by checking every once in a while if it is still false. You check that by using `stop.is_set()` this returns true if stop is still true and false if not. An easy way to make your function close with the rest of the program is by using `while(not stop.is_set()):` instead of `while(True):`.
***
### Examples of custom plot functions:
The below function plots data from one channel it is a bit simpler then the default plotfunction used. It uses waitForData, setupLivePlot, updateLivePlot from plotThread and circularNumpyBuffer from circBuff. 
```
def plotFunct(read_end, stop):
	#this buffer is used to keep the last 10000 points
	#that have been send from the mydaq for plotting
	buffer = circularNumpyBuffer(10000, np.float64)
	
	#the x axis is just the number of points for now
	x = np.linspace(0, 10000, num=10000)
	lines = {} #stores the data all the lines
	waitForData(read_end, stop)
	data = read_end.recv()#get the data
	buffer.append(data[:,0])  #append it to the buffer
	
	#Start the plot
	fig = plt.figure()
	ax = fig.add_subplot(1, 1, 1)
	
	#set things up for live plotting
	cachedPlotData = setupLivePlot(ax, fig)

	#add a new plot line (works just like plt.plot)
	lines["plot1"], = ax.plot(buffer.access(), x[:len(buffer)])
	
	#keep updating the plot until the program stops
	while(not stop.is_set()):
		#if there is new data, update the x and y data of the plots
		if(read_end.poll()):
			data = read_end.recv()#get the data
			buffer.append(data)
			
			#send all the data (that now includes the new
			#data we recieved above ) to matplotlib. Do
			#this for every plot
			lines["plot1"].set_ydata(buffer.access())
			lines["plot1"].set_xdata(x[:len(buffer)])

			#update the view
			updateLivePlot(cachedPlotData,ax, fig, lines)
			
		#give matplotlib time to check if the user has zoomed in 
		#or done other things with the interface
		plt.pause(0.000000000001)
```
This is a slightly modified version of the default plotfunction as in plotThread.py used by pyMyDAQ when plotFunct() is not used. The original also has bufferLen and nChannelsInData as arguments and adapts to the operation and number of channels that are being used. It also uses waitForData, setupLivePlot, updateLivePlot from plotThread and circularNumpyBuffer from circBuff. 
```
def plot(read_end, stop):
        bufferLen = 100000;
        nChannelsInData = 2;
	#this buffer is used to keep the last 'bufferLen' points
	#that have been send from the mydaq for plotting
	buffers = []
	for n in range(nChannelsInData):
		buffers.append(circularNumpyBuffer(bufferLen, np.float64))
	
	#the x axis is just the number of points for now
	x = np.linspace(0, bufferLen, num=bufferLen)
	waitForData(read_end, stop)
	data = read_end.recv()#get the data
	if(nChannelsInData == 1):
		buffers[0].append(data)
	else:
		for i, buffer in enumerate(buffers):
			print(data)
			buffer.append(data[:,i])  #append it to the buffer
	
	#Start the plot
	fig = plt.figure()
	ax = fig.add_subplot(1, 1, 1)
	
	#set things up for live plotting
	cachedPlotData = setupLivePlot(ax, fig)

	#add a new plot line (works just like plt.plot)
	#another possibility would be plt.scatter
	lines = []
	for i, buffer in enumerate(buffers):
		line, = ax.plot(buffer.access(), x[:len(buffer)])
		lines.append(line)
	
	#keep updating the plot until the program stops
	while(not stop.is_set()):
		#if there is new data, update the x and y data of the plots
		if(read_end.poll()):
			data = read_end.recv()#get the data
			if(nChannelsInData == 1):
				buffer.append(data)	
			else:
				for i, buffer in enumerate(buffers):
					buffer.append(data[:,i])
			
			#send all the data (that now includes the new
			#data we recieved above ) to matplotlib. Do
			#this for every plot
			for line, buffer in zip(lines, buffers):
				line.set_ydata(buffer.access())
				line.set_xdata(x[:len(buffer)])

			#update the view
			updateLivePlot(cachedPlotData,ax, fig, lines)
			
		#give matplotlib time to check if the user has zoomed in 
		#or done other things with the interface
		plt.pause(0.000000000001)
```
***
### Complete example
```
import pydaq
import pydaq.plotThread as pdPlot

import numpy as np
import matplotlib.pyplot as plt

def plotFunct(read_end, stop):
    #this buffer is used to keep the last 10000 points
    #that have been send from the mydaq for plotting
    buffer = pdPlot.circularNumpyBuffer(10000, np.float64)
    
    #the x axis is just the number of points for now
    x = np.linspace(0, 10000, num=10000)
    lines = [] #stores the data all the lines
    pdPlot.waitForData(read_end, stop)
    data = read_end.recv()#get the data
    buffer.append(data[:,0])  #append it to the buffer
    
    #Start the plot
    fig = plt.figure()
    ax = fig.add_subplot(1, 1, 1)
    
    #set things up for live plotting
    cachedPlotData = pdPlot.setupLivePlot(ax, fig)

    #add a new plot line (works just like plt.plot)
    #returns a list of lines that were added we merge that with the existing lines
    lines += ax.plot(buffer.access(), x[:len(buffer)])
    
    #keep updating the plot until the program stops
    while(not stop.is_set()):
        #if there is new data, update the x and y data of the plots
        if(read_end.poll()):
            data = read_end.recv()#get the data
            buffer.append(data[:,0])
            
            #send all the data (that now includes the new
            #data we recieved above ) to matplotlib. Do
            #this for every plot
            lines[0].set_ydata(buffer.access())
            lines[0].set_xdata(x[:len(buffer)])

            #update the view
            pdPlot.updateLivePlot(cachedPlotData,ax, fig, lines)
            
        #give matplotlib time to check if the user has zoomed in 
        #or done other things with the interface
        plt.pause(0.000000000001)

if __name__ == '__main__':

    pd = pydaqmx.PyDAQ()

    #configure
    pd.setCustomPlot(plotFunct)
    pd.onlyAquire("myDAQ1/ai0", 
      samplerate=800, maxMeasure=2, minMeasure=-2,
      plot=True, saveData=True)

    pd.begin()
    pd.menu()
    pd.end()
```