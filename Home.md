# The __vvtest__ test harness

__Vvtest__ is a test harness designed for running verification, validation and regression type tests on workstations up to high performance computers.  Being a stand-alone product, it can also be used by analysts to help manage sets of simulations, especially useful on batch platforms.

The inline documentation is obtained with __vvtest --help__ and can be used as a reference.  The current document is structured by topic.

### Getting started

* [Writing and running a simple test](simple)
* [Linking and copying working files](workingfiles)
* [Script header directives](VVT header directives) (ie, the "#VVT:" options)

### Parameterizing tests

* [Parameterizing a test](parameters)
* [Writing an execute/analyze test](ExecuteAnalyze)
* [Using the same script for multiple tests](The testname directive)
* the importance of the "np" parameter, and "ndevices" parameter
* Using the "analyze only" option and writing tests that work with it
* [Using staging in parameterized tests](Using-staging-in-parameterized-tests)

### Runtime behaviors

* [Defining and using test keywords](keywords)
* [Filtering and selecting tests](filtering)
* [Selectively rerunning tests](rerunning)
* [Marking tests for Test Driven Development](markingTDD)
* [Using arbitrary option strings](options)
* [Specifying test timeouts](testtimes)
* [Disabling tests](disabling)
* the special "long" keyword
* Directory locking and the __--force__ option
* [Encoding Test Results in Return Code](Encoding-Test-Results-in-Return-Code)
* [Testing with devices, such as GPUs](Testing-with-devices,-such-as-GPUs)

### Configuration

* [Writing tests that use the script utilities](scriptutils)
* [Platform configuration files](config)
* [Project provided script utilities](projectscripts)
* [Project specific configuration and plugins](Project-specific-configuration-and-plugins)
* Setting a termination function in the project script_util_plugin.py file

### More

* [General test dependencies](General-test-dependencies)
* [Integration with Jenkins](jenkins)
* [Integration with Kitware CDash](cdash)
* [Test baseline mechanism](baselining)
* [Inserting header directives from another file](Inserting-directives-from-another-file)
* batch mode
* tracking and using test run times
* The __-s__ or __--search__ option
* [Automating ssh with keytab.py](Automating ssh with keytab.py)