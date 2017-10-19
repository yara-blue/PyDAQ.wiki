end()

Stops all running tasks nicely by setting the special shared bool _stop_ to True. This causes all parallel PyDAQ and properly written Custom User functions to run their exit code and quit. For data generation all channels are set to 0V on exit. It is strongly recommended to always use end()

**Parameters**

None