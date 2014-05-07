## RESTRICTIONS

* The schema name for the test suite could have maximum 102 characters. Try to use a shorter schema if you have problems with very long names for the test suite names.
* When comparing numbers, if a SQL0413N appears it is because the maximum BIG INT has been reached. You should test smaller numbers, because this number overpasses the DB2 capacity.