This is the set of procedures and functions that are part of the API, and they allow to run tests by checking values or tables.

All assertions provide two type of calls: With and without message. When there is a message, and the assertion fails, it will include the given message in the report. This could help to easily identify the reason of the fail.

**Note**: Try to not use any kind of operation in the values passed to the assertions. Operations like concatenations, substrings, etc., could generate exception before calling the assertion, and this could lead to an invalid error. Please check the [Usage section](Usage#test-general-structure) to see an example of a bad/wrong call.

## General

Signature | Description
----------|------------
`REGISTER_MESSAGE (`<br/>`MESSAGE VARCHAR(256)`<br/>`)` | Register a message for the test, and it will be used if an exception is raised.
`FAIL ()` | Fail the test.
`FAIL (`<br/>`MESSAGE VARCHAR(256)`<br/>`)` | Fail the test, providing a message.

## Booleans

These tests are for boolean data type.

Signature | Description
----------|------------
`ASSERT_BOOLEAN_EQUALS (`<br/>`EXPECTED VARCHAR(32672),`<br/>`ACTUAL VARCHAR(32672)`<br/>`)` | Compares two booleans.
`ASSERT_BOOLEAN_EQUALS (`<br/>`MESSAGE VARCHAR(256),`<br/>`EXPECTED VARCHAR(32672),`<br/>`ACTUAL VARCHAR(32672)`<br/>`)` | Compares two booleans, providing a message to the test.
`ASSERT_BOOLEAN_TRUE (`<br/>`CONDITION BOOLEAN`<br/>`)` | Checks if the given BOOLEAN has a value of TRUE.
`ASSERT_BOOLEAN_TRUE (`<br/>`MESSAGE VARCHAR(256),`<br/>`CONDITION BOOLEAN`<br/>`)` | Checks if the given BOOLEAN has a value of TRUE, providing a message to the test.
`ASSERT_BOOLEAN_FALSE (`<br/>`CONDITION BOOLEAN`<br/>`)` | Checks if the given BOOLEAN has a values of FALSE.
`ASSERT_BOOLEAN_FALSE (`<br/>`MESSAGE VARCHAR(256),`<br/>`CONDITION BOOLEAN`<br/>`)` | Checks if the given BOOLEAN has a values of FALSE, providing a message to the test.
`ASSERT_BOOLEAN_NULL (`<br/>`CONDITION BOOLEAN`<br/>`)` | Checks if the given boolean is null.
`ASSERT_BOOLEAN_NULL (`<br/>`MESSAGE VARCHAR(256),`<br/>`CONDITION BOOLEAN`<br/>`)` | Checks if the given boolean is null, providing a message to the test.
`ASSERT_BOOLEAN_NOT_NULL (`<br/>`CONDITION BOOLEAN`<br/>`)` | Checks if the given boolean is not null.
`ASSERT_BOOLEAN_NOT_NULL (`<br/>`MESSAGE VARCHAR(256),`<br/>`CONDITION BOOLEAN`<br/>`)` | Checks if the given boolean is not null, providing a message to the test.

## Datetime

These tests are for timestamps, date and time data types.

Signature | Description
----------|------------
`ASSERT_TIMESTAMP_EQUALS (EXPECTED TIMESTAMP, ACTUAL TIMESTAMP)` | Compares two timestamps.
`ASSERT_TIMESTAMP_EQUALS (MESSAGE VARCHAR(256), EXPECTED TIMESTAMP, ACTUAL TIMESTAMP)` | Compares two timestamps, providing a message to the test.
`ASSERT_TIMESTAMP_NULL (VALUE TIMESTAMP)` | Checks if the given timestamp is null.
`ASSERT_TIMESTAMP_NULL (MESSAGE VARCHAR(256), VALUE TIMESTAMP)` | Checks if the given timestamp is null, providing a message of the test.
`ASSERT_TIMESTAMP_NOT_NULL (VALUE TIMESTAMP)` | Checks if the given timestamp is not null.
`ASSERT_TIMESTAMP_NOT_NULL (MESSAGE VARCHAR(256), OBJECT TIMESTAMP)` | Checks if the given timestamp is not null, providing a message to the test.
`ASSERT_DATE_EQUALS (EXPECTED DATE, ACTUAL DATE)` | Compares two dates.
`ASSERT_DATE_EQUALS (MESSAGE VARCHAR(256), EXPECTED DATE, ACTUAL DATE)` | Compares two dates, providing a message to the test.
`ASSERT_DATE_NULL (VALUE DATE)` | Checks if the given date is null.
`ASSERT_DATE_NULL (MESSAGE VARCHAR(256), VALUE DATE)` | Checks if the given date is null, providing a message of the test.
`ASSERT_DATE_NOT_NULL (VALUE DATE)` | Checks if the given date is not null.
`ASSERT_DATE_NOT_NULL (MESSAGE VARCHAR(256), OBJECT DATE)` | Checks if the given date is not null, providing a message to the test.
`ASSERT_TIME_EQUALS (EXPECTED TIME, ACTUAL TIME)` | Compares two times.
`ASSERT_TIME_EQUALS (MESSAGE VARCHAR(256), EXPECTED TIME, ACTUAL TIME)` | Compares two times, providing a message to the test.
`ASSERT_TIME_NULL (VALUE TIME` | Checks if the given time is null.
`ASSERT_TIME_NULL (MESSAGE VARCHAR(256), VALUE TIME)` | Checks if the given time is null, providing a message of the test.
`ASSERT_TIME_NOT_NULL (VALUE TIME)` | Checks if the given time is not null.
`ASSERT_TIME_NOT_NULL (MESSAGE VARCHAR(256), OBJECT TIME)` | Checks if the given time is not null, providing a message to the test.

## Decimals

These tests are for real, double, float and decfloat data types.

Signature | Description
----------|------------
`ASSERT_DEC_EQUALS (EXPECTED DOUBLE, ACTUAL DOUBLE)` | Compares two decimals.
`ASSERT_DEC_EQUALS (MESSAGE VARCHAR(256), EXPECTED DOUBLE, ACTUAL DOUBLE)` | Compares two decimals, providing a message to the test.
`ASSERT_DEC_NULL (VALUE DOUBLE)` | Checks if the given decimal is null.
`ASSERT_DEC_NULL (MESSAGE VARCHAR(256), VALUE DOUBLE)` | Checks if the given decimal is null, providing a message of the test.
`ASSERT_DEC_NOT_NULL (VALUE DOUBLE)` | Checks if the given decimal is not null.
`ASSERT_DEC_NOT_NULL (MESSAGE VARCHAR(256), OBJECT DOUBLE)` | Checks if the given decimal is not null, providing a message to the test.

## Integers

These tests are for smallint, int, and bigint data types.

Name | Description
-----|------------
`ASSERT_INT_EQUALS (EXPECTED BIGINT, ACTUAL BIGINT)` | Compares two integers.
`ASSERT_INT_EQUALS (MESSAGE VARCHAR(256), EXPECTED BIGINT, ACTUAL BIGINT)` | Compares two integers, providing a message to the test.
`ASSERT_INT_NULL (VALUE BIGINT)` | Checks if the given integer is null.
`ASSERT_INT_NULL (MESSAGE VARCHAR(256), VALUE BIGINT)` | Checks if the given integer is null, providing a message to the test.
`ASSERT_INT_NOT_NULL (VALUE BIGINT)` | Checks if the given integer is not null.
`ASSERT_INT_NOT_NULL (MESSAGE VARCHAR(256), VALUE BIGINT)` | Checks if the given integer is not null, providing a message to the test.

## Strings

These assertions are for char and varchar data type.

Signature | Description
----------|------------
`ASSERT_STRING_EQUALS (EXPECTED VARCHAR(32672), ACTUAL VARCHAR(32672))` | Compares two strings.
`ASSERT_STRING_EQUALS (MESSAGE VARCHAR(256), EXPECTED VARCHAR(32672), ACTUAL VARCHAR(32672))` | Compares two strings, providing a message to the test.
`ASSERT_STRING_NULL (STRING VARCHAR(32672))` | Checks if the given string is null.
`ASSERT_STRING_NULL (MESSAGE VARCHAR(256), STRING VARCHAR(32672))` | Checks if the given string is null, providing a message to the test.
`ASSERT_STRING_NOT_NULL (STRING VARCHAR(32672))` | Checks if the given string is not null.
`ASSERT_STRING_NOT_NULL (MESSAGE VARCHAR(256), STRING VARCHAR(32672))` | Checks if the given string is not null, providing a message to the test.

## Tables

Signature | Description
----------|------------
`ASSERT_TABLE_EQUALS (EXPECTED_SCHEMA VARCHAR(128), EXPECTED_TABLE_NAME VARCHAR(128), ACTUAL_SCHEMA VARCHAR(128), ACTUAL_TABLE_NAME VARCHAR(128))` | Compares two tables in structure and content.
`ASSERT_TABLE_EQUALS (MESSAGE VARCHAR(256), EXPECTED_SCHEMA VARCHAR(128), EXPECTED_TABLE_NAME VARCHAR(128), ACTUAL_SCHEMA VARCHAR(128), ACTUAL_TABLE_NAME VARCHAR(128))` | Compares two tables in structure and content, providing a message to the test.
`ASSERT_TABLE_EMPTY (SCHEMA VARCHAR(128), TABLE_NAME VARCHAR(128))` | Checks if the given table is empty.
`ASSERT_TABLE_EMPTY (MESSAGE VARCHAR(256), SCHEMA VARCHAR(128), TABLE_NAME VARCHAR(128))` | Checks if the given table is empty, providing a message to the test.
`ASSERT_TABLE_NON_EMPTY (SCHEMA VARCHAR(128), TABLE_NAME VARCHAR(128))` | Checks if the given table is not empty.
`ASSERT_TABLE_NON_EMPTY (MESSAGE VARCHAR(256), SCHEMA VARCHAR(128), TABLE_NAME VARCHAR(128))` | Checks if the given table is not empty, providing a message to the test.

**NOTE**: If the provided message, of any of the values exceeds the precision defined here, DB2 will throw an exception that is not related to the assertion. Make sure your message is shorter than 256 chars, and the precision of the assertion is less that the provided.

# RUN_SUITE

This is the main procedure of this framework. It can be called in four ways

1. All tests in a suite
2. A test in a suite
3. Execution of test with a previous order.
4. Self-testing (not direct call)

Also, it returns an error code about the execution:

 * 0: no errors in execution, all tests passed.
 * 1: At least one test failed or had an error.
 * 2: Error executing this procedure. 