This is the intention of this project. This is the initial planing:

The stored procedures it should include

Name | Description
-----|------------
`ASSERT_TRUE(CONDITION BOOLEAN)` | Checks if the given BOOLEAN has a values of TRUE.
`ASSERT_TRUE(MESSAGE VARCHAR(64), CONDITION BOOLEAN)` | Checks if the given BOOLEAN has a values of TRUE, providing a message of the test.
`ASSERT_FALSE(CONDITION BOOLEAN)` | Checks if the given BOOLEAN has a values of TRUE.
`ASSERT_FALSE(MESSAGE VARCHAR(64), CONDITION BOOLEAN)` | Checks if the given BOOLEAN has a values of TRUE, providing a message of the test.
`ASSERT_EQUALS(EXPECTED BIGINT, ACTUAL BIGINT)` | Compares two integers.
`ASSERT_EQUALS(MESSAGE VARCHAR(64), EXPECTED BIGINT, ACTUAL BIGINT)` | Compares two integers, providing a message of the test.
`ASSERT_EQUALS(EXPECTED DOUBLE, DOUBLE)` | Compares two decimals.
`ASSERT_EQUALS(MESSAGE VARCHAR(64), EXPECTED DOUBLE, ACTUAL DOUBLE)` | Compares two decimals, providing a message of the test.
`ASSERT_EQUALS(EXPECTED VARCHAR(32672), ACTUAL VARCHAR(32672))` | Compares two strings.
`ASSERT_EQUALS(MESSAGE VARCHAR(64), EXPECTED VARCHAR(32672), ACTUAL VARCHAR(32672))` | Compares two decimals, providing a message of the test.
`ASSERT_EQUALS(EXPECTED VARCHAR(257), ACTUAL VARCHAR(257))` | Compares two tables (with schema.)
`ASSERT_EQUALS(MESSAGE VARCHAR(64), EXPECTED VARCHAR(257), ACTUAL VARCHAR(257))` | Compares two tables (with schema), providing a message of the test.
`ASSERT_NULL(CONDITION BOOLEAN)` | Checks if the given boolean is null.
`ASSERT_NULL(MESSAGE VARCHAR(64), CONDITION BOOLEAN)` | Checks if the given boolean is null, providing a message of the test.
`ASSERT_NULL(OBJECT BIGINT)` | Checks if the given integer is null.
`ASSERT_NULL(MESSAGE VARCHAR(64), OBJECT BIGINT)` | Checks if the given integer is null, providing a message of the test.
`ASSERT_NULL(OBJECT DOUBLE)` | Checks if the given decimal is null.
`ASSERT_NULL(MESSAGE VARCHAR(64), OBJECT DOUBLE)` | Checks if the given decimal is null, providing a message of the test.
`ASSERT_NULL(OBJECT VARCHAR(32672))` | Checks if the given string is null.
`ASSERT_NULL(MESSAGE VARCHAR(64), OBJECT VARCHAR(32672))` | Checks if the given string is null, providing a message of the test.
`ASSERT_NOT_NULL(OBJECT BOOLEAN)` | Checks if the given boolean is not null.
`ASSERT_NOT_NULL(MESSAGE VARCHAR(64), OBJECT BOOLEAN)` | Checks if the given boolean is not null, providing a message of the test.
`ASSERT_NOT_NULL(OBJECT BIGINT)` | Checks if the given integer is not null.
`ASSERT_NOT_NULL(MESSAGE VARCHAR(64), OBJECT BIGINT)` | Checks if the given integer is not null, providing a message of the test.
`ASSERT_NOT_NULL(OBJECT DOUBLE)` | Checks if the given decimal is not null.
`ASSERT_NOT_NULL(MESSAGE VARCHAR(64), OBJECT DOUBLE)` | Checks if the given decimal is not null, providing a message of the test.
`ASSERT_NOT_NULL(OBJECT VARCHAR(32672))` | Checks if the given string is not null.
`ASSERT_NOT_NULL(MESSAGE VARCHAR(64), OBJECT VARCHAR(32672))` | Checks if the given string is not null, providing a message of the test.
`ASSERT_EMPTY (TABLE VARCHAR(257))` | Checks if the given table is empty.
`ASSERT_EMPTY (MESSAGE VARCHAR(64), TABLE VARCHAR(257))` | Checks if the given table is empty, providing a message of the test.
`ASSERT_NOT_EMPTY (TABLE VARCHAR(257))` | Checks if the given table is not empty.
`ASSERT_NOT_EMPTY (MESSAGE VARCHAR(64), TABLE VARCHAR(257))` | Checks if the given table is not empty, providing a message of the test.
`FAIL()` | Fail the test.
`FAIL (MESSAGE VARCHAR(64))` | Fail the test, providing a message.
`EXPECTED (SQLSTATE CHAR(5), PROCEDURE VARCHAR(257))` | Execute the given stored procedure (with a schema), and expect the given SQL state.
`EXPECTED (MESSAGE VARCHAR(64), SQLSTATE CHAR(5), PROCEDURE VARCHAR(257))` | Execute the given stored procedure (with a schema), and expect the given SQL state, providing a message of the test.

There will be other methods to set the environment

Name | Description
-----|------------
`BEFORE()` | Executed before each test.
`AFTER()` | Executed after each test.
`BEFORE_SUITE()` | Executed at the very beginning of the tests suite.
`AFTER_SUITE()` | Executed at the end after all tests.

## Suite definition

Each test is a stored procedure without parameters and the name starts with TEST_. For example:

    TEST_CHECK_RATE()

Once you have created your tests suite in a schema, you run the test by calling the procedure: `RUN_SUITE(SCHEMA VARCHAR(128))`

   RUN_SUITE('DB2INST1')

This will run all tests defined in the `db2inst1`schema.




## Other possible features

* Compare the result set of two given query statements.