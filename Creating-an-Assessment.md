This page shows how to create an assessment, with an example of creating an "Echo" assessment.

## Creating an Assessment
1. Click on the "Assessments" tab.
1. Click on the floating "+" button in the bottom-right.
1. Fill in the fields shown:

   <dl>
   <dt>Name</dt>
   <dd>The display name of the assessment. This is used throughout the application to refer to the assessment.</dd>
   <dt>Marks</dt>
   <dd>The number of marks that the assignment is worth. Leave as '0' to have an ungraded assessment.</dd>
   <dt>Due date</dt>
   <dd>The last date (and time) that the students may submit their assessment. Note: you can set a late submissions due date later.</dd>
   <dt>Maximum number of submissions</dt>
   <dd>To only allow a maximum number of submissions, set this value. If you don't want to limit the submission count, leave this as '0'.</dd>
   </dl>
1. Click "Create" to create the assessment. You will be taken to the full assessment details page.

## Modifying the Assessment
The assessment details is broken down into several sections.

### Details
As well as the fields listed above, this section has the following fields:

<dl>
<dt>Category</dt>
<dd>This field will group assessments on the home page. All assessments with the same category will be grouped.
 An assessment can have multiple categories (and hence will appear on the home page multiple times); just separate the categories with commas: <code>Category 1, Category 2</code>. If you want a category to only be visible for tutors and instructors, put an asterisk in front of it: <code>*Category</code>.</dd>

<dt>Late submission due date</dt>
<dd>The absolute latest that anyone can submit. If it is past the due date, but the late submission due date has not yet passed, students will receive a warning message when submitting, and any submissions will be labelled as late (including how late they are). Leave this blank to not allow late submissions.</dd>
<hr>

<dt>Allow group work</dt>
<dd>Check this box to allow students to form groups for group work. See the rest of the group work related fields and details about how to set up group work on the page <a href='https://github.com/ctds-usyd/pasta-docs/wiki/How-to-Allow-Group-Work'>How to Allow Group Work</a>.</dd>
<hr>

<dt>Count submissions that have failed to compile</dt>
<dd>Check this box if you want submissions that have not compiled to count in the submission limit. This distinction is only for languages that have a compile step.</dd>
<hr>

<dt>Solution name</dt>
<dd>The is the expected name of the main submission file (without extension). This is only necessary when you are using the simple input/output tests (usually with multiple languages, though this is not necessary). For example if you are expecting users to submit <code>MyProgram.java</code> then this should be set to <code>MyProgram</code>.</dd>

<dt>Allowed languages</dt>
<dd>The list of allowed submission languages for this assessment. Choose the expected languages from the list,
 or leave it blank to allow all available languages.</dd>
<hr>

<dt>Upload custom validator</dt>
<dd>You can upload a custom validator that will be run to check the validity of a submission before it is accepted. These validators are able to reject submissions as well as accept them with feedback. See <a href='https://github.com/ctds-usyd/pasta-docs/wiki/Custom-Submission-Validators'>Custom Submission Validators</a> for help on creating a validator.</dd>
</dl>

### Release Rule
This section allows you to set a rule for how the assessment is to be released to students; i.e. when they can see the assessment on their home page. Click on "Set release rule" if none have been set, or "Modify release rule" to change an existing rule.

For detailed help on how to do this, see [Releasing an Assessment](https://github.com/ctds-usyd/pasta-docs/wiki/Releasing-an-Assessment).

### Description
You are able to set a detailed description of the assessment here. This description will appear to the students when they view assessment details. Click on "Modify Description" to see the editor. This editor has many features, including adding of tables and LaTeX-style equations.

Note: Since in the end the resulting HTML will be inserted into PASTA, if you know how, you can make use of some of PASTA's own CSS for changing the styling on the description.

### Modules
Here you will decide which modules (unit tests, hand marking and competitions) will contribute marks towards your assessment.

Each module has the following fields:
<dl>
<dt>Selected</dt>
<dd>Whether or not this module is to be included in this assessment. Selected rows will be highlighted. Click on this checkbox to toggle it.</dd>
<dt>Weighting</dt>
<dd>The weight of this module. The simplest way to use weightings is to enter the number of marks that the module is worth, however if you have three modules (two unit tests and one hand marking template), and you want the marks to be split evenly between unit tests and hand marking, you might enter a weight of 1 for each of the unit tests, and 2 for the hand marking. If your assessment has a "Marks" value of 10, that would equate to each unit test being worth 2.5 marks, and the hand marking being worth 5 marks.</dd>
<dt>Group Work</dt>
<dd>Whether or not this module is to be counted as group work. It is fine to have some non-group work ("individual" work) and some group work components; students will have to specify whether each submission they make is for the group of for their own individual work. See <a href='https://github.com/ctds-usyd/pasta-docs/wiki/How-to-Allow-Group-Work'>How to Allow Group Work</a> for more details.</dd>
</dl>

Unit test modules have an extra field:
<dl>
<dt>Secret</dt>
<dd>Whether or not this unit test module will be secret. If a unit test module is secret, the results of the unit tests will not be shown to students until after the due date (or late submissions date, if that is not empty). Before this date, the students will see boxes for the secret tests, just not the names of the tests nor whether they have passed/failed.</dd>
</dl>

## Example Assessment
Students are to write a program that takes command-line arguments and prints them out, one on each line. This assessment should be language-agnostic, i.e. the students should be able to submit in any language available on PASTA.

### Creating the assessment
Adding an assessment with the following fields to start with:
1. Name: Echo
1. Marks: 10
1. Due date: 31/07/2017 17:00
1. Maximum number of submissions: 0

Our assessment "Echo" will be worth 10 marks, due at 5pm on 31/07/2017, and will not have a maximum number of submissions.

In the list of all assessments (click on the "Assessments" tab), this is what now appears for our Echo assessment:

![assessment create result](https://raw.githubusercontent.com/ctds-usyd/pasta-docs/master/images/create-assessment-result.png)

Note the gear icon, which indicates that the assessment has not yet had a release rule set. That means that no students can see this assessment.

### Filling in the details
Now on the assessment details page, let's set the category to `Assignments` so that this Echo assessment appears in the Assignments category on the main page.

![category change result](https://raw.githubusercontent.com/ctds-usyd/pasta-docs/master/images/set-category-result.png)

Our assessment is to be released on 01/10/2017, and only to one of the classes in our course. Perhaps each class will have its own assessment. Click on "Set release rule" to set this. We will need an "AND" rule for setting a requirement that both the specific date has passed and the student is in the class `class1`.

![set release rule](https://raw.githubusercontent.com/ctds-usyd/pasta-docs/master/images/set-release-rule.png)

We will set a description of what the students need to do, along with a few examples:

![set description](https://raw.githubusercontent.com/ctds-usyd/pasta-docs/master/images/set-description.png)

Now we will set up a unit test module and a hand marking module for this assessment. See the respective pages on these tasks to see how they are set up:
* [Creating a Unit Test Module](https://github.com/ctds-usyd/pasta-docs/wiki/Creating-a-Unit-Test-Module#example-unit-test-module)
* [Creating a Hand Marking Module](https://github.com/ctds-usyd/pasta-docs/wiki/Creating-a-Hand-Marking-Module#example-hand-marking-module)

Once these are completed, they are to be worth equal marks (5 marks each in this case), so we will include them with equal weights:

![select modules](https://raw.githubusercontent.com/ctds-usyd/pasta-docs/master/images/select-modules.png)

Note that since we are using a module with simple input/output tests, we need to set the Solution Name for the assessment. Set that to `Echo`.

Now whenever a student submits for this assessment, the "Echo Test Command Line" unit test module will be run against their code, and the results will be immediately visible. At any point, you can go to the submission and click "Mark submission" to fill out the "Echo Command Line" hand marking module for that submission.