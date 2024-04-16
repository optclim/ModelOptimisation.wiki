
## on Archer2
  -  scripts use the python conda environment, /work/n02/shared/mjmn02/sw/conda/opt_4/bin 
 - BUT If users wanted their own, then the guidance on the installation page should be followed, and then (on archer2) add the code that modifies parameters, from the development package as below.
Then 
copy  /work/n02/shared/mjmn02/OptClim/optclim3/ModelOptimisation/UKESM/ModelOptimisation2 to your own directory (or if you cloned github, have your own version already)
```
python setup.py develop
```
However, note that if in the above instead of the usual install, the "develop" command is used then, according to https://python-packaging-tutorial.readthedocs.io/en/latest/setup_py.html, new parameters can be added to the python module without reinstalling.

## On puma2
 - See notes below:  either Install the archer2 branch of this repository, but only the directory tree under ModelOptimisation/Rose is used on PUMA2
 - Or use the mjmn02 code
 - And whichever. check your .bash_profile and .bashrc are as noted below.
 - to be able to use the cycl gscan and gcylc applications, enable X when connecting to ARCHER2 and then on to PUMA2
![image](https://github.com/optclim/ModelOptimisation/assets/12187463/ba884f06-ea54-4dd2-960f-3851cb4a36c8)

 