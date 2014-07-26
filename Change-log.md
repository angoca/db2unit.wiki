##Version 1 - Beta##

These are the features added in this release.

 * The main feature in this release was the integration with [Travis-CI](https://travis-ci.org/angoca/db2unit). This is a free Continuous Integration server, and many of the new features are related in some way to this integration.
 * Set of assertions to test datetime (timestamp, date, time). More information in the [API](API#datetime) section.
 * New procedure to associate a message with a test, when the test does not have assertions. A typical case to test the correct execution. More information in the [API](API#general) section.
 * The procedure that are part of a suite were changed to follow the standard of a xUnit implementation.
 * Way to execute just one test from a suite. More information in the [Usage](Usage#suite-definition) section.
 * Execution of `RUN_SUITE` returns a code that eases the integration with external scripts. More information in the [API](API#run_suite) section.
 * The results of the execution indicates the type of assertion performed. It could help to identify the origin of the error.
 * The name of the suite could be given not in the same case. Normally suite names are in capital (schema), but to run them, they can be specified in any case (if there are not collision name: two suites with the same name and different case). More information in [Usage](Usage#suite-definition) section. The same happens for the test name, when executing a specific test.
 * When no suite name is provided to the `RUN_SUITE`, the current schema is used as name. More information at [Usage](Usage#suite-definition) section.
 * There is a new script that executes several suites and returns the error code from the global execution. The user could use this script to develop its own external script that catches the error code from the `RUN_SUITE` procedure.
 * Way to reset the configuration, and start with empty table like after the installation. More information in the [Usage](Usage#reset-framework-tables) section.
 * Switch between autonomous and nonautonomous is done with with one procedure.
 * A procedure to show the license was added.
 * More tables were added and relations between them were added. This ensures the relational integrity between tables.
 * The installer shows the database name and schema name at the end of the process.
 * The installer returns an error code at the end of the execution that indicates if the process was correct or there were problems.
 * The installer integrates the version of this framework as the last step in the installation process. This is useful to identify if the installation was success.
 * The installer cleans the environment (unset used variables).
 * Scripts are compatible with SH and not only with Bash.
 * Documentation about how to install this framework without the _log4db2_ dependency. It is necessary to install the mock procedures, but they do nothing. More information in [Install](Install#log4db2-prerequisite) section.
 * List of supported DB2 version where this framework has been tested. To see the list, check the [Fun stuff](Fun-stuff#db2-versions) section.
 * Graphical documentation was added in the [Architecture](Architecture#sequence-diagram) section: A sequence diagram and an ER diagram.
 * A new section in the Wiki, where all links that talk about this project will be listed: Blogs, Tweets, Articles, Videos. Check the [Media](Media) section.
 * Different bugs were fixed:
   * String too long (The problem was with an error message).
   * Single quotes not escaped (When dynamic execution).
   * Problem solved with schemas with less than 8 chars.
   * Message of locks were improved.

##Version 1 - Alpha##

This version contains the first set of features. For this reason this section is empty.