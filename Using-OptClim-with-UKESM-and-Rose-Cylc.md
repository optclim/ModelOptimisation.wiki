# Overview
This page presumes familiarity with UKESM.
It describes how OptClim2 was linked to an exemplar UKESM model, illustrating a pattern suited to other Rose/Cylc models.

UKESM climate models are defined by and run using Rose/Cylc suites on PUMATEST. The rose/cylc servers are hosted on PUMATEST.

OptClim requires that a "base model" suite be cloned and modified, and in the case of UKESM this is as follows:
   - Cloning and running of a suite has to be done on PUMATEST, using Rose commands.
   - Cloning and running is invoked after the optimisation algorithm on Archer2 has identified which runs with which parameters are wanted
   - We chose to modify the clone on Archer2, to amend parameter values, and so the cloned suite has a "prerun" task in its workflow that applies the parameter modifications to the suite. This task also copies in prebuilt model executable(s).
   - For each model being run, as in all current OptCLim2A cases, OptClim sets up a corresponding (usually serial) batch job - this generates the simulated observables after the run has completed, and is part of the job synchronisation leading to the next run of the optimser.
   - The base suite includes a post-run task that releases this serial job when the model itself has completed.

Communication between Archer2 and PUMATEST is constrained by security setup, and so we use a prototype service called GeosMeta - a database to which both Archer2 and PUMATEST can read and write.  Reading is by polling the database. [Further Detail](https://github.com/optclim/ModelOptimisation/wiki/The-role-of-GeosMeta-with-OptClim2-for-UKESM)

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
The input/setup files for OptClim comprise:
| element | function |
| ----- | ----- |
| top studies' directory in Archer2 | /work/n02/shared/mjmn02/OptClim/optclim2A/studies/UKESM  |
| JSON to define the study | start_or7.json |
| base suite (run on PUMATEST) | held in GitHub, ModelOptimisation/Rose/roseSuites/base_um11atm |
| "outer loop"   - suite to manage the cloning (run on PUMATEST) | a2-puma-gm_3 |

The directories and files created by OptClim are
| role | location | notes |
| ---- | -------- | ----- |
| directory for the study | ./or7 | | 
| directory to connect each model run to OptClim | or7/yd001,2... | includes links to the corresponding Cylc output data |
| file to hold a new clones parameter values | yd00?/runParams.json | Generated from code called by the optimiser, in UKESM.py. These are read when the cloned suite starts so the modifications can be made to the rose suite config files.|
| Cylc directory for each model clone on Archer2 | /work/n02/n02/mjmn02/cylc_run/yj001_base_um11atm | | 
| Cylc directory polling on PUMATEST for requests for clones |  /work/n02/n02/mjmn02/a2-puma-gm_3 | |
| simobs for each run | yj00?/observations.json | |

Note that this example is really to test the OptClim framework, to see that new parameters are managed for the cloned jobs etc. The simobs are very artificial, in these cases not even being derived from model output, but just by applying a factor to each parameter so a simobs called iau_nontrop_max_p_tst is derived from the iau_nontrop_max_p parameter value. 

## Outline of the outer Rose-Cylc workflow that causes the cloning - runs on  PUMATEST
All these tasks - and probably this entire suite - will be removed/replaced when PUMATEST is replaced by PUMA@ARCHER2.
It is these that use GeosMeta as described on [wiki page.](https://github.com/optclim/ModelOptimisation/wiki/The-role-of-GeosMeta-with-OptClim2-for-UKESM)

### Environment set for the suite in rose.config 

| Name | Purpose |
| ---- | ------  |
| OPT_JSON_TEMPLATE | On Archer2  - the JSON to be used for the study, but with "XSTUDYNAMEX" text where the study name would be. Makes for easy reuse of a JSON file. |
| OPT_STUDY_PARENT | the directory in which a new study is to be created and run |
| OPT_GET_RUNS | the utility on Archer2 that finds runs in the state requiring cloning  (those defined by the runAlgorithm) |
| OPT_EXEDIR_SUITE | the suite from which executables are copied in cloned jobs. |

The user will:
- amend the paths to their own working directories. (/home.... are on PUMATEST)
- set their study directory and name

```
CYLC_VERSION='7.8.7'
ROSE_VERSION='2019.01.3'
HPC_ACCOUNT='n02-optclim'
HPC_HOST='login.archer2.ac.uk'
HPC_USER='mjmn02'
GEOSM_SETUP_A2='/work/n02/shared/mjmn02/geosmeta/GeosMetaClient_python/clientpy3/clientEnv.sh'
GEOSM_SETUP_PUMA='/home/mjm/dev/GeosMetaClient_python/clientpy3/clientEnv.sh'
OPT_SETUP_A2='/home/n02/n02/mjmn02/setup_optclim2.sh'
OPT_PUMA_BIN='/home/mjm/dev/ModelOptimisation/Rose/onPUMA'
OPT_GET_RUNS='/work/n02/shared/mjmn02/OptClim/optclim3/ModelOptimisation/Rose/checkruns/bin/getOptClimRun.py'
OPT_SEND_RUNS='/work/n02/shared/mjmn02/OptClim/optclim3/ModelOptimisation/Rose/geosm/gmopt_clone_request.py'
OPT_PUMA_RECV_AND_CLONE='/home/mjm/dev/ModelOptimisation/Rose/geosm/gmopt_accept_req.py'
OPT_JSON_TEMPLATE='/work/n02/shared/mjmn02/OptClim/optclim3/ModelOptimisation/UKESM/ex1_ukesm_dfols.json'
OPT_EXEDIR_SUITE='u-cl132'
OPT_BASE_SUITE='base_um11atm'
OPT_STUDY_PARENT='/work/n02/shared/mjmn02/OptClim/optclim3/studies/UKESM'
OPT_STUDY_DIR='/work/n02/shared/mjmn02/OptClim/optclim3/studies/UKESM/or7'
OPTCLIM_STUDY='or7'
```

###Schedule of tasks
- Runs task startopt to begin OptClim on Archer2
- Loops periodically to 
   -- get requests for clones from Archer2
   -- clone the base job
```
    [[dependencies]]
        [[[R1]]]
             graph = startopt
        [[[PT30M]]]
             graph = sendreq[-PT30M] => getreq => sendreq 
```

There is duplication that should be removed in further development startopt and sendreq tasks.

 
### Startup task, startopt - runs on Archer2
- sets up OptClim and GeosMeta client environments
- sets up the new study's JSON file by editing the template.
- runs python runAlgorithm.py, the OptCLim top script that identifies clones to be made
- Runs a utility to find models that have yet to be cloned, as defined in runAlgorithm

### sendreq task - runs on Archer2
- sets up OptClim and GeosMeta client environments
- Runs a utility to find models that have yet to be cloned, as defined in runAlgorithm
- Enters in GeosMeta the requests for these models to be cloned (sending a message in effect)
- changes he state of the requested models (in the RUNDIR) to QUEUED.

### getreq task - runs on PUMATEST
 - receives requests from GeosMeta (changing their status in GeosMeta to avoid repetition)
 - runs a script to clone 
  
##  Outline of the base job
This is cloned for each run and comprises a standard UKESM suite (atmos only run) with the following amendments.
### suite.rc - defines variables for the suite
This is also replcated for each model, and has two template fields:
| wwww | name of the study |
| yyyy | model name in OptClim (e.g. zd001) |
These fields are replaced by the script that clones this base job.

The definitions in the base job config file, added due to OptClim, are the following:

| variable | purpose | value |
| -------- | ------- | ----- |
| OPT_SOURCE_SHARE | location of the preexisting executables | '/work/n02/n02/mjmn02/cylc-run/u-cl132/share/' |
| OPT_STUDY_PARENT | top directory on Archer2 in which the study and all subdirectories for models are created | /work/n02/shared/mjmn02/OptClim/optclim3/studies/UKESM'|
| OPTCLIM_STUDY_DIR | directory in which the study will be created | '/work/n02/shared/mjmn02/OptClim/optclim3/studies/UKESM/wwww' |
| OPTCLIM_STUDY | template field for them study name | 'wwww' |
| OPTCLIM_RUNDIR | run directory | '/work/n02/shared/mjmn02/OptClim/optclim3/studies/UKESM/wwww/yyyy' |
| OPTCLIM_RUN | run name | 'yyyy' |

### Cylc scheduling graph
This is the sequence of tasks run from Cylc for each model:
```
optclim_prerun => recon => atmos => optclim_postrun 
```

### optclim_prerun - runs on Archer2
```
copy bin files that comprise the prexisting executables
run the script to amend parameters
```
### optclim_postrun task - runs on Archer2 
```
Runs the script optclim_finished which releases the held array job for this run.
Set up a link to the location of the model output
Update the file "state" to "finished"
``` 

The main purpose of the state file is to allow recognition of hte models that need to be cloned and run.

# Additional installations for using UKESM in OptClim
## to use GeosMeta
 This is a workaround, hopefully just until new PUMA is available.
 - register to use GeosMeta, requesting support from 
 - install and configure the GeosMeta client on both archer2 and PUMATEST

## on Archer2
  -  scripts use the python conda environment, /work/n02/shared/mjmn02/sw/conda/opt_1/bin 
 - BUT If users wanted their own, then the guidance on the installation page should be followed, and then (on archer2) also  download repository ModelOptimisation2 and in its top directory
 ```
python setup.py install
```
## On PUMATEST
 - Install the archer2 branch of this repository, but only the directory tree under ModelOptimisation/Rose is used on PUMATEST.
 - install and configure the GeosMeta client -

# Adding parameters
At present to add a new parameter entails:
1. adding the parameter, its range and default value (that typically used), and initial value for OptClim to the study's JSON file
2. amending the UKESM.py
3. amend ModelOptimisation2 and then reinstall the ModelOptimisation2  - noting at this point you would need your own python environment.

# Starting a run.

- check Gesometa is running (_cd )
- Setup suites as described above
- Make the template's prefix for jobs (in the json) unique otherwise there can be confusion in the cylc runs.

Rose suites are held in the ~/roses directory on PUMATEST. To run this test  example:
```
cd a2-puma-gm_3
rose suite-run
```

- the rose graphical interface opens: this does not show the model suites, just the outer loop. (File->"open another suite" is an easy way to see the suites for your models; "Control-> poll all " updates the gui for the tasks in a suite)
- On Archer2, "squeue -u $USER -l" shows jobs in the queue. The first to be set up will be:
  -- with prefix RE, the array of jobs corresponding to each run, held until it is released by the postrun script, using optclim_finished
  -- with prefix PP the "postprocessing job" released on completion of the array, and this reruns the optimisation code.
- the model completes quickly so is not always caught by the squeue, but here is an example:
```
             JOBID PARTITION     NAME     USER    STATE       TIME TIME_LIMI  NODES NODELIST(REASON)
           1928671    serial    REor9   mjmn02  PENDING       0:00     20:00      1 (Dependency)
     1928669_[1-3]    serial    PPor9   mjmn02  PENDING       0:00     20:00      1 (JobHeldUser)
           1928782    serial a2-puma-   mjmn02  RUNNING       0:03     20:00      1 dvn01
           1928775  standard ym002_ba   mjmn02 COMPLETI       0:35     20:00      1 nid003416
           1928780  standard ym001_ba   mjmn02  RUNNING       0:10     20:00      1 nid005090
           1928776  standard ym003_ba   mjmn02  RUNNING       0:15     20:00      1 nid003688
```
- wait for a few minutes (5 or so) and then check on pumatest ~/roses and in this case three new rose suites will be created.
- to stop a study, on PUMATEST "cylc stop suitename"
 
Note the cylc server polls, with a quite slow cycle, so do not expect real-time updates to the gui of a suite nor quick changes in the SLURM job queue.





