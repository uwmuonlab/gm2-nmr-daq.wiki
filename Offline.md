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

I've set up a crontab which checks for new raw data files every 20 minutes.  This should be fine for most cases, and if it isn't working letting me know.  If that's just not fast enough for you have a few options.

### Manual Option 1
I've added a button to the MIDAS run control page named 'Process Last Run' which will attempt to process the data from the most recent run that isn't in progress.

### Manual Option 2
The command line is your friend.  If you supply run numbers to the data processing script it goes for those runs immediately.  Be mindful though, if you run it without arguments it processes all new runs.

```bash
cd /home/newg2/Applications/gm2-nmr/offline
python scripts/crunch_runs.py [run1 run2 ...]
```

### Reprocess a Run
If it seems like something went wrong processing the run, you can force the computer to reprocess a run like this:

```bash
cd /home/newg2/Applications/gm2-nmr/offline
python scripts/reset_run_data.py [run1 run2 ...]
python scripts/crunch_runs.py [run1 run2 ...]
```
The first step erases metadata that was recorded about processing the data and the second steps reprocesses the runs.

### Under the Hood
The data processing scripts stores metadata about the procedure, so that later checks don't rerun the same programs.  For each step in the data processing it records a checksum for all input files and programs used.  If anything of these change when a full reprocess is triggered then it reruns the data processing routines, otherwise, the files are left as is.

#### Auto Crunching Process
The scripts are all in `gm2-nmr/offline/scripts`

1. cron - The crontab runs every 20 minutes and simply calls a bash script, auto_crunch.sh
1. auto_crunch.sh - This calls a python script, crunch_runs.py without any arguments
1. crunch_runs.py - Without any arguments the script tries to crunch anything new or uncrunched
  1. loads the metadata from the final dataset in `gm2-nmr/resources/data/crunched/.processing_metadata.json`
  1. determine the lowest run_number that hasn't yet been crunched
  1. double check all newer runs by calculating md5 checksums for dependent files
    1. the check sums are stored in a json file for each dataset called .processing_metadata.json
    1. up to the run before the current run
    1. get run attributes from the odb dumps (stored in resources/log/run_attributes.json)
  1. crunch runs
    1. check rome analyzers
    1. bundle data into shim dataset
    1. re-analyze the FID with full phase fit method

### Full Scans
The full scans are just a bunch of runs bundled together for convenience.  There is another python script to track these runs. To add a new set of runs defined as a full scan, try the following:
```
python scripts/update_full_scans.py add [run1 run2 ...]
```

This does not automatically bundle the scan though.  To do that (and check for changes that need to be incorporated for older scans) try:
```
python scripts/update_full_scans.py update
```