A test marked as disabled will not be run by __vvtest__. The simplest form is
```
#VVT: enable = false
```

The attributes "testname", "platform", and "options" can be used to conditionally disable the test. For example,
```
#VVT: enable (platform="not ATS")
```
would only enable the test if the platform name is not "ATS". Note that the value is assumed to be "true" if not specified.