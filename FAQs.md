The test execution could take a lot of time. It happens because the framework uses autonomous transactions to write the report and to execute each of the tests. The transaction change is expensive and takes time. If you want to see the progress execution, check the logs or query the report table with UR.

    db2 "CALL LOGGER.NEXT_LOGS()"
    db2 "SELECT * FROM myschema.REPORT_TESTS"
    db2 "SELECT * FROM DB2UNIT_1A.EXECUTION_REPORTS"

## RESTRICTIONS

* The schema name for the test suite could have maximum 102 characters. Try to use a shorter schema if you have problems with very long names for the test suite names.
* When comparing numbers, if a SQL0413N appears it is because the maximum BIG INT has been reached. You should test smaller numbers, because this number overpasses the DB2 capacity.