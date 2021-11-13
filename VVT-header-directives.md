# Script header specifications

Special comment lines at the top of a test file provide information and directives to __vvtest__.  For example,
```text
#!/usr/bin/env python
#VVT: parameterize : np = 1 4
#VVT: keywords : medium 2D cable_sgemp emphasis
#VVT: link : $NAME.inp $NAME.gen coax_q8_ceptresim1.gen
#VVT::       $NAME.exodiff $NAME.base.exo
#VVT: baseline (parameters="np=1") : $NAME.exo, $NAME.base_exo
```
Each directive must start with "#VVT:" and the set of directives must appear before any script content. However, blank lines and comments are ignored, as are file level Python doc strings.

The general format for a directive is
```
#VVT: keyword (attrname=attrvalue, ...) : keyword content ...
```
where the attributes are optional (multiple are separated by commas) and if there is no content, the colon after the attributes can be left off.  Also, an equals sign can be used instead of a colon:
```
#VVT: testname = mytest
```
The directives are detailed in separate sections of this document, but the list of possible directive keywords is
* __#VVT: testname__ : the name of the test; multiple __testname__ spawn multiple tests
* __#VVT: enable__ : used to enable or disable the test for particular platforms and options
* __#VVT: keywords__ : list of general keywords for the test; used for test selection
* __#VVT: link__ : soft link working files into the test execution directory
* __#VVT: copy__ : copy working files into the test execution directory
* __#VVT: parameterize__ : create multiple instances of the test with different parameter values
* __#VVT: analyze__ : indicates a separate "analysis" operation after the test instances have been run
* __#VVT: sources__ : additional working file list
* __#VVT: timeout__ : specify an explicit timeout for the test
* __#VVT: baseline__ : specify a test baseline or re-baseline operation for the test
* __#VVT: insert directive file__ : read and insert the contents of a file containing directives
* __#VVT: depends on__ : specify dependency test(s)
* __#VVT: preload__ : specify a label to be passed into the user plugin test_preload() function


# Line continuation

If a "#VVT:" directive is followed immediately by "#VVT::" then that content is appended to the previous directive line (note the double colon).  For example,
```
#VVT: parameterize : paramA, paramB = name1, value1
#VVT::                                name2, value2
#VVT::                                name3, value3
```
This would be interpreted the same as
```
#VVT: parameterize : paramA, paramB = name1, value1 name2, value2 name3, value3
```

# Directive attributes

The known and allowable attribute names and values depend on the directive keyword, and are generally documented in the same section as the directive. However, there are some common ones worth describing here.

* __testname__ : restrict processing of the directive to a test name
* __platforms__ : restrict processing of the directive to certain platforms
* __parameters__ : restrict processing of the directive to certain parameter values
* __options__ : restrict processing of the directive to command line __-o__ options

The values for these attributes are "word expressions". For example,
```
#VVT: link (platforms=Linux) : baseline.exo
#VVT: copy (platforms=not Linux) : loose_baseline.exo
```
In this case, the "link" directive is only applied if the platform word expression "Linux" is satisfied (if the platform is Linux). And the "copy" directive is only applied if the platform "not Linux" is satisfied.

In general for these attributes, if the word expression is satisfied, the directive applies to the test. If it is not satisfied, then the directive is ignored for the test. If multiple attributes are given for a single directive, then each must be satisfied for the directive to apply.

Some example expressions

| expression | notes |
| ------ | ------ |
| (platforms=Linux or Darwin) |  |
| (platforms="Linux or Darwin" | quotes are generally optional |
| (platforms=Linux, options=not debug) | attributes are separated by commas |
| (testname=foobar) |  |
| (parameters="np>4") | applies to tests that define parameter np and it is greater than 4 |
| (parameters="np<=4 or np>=8") |  |
| (options=debug or cuda) |  |
| (platforms=Linux/Darwin) | shorthand for "Linux or Darwin" |

The word expression syntax is generally the same for all four of these attributes.