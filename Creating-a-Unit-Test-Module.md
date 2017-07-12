This page shows how to create a unit test module, and demonstrates the creation of a unit test module to continue the "Echo" example started on the [Creating an Assessment](https://github.com/ctds-usyd/pasta-docs/wiki/Creating-an-Assessment) page.

A unit test module consists of two parts, both of which are optional:
1. The black box tests
1. The JUnit test(s)

## Execution Plan of Tests
When a student submits their code, it is sent to the queue for execution. If there are unit test modules attached to the assessment that the student submitted to, the following happens for each unit test module in order to test the submission:
1. If any black box tests define expected output, PASTA generates JUnit tests to compare the expected output with the actual output (one per black box test case defined).
1. The following files are all collected into the same location (when filename clashes occur, these are listed in order from least important to most important):
    1. The student submission files
    1. The code that executes black box tests
    1. Any custom JUnit test code
    1. Any accessory files
1. All code is compiled together (extra separate compilation step if the submission language is not Java).
1. Any black box tests that define command line arguments or input to the program are executed on the student's program. All output here is recorded for later use.
1. If any custom JUnit tests are defined, that JUnit code is executed, while the student submission and output is still available for reading.

This diagram shows how the parts work together:

![test execution](https://raw.githubusercontent.com/ctds-usyd/pasta-docs/master/images/test-execution.png)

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
<dd>Upload custom testing code here. Custom JUnit tests are used when you want to do more than just compare the program output with the expected output, or when you want to interact with Java submissions. See <a href='https://github.com/ctds-usyd/pasta-docs/wiki/Writing-a-Custom-JUnit-Test'>Writing a Custom JUnit Test</a> for details on how to write these tests.</dd>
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
Black box tests are designed to be run as simple, multi-language tests that can provide input to the student submission, and check its output.

#### Options
<dl>
<dt>Detailed error messages</dt>
<dd>If your test cases have an expected output (the "Compare User Output" option is checked), you can tick this box to let the student see the difference between their output and the expected output. If this option is unchecked, students will see only pass/fail for the test.</dd>
<dt>GCC Command Line Arguments</dt>
<dd>For C submissions, these arguments will be passed to `gcc` for the compile step.</dd>
</dl>

#### Tests
Each test case represents the student program being executed once. Note that for languages that require compiling, the submission will be compiled only once for each module.

To add a new test case, click "Add New Test" at the bottom of this section.

The following options are present for each test case:
<dl>
<dt>Name</dt>
<dd>The name of the unit test case. This name must be unique within the module, must contain only letters and numbers (no spaces), and must start with a letter. The name will be used to identify the test case, and if the test has an expected output, it will be the name shown to students in their results for this test case.</dd>
<dt>Timeout</dt>
<dd>The maximum time in milliseconds that the test should allow for execution. If the program takes longer than this, it will receive a TERM signal.</dd>
<dt>Command Line Arguments</dt>
<dd>Command line arguments that you would give to the program, exactly as you would write them on the command line. MATLAB will convert these arguments to the <code>varargin</code> function parameter for the function with the same name as the "Solution Name" for the relevant assessment. For example if the assessment solution name is "Echo", then the main function header for a MATLAB submission should be:
<pre>function Echo(varargin)</pre></dd>
<dt>Console Input</dt>
<dd>The input to be given via standard input. This is done by copying the contents of this field into a file,
 and using input stream redirection from the file to the program. This also means that the input stream will implicitly be followed by an <code>EOF</code> character.</dd>
<dt>Compare user output</dt>
<dd><p>There are two kinds of test case: ones that compare user output and ones that don't.
<p>Test cases that do not compare user output are essentially just designed to run the program so that a custom unit test can examine the output later. It is entirely possible to have a set of black box tests where none of the test cases are comparing user output.
<p>Test cases that do compare user output will be shown directly in unit test results as pass/fail tests. The output from these tests is still available afterwards for examination by a custom unit test.</dd>
<dt>Expected Console Output</dt>
<dd>The exact output that the program is expected to print to standard output. Whitespace is considered important.</dd>
</dl>

### Testing the module
Once all test components are prepared, you need to test the unit test on a sample submission to ensure that it runs correctly. To do this, simply click "Test Unit Test" at the bottom of the page, and upload a submission exactly as a student would.

If you are using black box tests, you will also be required to choose a "Solution Name". A solution name is the expected name of the main submission file; for example if the students will submit a program called `Echo`, then the solution name should be "Echo", and the students can submit files such as `Echo.java`, `Echo.py`, etc.

Click "Upload" to start the test running. The test will be run immediately (skipping the queue) and the page will be refreshed once the test has completed running. The test results will be available in the "Latest test results" section.

### Latest test results
If the test ran successfully, then you will see the table showing unit test results (pass/fail/error), including any output from the tests. The table will have one row for each test case, where a test case is either one black box test case that has "compare user output" checked, or a method marked `@Test` in a custom JUnit test.

If the test did not execute correctly (e.g. your custom code as a compilation error), then the execution and error details will be provided in full for you to examine.

At any point you can click "Show full output" to see the full Apache Ant log of execution, to see what exactly happened during the execution process.

## Example Unit Test Module
Continuing the example of the "Echo" assignment, started on the [Creating an Assessment](https://github.com/ctds-usyd/pasta-docs/wiki/Creating-an-Assessment) page, we want to test various cases to see that the student can print out the program's command line arguments, one per line.

For this, we want students to be able to submit in any language that PASTA supports, so we will have to execute the code using black box tests, however we want to have finer control over the output checking, so we will write a custom JUnit test class to compare the output.

We want to test the following test cases:
1. A single command line argument as a  base case.
1. Multiple command line arguments, to ensure they are printed on separate lines.
1. Quoted arguments, to ensure that we can send spaces in command line arguments.
1. Escaped double quotes, to ensure we can send double quotation marks in command line arguments.
1. Escaped single quotes, to ensure we can send single quotation marks in command line arguments.
1. Mixed double and single quotes, to show test another method of using quotes in the arguments.
1. Arguments containing commas (`,`)
1. Arguments containing pipes (`|`)

For each of the above test cases, we want to do the following:
1. Click "Add New Test"
1. Fill in the name of the test (e.g. "echoMixedQuotes"). Since these tests won't be used to compare output, their names won't be seen in the results list, so it does not matter if they are not descriptive. We will name them descriptively, however, and just use the same names for our custom test cases later on.
1. Set the timeout to "2000" for a 2 second timeout.
1. Set the command line arguments. This is what varies for each of our tests. We will use the following values for the eight tests mentioned above:
    1. `hello`
    1. `a b c`
    1. `a "b c"`
    1. `a '"b' 'c"'`
    1. `a "'b" "c'"`
    1. `a 'b "c" d'`
    1. `a b,c`
    1. `a b|c`
1. Each test should be set with "Compare user output" unchecked, as we will define the comparisons in our own custom unit test.

Save the changes, and see [Writing a Custom JUnit Test](https://github.com/ctds-usyd/pasta-docs/wiki/Writing-a-Custom-JUnit-Test#an-example) for the next step.
