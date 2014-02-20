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

These four methods should be defined to run a suite of tests:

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

The results will be generated in a table called TESTS_RESULTS in the given schema. It means you should have the privilege CREATE_IN on the given schema.

    CREATE OR REPLACE PROCEDURE BEFORE_SUITE()
     P_BEFORE_SUITE: BEGIN
      -- Your code
     END P_BEFORE_SUITE @
    CREATE OR REPLACE PROCEDURE BEFORE()
     P_BEFORE: BEGIN
      -- Your code
     END P_BEFORE @
    CREATE OR REPLACE PROCEDURE AFTER()
     P_AFTER: BEGIN
      -- Your code
     END P_AFTER @
    CREATE OR REPLACE PROCEDURE AFTER_SUITE()
     P_AFTER_SUITE: BEGIN
      -- Your code
     END P_AFTER_SUITE @
    CREATE OR REPLACE PROCEDURE TEST_my_first_test()
     BEGIN
      -- Your code using the test functions.
      ASSERT_EQUALS(EXPECTED,ACTUALS);
     END@

## Internal behavior

First, a table called `TEST_RESULTS` in the given schema will be created. If the table exist, then it will be emptied.

Then, `RUN_SUITE` will execute the `BEFORE_SUITE()` procedure.

After that, the `RUN_SUITE` procedure will query the DB2 catalog to search for procedures that start with `TEST_` and without parameters. 

Once it has the list, before the test execution, it calls the procedure `BEFORE()`, then it call them dynamically (i.e. `CALL TEST_TRANSFER()`), and finally the `AFTER()` procedure followed by a `COMMIT`.

    DECLARE SQLCODE INTEGER DEFAULT 0;
    DECLARE SQLSTATE CHAR(5) DEFAULT '00000';
    DECLARE TEST_PROC_STMT VARCHAR(1024);
    DECLARE PROC_NAME(128);
    DECLARE AT_END BOOLEAN;
    DECLARE ALL_PROCS CURSOR WITH HOLD FOR
      SELECT PROC_NAME
      FROM SYSCAT.PROCEDURES
      WHERE PROC_NAME LIKE 'TEST_%';
    DECLARE CONTINUE HANDLER FOR NOT FOUND
      SET AT_END = TRUE;
    DECLARE ALL CONDITION;

    SET SCHEMA = TRIM(SCHEMA);
    OPEN ALL_PROCS;
    FETCH ALL_PROCS INTO PROC_NAME;
    WHILE (AT_END = FALSE) DO
     BEGIN
      DECLARE CONTINUE HANDLER FOR ALL
        INSERT INTO TEST_RESULTS
        VALUES ('Generated: SQLCode '|| SQLSTATE || ' SQLState ' || SQLSTATE)
      CALL BEFORE();
      SET TEST_PROC_STMT = 'CALL ' || SCHEMA || '.' || TRIM(TEST_PROC_STMT) || '()';
      EXECUTE IMMEDIATE TEST_PROC_STMT;
      CALL AFTER();
     END;
     FETCH ALL_PROCS INTO PROC_NAME;
    END WHILE;

If any exception is raised when executing the test, a message will be written in the `TESTS_RESULTS` table.

At the end of the suite, it executes the `AFTER_SUITE()` with a commit.

Each time a Testing procedure is called, it performs the check and writes the results in the `TESTS_RESULTS` table.

## Other possible features

* Compare the result set of two given query statements.
* Compare two row types.
* Integrate the results into Maven
* Randomize tests. Normally tests are executed sequentially, but if they are executed randomly it will ensure that they work in more cases. http://randomjunit.sourceforge.net/

## Similar projects

* http://code.google.com/p/pluto-test-framework/
* http://utplsql.sourceforge.net/
* https://github.com/sodonnel/plsql-unit-test
* http://www.quest.com/toad-development-suite-for-oracle/code-tester-for-oracle.aspx
* https://github.com/rsim/ruby-plsql-spec
* http://plunit.com/

* https://code.google.com/p/maven-utplsql-plugin/ - Maven plugin for PL/SQL
* http://code.google.com/p/plsqlmaven/ - Maven plugin for PL/SQL

* http://www.dbunit.org/ - http://dbunit.sourceforge.net/ - Database generic tests
* http://sqlunit.sourceforge.net/
* http://pgtap.org/ - Postgres
* http://tsqlt.org/ - SQL Server
* http://en.wikipedia.org/wiki/Test_Anything_Protocol

* http://sqlmag.com/t-sql/unit-test-your-stored-procedures
* http://blogs.msdn.com/b/ssdt/archive/2012/12/07/getting-started-with-sql-server-database-unit-testing-in-ssdt.aspx
* https://maven.apache.org/surefire/maven-surefire-report-plugin/ - Maven tests report