## Data Sets
I define several different data sets which are chained into a pipeline.  All directories/filenames are relative to the data directory `resources/data` in the following, and %05i is a proxy for the run number which is an integer padded to 5 digits.

### Raw Data
Three raw data files come out of each run on the DAQ.

1. `midas/run%05i.mid`
1. `midas/sc_run%05i.mid`
1. `root/platform_run_%05.root`

### Rome Data
We have 4 different ROME analyzers that convert MIDAS files into ROOT TTrees.

1. `rome/sc_tree_run%05i.root`
1. `laser_tree_run%05i.root`
1. `tilt_tree_run%05i.root`
1. `cap_tree_run%05i.root`

### Bundled Data
All of the ROOT data is then combined into a single file which then undergoes a complete re-analysis of the FIDs.

1. `shim/run_%05i.root`
1. `crunched/run_%05i.root`

### Special Runs
The current end point for most runs is the crunched file.  Full scans are picked out and bundled into a single file for convenience as well.

1. `full_scans/full_scan_run_%05i.root`

## Data Processing
The first step after getting the data is to pre-process it into one integrate dataset.  The full process would go like this:

```bash
cd <expt-dir>/offline/rome-analyzers/ctec
./midanalyzer.exe -i romeConfig.xml -r <run-num> -m offline -p 0 -q

cd <expt-dir>/offline/rome-analyzers/slowcont
./midanalyzer.exe -i romeConfig.xml -r <run-num> -m offline -p 0 -q

cd <expt-dir>/offline/rome-analyzers/sync_ext_ltrk
./midanalyzer.exe -i romeConfig.xml -r <run-num> -m offline -p 0 -q

cd <expt-dir>/offline/rome-analyzers/tilt
./midanalyzer.exe -i romeConfig.xml -r <run-num> -m offline -p 0 -q

cd <expt-dir>/offline
./bin/shim_data_bundler <run-num>

cd <expt-dir>/offline
./bin/recrunch_fids data/shim/run_<run-num>.root data/crunched/
```

Or in lieu of all that you can just use the python script in offline/src

```
python scripts/crunch_runs.py <run-num>
```

I've also added a script button to the ODB, so that the last run can be processed from the MIDAS run control page.

### Full Scans
The full scans are just a bunch of runs bundled together for convenience.  There is another python script to track these runs. To add a new set of runs defined as a full scan, try the following:
```
python scripts/update_full_scans.py add [run1 run2 ...]
```

This does not automatically bundle the scan though.  To do that (and check for changes that need to be incorporated for older scans) try:
```
python scripts/update_full_scans.py update
```