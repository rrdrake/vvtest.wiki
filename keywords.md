# Defining and using test keywords

A test keyword is just a single word.  They are arbitrary and can be defined using the "keywords" directive:
```
#VVT: keywords : 3D mhd circuit
```
Optional attributes can be specified as well, such as
```
#VVT: keywords (testname=mytest) : 3D mhd circuit
```
The attributes that can be used in a keywords directive are "testname", "platforms", and "options".

The "keywords" directive can be used multiple times and all the keywords in each line are added to the test's keywords (and line continuations work as expected)
```
# VVT: keywords : foo
# VVT:          : bar
# VVT: keywords : baz
```
This test will have the three keywords "foo", "bar", and "baz".

The main use of test keywords are for filtering a set of tests, such as selecting which tests to run.  For example, if all your tests defined the "mhd" keyword when the test uses an MHD capability, then you could run only the MHD tests using the command line
```
$ vvtest -k mhd
```
Filtering tests using __-k__ and other options are covered in another chapter.

# Implicit keywords

A test has implicit keywords as well.  For example, the test name is always a test keyword.  This allows you to filter by test name.  For example, if the test files "test1.vvt" and "test2.vvt" existed, then
```
$ vvtest -k test1/test2
```
would run both of them, whereas this would only run test1:
```
$ vvtest -k test1
```

More implicit keywords come from "parameterize" directives.  If a test uses "parameterize" to define one or more parameter names and values, then the names are added to the test keyword list.

Finally, the results of running the test are added as keywords.  The result strings are
* __notrun__ : the test has not been run
* __notdone__ : the test is still running (or vvtest was killed while it was running)
* __pass__ : the test ran and completed successfully
* __diff__ : the test ran and completed with a numerical difference
* __fail__ : the test ran but crashed for some reason (exited with a non-zero exit status)
* __timeout__ : the test ran out of time and was killed

Note that a test that times out is also considered to have failed.