# Overview
This page presumes familiarity with UKESM.
It describes how OptClim2A was linked to an exemplar UKESM model, illustrating a pattern suited to other Rose/Cylc models.

UKESM climate models are defined by and run using Rose/Cylc suites on PUMATEST. The rose/cylc servers are hosted on PUMATEST.

OptClim requires that a "base model" suite be cloned and modified, and in the case of UKESM this is as follows:
   - Cloning and running of a suite has to be done on PUMATEST, using Rose commands.
   - Cloning and running is invoked after the optimisation algorithm on Archer2 has identified which runs with which parameters are wanted
   - We chose to modify the clone on Archer2, to amend parameter values, and so the cloned suite has a "prerun" task in its workflow that applies the parameter modifications to the suite. This task also copies in prebuilt model executable(s).
   - For each model being run, as in all current OptCLim2A cases, OptClim sets up a corresponding (usually serial) batch job - this generates the simulated observables after the run has completed, and is part of the job synchronisation
   - the base suite includes a post-run task that releases this serial job when the model itself has completed.

Communication between Archer2 and PUMATEST is constrained by security setup, and so we use a prototype service called GeosMeta - a database to which both Archer2 and PUMATEST and read and write.  Reading is by polling the database. Detail on request.

# The example case run on Archer2
  This is in /work/n02/shared/mjmn02/OptClim/optclim2A/studies/UKESM/or7
  - JSON file to set up the study. (In the example /work/n02/shared/mjmn02/OptClim/optclim2A/studies/UKESM/start_or7.json). In addition to the setting of parameters and simobs (same for all models, see the Home page)
  - Rose/cylc suite to run optclim for the first time, then poll on PUMATEST to receive requests for clones of a model
    -- this includes, in    , the specification of:

# 