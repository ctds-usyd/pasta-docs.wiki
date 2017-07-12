This page shows how to create a hand marking module, and demonstrates the creation of a hand marking module to continue the "Echo" example started on the [Creating an Assessment](https://github.com/ctds-usyd/pasta-docs/wiki/Creating-an-Assessment) page.

A hand marking module is designed to represent a marking rubric, structured as a table. Each row in the table corresponds to some attribute that you wish to mark on (e.g. "Code Formatting"), and each column represents a percentage of how well the student performed in the given attribute.

When the rubric is marked, the tutor or instructor will choose one column from each row; assigning a mark for each attribute.

## Creating a Hand Marking Module
1. Click on the "Hand Marking" tab.
1. Click on the floating "+" button in the bottom-right.
1. Fill in the name of the hand marking module. This name will be used to identify the module throughout the application, and will be visible to students as a heading for the marking rubric.
1. Click "Create" to create the module. You will be taken to the full hand marking details page, where you can see the default hand marking rubric will be already filled out.

## Modifying the Hand Marking Module
### Fields
#### For the row headers (down the left hand side of the rubric):
<dl>
<dt>Name</dt>
<dd>This is the name of the attribute being tested. You should keep this relatively short and concise; e.g. "Code Formatting".</dd>
<dt>Weight</dt>
<dd>This represents the weight of this row out of the whole table. If some rows are more important, give them higher weights. When the module is saved, these weights will be normalised to be between 0 and 1, so they will then represent a fraction of the total marks value of the module.</dd>
</dl>

You can reorder the rows in the rubric by clicking and dragging the background of the row.

#### For the column headers (along the top of the rubric):
<dl>
<dt>Name</dt>
<dd>A label for this percentage band. For example the default rubric has columns "Poor", "Acceptable", and "Excellent".</dd>
<dt>Weight</dt>
<dd>This column represents the fraction of full marks for each row, and so must be in the range [0, 1]. For example if "Acceptable" was given 0.5, then any rows marked as acceptable would be given 50% of the marks for that row.</dd>
</dl>

Columns will be reordered automatically to be from lowest weight (left) to highest weight (right).

#### For each cell:
<dl>
<dt>Value</dt>
<dd>This is automatically calculated by multiplying the row weight by the column weight. When the row weights are normalised (either by you or by saving the module), this value represents the fraction of the whole module that the student would get if they had this cell chosen.</dd>
<dt>Comment</dt>
<dd>An option description of this column for this row. For example if the row was "Code Formatting" and the column is "Excellent", the comment might say "Good use of indentation and consistent bracketing style."</dd>
</dl>

### Deleting rows, columns and cells
To delete a row, column or cell, just click on the delete button in the row header, column header or cell respectively. When hovering your mouse over the delete button, you will be shown which cells will be removed.

If you delete an individual cell, that cell will simply not be available to click on when marking. This may be case when one of the rows is simply did or did not perform some task, and should only have a 0% and 100% column option.

### Adding new rows, columns and cells
To add back a deleted cell, simply click the "New cell" button inside the deleted cell.

To add a new column or row, click the "More columns" or "More rows" buttons under the rubric. You can rearrange rows by clicking and dragging the row background, and columns will automatically order themselves by weight.

## Example Hand Marking Module
The module will extend the "Echo" example started on the [Creating an Assessment](https://github.com/ctds-usyd/pasta-docs/wiki/Creating-an-Assessment) page.

Students' code will be marked by hand on formatting and variable naming, with each area being graded as "Poor", "Acceptable", "Good", "Excellent" corresponding to 0%, 50%, 75% and 100% respectively.

Add a hand marking module with the name "Echo Command Line". You will be taken to the "Hand Marking Template" page and will see that the default template already looks similar to what we want.

A couple of changes are required, however:
1. Delete the "Code Reuse" row by clicking on the "Delete" link next to the row header, and then clicking "Confirm". Our students have not yet learned how to write functions, and so they will not have much code reuse in this assignment.
1. Add another column by clicking on the "More columns" button. Rename the new column (the rightmost one) to "Good", and set the value to 0.75, which should make it the third column. The rubric should look something like this:  
![hand marking empty](https://raw.githubusercontent.com/ctds-usyd/pasta-docs/master/images/hand-marking-empty.png)
1. Fill out the cells to give an appropriate description for each value of each area:  
![hand marking filled](https://raw.githubusercontent.com/ctds-usyd/pasta-docs/master/images/hand-marking-filled.png)
1. Notice that the row weights are currently 0.2 and 0.4. When saving the changes, we will be informed that these values will be scaled to be out of 1 (which would result in values of 0.333... and 0.666... respectively). We want these two areas to be weighted equally, so will change them both to 0.5.

This module is now ready to be added into the "Echo" assessment.