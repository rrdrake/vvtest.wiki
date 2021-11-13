# Platform configuration files

While __vvtest__ can run out-of-the-box, configuration settings can be specified for identifying platforms and for adding test script utilities.  The configuration settings are placed in python files contained in a designated directory.  The directory is provided to __vvtest__ using a command line option, __--config__, or by an environment variable, __VVTEST_CONFIGDIR__ (if both are provided, the command line takes precedence).

## Platform identification

In can be helpful to identify the machines that a project uses in order to set environment variables needed for execution, and/or specify a queuing batch system.  There are two relevant files that go in the config directory for platform configuration: __idplatform.py__ and __platform_plugin.py__.

The __idplatform.py__ file identifies the platform and provides a platform name and the default compiler name for the platform.  The node name (network name) is most commonly used for identification, but environment variables and really anything available to a script can be used.  Consider the following config directory:
```
s968057% pwd
/Users/rrdrake/vvtdoc/ex17/config
s968057% ls
idplatform.py      platform_plugin.py
s968057% setenv VVTEST_CONFIGDIR `pwd`
s968057% echo $VVTEST_CONFIGDIR
/Users/rrdrake/vvtdoc/ex17/config
```
And suppose the __idplatform.py__ file had these contents:
```python
#!/usr/bin/env python

import os, sys

uname = os.uname()
osname,nodename,osrelease,machine = uname[0], uname[1], uname[2], uname[4]

def platform( opts ):

  if nodename.startswith( 'chama' ):
    return 'TLCC2'
  if osname.startswith( 'CYGWIN' ):
    return 'CYGWIN'
  if osname == "Darwin" and machine in ["i386","i686","x86_64"]:
    return "iDarwin"
  if osname == 'Linux' and machine == 'ia64':
    return 'Altix'

def compiler( platform_name, opts ):

  if platform_name == "CTS1": return "cts1intel"
  if platform_name == "iDarwin":
    return 'idarwin'
  if platform_name == "Darwin": return "darwin"
  if platform_name == "Altix":
    return "altixicc"
  if platform_name == "CYGWIN": return "cygwin"
```
To be useful, the __idplatform.py__ file must define the function "platform" that takes a dictionary of command line options as its only argument.  This function probes the system to determine the current platform name.  If no specialty platforms are identified, the function can return None or not provide a return value (which just means None will be returned anyway).  If None is returned, the OS name is used as the platform name in __vvtest__.  The platform name is arbitrary and is used by __vvtest__ only to name the "TestResults.*" directory.  It is also passed into the __platform_plugin.py__ file's initialize function.

The function that determines the default compiler name for the platform can be provided (but is optional), called "compiler".  This function receives two arguments: the platform name (as determined by the previous function), and the dictionary of command line arguments.  The compiler name may be important to a project because it may mean different modules or environment variables have to be set in the __platform_plugin.py__ file.


## Platform configuration control

If a file called __platform_plugin.py__ exists in the config directory, it will be loaded into python and the "initialize" function will be called.  This function receives an instance of the Platform class, which is defined in the $VVTESTDIR/libvvtest/platform.py file.  This class has a few functions which the plugin can use to configure the platform:
* __setenv( name, value )__: define a variable name with value to be set before the start of each test
* __setattr( name, value )__: set an attribute name to a value; known attribute names are:
  * __queue__: set the queue name to submit the jobs to; usually comes from a command line option
  * __account__: submit all batch scripts using this account (string)
  * __walltime__: force all batch jobs to use this wall time; usually comes from a command line option
  * __maxsubs__: limit the number of jobs in the batch queue to this value; default is 5; usually comes from the command line options
  * __maxprocs__: by default, tests needing more processors than this value will be skipped; different platforms have different limits; it is usually overridden by command line option
  * __batchshim__: an arbitrary string (which can contain newlines) which is inserted into each batch script; usually used to setup environment modules
  * __mpifile__: set this to "hostfile" for OpenMPI style machine file option, and "machinefile" for MPICH style
  * __mpiopts__: if this is set, the value is passed through to each mpiexec launch
  * __testingdir__: set the directory which is used to read previous test times
* __setBatchSystem( batch, ppn, **kwargs )__: define the batch system for the platform;
  * __batch__: can be a string of one of the known batch systems, currently "craypbs", "pbs", "slurm".  Can also be a python object which implements functions to init, provide batch header, submit script, and query jobs
  * __ppn__: the number processors per compute node for the machine
  * __kwargs__: name=value arguments which are just passed through to the batch init function

TODO:
* provide an example