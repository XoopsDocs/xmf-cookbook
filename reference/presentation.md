# Presentation

_Since XMF 1.6._

The `Xmf\Presentation` namespace prepares tables for a template. The classes return plain, unescaped data and no HTML: **escape every value in the template.** [Lists with Pages and Sorting](../recipes/lists-with-pages.md) shows a complete page.

## DataTable

### DataTable::create\(_$idField_\)

Creates a table. _$idField_ is the name of the field with the id. The default is 'id'.

These methods return the table, so they can be chained:

| Method | Purpose |
| --- | --- |
| columns\(_$columns_\) | sets the Column objects |
| actions\(_$actions_\) | sets the Action objects |
| data\(_$result_\) | sets the rows from a PaginatedResult |
| setData\(_$rows_\) | sets the rows from an array, without pages |
| baseUrl\(_$baseUrl_\) | the address for the sort links |
| setEmptyMessage\(_$message_\) | the text for an empty table |
| sort\(_$column_, _$direction_\) | the current order; throws an InvalidArgumentException if the column is not sortable |

### toArray\(\)

Returns the table for the template:

| Key | Content |
| --- | --- |
| columns | key, label, sortable, sortField, active, direction, nextDirection, sortUrl |
| rows | id, cells, actions |
| hasActions, isEmpty | true or false |
| baseUrl, emptyMessage, idField | as set |
| sort | column, direction |
| pagination | total, page, perPage, totalPages, hasNext, hasPrevious; null after setData\(\) |

A cell has the keys type \('text', 'link' or 'status'\), text, url and variant. An action has the keys name, label, url, variant, icon and confirm.

## Column

| Method | Shows |
| --- | --- |
| Column::text\(_$key_, _$label_\) | the value |
| Column::link\(_$key_, _$label_, _$urlPattern_, _$idField_\) | a link; `{id}` and `{value}` are replaced in the address |
| Column::status\(_$key_, _$label_, _$statusMap_\) | a label for each value, such as `[1 => ['label' => 'New', 'variant' => 'info']]` |
| Column::boolean\(_$key_, _$label_, _$trueLabel_, _$falseLabel_\) | one of two labels |
| Column::date\(_$key_, _$label_, _$format_\) | a date; a timestamp is shown in UTC |
| Column::custom\(_$key_, _$label_, _$formatter_\) | what your function returns; it receives the value and the row |

### sortable\(_$sortField_\)

Allows sorting. _$sortField_ is the name of the database field, if it differs from the key.

## Action

| Method | Purpose |
| --- | --- |
| Action::edit\(_$urlPattern_, _$label_\) | an edit link |
| Action::delete\(_$urlPattern_, _$label_, _$confirm_\) | a delete link |
| Action::custom\(_$name_, _$label_, _$urlPattern_\) | any other link |

`{id}` in the address is replaced by the id of the row, and other names in braces by the fields of the row.

Each of these returns a changed copy of the action:

* `variant()`: an ActionVariant, such as `ActionVariant::Danger`
* `icon()`: the name of an icon
* `confirm()`: a question for the user. The template has to show it.
* `when()`: a function that receives the row and returns true if the action is shown

The default labels are English. Pass your own language constants.
