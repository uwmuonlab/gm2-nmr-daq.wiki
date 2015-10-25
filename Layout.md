## The Experiment

The gist is that code for acquiring data and online monitor goes in online, code for data post-processing and analysis goes into offline, anything binary, i.e., stuff that should not be under git version control goes in resources, and shared code and utilities go into common.  Put new code wherever seems most appropriate.

```
├── common - shared code, config, scripts
│   ├── .expt-env - defines which frontends to run
│   ├── bin - symlinks to the frontend/analyzer executables
│   ├── config - frontend json files (fnal/*.json)
│   └── submodules - other git subprojects
│       ├── fast-daq-core - a lot of frontend code for shim_platform
│       ├── gm2-field-core - start of field analysis framework
│       └── mhelper - MIDAS utilities under development
├── offline
│   ├── bin
│   ├── build
│   ├── config -> ../common/config
│   ├── core -> ../common/submodules/gm2-field-core
│   ├── data -> ../resources/data
│   ├── Makefile
│   ├── rome-analyzers
│   └── src
├── online
│   ├── analyzers - online analyzers, only an_online_monitor runs
│   ├── bin - MIDAS experiment control scripts daq_restart.sh, etc.
│   ├── frontends - other frontends, laser_tracker, shim_plaform
│   ├── mscb - scs2000 frontend
│   └── www - a few html files for online displays
└── resources
    ├── data - various datasets
    ├── history - dumps of the odb and config files for each run
    └── log - MIDAS log messages and runlog
```

## More Detail
The DAQ structure is based on previous MIDAS experiments with a few tweaks to the in the mix.  One of the reasons for the restructure is to facilitate version control of the entire experiment directory.

###Folder Structure
I put these into `~/Applications/<expt-name>` but they can really go anywhere.
*  online
*  offline
*  common
*  resources

####online
This folder is generally for utilities that are associated with the DAQ during the data taking process and run control. Mine contains the 3 folders
* bin - filled with start/stop scripts
* frontends - contains code + executable MIDAS front-ends
* www - contains html pages that will be linked to in the ODB

####offline
This is for manipulation of data offline.  It hasn't been used much yet, so it's not a immature design.
* studies

####common
The directory for things used by analyzers.
* .expt-env - important, experiment specific variables
* config - directory filled with config files used by the DAQ
* analyzers - used both online/offline so it lives here and gets symlinked
* scripts - utility scripts for things like resetting the ODB

####resources
A directory containing all the binary data.  This is the only folder that does not go under version control (although git-lfs could change that for some of the data, like odb).  This directory also contains all the MIDAS SHM chunks.
* data
* elog
* history
* log
* backups

###Important Files

####/etc/exptab
MIDAS needs to know about the experiment, so define it here with a line like
`<expt-name> <expt-dir> <expt-user>`
for instance my experiment current has
`gm2-nmr /home/newg2/Applications/gm2-nmr/resources newg2`
`simple-daq /home/newg2/Applications/simple-daq/resources newg2`


####.expt-env
Contains lots of experiment specific environment variables, for instance:

```bash
#!/bin/bash
# Store some useful experiment specific variables that are used by
# scripts in one place

export EXPT='gm2-nmr'
export EXPT_IP='nmr-daq'
export EXPT_DIR='/home/newg2/Applications/gm2-nmr'
export MSERVER_PORT='7070'
export MHTTPD_PORT='8080'

export EXT_IP=(
)

export MIDAS_UTIL=(
    'mserver'
    'mhttpd'
    'mlogger'
    'mevb'
)

export EXPT_FE=(
    'shim_trigger'
    'shim_platform'
    'laser_tracker'
    'mscb_fe'
)

export EXPT_AN=(
)

# end script
```

