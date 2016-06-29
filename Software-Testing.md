
> If you follow modern practices you should probably write the tests while you are writing your project, and not wait until your project is nearly finished.


# Some concepts

* A **test fixture** represents the **preparation** needed to perform one or more tests, and any associate cleanup actions. This may involve, for example, creating temporary or proxy databases, directories, or starting a server process.
* A **test case** is the individual **unit of testing**. It checks for a specific response to a particular set of inputs. 

* A **test suite** is a collection of test cases, test suites, or both. It is used to **aggregate tests** that should be executed together.
* A **test runner** is a component which **orchestrates the execution of tests** and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests.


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