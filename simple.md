# Writing and running a simple test

A test is just a script.  Any script can be run under __vvtest__, but there are convenient utility functions available for the Python and sh/bash languages.  The file extension of a test script must be ".vvt".

Create a file called __one.vvt__ with these contents:
```bash
#!/bin/sh
echo "this test will pass"
exit 0  # optional
```

and make it executable with `chmod +x one.vvt`. Create another file called __two.vvt__ with these contents:
```python
#!/usr/bin/env python
import sys
print ( "this test will fail" )
sys.exit(1)
```
Change directory to where these files are located and run __vvtest__.
```
s968057% ls
one.vvt two.vvt
s968057% vvtest
==================================================
Test list:
    completed: 0
    notrun: 2
    total: 2

Start time: Thu Nov 12 20:32:06 2020
Platform iDarwin, num procs = 4, max procs = 4
Starting: TestResults.iDarwin/two
Starting: TestResults.iDarwin/one
Finished: pass        0:01 11/12 20:32:06 TestResults.iDarwin/one
Finished: fail        0:01 11/12 20:32:06 TestResults.iDarwin/two
Progress: 2/2 = %100.0, time = 1s

==================================================
fail        0:01 11/12 20:32:06 TestResults.iDarwin/two
==================================================
Summary:
    completed: 2
          1 pass
          1 fail
    total: 2

Finish date: Thu Nov 12 20:32:07 2020 (elapsed time 1s)
Test directory: TestResults.iDarwin

s968057% ls
TestResults.iDarwin      one.vvt        two.vvt
```
The test scripts are run in a separate directory (also called out-of-source), which is printed at the very end.  In this example, the execution directory is "TestResults.Darwin".  In this test sequence, one test passed and the other failed, as expected.

The name of a test is the name of the test file without the extension.  In this case, the test names are "one" and "two".

Within the execution directory is a separate subdirectory for each test.
```
s968057% cd TestResults.Darwin
s968057% ls
one        test.cache testlist   testlist.2020-11-12_20:32:06  two
s968057% ls -l one
total 24
-rw-r--r--  1 rrdrake  SANDIA\Domain Users   300 Nov 12 20:32 execute.log
lrwxr-xr-x  1 rrdrake  SANDIA\Domain Users    43 Nov 12 20:32 one.vvt -> /Users/rrdrake/Projects/scidev/temp/one.vvt
-rw-r--r--  1 rrdrake  SANDIA\Domain Users   962 Nov 12 20:32 vvtest_util.py
-rw-r--r--  1 rrdrake  SANDIA\Domain Users  1258 Nov 12 20:32 vvtest_util.sh
s974534:TestResults.iDarwin rrdrake$ ls -l two
total 24
-rw-r--r--  1 rrdrake  SANDIA\Domain Users   314 Nov 12 20:32 execute.log
lrwxr-xr-x  1 rrdrake  SANDIA\Domain Users    43 Nov 12 20:32 two.vvt -> /Users/rrdrake/Projects/scidev/temp/two.vvt
-rw-r--r--  1 rrdrake  SANDIA\Domain Users   962 Nov 12 20:32 vvtest_util.py
-rw-r--r--  1 rrdrake  SANDIA\Domain Users  1258 Nov 12 20:32 vvtest_util.sh
```
Note that the test scripts themselves are soft linked back to the originals.  The output from each of the tests is contained in the file called "execute.log" (which contains both stdout and stderr).
```
s968057% cat one/execute.log
Cleaning execute directory for execution...
Linking and copying working files...
ln -s /Users/rrdrake/Projects/scidev/temp/one.vvt one.vvt
Starting test: one
Directory    : /Users/rrdrake/Projects/scidev/temp/TestResults.iDarwin/one
Command      : ./one.vvt
Timeout      : 3600


this test will pass

s968057%
s968057%
s968057% cat two/execute.log
Cleaning execute directory for execution...
Linking and copying working files...
ln -s /Users/rrdrake/Projects/scidev/temp/two.vvt two.vvt
Starting test: two
Directory    : /Users/rrdrake/Projects/scidev/temp/TestResults.iDarwin/two
Command      : /usr/bin/python two.vvt
Timeout      : 3600


this test will fail
```
By default, issuing __vvtest__ again will not rerun the tests.  There are a handful of ways to rerun them, but the easiest is to remove the TestResults.* directory, or to add __-w__ to the __vvtest__ command line.
```
s968057% vvtest
Test list:
    completed: 0
    skipped: 2
          2 due to "previous result keyword expression"
    total: 2

Finish date: Thu Nov 12 20:40:44 2020 (elapsed time 1s)
Test directory: TestResults.iDarwin

s968057% vvtest -w
rm -rf /Users/rrdrake/Projects/scidev/temp/TestResults.iDarwin/* ...done
==================================================
Test list:
    completed: 0
    notrun: 2
    total: 2

Start time: Thu Nov 12 20:37:19 2020
Platform iDarwin, num procs = 4, max procs = 4
Starting: TestResults.iDarwin/two
Starting: TestResults.iDarwin/one
Finished: pass        0:01 11/12 20:37:19 TestResults.iDarwin/one
Finished: fail        0:01 11/12 20:37:19 TestResults.iDarwin/two
Progress: 2/2 = %100.0, time = 1s

==================================================
fail        0:01 11/12 20:37:19 TestResults.iDarwin/two
==================================================
Summary:
    completed: 2
          1 pass
          1 fail
    total: 2

Finish date: Thu Nov 12 20:37:20 2020 (elapsed time 1s)
Test directory: TestResults.iDarwin
```