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

![assessment create result](https://github.com/ctds-usyd/pasta-docs/blob/master/images/create-assessment-result.png)

Note the gear icon, which indicates that the assessment has not yet had a release rule set. That means that no students can see this assessment.

### Filling in the details
Now on the assessment details page, let's set the category to `Assignments` so that this Echo assessment appears in the Assignments category on the main page.

![category change result](https://github.com/ctds-usyd/pasta-docs/blob/master/images/set-category-result.png)

Our assessment is to be released on 01/07/2017, and only to one of the classes in our course. Perhaps each class will have its own assessment. Click on "Set release rule" to set this. For detailed help on how to do this, see [Releasing an Assessment](https://github.com/ctds-usyd/pasta-docs/wiki/Releasing-an-Assessment).

![set release rule](https://github.com/ctds-usyd/pasta-docs/blob/master/images/set-release-rule.png)