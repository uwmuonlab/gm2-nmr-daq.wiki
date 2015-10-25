#The g-2 NMR-DAQ
This document is a draft of a guide to setting up and using the g-2 NMR-DAQ.  It is a work in progress as is the DAQ itself, but it's time to start.

##Getting Started
###Installing Scientific Linux 6
We are going start at the start here.  I made this guide based on getting a branch new computer up and running at Fermilab.  The first step was installing the OS itself which was done with a boot DVD from the Fermilab computing division. 

**Caveats:**
It was a network boot disk for me, so I couldn't do anything until internet reach the computer's location in the mezzanine.

####Create Principal User
I went the with some collaboration favorites
*  username: newg2
*  password: [standard-password]
*  root: [collab + standard password]
*  hostname: [nmr-daq]

**Caveats:**
 *  these will depend on the machine, but it's probably best to have standards for this 
 *  the user is not a sudoer by default on this distro, but you can change that by adding to /etc/visudo
  ```newg2	ALL=(ALL)	ALL```

####Setting Up the User Space
First thing we want to do is create some standard directories to use and keep organized.
*  ~/Applications: for midas experiments and potentially other user tools
*  ~/Packages: for user controlled packages like gm2midas and whatnot
*  ~/Workspace: a separate location for working and analyzing data
*  /home/data:  collect all of the data under one roof
	*  midas gets a directory here
	*  each midas experiment gets a subdirectory (i.e. /home/data/midas/gm2-nmr)

**Caveats:**
You may want to put the data directory in /data instead, but if you had a flash (or small separate) boot disk, you don't want to do this.  It will mount the data directory on the small disk partition

####Install zsh (optional)
Bash will work just fine, but I've really come to like zsh.  I'd recommend trying it at least.  You can get it from the system's package manager

```bash
sudo yum install zsh
```

Then you'll want to get oh-my-zsh or prezto for configuration, https://github.com/robbyrussell/oh-my-zsh.  My favorite default theme is mrtazz, so I changed that in the ~/.zshrc file.

**Caveats:**
You want all or your zsh scripts to work in bash (zsh is mainly better for interactive use), so you want them to have the same environment.  It becomes a bit annoying to manage environment variables for both bash and zsh, so I would recommend moving shell agnostic lines to a separate file that is sourced by both .zshrc and .bashrc.

###Install MIDAS
You'll need to initialize the kerberos principal on the machine, so that you can pull from the Redmine.  Kerberos comes with Fermilab's Scientific Linux distribution, but if it isn't present in your linux installation you can probably get kerberos via the package manager (yum install krb5, apt-get install krb5, etc.) and the Fermilab configuration file can be found here: http://computing.fnal.gov/authentication/krb5conf/.

With kerberos alive and well on your new computer go ahead and clone the gm2midas package into the appropriately named ~/Packages directory.  Instructions on downloading the packages can be found https://cdcvs.fnal.gov/redmine/projects/gm2midas/wiki/, but the gist that you need for now is this.

```bash
cd ~/Packages
git clone ssh://p-gm2midas@cdcvs.fnal.gov/cvs/projects/gm2midas
```

Now we are almost ready to compile MIDAS.  I had to install mysql before compiling, but that could be different case to case.

```bash
sudo yum install mysql-devel
```

Then compiling MIDAS was fine.

```bash
cd ~/Packages/gm2midas/midas
make midas
```

The next step is setting up the appropriate environment variables for MIDAS.
 I put mine in a separate file, ~/.midas-env, sourced by .bashrc (and .zshrc for me).
 
```bash
#!/bin/bash
# A short script setting up some MIDAS environment variables

export MIDASHOME=~/Packages/gm2midas/midas
export MIDAS_ROOT=$MIDASHOME
export MIDASSYS=$MIDASHOME
export MIDAS_EXPTAB=/etc/exptab
export DAQ_DIR=~/Applications/gm2-nmr
export ONLINEDISP=~/Applications/gm2-nmr/online/display
export ROMESYS=~/Packages/gm2midas/rome

LD_LIBRARY_PATH=$MIDASSYS/linux/lib:$LD_LIBRARY_PATH

PATH=$PATH:$MIDASSYS/linux/bin
PATH=$MIDASSYS/linux/bin:$MIDASSYS/utils:$PATH
PATH=$DAQ_DIR/resources/bin:$PATH
```

###Install ROOT
We have another old friend to get up and running on our new machine, ROOT!  I ended up building ROOT from source, the guide for which is here https://root.cern.ch/drupal/content/installing-root-source.  I would recommend installing all of the optional packages, or at the very least fftw and python (see https://root.cern.ch/drupal/content/build-prerequisites).  After getting the third party libraries installed, building is simple.

```bash
cd ~/Packages/
git clone http://root.cern.ch/git/root.git
git checkout -b v5-34-08 v5-34-08
./configure --all
make -j4
```

Then we ant to add the initialization script to our shell initialization script.

```bash
. ~/Packages/root/bin/thisroot.sh
```

**Caveats:**
*  ROOT is on version 6 which should work for the code in all the DAQ packages, but it isn't the officially ROOT version we want to use yet.  
*  DO NOT DO "make install" with ROOT.  The preferred method is bringing it into the environment by sourcing a script in your .bashrc file. 

```bash
. ~/Packages/root/bin/thisroot.sh
```

*  the source line is a bit more obtuse for zsh:

```bash
pushd ~/Packages/root >/dev/null; . libexec/thisroot.sh; popd >/dev/null
```

###Set up ssh (optional)
The SLF6 distribution doesn't come with openssh set up out of the box, so I set that up with the following lines.

```bash
sudo yum install openssh-client openssh-server
ssh-keygen
chmod 600 ~/.ssh/*
chmod 700 ~/.ssh
```

Additionally I commented out the "ALL" line in /etc/host.deny, and changed passwordAuth to yes in sshd_config
 

###Set Up Python (optional)
Python is a very useful tool for prototyping and quickly inspecting things, so let's go ahead and get it running with all some nice, standard scientific libraries.  One of the first things any python set up should get is to the package manager, pip.  Instructions for installing pip are found on the project's website, https://pip.pypa.io/en/stable/installing.html.  After installing pip we can install all the third-party libraries we want.

```bash
sudo pip install numpy scipy matplotlib scikit-learn
```

**Caveats:**
*  I had to install the python headers before anything else
```bash
sudo yum install python-devel
```
*  I still had to install a bunch of dependencies before getting the packages above to install with pip
```bash
sudo yum install libpng-devel qt-devel PyQt4 tkinter cmake lapack blas
```

###Installing the g-2 NMR-DAQ
Clone the code from the Redmine
```bash
git clone --recursive ssh://p-gm2daq@cdcvs.fnal.gov/cvs/projects/gm2daq
```

**Caveats:**
*  the "--recursive" option is to ask git to clone the code from the submodule as well as the container repository
*  if you forget it, or need to pull submodules into an already initialized repo use the following instead
```bash
git submodule update --init --recursive
```

####nmr-core
The nmr-core submodule needs to be be built first, but that will probably require some dependencies first.  Some were simple, others not so simple.

#####g++
The first one is g++4.8 or newer to accommodate c++11 features.  To get this in Scientific Linux you need to install the devtoolset-2.  The solution to this was found on http://stackoverflow.com/questions/29790076/error-while-installing-gcc-4-8-on-scientific-linux-6.  I then added the tools to the path

```bash
wget -O /etc/yum.repos.d/slc6-devtoolset.repo http://linuxsoft.cern.ch/cern/devtoolset/slc6-devtoolset.repo
sudo yum install devtoolset-2
echo '$PATH=$PATH:/opt/rh/devtoolset-2/root/usr/bin' > ~/.bashrc
```

#####zmq
To get zmq I had  to add the EPEL package repo to install libsodium. Then the included repos for yum had a version of zmq, but it was too old (need version >= 4.0).  I cloned the repository, compiled zmq and installed it.

```bash
cd ~/Packages
sudo yum install libsodium-devel
git clone https://github.com/zeromq/libzmq
make && make install
```

#####boost
Once again, yum has a version of boost, but it is too old to accomodate all the code here.  We need to get a newer version.  I downloaded a tarball of the latest stable version and untared it into ~/Packages

```bash
cd ~/Packages/boost
./bootstrap.sh
./b2 install
```

#####fid-analysis
This is a small library that I wrote for simulating and analyzing FIDs.

```bash
cd ~/Packages
sudo yum install libfftw-devel libarmadillo-devel
git clone https://github.com/mwsmith2/fid-analysis
make && make install
```

#####include deps
Some of the worker classes depend on CAEN libraries, so we need to install as well.

```bash
sudo yum install libusb-1.0-devel wxGTK-devel
cd deps/CAENVMELib-2.41/lib
sudo ./install_64
cd ../../CAENComm-1.2/lib
sudo ./install_64
cd ../../CAENDigitizer_2.4
sudo ./install_64
```

####nmr-core
Now we should be ready to compile nmr-core itself (including libuwlab.a).  Just before you install make the directory /usr/local/opt if it doesn't exist.

###NMR front-ends
This one should be easy by now.

```bash
sudo yum install sqlite-devel unixODBC-devel
make
```

If the front-ends don't compile let me know (mwsmith2@uw.edu), so I can fix this guide.

----------

##MIDAS Experiment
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
