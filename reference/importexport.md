# ImportExport

_Since XMF 1.6._

The `Xmf\ImportExport` namespace converts rows of data to files and back. A row is an array of column names and values. [Import and Export](../recipes/import-and-export.md) shows how the classes work together.

## CsvFormat

### new CsvFormat\(_$delimiter_, _$enclosure_, _$escape_, _$formulaPolicy_\)

* _$delimiter_ separates the columns. The default is a comma.
* _$enclosure_ surrounds values that contain special characters. The default is a double quote.
* _$escape_ is an escape character. The default is none, which is what spreadsheets expect.
* _$formulaPolicy_ is a CsvFormulaPolicy. The default is `CsvFormulaPolicy::Escape`.

### write\(_$rows_\)

Returns the rows as CSV text. The keys of the first row become the column names; without rows, the result is an empty string. Null becomes an empty value, true becomes 1 and false becomes 0.

Throws an InvalidArgumentException if a later row has a column that the first one doesn't have, or if a value is an array or an object without `__toString()`.

### read\(_$input_\)

Returns the rows of a CSV text one by one. The first line must contain the column names. All values are strings. A byte order mark at the start and empty lines are skipped.

Throws an InvalidArgumentException if a column name is empty or used twice, or if a row has more or fewer values than there are columns. The exception appears when that row is reached, not when you call the method.

A file with a byte order mark whose first column name is in quotes needs XMF 1.6.1.

## CsvFormulaPolicy

* `CsvFormulaPolicy::Escape` puts an apostrophe before text that a spreadsheet would run as a formula.
* `CsvFormulaPolicy::Preserve` writes such text unchanged. Use it only for files that no one opens in a spreadsheet.

## JsonFormat

### write\(_$rows_\)

Returns the rows as a JSON array of objects.

### read\(_$input_\)

Returns the rows of such an array one by one. Throws an InvalidArgumentException if the text is something else, and a JsonException if it is not valid JSON.

## FieldMap

### addMapping\(_$source_, _$target_, _$transform_\)

Renames the column _$source_ to _$target_. The optional callable _$transform_ receives the value and returns the new one.

### addDefault\(_$target_, _$value_\)

Sets a field that a row does not have.

### apply\(_$row_\)

Returns the converted row. Columns without a mapping are kept, so remove those you don't expect.

### getTargetFields\(\)

Returns the names of the mapped fields.

## FormatInterface

`CsvFormat` and `JsonFormat` implement it: `read()`, `write()` and `name()`, which returns 'csv' or 'json'. Implement it to add a format of your own.
