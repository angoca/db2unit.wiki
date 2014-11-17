You can run the included example that has different types of tests with different generated messages.

First, you need to install the example in the database (The file is included in the sources: https://github.com/angoca/db2unit/blob/master/src/examples/sql-pl/Tests_DB2UNIT_EXAMPLE.sql)

    cd examples
    cd sql-pl
    db2 -tf Tests_DB2UNIT_EXAMPLE.sql

All sentences should have been run successfully.

And then, just call the test suite:

    db2 CALL DB2UNIT.RUN_SUITE('DB2UNIT_EXAMPLE')

Then, you will have the following output (The order of the tests could not be the same if [random execution](https://github.com/angoca/db2unit/wiki/Usage#random-execution) is active):

    Result set 1
    --------------

    TEST             FINAL_STATE MICROSECONDS MESSAGE                                                         
    ---------------- ----------- ------------ ----------------------------------------------------------------
    Before Suite     -                      - Starting execution                                              
    TEST_1           Passed             61845 Executing TEST_1                                                
    TEST_2           Error             122541 Executing TEST_2                                                
    TEST_2           -                      - Exception(2): SQLCode -438, SQLState 12345-SQL0438N  Application
    TEST_3           Error             102843 Executing TEST_3                                                
    TEST_3           -                      - Exception(2): SQLCode -438, SQLState 12345-SQL0438N  Application
    TEST_4           Passed            127028 Executing TEST_4                                                
    TEST_5           Failed            301666 Executing TEST_5                                                
    TEST_5           -                      - STRING_EQUALS                                                   
    TEST_5           -                      - Strings have different lengths                                  
    TEST_5           -                      - Expected      : "A"                                             
    TEST_5           -                      - Actual        : "AB"                                            
    TEST_6           Passed             39569 Executing TEST_6                                                
    TEST_7           Passed             32031 Executing TEST_7                                                
    TEST_8           Failed            233767 Executing TEST_8                                                
    TEST_8           -                      - Different strings. The content of both strings is different     
    TEST_8           -                      - STRING_EQUALS                                                   
    TEST_8           -                      - Expected      : "A"                                             
    TEST_8           -                      - Actual        : "B"                                             
    After Suite      -                      - Finishing execution                                             
                     -                      - 8 tests were executed                                           
                     -                      - 4 tests passed                                                  
                     -                      - 2 tests failed                                                  
                     -                      - 2 tests with errors                                             

    24 record(s) selected.


    Result set 2
    --------------

    TIME     EXECUTION_ID STATUS                MESSAGE                                                         
    -------- ------------ --------------------- --------------------------------------------------------------
    20:18:14        38902 Initialization        db2unit is license under the terms of the GPL v3              
    20:18:14        38902 Initialization        Execution of DB2UNIT_EXAMPLE with ID 38902                    
    20:18:14        38902 Initialization        The reports table created: DB2UNIT_EXAMPLE.REPORT_TESTS       
    20:18:19        38902 Calculating time      Total execution time is: 5 seconds                            

    4 record(s) selected.

    Return Status = 1

The upper part shows a report about the current test suite execution. The downer part is general information (common for all suite executions.)

Each time a test suite is executed, it will have an execution ID. This allows to see the results of a specific execution. The execution ID is stored in the `EXECUTION_REPORTS` table and in the `REPORT_TESTS` table for the current suite.

The suite report has the name of the test, the status, the elapsed time, and messages about the execution.

The status means how the test was finished. The possible values are:

 * Passed
 * Failed (the assertion execution failed).
 * Error (the test failed before the assertion).

The messages always include the name of the test, but in the case of an error or a failure, it will include relative messages. In the case of a failed assertion, it will show the expected valued and the actual value.
