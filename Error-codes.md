These are the possible error codes raised by _db2unit_.

# Errors while using the framework

The following errors appear when calling the framework.

**Conventions used**

## ERROR CODE ##

Descriptive message.

* Error description.
  * User response.

## DBUN1 ##

Impossible to retrieve the last execution.

* The procedure could not retrieve the information of the most recent executed tests suite in the current session.
  * Execute a Tests Suite with the RUN_SUITE procedure, before call this procedure.
This message is raised from these stored procedures: `GET_LAST_EXECUTION_ORDER` and `CREATE_TAP_REPORT`

## DUIN1 ##

log4db2 is not installed.

* The required tool for _db2unit_ is not installed.
  * Please install _log4db2_ before install _db2unit_.
This message is raised during the installation.