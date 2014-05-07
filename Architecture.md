This architecture is based on the Wikipedia article about [xUnit](https://en.wikipedia.org/wiki/XUnit)

## Test runner

TODO
A test runner is an executable program that runs tests implemented using an xUnit framework and reports the test results.[1]

## Test case

The test cases are each of the stored procedure that its name starts by `TEST_` and that does not have any IN/OUT arguments.

## Test fixtures

The four stored procedures called `ONE_TIME_SETUP`, `SETUP`, `TEAR_DOWN` and `ONE_TIME_TEAR_DOWN`

## Test suites

A test suite is a schema under the stored procedures are defined.

## Test execution

The execution has the structure setup > test > tearDown. For more information, check the [source code](https://github.com/angoca/db2unit/blob/master/src/main/sql-pl/Body.sql#L276)

## Test result formatter

The results are stored in a table called `REPORT_TESTS`. At the end of the execution, the report is presented to the user, however it can be accessed later by querying this table.

## Assertions

The framework has a set of assertion for all data types.

For more information about the assertions, please check the [API section](https://github.com/angoca/db2unit/wiki/API).