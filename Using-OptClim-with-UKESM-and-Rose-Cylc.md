# Overview
This page presumes familiarity with UKESM.
It describes how OptClim2A was linked to an exemplar UKESM model, illustrating a pattern suited to other Rose/Cylc models.

UKESM climate models are defined by and run using Rose/Cylc suites on PUMATEST. The rose/cylc servers are hosted on PUMATEST.

OptClim requires that a "base model" suite be cloned and modified, and in the case of UKESM this is as follows:
   - Cloning and running of a suite has to be done on PUMATEST, using Rose commands.
   - Cloning and running is invoked after the optimisation algorithm on Archer2 has identified which runs with which parameters are wanted
   - We chose to modify the clone on Archer2, to amend parameter values, and so the cloned suite has a "prerun" task in its workflow that applies the parameter modifications to the suite. This task also copies in prebuilt model executable(s).
   - For each model being run, as in all current OptCLim2A cases, OptClim sets up a corresponding (usually serial) batch job - this generates the simulated observables after the run has completed, and is part of the job synchronisation leading to the next run of the optimser.
   - the base suite includes a post-run task that releases this serial job when the model itself has completed.

Communication between Archer2 and PUMATEST is constrained by security setup, and so we use a prototype service called GeosMeta - a database to which both Archer2 and PUMATEST and read and write.  Reading is by polling the database. Detail on request.

A change in structure of OptClim2 is made for UKESM:
```

LOOP until converge or stop
   Run optimiser 
       Define models’ parameters 
       For each model 
           Clone 
           Modify  
           Submit Run 
   Use job dependencies to wait for completion of all model runs
```
 

When using Rose/Cylc when the run is invoked via Rose from PUMATEST, we needed looser coupling: 
```
LOOP until converge or stop
   Run optimiser to define models’ parameter sets 
   Send requests to PUMATEST to clone and run suites 
   Use job dependencies to wait for completion of all model runs
```
# The example case run on Archer2
The input files for OptClim comprise:
| element | function |
| ----- | ----- |
| top studies' directory in Archer2 | /work/n02/shared/mjmn02/OptClim/optclim2A/studies/UKESM |
| JSON to define the study | start_or7.json |
| base suite (run on PUMATEST) | held in GitHub, ModelOptimisation/Rose/roseSuites/base_um11atm |
| suite to manage the cloning (run on PUMATEST) | a2-puma-gm_3 |

The directories and files created by OptClim are
| role | location | notes |
| ---- | -------- | ----- |
| directory for the study | ./or7 | | 
| directory to connect each model run to OptClim | or7/yd001,2... | includes links to the corresponding Cylc job directory |
| directory to hold a new clones paramer values | yd00?/runParams.json | Generated from code called by the optimiser, in UKESM.py. These are read when the cloned suite starts so the modifications can be made to the rose suite config files.|
| Cylc directory for each model clone on Archer2 | /work/n02/n02/mjmn02/cylc_run/yj001_base_um11atm | | 
| Cylc directory polling on PUMATEST for requests for clones |  /work/n02/n02/mjmn02/a2-puma-gm_3 | |
| simobs for each run | yj00?/observations.json |

Note that this example is really to test the OptClim framework, to see that new parameters are managed for the cloned jobs etc. The simobs are very artificial, in these cases not even being derived from model output, but just by applying a factor to each parameter so a simobs called iau_nontrop_max_p_tst is derived from the iau_nontrop_max_p parameter value.

   
##  Outline of the base job
   ### optclim_prerun - runs on Archer2
```
copy bin files that copmrise the prexisting executables
run the script 
   ### optclim_postrun task - runs on Archer2 
```
Runs the script optclim_finished which releases the held array job for this run.
Set up a link to the location of the model output
Update the file "state"
``` 

# Additional installations for using UKESM in OptClim
## Currently users need to register to use GeosMeta
This is a workaround, hopefully just until new PUMA is available
## scripts use the python conda environment, /work/n02/shared/mjmn02/sw/conda/opt_1/bin
If users wanted their own, then the guidance on the installation page should be followed, and then 
