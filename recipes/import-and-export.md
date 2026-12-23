# Import and Export

_Needs XMF 1.6 (XOOPS 2.8)._

A webmaster wants to edit the categories in a spreadsheet, or move them to another site. `Xmf\ImportExport` writes and reads the files for that: CSV for spreadsheets, JSON for other programs. Think of it as an adapter plug: your module always works with the same rows, and the format class fits them to the file.

The examples export and import the categories of Publisher.

## Export to a Spreadsheet

File `admin/category-export.php`:

```php
<?php

use Xmf\ImportExport\CsvFormat;

require_once __DIR__ . '/admin_header.php';

$handler = \XoopsModules\Publisher\Helper::getInstance()->getHandler('Category');

$rows = [];
foreach ($handler->getObjects() as $category) {
    $rows[] = [
        'Name'        => $category->getVar('name', 'n'),
        'Description' => $category->getVar('description', 'n'),
        'Weight'      => $category->getVar('weight', 'n'),
    ];
}

$csv = (new CsvFormat())->write($rows);

$GLOBALS['xoopsLogger']->activated = false;
header('Content-Type: text/csv; charset=UTF-8');
header('Content-Disposition: attachment; filename="categories.csv"');
echo "\u{FEFF}" . $csv;
```

* The keys of the first row become the column names. A later row may leave a column out, but it cannot add one.
* `getVar()` with 'n' returns the value as it is stored. Without it, the file would contain HTML such as `&amp;`.
* The logger is switched off, because its debug output would end up in the file.
* `"\u{FEFF}"` is the _byte order mark_. Without it, Excel may show "Zoë" as "ZoÃ«".

### Protection Against Formulas

A spreadsheet runs a cell that starts with `=` as a formula. A visitor could submit one as a title and wait until the webmaster opens the export. `CsvFormat` therefore puts an apostrophe before text that starts with `=`, `+`, `-` or `@`. Numbers such as -5 stay as they are.

Reading does not remove the apostrophe: a category "-10% week" comes back as "'-10% week". To move data between sites, use JSON instead.

## Export for Another Site

`JsonFormat` has the same methods. Values come back exactly as they were, and numbers stay numbers:

```php
$json = (new \Xmf\ImportExport\JsonFormat())->write($rows);
```

Send it with the type `application/json` and without the byte order mark.

## Import

File `admin/category-import.php`. It shows a form, reads the file, checks all rows, and only then saves:

```php
<?php

use Xmf\ImportExport\CsvFormat;
use Xmf\ImportExport\FieldMap;
use Xmf\Request;

require_once __DIR__ . '/admin_header.php';

$handler = \XoopsModules\Publisher\Helper::getInstance()->getHandler('Category');

if ('POST' === Request::getMethod()) {
    if (!$GLOBALS['xoopsSecurity']->check()) {
        redirect_header('category-import.php', 3, implode('<br>', $GLOBALS['xoopsSecurity']->getErrors()));
    }
    $upload = Request::getArray('csvfile', [], 'FILES');
    if (UPLOAD_ERR_OK !== ($upload['error'] ?? UPLOAD_ERR_NO_FILE)) {
        redirect_header('category-import.php', 3, 'The file was not uploaded.');
    }

    $map = (new FieldMap())
        ->addMapping('Name', 'name', trim(...))
        ->addMapping('Description', 'description')
        ->addMapping('Weight', 'weight', intval(...))
        ->addDefault('weight', 1);
    $allowed = array_flip($map->getTargetFields());

    // first check every row
    $rows = [];
    try {
        foreach ((new CsvFormat())->read(file_get_contents($upload['tmp_name'])) as $row) {
            $row = array_intersect_key($map->apply($row), $allowed);
            if ('' === ($row['name'] ?? '')) {
                throw new \InvalidArgumentException('Every category needs a name.');
            }
            $rows[] = $row;
        }
    } catch (\InvalidArgumentException $e) {
        redirect_header('category-import.php', 5, 'Nothing was imported. ' . $e->getMessage());
    }

    // then save
    $saved = 0;
    foreach ($rows as $row) {
        $category = $handler->create();
        $category->setVars($row);
        if ($handler->insert($category)) {
            $saved++;
        }
    }
    redirect_header('category.php', 3, sprintf('%d of %d categories imported.', $saved, count($rows)));
}

require_once XOOPS_ROOT_PATH . '/class/xoopsformloader.php';

$form = new \XoopsThemeForm('Import Categories', 'importform', 'category-import.php', 'post', true);
$form->setExtra('enctype="multipart/form-data"');
$form->addElement(new \XoopsFormFile('CSV file', 'csvfile', 1048576), true);
$form->addElement(new \XoopsFormButton('', 'submit', _SUBMIT, 'submit'));

xoops_cp_header();
$form->display();
xoops_cp_footer();
```

### Check First, Then Save

`read()` returns one row at a time and reports an error only when it reaches it. If you save inside that loop, an error in row 50 leaves 49 categories behind. Collect the rows first, as above, and a wrong file changes nothing.

### Map the Columns

`FieldMap` translates the columns of the file into the fields of your table:

* `addMapping()` names the column and the field. The optional function converts the value: everything in a CSV file is text.
* `addDefault()` fills in a field when the file has no such column. An empty cell is not missing, so it does not get the default.

**Keep only the fields you expect.** `FieldMap` passes on columns it doesn't know. Without `array_intersect_key()`, a file with a column `categoryid` or `moderator` could set fields that you never meant to import.

### Files With Semicolons

In many countries, Excel separates the columns with semicolons. Choose the separator from the first line:

```php
$content = file_get_contents($upload['tmp_name']);
$first   = strtok($content, "\r\n");
$format  = new CsvFormat(substr_count($first, ';') > substr_count($first, ',') ? ';' : ',');

foreach ($format->read($content) as $row) {
    // as above
}
```

## Which Format for What?

| You need | Use |
| --- | --- |
| A file to open or edit in a spreadsheet | `CsvFormat` |
| Data for another site or program | `JsonFormat` |
| Data that comes with your module | [TableLoad](loading-initial-data.md) |

See the reference section for [Xmf\ImportExport](../reference/importexport.md).
