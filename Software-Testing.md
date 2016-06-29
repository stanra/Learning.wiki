
> If you follow modern practices you should probably write the tests while you are writing your project, and not wait until your project is nearly finished.

Need to make sure that all the tests actually test functionality - even unit test. If you don't need to change the tests if you change a functionality, then the value of the test is really low. 

# Some concepts

* A **test fixture** represents the **preparation** needed to perform one or more tests, and any associate cleanup actions. This may involve, for example, creating temporary or proxy databases, directories, or starting a server process.
* A **test case** is the individual **unit of testing**. It checks for a specific response to a particular set of inputs. 

* A **test suite** is a collection of test cases, test suites, or both. It is used to **aggregate tests** that should be executed together.
* A **test runner** is a component which **orchestrates the execution of tests** and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests.

# Methodologies

## *Test First* and *Test Driven Development*
[[*Test First*|Test First Progamming]] and [[*Test Driven Development*|Test Driven Development]]  are at the base of *Agile* methodologies and have been pretty popular in the past years.

Recently some concern have emerged, as detailed [here](http://pythontesting.net/agile/is-tdd-dead/) (biased?).

### Advantages

Methodologies that need to write the tests first have a few advantages : 
* no adding of non-necessary code
* writing the code has no influence on designing the tests
* ensure that the testing is actually done
* helps with understanding and improving the specs

Early feedback is always appreciated, the sooner the better!

### The concerns

Globally, the main point seems to be that Unit test with *TDD* is great, but shouldn't be the only testing focus. *system test* are actually what decide if the program works.

Besides, designing the code based on the tests is not a better idea than designing the tests from the code, and it is what happens when going too far in the *TDD* focus. 

*TDD* encourages *continuous testing* which requires fast tests. This is often pushed too far, rejecting tests that are not instant. But don't actually need to run the tests every 5 minutes right ? And could have 2 tests groups, one excluding the slow tests. It seems a very counter  efficient idea to discard some test cases because they are not convenient.

In short, as always, *TDD* is not a bad thing, and is useful for many dev, but extremism is bad.

Should never lose the sight that testing is for improving the code quality, not for testing. (e.g structure the code in a way that makes the code coverage 'artificially' easier to get higher. 

Need to avoid adding tests for too many special cases of internal functions : it is a loss of time, and every design change becomes a lot more costly.
 
# How to write tests ?

DO's:
Make sure every non-trivial method is tested
EG: get_account_status() →
test_get_account_status()
For every branch of logic within each method, create
EG: withdraw_cash() →
test_withdraw_test_normal()
test_withdraw_test_overdraft()
test_withdraw_test_disallowed()
DONT's:
No need to test trivial getters/setters
Don't stack all the logical pathways into a single long test for the method being tested. Instead, split them up as above


# Notes

* Code coverage is a useful metric (but not sufficient ?)

* Every unit test should be completely independent of every other unit test. You'll have to build-up any necessary objects and context to make that specific unit testable.


Ping-Pong Programming: A TDD pair programming technique in which one developer writes the unit test while the other makes the tests pass, and then they switch roles.


* unit tests should be fast. We want to run the tests all the time (literally) so slow tests is annoying. Some tests will inevitably be slow, these should be separated, and run regularly (not continuously like the others)

# Additional Reading

https://web.archive.org/web/20150315073817/http://www.xprogramming.com/testfram.htm



# Sources
<https://docs.python.org/3.5/library/unittest.html>

<http://docs.python-guide.org/en/latest/writing/tests/>

http://code.tutsplus.com/tutorials/beginning-test-driven-development-in-python--net-30137

http://pythontesting.net/start-here/ 