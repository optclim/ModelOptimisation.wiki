# Overview
This page presumes familiarity with UKESM.
It describes how OptClim2A was linked to an exemplar UKESM model, illustrating a pattern suited to other Rose/Cylc models.

UKESM climate models are defined by  and run using Rose/Cylc suites on PUMA. The rose/cylc servers are hosted on PUMATEST.

OptClim requires that a "base model" suite be cloned and modified. 
   - Cloning and runnning of a suite has to be done on PUMATEST, using Rose commands, due to the rose/cylc servers being hosted there.
   - The clone copies in prebuilt model executable(s).
   - Cloning and running is invoked after the optimisation algorithm on Archer2 has identified which runs with which parameters are wanted
   - We chose to modify the clone on Archer2, to amend parameter values,  nd so the cloned suite has a "prerun" task in its workflow that applies the parameter modifications to the suite.
   - for each model being run, as in all current OptCLim2A cases, a corresponding (usually serial) batch job exists and this generates the simulated observables after the run has completed
   - the base suite includes a post-run task that releases this serial job when the model itself has completed.

Communication between Archer2 and PUMATEST is constrained by security setup, and so we use a prototype service called GeosMeta - a database to which both Archer2 and PUMATEST and read and write.  Reading is by polling the database. Detail

# The example case run on Archer2
This is in /work/ 
## JSON file to set up the study. In addition to the setting of parameters and simobs (same for all models)
## 

# 