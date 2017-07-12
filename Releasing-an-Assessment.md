Assessments can be released to students using a set of rules, which can be as simple or complex as you wish. You might have something as simple as releasing an assessment on a certain date, or as complex as releasing an assessment to a certain class, but only if they are struggling with a different assessment.

Once you have set a release rule for an assessment, when a student checks their home page, they will be checked against each assessment's release rule to see if the assessment is released to them yet. If it is, the student will see the assessment on their home page, and will be able to make submissions (provided it is not past the due date of the assessment).

## Setting a Release Rule
To set a release rule:
1. Click on the Assessments tab.
1. Click "Details" next to the assessment you want to release.
1. Click on "Set Release Rule".

Once on the release rule page, you must select a release rule from the select box. The following options are available:

### AND - Intersection of rules
The "AND" rule will be met when a student fulfils **all** of the sub-rule conditions provided. You can have any number of sub-rules for this rule. You can nest rules, so each sub-rule could be an "AND"/"OR" rule, and so on.

Simply choose a sub-rule from the list provided, and a space for the next sub-rule will be shown.

### OR - Union of rules
The "OR" rule will be met when a student fulfils **at least one** of the sub-rule conditions provided. You can have any number of sub-rules for this rule. You can nest rules, so each sub-rule could be an "AND"/"OR" rule, and so on.

Simply choose a sub-rule from the list provided, and a space for the next sub-rule will be shown.

### Release after completing another assessment
This rule is met if the student has made at least one submission to the given assessment.

### Release based on assessment mark
This rule is met if the student has achieved the given mark condition on the given assignment. The mark condition has the following properties:
<dl>
<dt>Assessment</dt>
<dd>The assessment whose marks are being checked.</dd>
<dt>Mark type</dt>
<dd>Either overall mark, auto mark or manual mark. This chooses between using total marks, unit test module marks or hand marking module marks respectively.</dd>
<dt>Compare mode</dt>
<dd>You can choose to release when the student has a mark less than, equal to or greater than some threshold.</dd>
<dt>Mark</dt>
<dd>The actual mark value to use for the comparison. If you tick "Use percentages rather than raw marks", then the comparison will be made as a percentage of the highest possible mark rather than raw mark.</dd>
</dl>

For example if the rule is "Assessment 1 auto mark must be less than or equal to 40%", and Assessment 1 has a total of 10 marks allocated to unit testing modules, then the assessment will only be released to any student who has achieved at most 4 marks in the unit test modules, regardless of what any hand-marking modules are graded.

Note that a student must have submitted at least once for this rule to be met.

### Release by submission count
This rule is met when the student's submission count for the given assessment has met the given condition. The rule has the following properties:

<dl>
<dt>Assessment</dt>
<dd>The assessment whose submission count is being checked.</dd>
<dt>Compare mode</dt>
<dd>You can choose to release when the student has a submission count less than, equal to or greater than some threshold.</dd>
<dt>Submission count</dt>
<dd>The actual threshold to use for the comparison.</dd>
</dl>

For example if the rule is "Assessment 1 submission could is greater than 10", then any students who have submitted Assessment 1 at least 11 times will meet the conditions for this rule.

### Release on a certain date
This rule is met if the current date and time is on or after the specified date and time.

### Release to a set of classes
This rule is met if the student belongs to one of the specified list of classes.

### Release to a set of streams
This rule is met if the student belongs to one of the specified list of streams.

### Release to a set of usernames
This rule is met if the student is listed as one of the usernames.

## Examples

### Release on a certain date
A simple example. The assessment is to be released on 31st October, 2017 at midnight (the start of the day).

![release example 1](https://raw.githubusercontent.com/ctds-usyd/pasta-docs/master/images/release-example-1.png)

### Release on a certain date to a certain class
The assessment is to be released to "class1" on 31st October, 2017 at midnight (the start of the day).

![release example 2](https://raw.githubusercontent.com/ctds-usyd/pasta-docs/master/images/release-example-2.png)

### Release to students who are excelling
Suppose we have two assessments: "Echo Assignment" and "Timeout Assessment". These two assessments are relatively easy and you want students who have no problems with them to be given a more challenging task, but you don't want to give the challenging task to all students (so it does not put them off).

The following rule releases the assessment to students who are getting full auto marks in either of the two assessments:

![release example 3](https://raw.githubusercontent.com/ctds-usyd/pasta-docs/master/images/release-example-3.png)

This long rule compressed down to the following explanation on the assessment details page:

![release example 3 result](https://raw.githubusercontent.com/ctds-usyd/pasta-docs/master/images/release-example-3-result.png)