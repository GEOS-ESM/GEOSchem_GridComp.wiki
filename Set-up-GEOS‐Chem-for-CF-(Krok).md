The following command sequence can be used to set up a fresh CF experiment.
It relies on a customized version of GEOS v11.11.0 (a KROK release).
========================

### CHECK OUT THE CODE

git clone git@github.com:GEOS-ESM/GEOSgcm.git

cd GEOSgcm

git checkout  GCMv11.11.0+CFv2.1.0

mepo clone

### COMPILE

./parallel_build.csh -mepo -walltime 00:59:00 -q debug -account s1866 -no-tar -mil

Once finished, check the end of the log, for exit status 0:
tail -40 parallel_build.o*

### SET UP A NEW EXPERIMENT

cd install/bin

./geoschemchem_setup

  * Create a new c90 experiment
  * Vertical options 72-level and 91-level are currently being evaluated
  * Accepting the default answers ensures the experiment will run

## IN THE EXPERIMENT DIRECTORY
### FINISH THE SETUP

Copy in restart files   (to change resolution etc of exiting restarts, run install/bin/remap_restarts.py)

Generate cap_restart    (single line:  YYYYMMDD HHMMSS)

Edit CAP.rc     (set the END DATE, and the Segment length)

Edit gcm_run.j    (set the max run time, optional qos, etc)

A NOTE ABOUT NX/NY, ASSUMING c90

* 10x60   5 nodes, use 120 cpu's per node
* 10x108 10 nodes, use 108 cpu's per node
* 15x90  15 nodes, use  90 cpu's per node  (default)
* to change the NX NY values, along with number of nodes and procs per node, edit AGCM.rc and gcm_run.j

Note the HEARTBEAT should be 450 when using Bacmeister physics (72-levels)

To see the how many Discover nodes are allocated, idle, etc:   /home/mmanyin/bin/nodestats.bash

### RUN THE MODEL
sbatch gcm_run.j

### MISC
To plot memory usage after the run:   /home/mmanyin/bin/mem_plot.csh  <slurm_output_file>

Useful GEOS wiki:   https://github.com/GEOS-ESM/GEOSgcm/wiki

Notes about the K72 and K91 experiments run during Christmas week 2026:
  * Both experiments used a previous version of the GEOS-IT replay parameters
  * K91 used non-default values for these FastJX parameters-   LLFASTJX: 1201     FJX_EXTRAL_ITERMAX: 5
