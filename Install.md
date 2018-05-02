This page explains how to retrieve the necessary files to install the framework in a database.

## Prerequisites

The framework could be installed in recent versions of DB2 (starting from 9.7). For more information, check this [section](Fun-stuff#db2-versions).

_log4db2_ should be installed in your database before installing this framework. For more information about this project, please visit https://github.com/angoca/log4db2

This is the correspondence table between _db2unit_ version and _log4db2_ versions.

db2unit | Min log4db2 version | log4db2 version tested
--------|---------------------|-----------------------
Version 1 (2014-10-13) | Version 1B (>= 2014-04-21) | 1RC
Version 1B (2014-07-26) | Version 1B (>= 2014-04-21) | 1B, 1RC
Version 1A (2014-05-11) | Version 1B (>= 2014-04-21) | 1B, 1RC

In addition, the user used to execute the installation has to have higher privileges. If the user has not `DBADM` authority, you should review the section [Installation with restrictive rights](Install#installation-with-restrictive-rights).

### log4db2 prerequisite

As said before, _log4db2_ is a prerequisite to install this framework. You can download the sources it from https://github.com/angoca/log4db2 and then installed. However, if you do not want to use that software, you can install a fake _log4db2_ from: https://github.com/angoca/log4db2/tree/master/src/examples/sql-pl/disable

The files there allow you to create the necessary tables and empty procedures from _log4db2_. This framework will use the fake procedures, and this does not generate any impact. The only thing, is that you will not log any operation of _db2unit_ and sometimes, messages could be better explained in the logs.

### Steps to check _log4db2_

When installing, there are several steps to check if _log4db2_ is installed. If that utility is not present, or incorrectly installed, you can face an error like this:

    log4db2 is not installed. Step X

X represents any of the following steps of the check process:

1. Check `LOGGER` module in `LOGGER_X` schema.
2. Check public `LOGGER` module.
3. Check `LOG` procedure in `LOGGER` module.
4. Check `GET_LOGGER` procedure in `LOGGER` module.
5. Check date.
6. Test the _log4db2_ procedures for no errors.

## Retrieve installation files (release)

First, you need to retrieve a release that contains the files for the installation. These files are part of the sources, but they do not contain the tests, nor the examples.

The releases are published at: https://github.com/angoca/db2unit/releases

You should choose a release to download, the best is to get the most recent version. Once it is on your computer, remember where it was stored in order to extract it.

The package contains the following files and directories:

* README.txt - Description of this framework.
* LICENSE.txt - Licenses.
* _files_.bat - Set of files for the Windows OS family terminal (CMD.exe).
* _files_.ps1 - Set of files for the PowerShell in Windows OS.
* _files_ - Set of files for the UNIX-like OS family (AIX, HP-UX, Solaris, MAC OSX) (Bash required).
* doc - A directory with documentation about the framework.
* sql-pl - A directory with the DDL / DML to create the framework in the database (source code).

The Windows files have the same names of the UNIX files; the only difference is that Windows files have extensions (.bat or .ps1).

## Installing from release

Before beginning with the installation, you need to establish a connection to the database where the framework is going to be installed. If you do not do that, an error will be raised indicating that there is not an established connection.

In order to run the installation, it is necessary to indicate where the installation code is (sources.) For this, there is a variable that is necessary to set:

 * `DB2UNIT_SRC_MAIN_CODE_PATH`

To ease this part, the _init_ script will set the value of this variable, and it will be set based on the `DB2UNIT_PATH` variable.

**NOTE**: The installation process changes the DB2's internal `CURRENT PATH` special register (`SYSTEM PATH, CURRENT USER`).

**NOTE**: v2. As part of the installation, in order to identify the environment, the SQL_CCFLAGS for conditional compilation are changed. If you have set them, they will have extra values after executing the installation.

### UNIX like

In the UNIX like systems, the scripts are written to use Bash.

    tar -zxf db2unit.tar.gz
    cd db2unit
    . ./install

Make sure to put the **dot** before the command. This will 'source' the values and use the current connection.

If Bash is not present, then each SQL file can be executed independently.

### Windows terminal (CMD.exe - db2clp)

_Unzip the file db2unit.zip_

    cd db2unit
    install.bat

### Windows PowerShell

_Unzip the file db2unit.zip_

    cd db2unit
    .\install.ps1

If an error about signing (PSSecurityException) appears, you need to deactivate the Execution strategie:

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

After the execution of the install scripts, all statements should have been successful.

If you have any problem, please visit the [FAQs](FAQs) section or put an [issue](https://github.com/angoca/db2unit/issues).

---

You can also [install the framework from the sources](Install from sources), not from a release. This will allow to execute the tests, the example, or use an older or newer version.

### Error codes

Once the installation script finish its execution, it returns an error code. This could be helpful if you integrate _db2unit_ in an installation chain. The error codes are:

 * 0: Installation success.
 * 1: There were errors during the installations.
 * 2: There is not an established connection to any database.

## Reinstalling

If you want to reinstall the framework, you use the `reinstall` command (`reinstall.bat`, `reinstall.ps1` or `reinstall`).

Each release of this framework will have its own schema, this allows to have multiple version of this framework in a single database. This will ease the migration process of the other stored procedures or functions, because they do not have to be modified in order to be adapted to the new version.

Once you are sure a given version of this framework is not longer used in your database, you could uninstall it.

## Uninstalling

If you want to uninstall the framework you just call the 'uninstall'.

## Installation with restrictive rights

You can install this framework in a database where you do not have `DBADM` authority. However, the DBA should create for you different objects and give you the necessary rights to use them. The DBA should execute the file `ObjectsAdmin.sql` and give you the following rights:

    grant execute on module LOGGER_1RC.logadmin to user USERNAME;
    grant execute on module LOGGER_1RC.logger to user USERNAME;

    grant createtab on database to user USERNAME;
    grant createin on schema DB2UNIT_1 to user USERNAME;
    grant use of tablespace MAX_VALUES_TS to user USERNAME

Most of the tables are installed in a default tablespace, normally 4KB pagesize. However, one of the anchor model table needs a 32KB pagesize tablespace. This can be changed to any 32KB pagesize tablespace, because it will not contain data, just the table structure is important.

The user that will create this framework should have the necessary rights to create objects in the assigned schema. In a similar way, the user that installs this framework should have access to _log4db2_.

Once you have these rights, you can install the utility with the -A option (Non-administrative objects.)

    install -A

## Memory and storage distribution

The installation process creates several tables in the default tablespace. It does not assign any tablespace for those configuration tables. You can modify the installation scripts in order to assign your own tablespaces.

There is an additional tablespace, for a big table, for this is only used for anchoring datatypes. You can put that table in other tablespace that fit that page size (32KB), because that table will never store data.

All schemas, tablespaces and bufferpools defined in the `ObjectsAdmin.sql`. If you do not have the necessary right to create these objects in the database, this is the script you have to give to your DBA.