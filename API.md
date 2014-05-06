These are the procedures in the API that allows to check your values.

## General

Name | Description
-----|------------
`FAIL()` | Fail the test.
`FAIL (MESSAGE VARCHAR(64))` | Fail the test, providing a message.

## Strings

These assertions are for char and varchar data type.

Name | Description
-----|------------
`ASSERT_EQUALS(EXPECTED VARCHAR(32672), ACTUAL VARCHAR(32672))` | Compares two strings.
`ASSERT_EQUALS(MESSAGE VARCHAR(64), EXPECTED VARCHAR(32672), ACTUAL VARCHAR(32672))` | Compares two strings, providing a message to the test.
`ASSERT_NULL(STRING VARCHAR(32672))` | Checks if the given string is null.
`ASSERT_NULL(MESSAGE VARCHAR(64), STRING VARCHAR(32672))` | Checks if the given string is null, providing a message to the test.
`ASSERT_NOT_NULL(STRING VARCHAR(32672))` | Checks if the given string is not null.
`ASSERT_NOT_NULL(MESSAGE VARCHAR(64), STRING VARCHAR(32672))` | Checks if the given string is not null, providing a message to the test.

## Booleans

These tests are for boolean data type.

Name | Description
-----|------------
`ASSERT_TRUE(CONDITION BOOLEAN)` | Checks if the given BOOLEAN has a value of TRUE.
`ASSERT_TRUE(MESSAGE VARCHAR(64), CONDITION BOOLEAN)` | Checks if the given BOOLEAN has a value of TRUE, providing a message to the test.
`ASSERT_FALSE(CONDITION BOOLEAN)` | Checks if the given BOOLEAN has a values of FALSE.
`ASSERT_FALSE(MESSAGE VARCHAR(64), CONDITION BOOLEAN)` | Checks if the given BOOLEAN has a values of FALSE, providing a message to the test.
`ASSERT_NULL(CONDITION BOOLEAN)` | Checks if the given boolean is null.
`ASSERT_NULL(MESSAGE VARCHAR(64), CONDITION BOOLEAN)` | Checks if the given boolean is null, providing a message to the test.
`ASSERT_NOT_NULL(CONDITION BOOLEAN)` | Checks if the given boolean is not null.
`ASSERT_NOT_NULL(MESSAGE VARCHAR(64), CONDITION BOOLEAN)` | Checks if the given boolean is not null, providing a message to the test.

## Integers

These tests are for smallint, int, and bigint data types.

Name | Description
-----|------------
`ASSERT_EQUALS(EXPECTED BIGINT, ACTUAL BIGINT)` | Compares two integers.
`ASSERT_EQUALS(MESSAGE VARCHAR(64), EXPECTED BIGINT, ACTUAL BIGINT)` | Compares two integers, providing a message to the test.
`ASSERT_NULL(VALUE BIGINT)` | Checks if the given integer is null.
`ASSERT_NULL(MESSAGE VARCHAR(64), VALUE BIGINT)` | Checks if the given integer is null, providing a message to the test.
`ASSERT_NOT_NULL(VALUE BIGINT)` | Checks if the given integer is not null.
`ASSERT_NOT_NULL(MESSAGE VARCHAR(64), VALUE BIGINT)` | Checks if the given integer is not null, providing a message to the test.

## Decimals

These tests are for real, double, float and decfloat data types.

Name | Description
-----|------------
`ASSERT_EQUALS(EXPECTED DOUBLE, ACTUAL DOUBLE)` | Compares two decimals.
`ASSERT_EQUALS(MESSAGE VARCHAR(64), EXPECTED DOUBLE, ACTUAL DOUBLE)` | Compares two decimals, providing a message to the test.
`ASSERT_NULL(VALUE DOUBLE)` | Checks if the given decimal is null.
`ASSERT_NULL(MESSAGE VARCHAR(64), VALUE DOUBLE)` | Checks if the given decimal is null, providing a message of the test.
`ASSERT_NOT_NULL(VALUE DOUBLE)` | Checks if the given decimal is not null.
`ASSERT_NOT_NULL(MESSAGE VARCHAR(64), OBJECT DOUBLE)` | Checks if the given decimal is not null, providing a message to the test.

----

This list of procedures represents the routines that will be developed in the future.

Name | Description
-----|------------
`ASSERT_EQUALS(EXPECTED VARCHAR(257), ACTUAL VARCHAR(257))` | Compares two tables (with schema.)
`ASSERT_EQUALS(MESSAGE VARCHAR(64), EXPECTED VARCHAR(257), ACTUAL VARCHAR(257))` | Compares two tables (with schema), providing a message of the test.
`ASSERT_EMPTY (TABLE VARCHAR(257))` | Checks if the given table is empty.
`ASSERT_EMPTY (MESSAGE VARCHAR(64), TABLE VARCHAR(257))` | Checks if the given table is empty, providing a message of the test.
`ASSERT_NOT_EMPTY (TABLE VARCHAR(257))` | Checks if the given table is not empty.
`ASSERT_NOT_EMPTY (MESSAGE VARCHAR(64), TABLE VARCHAR(257))` | Checks if the given table is not empty, providing a message of the test.
`EXPECTED (SQLSTATE CHAR(5), PROCEDURE VARCHAR(257))` | Execute the given stored procedure (with a schema), and expect the given SQL state.
`EXPECTED (MESSAGE VARCHAR(64), SQLSTATE CHAR(5), PROCEDURE VARCHAR(257))` | Execute the given stored procedure (with a schema), and expect the given SQL state, providing a message of the test.
