# v2. XML report

## XML schema

This is based on the documentation at http://llg.cubic.org/docs/junit/.

    <?xml version="1.0" encoding="UTF-8"?>
    <testsuites disabled="" <!-- The total number of unexecuted tests from all testsuites. -->
                errors=""   <!-- The total number of tests with error result from all testsuites. -->
                failures="" <!-- The total number of failed tests from all testsuites. -->
                name=""     <!-- The name of the database. -->
                tests=""    <!-- The total number of successful tests from all testsuites. -->
                time=""     <!-- TODO The time in seconds to execute all test suites. -->
                >

     <testsuite name=""      <!-- The schema name - test suite name. -->
                tests=""     <!-- The total number of tests in the test suite. -->
                disabled=""  <!-- the total number of unexecuted tests in the test suite. -->
                errors=""    <!-- The total number of tests in the test suite that errored. An errored
                                  test is one that had an unanticipated problem, for example an
                                  uncatched signal; or a problem with the implementation of the
                                  test. -->
                failures=""  <!-- The total number of tests in the test suite that failed. A failure is
                                  a test which the code has explicitly failed by using the mechanisms
                                  for that purpose. e.g., via an assertStringEquals. -->
                hostname=""  <!-- Host on which the tests were executed. -->
                id=""        <!-- Starts at 0 for the first test suite and is incremented by 1 for each
                                  following testsuite -->
                time=""      <!-- Time taken (in seconds) to execute the tests in the test suite.
                                  Optional -->
                timestamp="" <!-- When the test was executed (2014-01-21-16:17:18). Optional -->
	        >

      <!-- Properties (e.g., environment settings) set during test execution.-->
      <properties>
       <!-- Property can appear multiple times. -->
       <property name="" value=""/>
      </properties>

      <!-- testcase can appear multiple times. -->
      <testcase name=""       <!-- Name of the procedure. -->
	        assertions="" <!-- TODO Number of assertions in the test case. -->
	        classname=""  <!-- Full procedure name for the procedure the test method is in
                                   (Schema.Procedure). -->
                status=""
                time=""       <!-- Time taken (in seconds) to execute the test. Optional -->
	        >

       <!-- skipped can appear 0 or once. Optional -->
       <skipped/>

       <!-- Indicates that the test errored. An errored test is one that had an unanticipated
            problem. -->
       <error message="" <!-- The error message. -->
              type=""    <!-- The type of error that occurred. The SQL code -->
	      />

       <!-- Indicates that the test failed. A failure is a test which the code has explicitly failed by
            using the mechanisms for that purpose. -->
       <failure message="" <!-- The message specified in the assert. -->
	        type=""    <!-- The type of the assert. -->
	       ></failure>

       <!-- Extra data from Report test. -->
       <system-out></system-out>
      </testcase>

      <!-- Data from the Execution report. -->
      <system-out></system-out>
     </testsuite>
    </testsuites>