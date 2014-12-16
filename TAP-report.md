Since version 2.

[TAP](http://testanything.org/) is a protocol to integrate different kind of tests executed in different programming language, and then integrate the results in a single report. The frameworks that create reports are called [TAP Producers](http://testanything.org/producers.html), and these reports are used by [TAP Consumer](http://testanything.org/consumers.html) to aggregate the results and generate a general output.
This framework provides the functionality to create a [TAP report](http://testanything.org/tap-version-13-specification.html). The version of the generated output is TAP v13.

The generated report could help to integrate the test units into a continuous integration system, like [Jenkins](https://wiki.jenkins-ci.org/display/JENKINS/TAP+Plugin).

You can see the a report by executing the test suite Example, and then generate the report.

    db2 -tf Tests_DB2UNIT_EXAMPLE.sql
    db2 "CALL DB2UNIT.RUN_SUITE('DB2UNIT_EXAMPLE')"

There are two ways to create the TAP report:

 * By calling the stored procedure that generates the report and returns an opened cursor, with a user temporary table with the data (`DB2UNIT_x.TAP_REPORT` table).
 * By calling the shell script that calls the stored procedure and then creates a file with the content.

Both methods

    db2 -x "CALL DB2UNIT.CREATE_TAP_REPORT()"

    . ./tap_report
   tap_report.bat

The scripts will call the following line, that retrieves the values from a declared global temporary table.

    db2 "EXPORT TO tap.report OF DEL MODIFIED BY NOCHARDEL
      SELECT MESSAGE
      FROM DB2UNIT_2_BETA.TAP_REPORT
      ORDER BY NUMBER"

After calling the report generator, you will get an output like this:

    TAP version 13
    1..9
    not ok 1 TEST_9
     ---
      Message: 'Exception(2): SQLCode -438, SQLState TEST9-SQL0438N  Application raised error or warning with diagnostic text: "Normal error test 9".  SQLSTATE=TEST9'
     ...
    not ok 2 TEST_2
     ---
      Message: 'Exception(2): SQLCode -438, SQLState 12345-SQL0438N  Application raised error or warning with diagnostic text: "".  SQLSTATE=12345'
     ...
    not ok 3 TEST_8
     ---
      Message: 'STRING_EQUALS'
      Message: 'Different strings. The content of both strings is different'
      Message: 'Expected      : "A"'
      Message: 'Actual        : "B"'
     ...
    not ok 4 TEST_5
     ---
      Message: 'STRING_EQUALS'
      Message: 'Strings have different lengths'
      Message: 'Expected      : "A"'
      Message: 'Actual        : "AB"'
     ...
    not ok 5 TEST_3
     ---
      Message: 'Exception(2): SQLCode -438, SQLState 12345-SQL0438N  Application raised error or warning with diagnostic text: "Test signal".  SQLSTATE=12345'
     ...
    ok 6 TEST_4
    ok 7 TEST_1
    ok 8 TEST_6
    ok 9 TEST_7

You can test the generated output in the following site: http://instanttap.appspot.com/ If the output is valid, you can integrate your tests with a TAP consumer.

