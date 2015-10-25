## The layout of the experiment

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
