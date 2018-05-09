If you do not want to use _log4db2_, something that is not recommended, you can install a fake one from: https://github.com/angoca/log4db2/tree/master/src/examples/sql-pl/disable.
The files there allow you to create the necessary tables and empty procedures to simulate _log4db2_.
_db2unit_ will use the fake procedures, and this will not generate any negative impact.
Instead, you will not log any operation of _db2unit_, something that could help you to get messages to explain the behavior of the tool.

### Steps to check _log4db2_

When installing _log4db2_, there are several steps to check if that framework is installed. If that framework is not present, or incorrectly installed, you can face an error like this:

    log4db2 is not installed. Step X

X represents any of the following steps of the check process:

1. Check `LOGGER` module in `LOGGER_X` schema.
2. Check public `LOGGER` module.
3. Check `LOG` procedure in `LOGGER` module.
4. Check `GET_LOGGER` procedure in `LOGGER` module.
5. Check date.
6. Test the _log4db2_ procedures for no errors.

