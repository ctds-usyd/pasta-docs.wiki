This page shows how to create a unit test module, and demonstrates the creation of a unit test module to continue the "Echo" example started on the [Creating an Assessment](https://github.com/ctds-usyd/pasta-docs/wiki/Creating-an-Assessment) page.

A unit test module consists of two parts, both of which are optional:
1. The black box tests
1. The JUnit test(s)

## Execution Plan of Tests
When a student submits their code, it is sent to the queue for execution. If there are unit test modules attached to the assessment that the student submitted to, the following happens for each unit test module in order to test the submission:
1. The student's submission is compiled (if applicable to the submission language). 
1. Any black box tests that define command line arguments or input to the program are executed on the student's program. All output here is recorded for later use.
1. If any black box tests define expected output, PASTA generates JUnit tests to compare the expected output with the actual output (one per black box test case defined).
1. If any custom JUnit tests are defined, that JUnit code is compiled and executed, while the student submission and output is still available for reading.

## Creating a Unit Test Module
1. Click on the "Unit Tests" tab.
1. Click on the floating "+" button in the bottom-right.
1. Fill in the name of the unit test module. This name will be used to identify the module throughout the application, and will not be visible to students.
1. Click "Create" to create the module. You will be taken to the full unit test details page.

## Modifying the Unit Test Module
The unit test details page is broken down into several sections:

### Details
<dl>
<dt>Compatible languages</dt>
<dd>If this unit test module is to be used in an assessment, these languages are the only ones that students will be able to submit in. Submissions in other languages will be rejected.</dd>
<hr/>
<dt>Has been tested</dt>
<dd>In order to ensure the unit test module works, once you have set everything up, you need to do a test submission (see "Testing the module" section below). Once you have run a submission and the test shows results (regardless of whether the tests pass or fail), then you can mark the module as tested. All modules should be tested before being used in an assessment.</dd>
<hr/>
<dt>Custom JUnit Test Code - Upload code</dt>
<dd></dd>
<dt>Submission base directory</dt>
<dd></dd>
<hr/>
<dt>Accessory files - Upload new files</dt>
<dd></dd>
</dl>

### Black box tests
#### Options

#### Tests

### Testing the module

### Latest test results


