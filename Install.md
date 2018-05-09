These are the steps to retrieve the necessary files to install the framework in a database.

## Prerequisites

These are the prerequisites to install db2unit in an existing Db2 database:

* The framework could be installed in recent versions of Db2 (9.7 or higher).
For more information, check this [section](Fun-stuff#db2-versions).

* [_log4db2_](https://angoca.github.io/log4db2/) should be installed in your database before installing this framework.

* In addition, the user used to execute the installation has to have elevated privileges.
If the user has not `DBADM` authority, you should review the section [Installation with restrictive rights](Install#installation-with-restrictive-rights).

### log4db2 prerequisite

As said before, _log4db2_ is a prerequisite to install this framework.
You can download the sources it from https://github.com/angoca/log4db2/releases/latest and then install them.

This is the compatibility table between _db2unit_ version and _log4db2_ versions.

db2unit | Min log4db2 version | log4db2 version tested
--------|---------------------|-----------------------
Version 1 (2014-10-13) | Version 1B (>= 2014-04-21) | 1RC
Version 1B (2014-07-26) | Version 1B (>= 2014-04-21) | 1B, 1RC
Version 1A (2014-05-11) | Version 1B (>= 2014-04-21) | 1B, 1RC

## Retrieve installation files (release)

First, you need to retrieve a release that contains the files for the installation.
These files are part of the sources, but they do not contain the tests, nor the examples.

For the most recent release, it is published at: https://github.com/angoca/db2unit/releases/latest

You could choose the latest release to download or a previous version.
Once it is on your computer, remember where it was downloaded in order to extract it or to copy to a server.

The installer package contains the following files and directories:

* README.txt - Description of this framework.
* LICENSE.txt - Licenses.
* _files_ - Set of files for the UNIX-like OS family (Linux, AIX, HP-UX, Solaris, MAC OSX) (Bash required).
* _files_.bat - Set of files for the Windows OS family to be run in terminal (CMD.exe).
* _files_.ksh - (v2) Set of files mainly for AIX with only Korn.
* _files_.ps1 - Set of files for PowerShell in Windows OS.
* doc - A directory with documentation about the framework.
* sql-pl - A directory with the DDL / DML to create the framework in the database (source code).

For ease in the documentation, we will use the installer without extension.
However, depending on the platform you use, you will use the files with the appropriate extension.

## Installing from release

Before beginning with the installation, you need to establish a connection to the database where the framework is going to be installed.
If you do not do that, an error will be raised indicating that there is not an established connection.

In order to run the installation, it is necessary to indicate where the installation code is (source code.)
For this, there is a variable that is necessary to set:

 * `DB2UNIT_SRC_MAIN_CODE_PATH`

To ease this part, the _init_ script will set the value of this variable, and the value is based on the `DB2UNIT_PATH` variable.

**NOTE**: The installation process changes the Db2's internal `CURRENT PATH` special register (`SYSTEM PATH, CURRENT USER`).

**NOTE**: (v2) As part of the installation, in order to identify the environment, the SQL_CCFLAGS for conditional compilation are changed.
If you have set them, they will have extra values after executing the installation.

### UNIX like systems

In the UNIX like systems, the scripts are written to use Bash.

    tar -zxf db2unit.tar.gz
    cd db2unit
    . ./install

Make sure to put the **dot** before the command.
This will 'source' the values and use the current connection.

If Bash is not present, then each SQL file can be executed independently.
(v2) Also, if you have AIX with only Korn shell, you can use the scripts with .ksh extension.

### Windows terminal (CMD.exe - db2clp)

_Unzip the file db2unit.zip_ with an appropriate tool.

    cd db2unit
    install.bat

### Windows PowerShell

_Unzip the file db2unit.zip_ with an appropriate tool.

    cd db2unit
    .\install.ps1

If an error about signing (PSSecurityException) appears, you need to deactivate the Execution strategy:

    Set-ExecutionPolicy unrestricted

### CLPPlus

You do not need to use scripts, you just need to execute the SQL files directly.

    cd db2unit
    cd sql-pl
    clpplus -nw username@localhost/db2unit
    @01-ObjectsAdmin.sql
    @02-Objects.sql
    @03-Headers.sql
    @04-Body.sql
    @05-Asserts.sql
    @06-AssertNoMessage.sql
    @07-Version.sql

Since version 2, the 07-Version.sql is replaced by the following two ones:

    @07-XMLReport.sql
    @08-Version.sql

After the execution of the install scripts, all statements should have been successful.

If you have any problem, please visit the [FAQs](FAQs) section or put an [issue](https://github.com/angoca/db2unit/issues).

---

You can also [install the framework from the sources](Install from sources), not from a published release.
This method will allow to execute the tests, the examples, and to try the framework with older or more recent Db2 versions.

### Error codes

Once the installation script has finished its execution, it returns an error code.
This could be helpful if you need to integrate _db2unit_ with an installation chain.
The error codes are:

 * 0: Installation success.
 * 1: There were errors during the installation.
 * 2: There is not an established connection to any database.

## Reinstalling

If you want to reinstall the framework, you use the `reinstall` command.

## Uninstalling

If you want to uninstall the framework you just call the 'uninstall' command.

## Installation with restrictive rights

You can install this framework in a database where you do not have `DBADM` authority.
However, the DBA should have created for you different objects and have gave you the necessary rights to use them.
The DBA should execute the file `ObjectsAdmin.sql` and additionally give you the following rights:

    grant execute on module LOGGER_1RC.logadmin to user USERNAME;
    grant execute on module LOGGER_1RC.logger to user USERNAME;

    grant createtab on database to user USERNAME;
    grant createin on schema DB2UNIT_1 to user USERNAME;
    grant use of tablespace MAX_VALUES_TS to user USERNAME

The user that will create this framework should have the necessary rights to create objects in the assigned schema.
In a similar way, the user that installs this framework should have access to _log4db2_.

Once you have these rights, you can install the utility with the -A option (Non-administrative objects.)

    install -A

## Memory and storage distribution

The installation process creates several tables in the default tablespace.
It does not assign any tablespace for those configuration tables.
You can modify the installation scripts in order to assign your own tablespaces instead of using a default tablespace.

There is an additional tablespace, for a big table, but this is only used for anchoring datatypes.
You can put that table in other tablespace that fit that page size (32KB).
Anyway that table will never store data.

All schemas, tablespaces and bufferpools are defined in the `ObjectsAdmin.sql`.
If you do not have the necessary right to create these objects in the database, you can give this script to your DBA to create the necessary objects.
