This is the intention of this project. This is the initial planing:

The stored procedures it should include

Name | Description
-----|------------
ASSERT_TRUE(BOOLEAN) | Checks if the given BOOLEAN has a values of TRUE.
ASSERT_TRUE(VARCHAR(64), BOOLEAN) | Checks if the given BOOLEAN has a values of TRUE, providing a message of the test.
ASSERT_FALSE(BOOLEAN) | Checks if the given BOOLEAN has a values of TRUE.
ASSERT_FALSE(VARCHAR(64), BOOLEAN) | Checks if the given BOOLEAN has a values of TRUE, providing a message of the test.
ASSERT_EQUALS(BIGINT, BIGINT) | Compares two integers.
ASSERT_EQUALS(VARCHAR(64), BIGINT, BIGINT) | Compares two integers, providing a message of the test.
ASSERT_EQUALS(DOUBLE, DOUBLE) | Compares two decimals.
ASSERT_EQUALS(VARCHAR(64), DOUBLE, DOUBLE) | Compares two decimals, providing a message of the test.
ASSERT_EQUALS(VARCHAR(32672), VARCHAR(32672)) | Compares two strings.
ASSERT_EQUALS(VARCHAR(64), VARCHAR(32672), VARCHAR(32672)) | Compares two decimals, providing a message of the test.
ASSERT_EQUALS(VARCHAR(128), VARCHAR(128)) | Compares two tables in the current schema.
ASSERT_EQUALS(VARCHAR(64), VARCHAR(128), VARCHAR(128)) | Compares two decimals in the current schema, providing a message of the test.
ASSERT_EQUALS(VARCHAR(128), VARCHAR(128), VARCHAR(128), VARCHAR(128)) | Compares two tables in a specific schema.
ASSERT_EQUALS(VARCHAR(64), VARCHAR(128), VARCHAR(128)) | Compares two decimals in a specific schema, providing a message of the test.
ASSERT_NULL(BOOLEAN) | Checks if the given boolean is null.
ASSERT_NULL(VARCHAR(64), BOOLEAN) | Checks if the given boolean is null, providing a message of the test.
ASSERT_NULL(BIGINT) | Checks if the given integer is null.
ASSERT_NULL(VARCHAR(64), BIGINT) | Checks if the given integer is null, providing a message of the test.
ASSERT_NULL(DOUBLE) | Checks if the given decimal is null.
ASSERT_NULL(VARCHAR(64), DOUBLE) | Checks if the given decimal is null, providing a message of the test.
ASSERT_NULL(VARCHAR(32672)) | Checks if the given string is null.
ASSERT_NULL(VARCHAR(64), VARCHAR(32672)) | Checks if the given string is null, providing a message of the test.
ASSERT_NOT_NULL(BOOLEAN) | Checks if the given boolean is not null.
ASSERT_NOT_NULL(VARCHAR(64), BOOLEAN) | Checks if the given boolean is not null, providing a message of the test.
ASSERT_NOT_NULL(BIGINT) | Checks if the given integer is not null.
ASSERT_NOT_NULL(VARCHAR(64), BIGINT) | Checks if the given integer is not null, providing a message of the test.
ASSERT_NOT_NULL(DOUBLE) | Checks if the given decimal is not null.
ASSERT_NOT_NULL(VARCHAR(64), DOUBLE) | Checks if the given decimal is not null, providing a message of the test.
ASSERT_NOT_NULL(VARCHAR(32672)) | Checks if the given string is not null.
ASSERT_NOT_NULL(VARCHAR(64), VARCHAR(32672)) | Checks if the given string is not null, providing a message of the test.
FAIL() | Fail the test.
FAIL (VARCHAR(64)) | Fail the test, providing a message.

For the moment, it does not have relation with http://db2unit.sourceforge.net/