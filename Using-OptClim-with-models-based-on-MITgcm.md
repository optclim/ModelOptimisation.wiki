# Overview
Documentation on routine (not in OptClim) running with MITgcm on Archer2 is at https://docs.archer2.ac.uk/research-software/mitgcm/.

An example of ECCOv4 being used in an illustrative study is:
 - /work/n02/shared/mjmn02/OptClim/optclim2A/studies/ecco/Exampdfols_TestRunKeep/
 - with the json file that defines the study being /work/n02/shared/mjmn02/OptClim/optclim2A/ModelOptimisation/ECCOv4/example_ecco_dfols.json

This uses 2 parameters just to illustrate the methods. That it is merely illustrative can be seen when you notice one is gravity!
MITgcm models are usually run in a directory called "run" with links to all input data and the executable itself, and the usual SLURM script to run the model.

The "base" model is the built but not yet run model upon which all OptClim runs are based - after copying and modification to parameters in namelists.

Each run is in its own directory under the study directory. 
In the example on Archer2 the study top directory is as given above, and within it:
- the json defines the study, including the prefix zd for each run directory
- the runs are in subdirectories zd001,2......
- results from each run are in zd???/observables.json 
- the directory jobOutput has the SLURM output files:
  - prefix PP: files from the array of jobs that create the simulated observables
  - prefix RE: 2nd and subsequent run of the optimiser in a job that initiates the next set of runs.


# Preparing a Study
## code the generation of simulated observables

## Add to the slurm script that runs the model
The "base" model which is copied for each instance of a model run under optClim will include the usual SLURM script.
After the srun, insert code to check that the model completed successfully and if so the insert a line that causes the "postProcess" script to generate simulated observbles.

# Notes for developers
## pytest