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
For the row headers (down the left hand side of the rubric):
<dl>
<dt>Name</dt>
<dd>This is the name of the attribute being tested. You should keep this relatively short and concise; e.g. "Code Formatting".</dd>
<dt>Weight</dt>
<dd>This represents the weight of this row out of the whole table. If some rows are more important, give them higher weights. When the module is saved, these weights will be normalised to be between 0 and 1, so they will then represent a fraction of the total marks value of the module.</dd>
</dl>

For the column headers (along the top of the rubric):
<dl>
<dt>Name</dt>
<dd></dd>
<dt>Weight</dt>
<dd></dd>
</dl>

For each cell:
<dl>
<dt>Value</dt>
<dd></dd>
<dt>Comment</dt>
<dd></dd>
</dl>

### Deleting rows, columns and cells

### Adding new rows, columns and cells
