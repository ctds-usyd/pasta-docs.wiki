This page shows how to create a hand marking module, and demonstrates the creation of a hand marking module to continues the "Echo" example started on the [Creating an Assessment](https://github.com/ctds-usyd/pasta-docs/wiki/Creating-an-Assessment) page.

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
