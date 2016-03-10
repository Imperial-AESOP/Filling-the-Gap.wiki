* algorithm: The algorithm to use for demand estimation. If put ”automatic”, the FG Analyzer will automatically choose the algorithm according to the monitoring data at run time
* timeStep: The time interval to execute the analysis
* dataHorizon: The horizon of data to be used. If put a single integer, such as 5, it means is will use the data generated from the last 5 hours. You can also give a range such as 13.08.10.2014-14.08.10.2014. The format is hour.day.monty.year.
* localDBIP: The IP of the local database
* reportDataFolder: The folder to keep the JSON data needed by the FG Reporter
* window: The window parameter for the common data format
* LQNFile: The path to the QoS model file
* PCMProcessorScaleFile: The path to the PCM model that determines the processor rate
* PCMDemandFile: The path to the PCM model that defines the resource demand
* PCMUsageModelFile: The path to the PCM model that defines the users
* ClassMapFile: The mapping file of job classes between LQN and PCM models
* ResourceMapFile: The mapping file of resources between LQN and PCM models