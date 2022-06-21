Welcome to the _OptClim2_ wiki!
# What is OptClim?
OptClim is a software framework to run models to optimise parameters in the models. Models that include parametrised processes are commonplace. Among examples  in atmospheric modelling  are those representing  cloud processes – their formation and processes concerning both rain and reflection/radiation.   Parameters have ranges of possible values, and with OptClim these parameters can be tuned so models better represent past observations, and so can be projected forward with more confidence – e.g. to understand the impacts of the increasing CO2 concentrations on climate. 

![overview1JPG](https://user-images.githubusercontent.com/12187463/174880444-2b808fd5-4698-4cc7-b73b-f8d130295d14.JPG)

Development of OptClim 

The initial prototype of OptClim, termed OptClim1 was developed and used on the University of Edinburgh cluster Eddie.
OptClim2 was coded by Prof. Tett and this added functionality and reimplemented some of the bash scripts of OptClim1 in Python. 

This branch of GitHub was developed with support from eCSE to  enable use of OptClim2 on Archer2 with the MITgcm, CESM2 and UKESM models, with time available for the minimal redevelopment of code.

The OptClim2 workflow does the following: 
1. Run the optimiser script that assimilates all results to date and determines the next set of models to be run, with their corresponding parameter values. 
2. Queue an array of sequential jobs, one task for each of the models to be run.  These are in state “held” 
3. Queue a job to await completion of all the array tasks, to run the optimiser script again.  
4. Clone each model and modify their parameters 
5. Start each model, the model scripts including a “release command” for its array task, this being run on completion of the model. 
For each cloning, a “base model” is replicated – one already tested and amended so it interfaces with OptClim as described below. 

 