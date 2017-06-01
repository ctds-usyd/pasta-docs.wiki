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
<dd>Upload custom testing code here. Custom JUnit tests are used when you want to do more than just compare the program output with the expected output, or when you want to interact with Java submissions. See <a> href='https://github.com/ctds-usyd/pasta-docs/wiki/Writing-a-Custom-JUnit-Test'>Writing a Custom JUnit Test</a> for details on how to write these tests.</dd>
<dt>Submission base directory</dt>
<dd>If the submission is made up of parts, and only some of the submission is relevant to the unit testing code,
 then use this field to set an expected base directory. For example if the students will be submitting some code to be auto-tested, and then a set of data files, instruct the students to submit the code in a <code>src</code>
 directory, and set this field to <code>src</code>.</dd>
<hr/>
<dt>Accessory files - Upload new files</dt>
<dd>Accessory files are available to both students submissions when they are running, and custom unit tests.
 Any uploaded accessory files are added to the same directory as the running code, and so are available using relative paths. For example, if your program requires reading from some input files, you might submit a zip file of several input files inside an <code>input</code> folder. The input files can then be read by the student submission; e.g. Your black box might pass the file location as a command line argument:
<pre>./ReadFromFile input/data.txt</pre></dd>
<dt>Allow students to write to accessory files</dt>
<dd>By default, student cannot write over any files that they do not create themselves. If you tick this box,
 students will be given write permissions on the accessory files, and so will be able to modify the files.</dd>
</dl>

### Black box tests
#### Options

#### Tests

### Testing the module

### Latest test results


