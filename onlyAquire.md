Configure the mydaq to aquire signals only, this function requires only one argument either a list of inputchannels as strings or a strings one inputchannel. 

For the mydaq the available input channels are: myDAQ1/ai1 and myDAQ1/ai0

Optionally the samplerate, maxMeasurable voltage and minMeasurable
voltage van be set as keyword arguments. MaxMeasure and minMeasure 
can be passed as a single number, in which case the value is applied 
to both all if there are multiple. 
Or (when there are multiple input channels) as a list.
		
A closer range between max and min measurable voltages gives a smaller error in the measurements.

Examples:
`
pd.onlyAquire(["myDAQ1/ai1", "myDAQ1/ai0"])
pd.onlyAquire("myDAQ1/ai1")
pd.onlyAquire(["myDAQ1/ai0"]) #this form is also accepted
pd.onlyAquire("myDAQ1/ai1", samplerate=1000, maxMeasure=[10,10], minMeasure=[-10,-10])
pd.onlyAquire("myDAQ1/ai1", samplerate=1000, maxMeasure=10, minMeasure=-10)
`