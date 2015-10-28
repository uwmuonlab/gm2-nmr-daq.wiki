## Debugging Resources
1. **Screens:** Attach to the problematic process as it runs in it's own screen.  Note that I've swapped the usual screen `Ctrl-A` for the escape quote character `.  List the screens with `screen -ls` and attach to say the shim_plaform front-end with `screen -r gm2-nmr.shim-platform`.  

1. **Log Files** 
    1. MIDAS logs can be found in resources/logs/midas.log
    1. shim_platform/sync_trigger logs are dumped to `/var/logs/lab-daq/` as `gm2-nmr-shim-platform.log` and `fast-daq.log`


## Common Issues

1. **Logger:** Right now, it's best to restart the DAQ in between runs.  The mlogger is prone to die, and I have not yet been able to track down where the toxic code is.  

1. **Restart:** Occasionally the restart scripts don't work properly.  The two signs of this are warnings on the command line of `no screens found` and the fact that not all of the expected front-end programs will restart successfully.

1. **ODB Corruptions:** In this case the best thing to do is kill all DAQ processses, delete all the shared memory files, and regenerate the ODB.  Something like the following code:
```bash
cd resources/history
mhelper daq kill
rm ../.*SHM*
odbedit -e -gm2-nmr -s 50000000
> load run%05i.odb
> set /Runinfo/State 1
> set "/Runinfo/Transition in progress" 0
> exit
mhelper daq restart
```

Note that sometimes I have to recreate the ODB twice before the flood of error messages recede.

