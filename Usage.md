## Suite definition

Each test is defined in a stored procedure without parameters and the name must start with TEST_. For example:

    TEST_CHECK_RATE()

All procedures in a same schema belongs to the same test suite. A schema defines a test suite, and you run all tests in a given suite by calling the procedure: `RUN_SUITE(SCHEMA VARCHAR(128))`. For example, for the test suite `DB2INST1`, you execute:

    RUN_SUITE('DB2INST1')

This will run all tests defined in the `DB2INST1` schema.

**NOTE**: It is very important to indicate the name of the suite in capitals. Otherwise, the framework will search for a schema in no-capitals, which is not common.

The results will be generated in a table called REPORT_TESTS in the given schema. It means you should have the privilege CREATE_IN on the given schema.

## Test fixtures

These four procedures could be defined in a suite of tests, to initialize, establish or clean the execution environment.

Name | Description
-----|------------
`ONE_TIME_SETUP()` | Executed at the very beginning of the tests suite.
`SETUP()` | Executed before each test.
`TEAR_DOWN()` | Executed after each test.
`ONE_TIME_TEAR_DOWN()` | Executed at the end after all tests.

## Test general structure

When you want to create a test suite from a file, your file will have the following structure:

    -- Test fixtures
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

    -- Tests
    CREATE OR REPLACE PROCEDURE TEST_my_first_test()
     BEGIN
      -- Your code using the test functions.
      ASSERT_STRING_EQUALS(EXPECTED, ACTUALS);
     END@
