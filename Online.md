## Starting the Field DAQ
The DAQ can be started using the start script in `online/bin/(re)start_daq.sh`, or you can use the command line utility mhelper with `mhelper daq (re)start`.  Mhelper detects if you are in a directory related to one of the MIDAS experiments on the machine, and it assumes you want to manipulate the one you are in.  As long as you are in the parent directory of the gm2-nmr-daq experiment it will just work, and if not it will ask which experiment you want to restart. The MIDAS run control can be reached at http://nmr-daq:8080 (or http://localhost:8080) on the host machine.  Everything here is pretty intuitive.

### Options

#### Front-ends
If you want to change up which front-ends are running, you'll want to edit `common/.expt-env`.  The file has a list of front-ends that are launched with DAQ restarts.  When you change which front-ends are running it's best to just restart everything, since the synchronized front-ends are counted at start up.  They will not work properly if one drops out after start up.

#### Front-end Config
The front-end configuration files are set in the ODB, `/Params/config-files`, and you can of course change options in the files themselves.

#### Stepper Motor
The stepper motor step_size is set at the beginning of each run.

#### Laser Tracker Point
The point should be set to `P1` or `P2` depending on which is in use (`P1` is behind the NMR probes and `P2` is in front, both on the top of shimming platform).  Anything else is interpreted as no laser tracking, and the front-end feeds empty data.
