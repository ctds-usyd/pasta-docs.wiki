When a submission is made, PASTA will automatically check certain pre-conditions before accepting the submission, however these pre-conditions may not be sufficient to catch obvious errors for your assessment, for example missing files or wrong file types.

Custom validators can also be used to provide feedback on a submission before any testing is done; for example you might want to remind a student that they have not included an optional component of the assessment, however you don't want this to completely reject the assessment.

## Writing the Validator
The validator must be a Java class that implements the `pasta.service.validation.PASTASubmissionValidator` interface:

```java
package pasta.service.validation;

public interface PASTASubmissionValidator {
	public Collection<ValidationFeedback> getFeedback(String username, File submissionBase);
	public Collection<ValidationFeedback> getErrors(String username, File submissionBase);
}
```

Note that these methods return collections of `pasta.service.validation.ValidationFeedback` objects:

```java
package pasta.service.validation;

public final class ValidationFeedback implements Comparable<ValidationFeedback> {
	// Creates an empty feedback item
	public ValidationFeedback() {/* ... */}
	
	// Creates a feedback item with an empty category
	public ValidationFeedback(String feedback) {/* ... */}
	
	// Creates a feedback item with a category
	public ValidationFeedback(String category, String feedback) {/* ... */}
	
	// All feedback in the same category is grouped when displayed to the user
	public String getCategory() {/* ... */}
	public void setCategory(String category) {/* ... */}

	// The text to display to the user
	public String getFeedback() {/* ... */}
	public void setFeedback(String feedback) {/* ... */}
	
	// Mark as preFormat for feedback text to be displayed in a 
	// monospace font, maintaining whitespace
	public boolean isPreFormat() {/* ... */}
	public void setPreFormat(boolean preFormat) {/* ... */}
}
```

### `ValidationFeedback` objects
These objects represent a single item of feedback each. They each have a category, which is used to group similar feedback items, and some text. The text can be marked as preformatted, where it will be displayed as preformatted text (maintaining whitespace).

Once feedback is returned, it will be grouped by category (with no guarantee about the order in which categories will be displayed). Items within the category will be listed in alphabetical order, with duplicate feedback items being removed.

### The `getFeedback` method
Any items returned from this method will be shown to the user as "information", and will not prevent the submission from being accepted. You are given the username of the student, and the base File object representing the base of the student submission.

You can access files within the submission by using relative paths:
```java
File expectedFile = new File(submissionBase, "path/to/file.txt");
```

### The `getErrors` method
If any items are returned from this method, the submission will not be accepted, and will not count toward the submission count for the user. Any items returned will be displayed as "error".

The input to this method is the same as the `getFeedback` method.

## What to Do With the Validator File
To use the validator for an assessment, simply go to the assessment details page ("Assessment" tab -> "Details" next to the relevant assessment), and look for "Upload custom validator".

Upload the file, then save the assessment. You can only have one custom validator file per assessment.

## An Example
```java
// Necessary imports
import pasta.service.validation.ValidationFeedback;
import pasta.service.validation.PASTASubmissionValidator;
import java.util.Collection;
import java.io.File;

// Imports for this example
import java.util.LinkedList;

public class MyValidator implements PASTASubmissionValidator {
	// This feedback (if it exists) is always given to the user, and does not prevent the submission from being accepted
	public Collection<ValidationFeedback> getFeedback(String username, File submissionBase) {
		Collection<ValidationFeedback> feedback = new LinkedList<>();
		feedback.add(new ValidationFeedback("Your username is " + username));
		if(new File(submissionBase, "extra_work.txt").exists()) {
			feedback.add(new ValidationFeedback("Good Work!",
					"It looks like you've done the extra work."));
		}
		return feedback;
	}
	
	// If this feedback is not null or empty, it will prevent the user's submission from being accepted.
	public Collection<ValidationFeedback> getErrors(String username, File submissionBase) {
		Collection<ValidationFeedback> errors = new LinkedList<>();
		if(!new File(submissionBase, "expected_work1.txt").exists()) {
			errors.add(new ValidationFeedback("Files Expected",
					"You haven't included expected_work1.txt in your submission."));
		}
		if(!new File(submissionBase, "expected_work2.txt").exists()) {
			errors.add(new ValidationFeedback("Files Expected",
					"You haven't included expected_work2.txt in your submission."));
		}
		return errors;
	}
}
```

After submitting a blank submission to this assessment, I get the following output:
![validator output](https://raw.githubusercontent.com/ctds-usyd/pasta-docs/master/images/validator-output.png)