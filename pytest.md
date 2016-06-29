# `pytest`

[`pytest`](https://pytest.org/latest/faq.html) is currently the 'main' testing framework in python. It is built on the standard library's [[`unittest`||unittest]].

An introduction can be found [here](http://pythontesting.net/framework/pytest/pytest-introduction/)

The official documentation is [here](https://pytest.org/latest/contents.html) and has a [Getting Started](https://pytest.org/latest/overview.html) guide.

## What does it bring ?

Makes writing test much more natural than `unittest` : 
* No need to import anything
* Test classes don't need to derive from `TestCase`
* can use built-in `assert` functions.


Pytest can also run tests written  `unittest` or `doctest`.

You can write plugins or simply find some to extend functionality

### Fixtures

Fixtures are already available with `unittest`, allowing you to write `setUp()` or `tearDown()`.  It is quite extended in `pytest`, as we can easily write code to run : 
* beginning/end of module test code  --> `setup_module(module)` / `teardown_module(module)`
* beginning/end of class of test methods --> `setup_class()` / `teardown_class()` (or as `setup(self)`/`teardown(self)` in the classes
* before and after a test function or method call --> `setup_function(function)` / `teardown_function(function)` | `setup_module(module)` / `teardown_module(module)`

Some details about fixtures can be found [here](http://pythontesting.net/framework/pytest/pytest-fixtures-nuts-bolts/)


### Discovery

The discovery features from `unittest` is also inculded and improved in `pytest`


### Running tests

Many options from command line. Also integrated with many IDE, including PyCharm.

### Plugins

Among the many plugins available, here are some that might be interesting : 

* jaraco.mongodb-3.18     : Routines and classes supporting MongoDB environments
* pytest-bdd-2.16.1       : BDD for pytest
* pytest-cagoule-0.2.0    : Pytest plugin to only run tests affected by changes
* pytest-codecheckers-0.2 : pytest plugin to add source code sanity checks (pep8 and friends)
* pytest-coverage-0.0     : Pytest plugin for measuring coverage. Forked from `pytest-cov`.
* pytest-cpp-0.4          : Use pytest's runner to discover and execute C++ tests
* pytest-flask-0.10.0	  : A set of py.test fixtures to test Flask applications.
* pytest-poo 0.2          : Show crappy tests	
* And many many **more**


## How to use it ?

Same as `unittest` : a test function should start with the letters 'test' so that is is detected. 
This is all there is to do.

Then can simply run `py.test` to find and exectute the tests, and we will get a nice report.

pytest will find all the tests defined in python files named  test_*.py or *_test.py in the current directory and its sub-directories. 

The naming conventions are more advanced than just that, so take a look at [them](https://pytest.org/latest/goodpractices.html#test-discovery) ! 

### Other basic functionalities

#### assert that an exception is raised

```
import pytest
def f():
    raise SystemExit(1)
    

def test_mytest():
    with pytest.raises(SystemExit):
        f()
```

#### Grouping tests in a class 

```
# content of test_class.py
class TestClass:
    def test_one(self):
        x = "this"
        assert 'h' in x

    def test_two(self):
        x = "hello"
        assert hasattr(x, 'check')
```

#### Requesting a unique temporary directory

the power of pytest is in its ability to deal with fixtures setup.

Test functions can take an argument, to request some arbitrary ressources.
For example, could give a test directory. Before the test is run, a temporary test directory will be created.
```
# content of test_tmpdir.py
def test_needsfiles(tmpdir):
    print (tmpdir)
    assert 0
```

Fixtures are much more advanced than that and some (like directory creation, explained [here](https://pytest.org/latest/builtin.html#builtinfixtures)) are already included, while specific fixtures will need to be written. Read more about that [here](https://pytest.org/latest/fixture.html#fixtures).

### Calling it

Many command line options are available and are introduced in [this beginner guide](https://pytest.org/latest/usage.html)

Most useful ones : 
* `--pdb` to drop to debugger on failure. Can also drop to the debugger by calling `pytest.set_trace()`

pytest can also be called from Python code with `pytest.main()`. Can pass the command line options as string or as list of strings (and keyword argument plugins=[] to invoke plugins).

 
### Integration

The discovery tool will collect tests from files in the current directory or is the `testpath` if defined in the configuration file.

It will read python files that match with *_test.py/test_*.py . Classes need to start with `Test` and functions/methods with `test_`

This can be [customized](https://pytest.org/latest/example/pythoncollection.html)


