Using OptClim2 with CESM - preliminary write-up to be further developed.

The background for using CESM with OptClim2 is as follows:
1. OptClim class CESM.py
- manages the cloning and settign of parameter values
- sets up the execution of the model

2. Internal workflow in CESM, https://esmci.github.io/cime/versions/ufs_release_v1.0/html/users_guide/workflows.html
    - This is expressed as SLURM dependencies, with serial or parallel jobs 
    - We have a non-standard workflow, that includes a postrun task specific to OptClim.

3. The base model - that used to make clones - is created from a script including that distinctive workflow's name.
${CIMEROOT}/scripts/create_newcase --case CASENAME --compset F2000climo --res f19_f19_mg17  \
                 --workflow optclim1 --walltime 00:20:00 --project ACCOUNT --queue=short

3. Cloning the base case to make a new case is simple - a CIME command included in an OptClim script for CESM that manages the setting of parameter values. It avoids the need to rebuild the model.

4. CESM uses namelists, but rather than editing these directly CESM provides  a file into which modifi9cations can eb written

The user sets up an OptClim study by defining parameter values, simobs etc as is always needed but other than specifying that CESM is the model to run, there is no added action, so long as the base case is set up as noted above.

An example is on ARCHER2
Directories/files in porting and in initial test:

| directory/file | purpose |
| -------------- | ------- |
​| /work/n02/shared/mjmn02/cesm/cases/Wa2 | workflow example with F2000 case  |
| /work/n02/shared/mjmn02/OptClim/optclim3/base/CESM/base1 | BASE_CASE: Recreation of above, built not run,.This is the initial base case for testing.  This should not be a clone. When clone to make eg. zd001 then subdirectory IN THIS base1 directory hold the run data. |

The file "lite_setup_for_cesm" just adds teh minimum envioronment definitions:

```

          # define CIME directory and the model name we are using
    export CIMEROOT="/work/n02/shared/mjmn02/cesm/CESM2.1.3/my_cesm_sandbox/cime"
    export CIME_MODEL="cesm"


```


