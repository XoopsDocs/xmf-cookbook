# Pagination

_Since XMF 1.6._

## PaginatedResult

One page of a longer list. [Lists with Pages and Sorting](../recipes/lists-with-pages.md) shows how to use it.

### PaginatedResult::fromArray\(_$items_, _$total_, _$page_, _$perPage_\)

* _$items_ is an array with the entries of this page only.
* _$total_ is the number of all entries.
* _$page_ is the number of the page, starting with 1.
* _$perPage_ is the number of entries on a page.

A page number below 1 becomes 1. A number that is too high is not corrected, so check it yourself.

### PaginatedResult::lazy\(_$itemSource_, _$total_, _$page_, _$perPage_\)

The same, but _$itemSource_ is a callable that returns the entries. It is called only when they are needed.

### PaginatedResult::empty\(_$perPage_\)

A result without entries.

### Properties

_total_, _page_ and _perPage_, all read-only.

### Methods

| Method | Returns |
| --- | --- |
| items\(\) | the entries of this page |
| count\(\) | the number of entries on this page |
| isEmpty\(\) | true if the whole list has no entries |
| totalPages\(\) | the number of pages |
| hasNextPage\(\), hasPreviousPage\(\) | true or false |
| nextPage\(\), previousPage\(\) | the number of that page, within the limits |
| offset\(\) | the position of the first entry, for the start of a query |
| map\(_$callback_\) | a new result with changed entries |
| toArray\(\) | everything as an array, also used for JSON |
