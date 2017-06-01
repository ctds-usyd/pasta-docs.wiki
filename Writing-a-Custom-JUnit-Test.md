Custom JUnit tests have two main use cases:
1. The standard "Compare user output" functionality of black box tests is not flexible or powerful enough for the comparison you want to do between student output and expected output.
1. You want to interact specifically with Java submissions; e.g. calling specific methods or using Java classes from the submission.

In either case, you need to write a custom JUnit test.

## The `PASTAJUnitTest` class
While it is not strictly necessary, it is recommended that the class that you write extends the `pasta.PASTAJUnitTest` class. This class provides several methods for interacting with the student submission, as seen below:

```java
import java.io.File;
import java.io.FileNotFoundException;

public class PASTAJUnitTest {
    /**
     * Get anything that has been sent to std out
     * since you last cleared the output
     */
    protected final String getOutput() {/*...*/}

    /**
     * Get anything that has been sent to std out
     * since you last cleared the output as an array
     * of lines.
     * Split on any line endings (Unix-style or
     * Windows-style).
     */
    protected final String[] getOutputLines() {/*...*/}

    /**
     * Throw away any previous output.
     */
    protected final void clearOutput() {/*...*/}

    /**
     * Throw away any unread input.
     */
    protected final void clearInput() {/*...*/}
    
    /**
     * Send input to standard in. Successive calls to this
     * method will queue the input.
     * 
     * @throws IllegalStateException if you have already
     * sent terminated input, which closes the input stream.
     */
    protected final void sendInput(String input) {/*...*/}
    
    /**
     * Send input to standard in, and close the stream. 
     * This indicates that no more input should be read.
     * 
     * @throws IllegalStateException if you have already
     * sent terminated input, which closes the input stream.
     */
    protected final void sendTerminatedInput(String input) {/*...*/}
    
    /**
     * Read the contents of the given file into an array of lines.
     * 
     * @throws FileNotFoundException if the given file is not found.
     */
    protected final String[] readFileLines(File file) 
    		throws FileNotFoundException {/*...*/}
    
    /**
     * Read the contents of the given file into a single String
     * 
     * @throws FileNotFoundException if the given file is not found.
     */
    protected final String readFile(File file) 
    		throws FileNotFoundException {/*...*/}
}
```

When extending this class, you will need to import it, however you do not need to submit the class as part of the code; it will be provided for you:
```java
import pasta.PASTAJUnitTest;
```

## Writing a JUnit class
PASTA uses JUnit 4. A tutorial for writing JUnit classes can be found [here](http://www.vogella.com/tutorials/JUnit/article.html#usingjuni4).

**Note:** If your unit test will be directly calling student code, it is very important that you include test timeouts to the tests; e.g. `@Test(timeout=1000)`, as otherwise students who submit code with infinite loops will cause large delays to other students. 

## Accessing Submission Output
As black box tests are run before any custom JUnit tests, by the time the custom tests are run, they will be able to examine the output from the black box tests.

Test output is available at the relative directory `userout/`, where the output from a test case is stored in a file with the same name as the test. For example if there is a black box test called "testCase1" then any output that the submission generated will be stored in the file `userout/testCase1`. You can read this file and use JUnit's assertion and fail methods to determine if the user has passed the test.

### Accessing Test Meta Information
All tests will also generate meta information about the execution using the Unix `time` command, including running time, memory usage and exit code. Unit test meta information for a test called "testCase1" can be found in the file `usermeta/testCase1`.

An example of the contents of this file:

```
real 0.36
user 0.07
sys 0.00
memory 25400
exit 0
```

This means that the test had the following attributes:

* Time spent processing was 0.36 seconds
* Time spent processing in user mode was 0.07 seconds
* Time spent processing in kernel mode was 0.00 seconds
* Maximum resident set size of the process was 25400 kB
* The exit code of the process was 0

If the test case "testCase1" timed out, then the file `usermeta/testCase1.timedout` will be created, and if the same test case caused a segmentation fault, then the file `usermeta/testCase1.segfault` will be created. You can check for the presence of these files to determine if either of these two cases have occurred.

## Interacting With Java Submissions
If you wish to use the custom test to test Java submissions only, then you can interact with student submissions as you would using a normal JUnit test class.

For example if the student was submitting a class called `StudentClass`, and you wanted to test the `doCalculation` method in this class, you might call it like this:

```java
assertEquals(4, StudentClass.doCalculation(8));
```

If you use test commands like this, crafty students can use compile errors to find out the inputs that you are giving their code. Because of this, it is recommended that any line of code that interacts with student code is obfuscated so that if the student were to see it, they won't gain any additional insight. For example, the line of code above should be written as:

```java
int input = 8;
int actual = StudentClass.doCalculation(input);
assertEquals(4, actual);
```

Now if the student removes their `doCalculation` method to get a compile error on the test, they will only see the line `int actual = StudentClass.doCalculation(input);`.

## An Example
Continuing the example of the "Echo" assignment, started on the [Creating an Assessment](https://github.com/ctds-usyd/pasta-docs/wiki/Creating-an-Assessment) page, we will write a custom test that is not Java-specific, and can be used to provide detailed feedback about the tests defined in the example from the [Creating a Unit Test Module](https://github.com/ctds-usyd/pasta-docs/wiki/Creating-a-Unit-Test-Module) page.

Recall that we created eight black box tests that did not have an expected output, because we are going to check the output here.

This test is similar (and actually a little bit more basic) than the default tests when using the "compare user output" option, however you can expand this test as much as you'd like.

```java
import static org.junit.Assert.*;
import org.junit.Test;
import pasta.PASTAJUnitTest;
import java.io.File;
import java.io.FileNotFoundException;

public class EchoTest extends PASTAJUnitTest {
    @Test
    public void echoOneArg() {
        checkOutput("echoOneArg", new String[] {"hello"});
    }
    @Test
    public void echoMultipleArgs() {
        checkOutput("echoMultipleArgs", new String[] {"a", "b", "c"});
    }
    @Test
    public void echoQuotedArgs() {
        checkOutput("echoQuotedArgs", new String[] {"a", "b c"});
    }
    @Test
    public void echoEscapedQuotes() {
        checkOutput("echoEscapedQuotes", new String[] {"a", "\"b", "c\""});
    }
    @Test
    public void echoSingleQuotes() {
        checkOutput("echoSingleQuotes", new String[] {"a", "'b", "c'"});
    }
    @Test
    public void echoMixedQuotes() {
        checkOutput("echoMixedQuotes", new String[] {"a", "b \"c\" d"});
    } 
    @Test
    public void echoCommas() {
        checkOutput("echoCommas", new String[] {"a", "b,c"});
    }
    @Test
    public void echoPipe() {
        checkOutput("echoPipe", new String[] {"a", "b|c"});
    }


    private void checkTimeout(String testName) {
        if(new File("usermeta", testName + ".timedout").exists()) {
            fail("Your code timed out.");
        }
    }
    private void checkSegfault(String testName) {
        if(new File("usermeta", testName + ".segfault").exists()) {
            fail("Your code caused a segmentation fault.");
        }
    }
    
    private void checkOutput(String testName, String[] expectedLines) {
        checkTimeout(testName);
        checkSegfault(testName);
        
        File outputFile = new File("userout", testName);
        try {
            String[] lines = readFileLines(outputFile);
            assertArrayEquals(expectedLines, line);
        } catch(FileNotFoundException e) {
            // This shouldn't happen as long as the test module compiles.
            fail("Output file not generated.");
        }
    }
}
```

For each of the black box tests, we have created one JUnit test case (with the same name, but this is not necessary; the JUnit test name is the one that will display in the results). The test case does a basic check to see if the user timed out or caused a segfault, and if not then performs a JUnit `assertArrayEquals` on the lines of the output file, which has been read using `PASTAJUnitTest`'s `readFileLines` method.

This file can now be uploaded to the Echo Test Command Line unit test module.