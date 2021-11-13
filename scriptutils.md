# Writing tests that use the script utilities

For tests written in Python or sh/bash, there are script utilities (containing useful functions) available from the __vvtest__ area.  These utilities can be imported (or sourced) from the test script.  Having functions available within your tests makes performing common actions easy and reduces the size of each test.

The first script you will want to use is a file called "vvtest_util.py", which is written by __vvtest__ into the test execution directory for each test.  This script contains all the settings for the test and also the command line options and arguments.  For example, if this is the start of the test script "mytest.vvt"

```
#!/usr/bin/env python
#VVT: parameterize : MODEL = 1 2
```
and this is run with the command
```
$ vvtest -o dbg
```
then the vvtest_util.py file in the TestResults.*.ON=dbg/mytest directory will contain
```python
import os, sys

NAME = "opts"
TESTID = "opts.MODEL=1"
PLATFORM = "iDarwin"
COMPILER = ""
VVTESTSRC = "/Users/rrdrake/Projects/scidev/scidev_transfer"
TESTROOT = "/Users/rrdrake/Projects/scidev/example/TestResults.iDarwin.ON=dbg"
PROJECT = ""
OPTIONS = ['dbg']
OPTIONS_OFF = []
SRCDIR = "/Users/rrdrake/Projects/scidev/example"
TIMEOUT = 3600
CONFIGDIR = []

sys.path.insert( 0, "/Users/rrdrake/Projects/scidev/scidev_transfer/trig" )
sys.path.insert( 0, "/Users/rrdrake/Projects/scidev/scidev_transfer" )
sys.path.insert( 0, "/Users/rrdrake/Projects/scidev/scidev_transfer/config" )

diff_exit_status = 64
skip_exit_status = 63
opt_analyze = "--execute-analysis-sections" in sys.argv[1:]

# platform settings
PLATFORM_VARIABLES = {}
def apply_platform_variables():
    "sets the platform variables in os.environ"

# parameters defined by the test
PARAM_DICT = {'MODEL': '1'}
MODEL = '1'

DEPDIRS = []

DEPDIRMAP = {}

RESOURCE_IDS_np = [1]
RESOURCE_TOTAL_np = 4
```
There are a number of useful variables and flags defined in this file.
* PLATFORM, COMPILER: these names may be important for the test to launch an executable correctly
* SRCDIR: the path to the directory containing the original test file
* OPTIONS: the command line test options form this list
* PARAM_DICT: a Python dictionary of the parameter names mapped to their values

The parameter names are also defined as simple variables.  In this case MODEL is a parameter in the test, so it forms a variable whose value is the value of the parameter for that test.  In nearly every case, these parameters are used in the test script to set up or apply a variation before the core test is performed.

Another important variable is "diff_exit_status".  It contains the script exit value if you want to signal to the test harness that the test diff-ed (that there were differences).  In Python, you could write
```python
sys.exit( diff_exit_status )
```
to cause the test to diff.

The "vvtest_util.py" script can be imported in a test like this:
```python
#VVT: parameterize : MODEL = 1 2
import vvtest_util as vvt
print ( "parameter dict is " + str(vvt.PARAM_DICT) )
print ( "the model number is " + str(vvt.MODEL) )
```

## Using the additional script utility functions

There are more utility functions available in the vvtest/config directory. The path to the utilities are automatically added to Python sys.path when you import vvtest_util.py. There are a number of Python functions that are generally useful to different software projects.  It can be imported into a test file like this:
```python
#VVT: parameterize : MODEL = 1 2
import vvtest_util as vvt
import script_util as util
print ( "parameter dict is " + str(vvt.PARAM_DICT) )
print ( "the model number is " + str(vvt.MODEL) )
p = util.which( 'python' )
print ( "which python = " + p )
```
In this example, the "which" function comes from the script util.  Here is the output of the MODEL=1 test from the above example:
```
Cleaning execute directory for execution...
Linking and copying working files...
ln -s /Users/rrdrake/Projects/scidev/example/opts.vvt opts.vvt
Starting test: opts
Directory    : /Users/rrdrake/Projects/scidev/example/TestResults.iDarwin.ON=dbg/opts.MODEL=1
Command      : /usr/bin/python opts.vvt
Timeout      : 3600


parameter dict is {'MODEL': '1'}
the model number is 1
which python = /usr/bin/python
```
The best way to become familiar with the functions available in the script_util.py file is to look at the file itself.  It is $VVTESTDIR/libvvtest/script_util.py where VVTESTDIR is the directory containing the __vvtest__ executable.  However, we list some of the functions here:
* __platform_expr__: evaluates an expression involving platform names, such as "Linux or Darwin"
* __parameter_expr__: evaluates an expression against the parameters defined in the test, such as "dt<0.01 and dh=0.1"
* __option_expr__: evaluates an expression against the options given on the command line
* __set_have_diff__: sets the variable "have_diff" to True
* __exit_diff__: exits the test with a diff status
* __if_diff_exit_diff__: checks the variable "have_diff" and if True, then exits with a diff status
* __analyze_only__: returns True if the __-a__ or __--analyze__ option was given on the command line
* __set_python_trace__: engages or disengages python statement tracing to help debugging
* __print3__: a Python 2.x and 3.x compatible print function
* __which__: returns the full path of the given program name
* __sedfile__: applies regex pattern replacements to a file
* __unixdiff__: compares two files and if there are differences, then sets the "have_diff" variable
* __runcmd__: executes a shell command; can return the output; can redirect to a file
* __catfile__: reads a file and writes its output to the stdout
* __grepfile__: searches lines of a file for a regex pattern

These functions have more explanation in the script_util.py file itself.  Note that the __runcmd__ function is very helpful when using Python for your test script.

## The project specific script utility functions

Note that a project can provide additional script utilities by using the __--config__ option, described [here](projectscripts).
