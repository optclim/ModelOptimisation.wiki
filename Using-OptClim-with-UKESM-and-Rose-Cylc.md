# Overview
This page presumes familiarity with OptClim concepts and UKESM. ([Tutorial from NCAS](https://ncas-cms.github.io/um-training/useful-information.html))
It describes how OptClim2 was linked to an exemplar UKESM model. 

UKESM climate models are defined by and run using Rose/Cylc suites  and are served from PUMA2. 

OptClim requires that a "base model" suite be cloned, modified then run.

In the case of UKESM this is as follows:
   - Cloning and running of a suite has to be done on PUMA2, using Rose commands
   - The Rose commands are invoked from ARCHER2 by ssh onto puma2.

Puma2 is used as a server to cause a model to run. 

Parameter values have to be modified.  These are held in config files of each cloned model, and are edited on Archer2 by a "prerun" task inserted in the model's Rose suite. This is one of 3 tasks that are added to the Rose suite of each model that is run. The set are:
1. optclim_preuse: previously built binaries are copied for each model instance to avoid rebuild of each instance.
2. optclim_prerun: amends the parameters held in the Rose suite's config files
3. optclim_postrun: when the model has run to completion this executes - its effect is to release a held job that calculates simulated observables.

 SLURM is used by OptClim as follows:
   - via Rose/Cylc to cause the models to run 
   - For each model being run, as in all current OptClim2A cases, OptClim sets up a corresponding (usually serial) batch job - this generates the simulated observables after the run has completed, and is part of the job synchronisation leading to the next run of the optimser. There is an array of such jobs, one for each instance of the model, as defined and set up by OptClim. The base suite includes a post-run task that releases this serial job when the model itself has completed.
   - On completion of the array of post-run jobs, the optimiser is run once more to generate the next set of runs.

The Python runAlgorithm.py initiates each set of runs, after assessing the simulated observations of already completed runs.

The demo example is described below, and then steps for a new user to replicate it are given.
It is suggested that you look at teh one already run, and then try to replicate it.

# Overview of a demo example
```

runAlgorithm.py ex3_start.json  > trace.txt 2>&1 &
```
The input/setup files for OptClim comprise, in a test example:
| element | function |
| ----- | ----- |
| top studies' directory in Archer2 |/work/n02/shared/mjmn02/OptClim/optclim2A/studies/UKESM_P2 |
| JSON to define the study | ex3_start.json |
| base suite | defined in the json,"study": "referenceModelDirectory":"base-db167" |

Note the base suite, as well as each clone, is held on puma 2 in ~/roses

The directories and files created by OptClim are
| role | location | notes |
| ---- | -------- | ----- |
| directory for the study | ./ex3 | | 
| interface directory to connect each model run to OptClim | ex3/ea001,2... | includes links to the corresponding Cylc output data |
| file to hold a new clones' parameter values | ea00?/runParams.json | Generated from code called by the optimiser, in UKESM.py. These are read when the cloned suite starts so the modifications can be made to the rose suite config files.|
| simobs for each run | ea00?/observations.json |  |
| json file with parameters and simobs collated | ex3_start_final.json | |

Note that this example is really to test the OptClim framework. The simobs are very artificial, in these cases not even being derived from model output, but derived from each parameter so a simobs called iau_nontrop_max_p_tst is derived from the iau_nontrop_max_p parameter value. 

After a few runs (an initial set of 3, then a 4th run) the ...final.json file includes:
```
...         "targets": {
        "comment": "Observed targets for optimisation. Should include constraint value.",
        "comment_UKESM": "default run values less a bit",
        "iau_nontrop_max_p_tst": 40000.0,
        "diagcloud_qn_compregimelimit_tst": 20
    },
...
 "standardModel": {
        "SimulatedValues": {
            "comment": "Values from default run -- used for display",
            "iau_nontrop_max_p_tst": 40000.0,
            "diagcloud_qn_compregimelimit_tst": 20
        }
    },
    "costd": {
        "ea001": 268700.5769104339,
        "ea002": 219952.6354286304,
        "ea003": 268700.5768846063,
        "ea004": 171204.6939543423,
        "ea005": 2.976319289236364,
        "ea006": 1.9036052185533093e-10
    },
    "bestEval": "ea006",
    "parameters": {
        "iau_nontrop_max_p": {
            "ea001": 420000.0,
            "ea002": 351060.0,
            "ea003": 420000.0,
            "ea004": 282120.00000000006,
            "ea005": 39999.999874744695,
            "ea006": 40000.00000000027
        },
        "diagcloud_qn_compregimelimit": {
            "ea001": 28.0,
            "ea002": 28.0,
            "ea003": 26.020000000000003,
            "ea004": 27.99999999853747,
            "ea005": 24.209151102927052,
            "ea006": 19.999999999999996
        }
    },
    "simObs": {
        "iau_nontrop_max_p_tst": {
            "ea001": 420000.0,
            "ea002": 351060.0,
            "ea003": 420000.0,
            "ea004": 282120.00000000006,
            "ea005": 39999.999874744695,
            "ea006": 40000.00000000027
        },
        "diagcloud_qn_compregimelimit_tst": {
            "ea001": 28.0,
            "ea002": 28.0,
            "ea003": 26.020000000000003,
            "ea004": 27.99999999853747,
            "ea005": 24.209151102927052,
            "ea006": 19.999999999999996
        }

```

The parameters generated by the runAlgorithm.py are held in files runParams.json, and are then applied to the atmos suite config file, from which they are passeed (by the UM code) into the namelist. So if two such runs' namelists are compared:
```
exa1> diff xa003/my_cylc_link/ATMOSCNTL xa004/my_cylc_link/ATMOSCNTL
4c4
....
273c273
< diagcloud_qn_compregimelimit=26.020000000000003,
---
> diagcloud_qn_compregimelimit=27.99999999853747,
278c278
< iau_nontrop_max_p=420000.0,
---
> iau_nontrop_max_p=282120.00000000006,
```


##  Outline of the base job
This is held on puma2 where it is cloned for each run.  It comprises a standard UKESM suite (atmos only run) with the following amendments.
### suite.rc - defines variables for the suite
This is also replicated for each model, and has two template fields (to be avoided in near future with rose options to override env variables, --define-suite):

| wwww | name of the study |
| yyyy | model name in OptClim (e.g. zd001) |

These fields are replaced by the script that clones this base job.

The definitions in the base job config file, added due to OptClim, are the following:
'''
$ grep OPT rose-suite.conf 
TASK_OPTCLIM=true
OPT_SOURCE_SHARE='/work/n02/n02/tetts/cylc-run/u-db167/share/'
OPTCLIM_RUNDIR='xxxx'
OPTCLIM_PARAM_EDIT="/work/n02/shared/mjmn02/sw/conda/opt_4/bin/modeloptimisation2-create"
'''
where
| variable | purpose | value |
| -------- | ------- | ----- |
| OPT_SOURCE_SHARE | location of the preexisting executables | '/work/n02/n02/tetts/cylc-run/u-db167/share/' |
| OPTCLIM_RUNDIR | run directory, the cloning script replaces the xxxx by the cloned suite name | 'xxxx' |
| OPTCLIM_PARAM_EDIT | python utility,  explained further below |  "/work/n02/shared/mjmn02/sw/conda/opt_4/bin/modeloptimisation2-create" |

### Cylc scheduling graph
This is the sequence of tasks run from Cylc for each model:
```
optclim_reuse => optclim_prerun => recon => atmos => optclim_postrun 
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

The main purpose of the state file is to allow recognition of the models that need to be cloned and run.

## on Archer2
  -  scripts use the python conda environment, /work/n02/shared/mjmn02/sw/conda/opt_4/bin 
 - BUT If users wanted their own, then the guidance on the installation page should be followed, and then (on archer2) 
Then 
cd $OPTCLIMTOP/../pre_puma2/ModelOptimisation2
```
python setup.py develop
```
However, note that if instead of the usual install, the "develop" command is used then, according to https://python-packaging-tutorial.readthedocs.io/en/latest/setup_py.html, new parameters can be added to the python module without reinstalling.

## On puma2
 - See notes below:  either Install the archer2 branch of this repository, but only the directory tree under ModelOptimisation/Rose is used on PUMA2
 - Or use the mjmn02 code
 - And whichever. check your .bash_profile and .bashrc are as noted below.
 - to be able to use the cycl gscan and gcylc applications, enable X when connecting to ARCHER2 and then on to PUMA2
![image](https://github.com/optclim/ModelOptimisation/assets/12187463/ba884f06-ea54-4dd2-960f-3851cb4a36c8)

 
# Adding parameters for use by OptClim
At present this entails setting up your own python environment so you can make amendments for the parameters you are using by:
1. adding to the study's JSON file: for each parameter, its range and default value (that typically used), and initial value for OptClim 
2. amending the UKESM.py in $OPTCLIMTOP/OptClimVn2/UKESM.py - the OptClim2 code that manages parameter definitions, and also....
3. amending ModelOptimisation2/UKESM.py (different file to the one just above! This is the new way to manage parameters used for UKESM).

# Starting a run.

- Setup suites as described above
On archer2, in study's top directory with the json config:
```
runAlgorithm.py ex3_start.json > trace.ex3 2>&1 &
```
- Make the template's prefix for jobs (in the json) unique otherwise there can be confusion in the cylc runs.
- wait a few minutes before worrying then on ARCHER2:
```
squeue -u mjmn02 -l
Thu Mar 28 15:58:30 2024
             JOBID PARTITION     NAME     USER    STATE       TIME TIME_LIMI  NODES NODELIST(REASON)
           6084151    serial    REST3   mjmn02  PENDING       0:00     20:00      1 (Dependency)
     6084150_[1-5]    serial    PPST3   mjmn02  PENDING       0:00     20:00      1 (JobHeldUser)
```

- On PUMA2,  "cylc scan" or "cylc gscan & " shows all current suites; right click on one to see its progress with gcylc
![image](https://github.com/optclim/ModelOptimisation/assets/12187463/22745067-cdc9-4379-b4d7-dcc5ac3a7ca7)

- On Archer2, "squeue -u $USER -l" shows jobs in the queue. The first to be set up will be:
  -- with prefix RE, the array of jobs corresponding to each run, held until it is released by the postrun script, using optclim_finished
  -- with prefix PP the "postprocessing job" released on completion of the array, and this reruns the optimisation code.
- to stop a study, on PUMA2 "cylc stop suitename"
 
Note the cylc server polls, with a quite slow cycle, so do not expect real-time updates to the gui of a suite nor quick changes in the SLURM job queue.

# Notes for developers
## set up environment on archer2

```
export OPTCLIMTOP=/work/n02/shared/mjmn02/OptClim/optclim3/ModelOptimisation
export PATH=/work/n02/shared/mjmn02/sw/conda/opt_1/bin/:$OPTCLIMTOP/tools:$PATH

export PYTHONPATH=$OPTCLIMTOP:$OPTCLIMTOP/OptClimVn2:$PYTHONPATH

export OPT_ROSE=/work/n02/shared/mjmn02/OptClim/optclim3/ModelOptimisation/Rose
export OPT_UKESM=/work/n02/shared/mjmn02/OptClim/optclim3/ModelOptimisation/UKESM

## Generating simulated observables
An array job is created for each model instance, by the OptClim framework in config.py.
It is released when the postrun task in the model suite is run, calling optclim_finished in that runs's interface directory, ea001/2/.

The json config file for the study specifies the name of a shell script that is called from this array job.

In a PP… output from an array job creates output in studydir/jobOutput/PP.... out

The specified user script:
 - sets its environment
 - calls (usually) a python script to generate the simulated observables, put in observables.json (unless otherwise specified in the config file)

It is run in the model interface directory (such as ea001 ) 

Arguments are:
- json config filepath for the study
- filename , usually observables.json (maybe superfluous to define this, but we do)

Inputs:
 - In  the interface directory , e.g. /work/n02/shared/mjmn02/OptClim/optclim2A/studies/UKESM_P2/ex3/ea005 exists a symlink to the cylc suite's history directory, in which data derived by the model are held.

Outputs:
 - simulate observables in the file whose name was specified in the arguments 9observables.json typically)

Once all such array jobs are run, then the runAlgorithm is executed, this from a further serial job which was also set up with the relevant dependencies by OptClim

OptClimVn2/UKESM.py:306
        pumacmd="/home/n02/n02/mjmn02/dev/ModelOptimisation/Rose/onPUMA/launchArun.sh"
        cloneCmd="ssh puma2 %s %s %s \n" %(pumacmd,self.dirPath,self.refDirPath())
        subout=subprocess.check_output(cloneCmd, shell=True)  # submit the script
```
 # if not using the mjmn02 code on puma2 (should be ok!) need to fix the hard coded file path - bug 3 in this github project... 
 # need base job on puma2, suite name in the json of the study.
```
"study": {
    "comment": "Parameters that specify the study. Used by framework and not by optimisation routines",
    "referenceModelDirectory": "base-db167",
```

# to stop a suite
on archer2, kill jobs

on puma2:



