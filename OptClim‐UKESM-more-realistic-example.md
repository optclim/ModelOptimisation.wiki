# To use a new suite
see the existing base suites on PUMA, mjmn02
## single job (an NRUN with out CRUN)
example: base-db167.  This has the optclim tasks code included within it.
## NRUN with CRUNs
example: obase-db898 which currently runs for 15 months, 1 month per SLURM job, so each instance uses 15 cycles on Cylc.
```
/work/n02/shared/mjmn02/OptClim/optclim3/studies/UKESM_P2/898/UKESM_2.json
using base job:
        "referenceModelDirectory": "obase-db898",
and running the study in ./on
```
The suite.rc is more complex than the demo case as multiple cycles run.

# steps to take
See [demo example](https://github.com/optclim/ModelOptimisation/wiki/OptClim%E2%80%90UKESM:-demonstration) for the anatomy of the study
1. Run a routine model without OptClim. (st-db898 for example below)
2. COPy that suite on PUMA to make a new base suite: the one the optclim stuff is added into. (obase-db898)
3. Add to the base uite's rose-suite.config the environment variables 
```
diff st-db898/rose-suite.conf obase-db898/
81c81
< TASK_BUILD_UM=true
---
> TASK_BUILD_UM=false
94a95,98
> TASK_OPTCLIM=true
> OPT_SOURCE_SHARE='/work/n02/n02/mjmn02/cylc-run/st-db898/share/'
> OPTCLIM_RUNDIR='xxxx'
> OPTCLIM_PARAM_EDIT="/work/n02/shared/mjmn02/sw/conda/opt_4/bin/modeloptimisation2-create"
Noting that the BUILD is now false as we are reusing executables.

```
4. Into suite.rc add these variables, for example.
```
under the 
[runtime]
    [[root]]
        script = {{TASK_RUN_COMMAND}}
        env-script = "eval $(rose task-env)"
        [[[environment]]]
....
add the following:
           DATASHR=$CYLC_TASK_WORK_PATH/../../../share
            SRCSHR={{ OPT_SOURCE_SHARE }}
            OPTCLIM_RUNDIR={{ OPTCLIM_RUNDIR }}
            OPTCLIM_PARAM_EDIT={{ OPTCLIM_PARAM_EDIT }}
```
because:
DATASHR - is the destination for the reused execs

5. into suite.rc 
following obase-db898
```
under dependencies add  tasks to the INIT_GRAPH
        {% set INIT_GRAPH = ' ' %}

        {% if TASK_OPTCLIM %}
        {% set INIT_GRAPH = 'optclim_reuse => optclim_prerun => ' %}
        {% endif %}
```
6. into suite.rc, follow the relevant base example according to whether you have an NRUN or NRUN+CRUN suite to include
```
in CRUNS case, add the R1/$ after 
        [[[ {{EXPT_RESUB}} ]]]
            graph = {{ RESUB_GRAPH }}

add this:
        [[[ R1/$ ]]]
            graph = "housekeeping => optclim_postrun"
```
In NRun case, add optclim_postrun to the INIT_GRAPH, as in the demonstration suite

7. unless you already have explicit code for optclim_* in the suite.rc you copied, then add to your suite directory:
```
cp ~mjmn02/roses/obase-db898/optclim_tasks.rc .
```
and in suite.rc in the tasks list, after housekeeping add the include line below.
```
   [[housekeeping]]
        inherit = RUN_MAIN, HOUSEKEEP_RESOURCE
%include optclim_tasks.rc
```

You can now check the base suite by:
```
cd ~/roses/your-suite-name
rose suite-run -l
cylc graph your-suite-name
```

Once it is set up, and the json file exists then run the study as described elsewhere with runAlgorithm.py

When the model has run to completion, as with one based on obase-db898 you will see log files in the cylc directory such as:
```
cd /home/n02/n02/mjmn02/cylc-run/on011_obase-db898/log/job
ls -ltr
total 16K
drwxr-sr-x 4 mjmn02 n02 4.0K Apr 17 13:27 20110901T0000Z
drwxr-sr-x 4 mjmn02 n02 4.0K Apr 17 14:07 20111001T0000Z
drwxr-sr-x 4 mjmn02 n02 4.0K Apr 17 14:52 20111101T0000Z
drwxr-sr-x 3 mjmn02 n02 4.0K Apr 17 14:58 20111130T2359Z
```
The first three are the final cycles of the model, the 4th and last of these is the final task that runs optclim_postrun.

