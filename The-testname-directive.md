## Defining multiple test names in one file

A single test file can specify more than one test name (the basename, not the parameterized name). This is done with the "testname" directive, such as

```python
#VVT: testname = foo
#VVT: testname = bar

import vvtest_util as vvt

if vvt.NAME == 'foo':
    pass  # run test foo
elif vvt.NAME == 'bar':
    pass  # run test bar
```

This file would result in two tests: "foo" and "bar". Note that "name" is an alias for "testname", so that the above could also be done like this

```python
#VVT: name = foo
#VVT: name = bar
...
```

## Using the testname in a directive attribute

Other directives in the test header can be made to apply to a specific test name. For example,

```python
#VVT: testname = foo
#VVT: testname = bar
#VVT: keywords (testname=foo) : animal vegetable
#VVT: timeout (testname=bar) = 1h
```

The "depends on" directive is special. Consider this file

```python
#VVT: testname = foo
#VVT: testname = bar
#VVT: depends on (testname=bar) : foo
```

Here, the test "bar" is made to depend on the test "foo". A short cut for this is

```python
#VVT: testname = foo
#VVT: testname = bar (depends on=foo)
```

The section on general test dependencies describes the "depends on" directive in more detail, just note that the "result" and "expect" attributes can be used in this short cut form.