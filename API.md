This set of procedures and functions are the API, and they allow to run assertions by checking values or tables.

All assertions provide two type of calls: With and without message. When there is a message and the assertion fails, it will include the given message in the report. This could help to easily identify the reason of the fail.

**Note**: Try to not use any kind of operation in the values passed to the assertions. Operations like concatenations, substrings, etc., could generate exception before calling the assertion, and this could lead to an invalid error. Please check the [Usage section](Usage#test-general-structure) to see an example of a bad/wrong call.

## General

Signature | Description
----------|------------
`REGISTER_MESSAGE (`<br/>`MESSAGE VARCHAR(256))` | Registers a message for the test that will be used if an exception is raised.
`FAIL ()` | Fails the test.
`FAIL (`<br/>`MESSAGE VARCHAR(256))` | Fails the test and provides a message.

## Booleans

These tests are for boolean data type.

Signature | Description
----------|------------
`ASSERT_BOOLEAN_EQUALS (`<br/>`EXPECTED VARCHAR(32672),`<br/>`ACTUAL VARCHAR(32672))` | Compares two booleans.
`ASSERT_BOOLEAN_EQUALS (`<br/>`MESSAGE VARCHAR(256),`<br/>`EXPECTED VARCHAR(32672),`<br/>`ACTUAL VARCHAR(32672))` | Compares two booleans, providing a message for the test.
`ASSERT_BOOLEAN_TRUE (`<br/>`CONDITION BOOLEAN)` | Checks if the given BOOLEAN has a value of TRUE.
`ASSERT_BOOLEAN_TRUE (`<br/>`MESSAGE VARCHAR(256),`<br/>`CONDITION BOOLEAN)` | Checks if the given BOOLEAN has a value of TRUE, providing a message for the test.
`ASSERT_BOOLEAN_FALSE (`<br/>`CONDITION BOOLEAN)` | Checks if the given BOOLEAN has a value of FALSE.
`ASSERT_BOOLEAN_FALSE (`<br/>`MESSAGE VARCHAR(256),`<br/>`CONDITION BOOLEAN)` | Checks if the given BOOLEAN has a value of FALSE, providing a message for the test.
`ASSERT_BOOLEAN_NULL (`<br/>`CONDITION BOOLEAN)` | Checks if the given boolean is null.
`ASSERT_BOOLEAN_NULL (`<br/>`MESSAGE VARCHAR(256),`<br/>`CONDITION BOOLEAN)` | Checks if the given boolean is null, providing a message for the test.
`ASSERT_BOOLEAN_NOT_NULL (`<br/>`CONDITION BOOLEAN)` | Checks if the given boolean is not null.
`ASSERT_BOOLEAN_NOT_NULL (`<br/>`MESSAGE VARCHAR(256),`<br/>`CONDITION BOOLEAN)` | Checks if the given boolean is not null, providing a message for the test.

## Datetime

These tests are for timestamps, date and time data types.

Signature | Description
----------|------------
`ASSERT_TIMESTAMP_EQUALS (`<br/>`EXPECTED TIMESTAMP,`<br/>`ACTUAL TIMESTAMP)` | Compares two timestamps.
`ASSERT_TIMESTAMP_EQUALS (`<br/>`MESSAGE VARCHAR(256),`<br/>`EXPECTED TIMESTAMP,`<br/>`ACTUAL TIMESTAMP)` | Compares two timestamps, providing a message for the test.
`ASSERT_TIMESTAMP_NULL (`<br/>`VALUE TIMESTAMP)` | Checks if the given timestamp is null.
`ASSERT_TIMESTAMP_NULL (`<br/>`MESSAGE VARCHAR(256),`<br/>`VALUE TIMESTAMP)` | Checks if the given timestamp is null, providing a message for the test.
`ASSERT_TIMESTAMP_NOT_NULL (`<br/>`VALUE TIMESTAMP)` | Checks if the given timestamp is not null.
`ASSERT_TIMESTAMP_NOT_NULL (`<br/>`MESSAGE VARCHAR(256),`<br/>`VALUE TIMESTAMP)` | Checks if the given timestamp is not null, providing a message for the test.
`ASSERT_DATE_EQUALS (`<br/>`EXPECTED DATE,`<br/>`ACTUAL DATE)` | Compares two dates.
`ASSERT_DATE_EQUALS (`<br/>`MESSAGE VARCHAR(256),`<br/>`EXPECTED DATE,`<br/>`ACTUAL DATE)` | Compares two dates, providing a message for the test.
`ASSERT_DATE_NULL (`<br/>`VALUE DATE)` | Checks if the given date is null.
`ASSERT_DATE_NULL (`<br/>`MESSAGE VARCHAR(256),`<br/>`VALUE DATE)` | Checks if the given date is null, providing a message for the test.
`ASSERT_DATE_NOT_NULL (`<br/>`VALUE DATE)` | Checks if the given date is not null.
`ASSERT_DATE_NOT_NULL (`<br/>`MESSAGE VARCHAR(256),`<br/>`VALUE DATE)` | Checks if the given date is not null, providing a message for the test.
`ASSERT_TIME_EQUALS (`<br/>`EXPECTED TIME,`<br/>`ACTUAL TIME)` | Compares two times.
`ASSERT_TIME_EQUALS (`<br/>`MESSAGE VARCHAR(256),`<br/>`EXPECTED TIME,`<br/>`ACTUAL TIME)` | Compares two times, providing a message for the test.
`ASSERT_TIME_NULL (`<br/>`VALUE TIME)` | Checks if the given time is null.
`ASSERT_TIME_NULL (`<br/>`MESSAGE VARCHAR(256),`<br/>`VALUE TIME)` | Checks if the given time is null, providing a message for the test.
`ASSERT_TIME_NOT_NULL (`<br/>`VALUE TIME)` | Checks if the given time is not null.
`ASSERT_TIME_NOT_NULL (`<br/>`MESSAGE VARCHAR(256),`<br/>`VALUE TIME)` | Checks if the given time is not null, providing a message for the test.

## Decimals

These tests are for real, double, float and decfloat data types.

Signature | Description
----------|------------
`ASSERT_DEC_EQUALS (`<br/>`EXPECTED DOUBLE,`<br/>`ACTUAL DOUBLE)` | Compares two decimals.
`ASSERT_DEC_EQUALS (`<br/>`MESSAGE VARCHAR(256),`<br/>`EXPECTED DOUBLE,`<br/>`ACTUAL DOUBLE)` | Compares two decimals, providing a message for the test.
`ASSERT_DEC_NULL (`<br/>`VALUE DOUBLE)` | Checks if the given decimal is null.
`ASSERT_DEC_NULL (`<br/>`MESSAGE VARCHAR(256),`<br/>`VALUE DOUBLE)` | Checks if the given decimal is null, providing a message for the test.
`ASSERT_DEC_NOT_NULL (`<br/>`VALUE DOUBLE)` | Checks if the given decimal is not null.
`ASSERT_DEC_NOT_NULL (`<br/>`MESSAGE VARCHAR(256),`<br/>`OBJECT DOUBLE)` | Checks if the given decimal is not null, providing a message for the test.

## Integers

These tests are for smallint, int, and bigint data types.

Name | Description
-----|------------
`ASSERT_INT_EQUALS (`<br/>`EXPECTED BIGINT,`<br/>`ACTUAL BIGINT)` | Compares two integers.
`ASSERT_INT_EQUALS (`<br/>`MESSAGE VARCHAR(256),`<br/>`EXPECTED BIGINT,`<br/>`ACTUAL BIGINT)` | Compares two integers, providing a message for the test.
`ASSERT_INT_NULL (`<br/>`VALUE BIGINT)` | Checks if the given integer is null.
`ASSERT_INT_NULL (`<br/>`MESSAGE VARCHAR(256),`<br/>`VALUE BIGINT)` | Checks if the given integer is null, providing a message for the test.
`ASSERT_INT_NOT_NULL (`<br/>`VALUE BIGINT)` | Checks if the given integer is not null.
`ASSERT_INT_NOT_NULL (`<br/>`MESSAGE VARCHAR(256),`<br/>`VALUE BIGINT)` | Checks if the given integer is not null, providing a message for the test.

## Strings

These assertions are for char and varchar data type.

Signature | Description
----------|------------
`ASSERT_STRING_EQUALS (`<br/>`EXPECTED VARCHAR(32672),`<br/>`ACTUAL VARCHAR(32672))` | Compares two strings.
`ASSERT_STRING_EQUALS (`<br/>`MESSAGE VARCHAR(256),`<br/>`EXPECTED VARCHAR(32672),`<br/>`ACTUAL VARCHAR(32672))` | Compares two strings, providing a message for the test.
`ASSERT_STRING_NULL (`<br/>`STRING VARCHAR(32672))` | Checks if the given string is null.
`ASSERT_STRING_NULL (`<br/>`MESSAGE VARCHAR(256),`<br/>`STRING VARCHAR(32672))` | Checks if the given string is null, providing a message for the test.
`ASSERT_STRING_NOT_NULL (`<br/>`STRING VARCHAR(32672))` | Checks if the given string is not null.
`ASSERT_STRING_NOT_NULL (`<br/>`MESSAGE VARCHAR(256),`<br/>`STRING VARCHAR(32672))` | Checks if the given string is not null, providing a message for the test.

## Tables

Signature | Description
----------|------------
`ASSERT_TABLE_EQUALS (`<br/>`EXPECTED_SCHEMA VARCHAR(128),`<br/>`EXPECTED_TABLE_NAME VARCHAR(128),`<br/>`ACTUAL_SCHEMA VARCHAR(128),`<br/>`ACTUAL_TABLE_NAME VARCHAR(128))` | Compares two tables in structure and content.
`ASSERT_TABLE_EQUALS (`<br/>`MESSAGE VARCHAR(256),`<br/>`EXPECTED_SCHEMA VARCHAR(128),`<br/>`EXPECTED_TABLE_NAME VARCHAR(128), ACTUAL_SCHEMA VARCHAR(128),`<br/>`ACTUAL_TABLE_NAME VARCHAR(128))` | Compares two tables in structure and content, providing a message for the test.
`ASSERT_TABLE_EMPTY (`<br/>`SCHEMA VARCHAR(128),`<br/>`TABLE_NAME VARCHAR(128))` | Checks if the given table is empty.
`ASSERT_TABLE_EMPTY (`<br/>`MESSAGE VARCHAR(256),`<br/>`SCHEMA VARCHAR(128),`<br/>`TABLE_NAME VARCHAR(128))` | Checks if the given table is empty, providing a message to the test.
`ASSERT_TABLE_NON_EMPTY (`<br/>`SCHEMA VARCHAR(128),`<br/>`TABLE_NAME VARCHAR(128))` | Checks if the given table is not empty.
`ASSERT_TABLE_NON_EMPTY (`<br/>`MESSAGE VARCHAR(256),`<br/>`SCHEMA VARCHAR(128),`<br/>`TABLE_NAME VARCHAR(128))` | Checks if the given table is not empty, providing a message to the test.

**NOTE**: If the provided message, of any of the values exceeds the precision defined here, DB2 will throw an exception that is not related to the assertion. Make sure your message is shorter than 256 chars, and the precision of the asserted data type is greater than the provided.

# RUN_SUITE

This is the main procedure of this framework. It can be called in four ways

1. All tests in a suite
2. A test in a suite
3. Execution of test with a previous order.
4. Self-testing (not direct call)

Also, it returns an error code about the execution:

 * 0: No errors in execution, all tests passed.
 * 1: At least one test failed or had an error.
 * 2: Error executing this procedure.
