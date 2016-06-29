
# The 'official' `unittest` library

*[Official Tutorial](https://docs.python.org/3.5/library/unittest.html)*
(`unittest` framework was inspired by `JUnit`)

A *testcase* is created by subclassing `unittest.TestCase`. 
Individual tests are defined with methods whose names start with the letters test. This naming convention informs the test runner about which methods represent tests.

Shouldn't use the `assert` keyword : it raises an error and stop execution of tests if any test fails. Instead, use the `TestCase` methods `assertEqual()`, `assertTrue()`, `assertFalse()` or `assertRaises()` (ex. `self.assertTrue(2==2)`)

To run the all the tests in a module, simply run  `unittest.main()`

## Command Line interface

It is possible to run all tests or a part of them via the command line as follow : 
```
python -m unittest test_module1 test_module2
python -m unittest test_module.TestClass
python -m unittest test_module.TestClass.test_method
python -m unittest tests/test_something.py
```

For more details, see [the official tutorial](https://docs.python.org/3.5/library/unittest.html#command-line-interface)

## Organization

Unit tests should be written as **independant** functions in `TestCase` subclasses. Writing the set up might be very repetitive. 

This is what *fixtures* are used for : grouping tests.

The function `setUp()` is used to factorize this code.
`tearDown()` will be called after each test method to do the cleaning. It will be called no matter whether the test succeeded, as long as `setUp()` succeded.


unittest.main() will collect all the modules test cases automatically (this feature is called `discovery` and it is more than just that), but it is also possible to create a *suite* thanks to the `TestSuite` class.

## Skipping tests

It is possible to skip some tests methods or classes based on some condition thanks to the decorator `@unittest.skip()`
Some tests can also be noted as expected to fail.
See the [official guide](https://docs.python.org/3.5/library/unittest.html#skipping-tests-and-expected-failures)

## subTest

Using the `TestCase`'s method `subTest()` allows to write many similar tests in a single test method. 
```
class NumbersTest(unittest.TestCase):

    def test_even(self):
        """
        Test that numbers between 0 and 5 are all even.
        """
        for i in range(0, 6):
            with self.subTest(i=i):
                self.assertEqual(i % 2, 0)
```
It helps simply writing more 'atomic' tests, which in return provide better reports.

## ... and more

See the guide and documentation to see more functions (more assert* for example) and more details. 

There are also many more advanced possibilities. 

# `doctest`

Doctest is used to generate test based on code written in documentation. 

It'll make the documentation long and inefficient to have comprehensive testing with doctest. Sometimes tests actually show how to use the functions, so it may serve well this double purpose.

Main use : make sure that the code and the documentation match each other with short expressive test cases.

For some simple functions, it might actually be completely enough.
 


# Testing Frameworks

As of 06/2016, there are two main library that extend `unittest` : [Nose](https://nose.readthedocs.io/en/latest/
) and [py.test](http://pytest.org/latest/)

## Nose

Nose was (and is still) a serious testing framework, but is apparently not currently maintained.
Developers advice to use nose2 or pytest.

## pytest

Pytest allows to directly use assert, gives better reports and offers many extensions.
It also integrates well with pycharm.

## Choice
*(Note : this choice was valid in June 2016)*

py.test is more popular right now. With nose not being supported, and nose2 seemingly young, pytest is the natural choice

# environment testing

It is recommanded to test python package in a virtual environment to ensure that the dependencies are indeed sufficient, and that the package is independant from your personal configuration.
[tox](https://testrun.org/tox/latest/) is a great tool for that

# Mock Testing

https://docs.python.org/3/library/unittest.mock-examples.html
http://www.drdobbs.com/testing/using-mocks-in-python/240168251
https://www.toptal.com/python/an-introduction-to-mocking-in-python
https://blog.fugue.co/2016-02-11-python-mocking-101.html
https://pypi.python.org/pypi/pytest-mock

# Tools for testing

## PyCharm IDE

Video explaining testing in PyCharm (by PyCharm) on [Youtube](https://www.youtube.com/watch?v=-VzJvNLooj4&list=PLQ176FUIyIUZ1mwB-uImQE-gmkwzjNLjP&index=8). This is a more [in-depth one](https://www.youtube.com/watch?v=nmBbR97Vsv8&index=10&list=PLQ176FUIyIUZ1mwB-uImQE-gmkwzjNLjP).

There is a [simple guide](https://www.jetbrains.com/help/pycharm/2016.1/testing.html) on the offial website.

Creating test is as simple as right click on a class/function->GoTo->test or Ctrl+Shift+T.
It will give a list of tests or suggest to create one.

It is possible to chose the default testing framework in the settings, and chose py.test.
However, when creating a test case from the contextual menu, the test will always be created on unittest bases. That's a shame.

Once all the tests have been selected, it is possible to run them (with the chose framework)

It will open a window with lots of options about the tests, such a re-running failed test, test coverage (?), etc...


# Sources 
<https://docs.python.org/3.5/library/unittest.html> : Official guide

<https://wiki.python.org/moin/PythonTestingToolsTaxonomy>  : list all the testing tools available for 


--- Still need to read ----

http://learnpythonthehardway.org/book/ex47.html

http://www.diveintopython3.net/unit-testing.html
http://www.diveintopython.net/unit_testing/

http://www.onlamp.com/pub/a/python/2004/12/02/tdd_pyunit.html
and http://www.onlamp.com/pub/a/python/2005/02/03/tdd_pyunit2.html

http://code.tutsplus.com/tutorials/beginning-test-driven-development-in-python--net-30137

http://pythontesting.net/start-here/