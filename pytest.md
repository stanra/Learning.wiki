# `pytest`

[`pytest`](https://pytest.org/latest/faq.html) is currently the 'main' testing framework in python. It is built on the standard library's [[`unittest`||unittest]].

An introduction can be found [here](http://pythontesting.net/framework/pytest/pytest-introduction/)

Makes writing test much more natural than `unittest` : 
* No need to import anything
* Test classes don't need to derive from `TestCase`
* can use built-in `assert` functions.


Pytest can also run tests written  `unittest` or `doctest`.

You can write plugins or simply find some to extend functionality

## Fixtures

Fixtures are already available with `unittest`, allowing you to write `setUp()` or `tearDown()`.  It is quite extended in `pytest`, as we can easily write code to run : 
* beginning/end of module test code  --> `setup_module(module)` / `teardown_module(module)`
* beginning/end of class of test methods --> `setup_class()` / `teardown_class()` (or as `setup(self)`/`teardown(self)` in the classes
* before and after a test function or method call --> `setup_function(function)` / `teardown_function(function)` | `setup_module(module)` / `teardown_module(module)`

Some details about fixtures can be found [here](http://pythontesting.net/framework/pytest/pytest-fixtures-nuts-bolts/)


## Discovery

The discovery features from `unittest` is also inculded and improved in `pytest`

## Running tests

Many options from command line. Also integrated with many IDE, including PyCharm.

