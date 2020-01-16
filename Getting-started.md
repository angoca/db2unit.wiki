This is a 5 minutes guide to get started with _db2unit_.

# Downloading

You can download _db2unit_ from [Releases](https://github.com/angoca/db2unit/releases).

One you have download the file, you need to extract it. In Linux:

`tar -xvf db2unit.tar.gz`

You should also download _log4db2_ in order to install this framework. You can download them from [Releases](https://github.com/angoca/log4db2/releases).

Once it is in your computer, you will need to extract it:

    tar -xvf log4db2.tar.gz

# Preparing

First you need to connect to your database:

    db2 connect to mydb

The output is:

       Database Connection Information

     Database server        = DB2/LINUXX8664 10.5.10
     SQL authorization ID   = ANGOCA
     Local database alias   = MYDB`

Then, you will need to install _log4db2_ if it is not installed yet.

    cd log4db2
    . ./install

The output is something like:

    Installing utility for v10.1
    /home/ext/angoca/workspace/install/log4db2/sql-pl/Tables.sql
    DB20000I  The SQL command completed successfully.

    DB20000I  The SQL command completed successfully.
    
    ...
    
    DB20000I  The SQL command completed successfully.
    
    DB20000I  The SQL command completed successfully.
    
    log4db2 was installed successfully`

Then, you can install _db2unit_:

    cd ../db2unit
    . ./install

And the output:

    . ./install
    db2unit is licensed under the terms of the GNU General Public License v3.0
    Checking prerequisites
    /home/ext/angoca/workspace/install/db2unit/sql-pl/00-Prereqs.sql
    DB20000I  The SQL command completed successfully.
    
    Installing utility
    /home/ext/angoca/workspace/install/db2unit/sql-pl/01-ObjectsAdmin.sql
    DB20000I  The SQL command completed successfully.
    
    ...
    
    DB20000I  The SQL command completed successfully.
    
    DB20000I  The SQL command completed successfully.
    
    Please visit the wiki to learn how to use and configure this utility
    https://github.com/angoca/db2unit/wiki
    To report an issue or provide feedback, please visit:
    https://github.com/angoca/db2unit/issues
    
    db2unit was successfully installed
    Database: DB2UNIT           
    Version: 2014-10-13 1                    
    Schema: DB2UNIT_1