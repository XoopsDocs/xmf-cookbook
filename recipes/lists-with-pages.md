# Lists with Pages and Sorting

_Needs XMF 1.6 (XOOPS 2.8)._

Almost every module has an admin page with a long table: some columns, links to edit and delete, sorting, and pages. `Xmf\Presentation\DataTable` prepares such a table, and `Xmf\Pagination\PaginatedResult` counts the pages. Neither writes any HTML. They work like a kitchen that prepares the plates, while your template serves them, in the look of your module.

The example lists the articles of Publisher.

## The Page

File `admin/item-list.php`:

```php
<?php

use Xmf\Pagination\PaginatedResult;
use Xmf\Presentation\Action;
use Xmf\Presentation\Column;
use Xmf\Presentation\DataTable;
use Xmf\Request;

require_once __DIR__ . '/admin_header.php';

$handler = \XoopsModules\Publisher\Helper::getInstance()->getHandler('Item');

// 1. describe the table
$table = DataTable::create('itemid')
    ->columns([
        Column::link('title', 'Title', '../item.php?itemid={id}', 'itemid')->sortable(),
        Column::custom('datesub', 'Date', static fn (mixed $time): string => formatTimestamp((int) $time))->sortable(),
        Column::status('status', 'Status', [
            1 => ['label' => 'Submitted', 'variant' => 'warning'],
            2 => ['label' => 'Published', 'variant' => 'success'],
        ]),
    ])
    ->actions([
        Action::edit('item.php?op=mod&itemid={id}'),
        Action::delete('item.php?op=del&itemid={id}'),
    ])
    ->baseUrl('item-list.php')
    ->setEmptyMessage('There are no articles.');

// 2. sort, but only by the columns marked above
try {
    $table->sort(Request::getString('sort', 'datesub'), Request::getString('order', 'desc'));
} catch (\InvalidArgumentException) {
    $table->sort('datesub', 'DESC');
}
$sort = $table->toArray()['sort'];

// 3. read one page
$perPage = 20;
$total   = (int) $handler->getCount();
$pages   = max(1, (int) ceil($total / $perPage));
$page    = min($pages, max(1, Request::getInt('page', 1)));

$criteria = new \CriteriaCompo();
$criteria->setSort($sort['column']);
$criteria->setOrder($sort['direction']);
$criteria->setStart(($page - 1) * $perPage);
$criteria->setLimit($perPage);

$rows = [];
foreach ($handler->getObjects($criteria) as $item) {
    $rows[] = [
        'itemid'  => $item->getVar('itemid', 'n'),
        'title'   => $item->getVar('title', 'n'),
        'datesub' => $item->getVar('datesub', 'n'),
        'status'  => $item->getVar('status', 'n'),
    ];
}
$table->data(PaginatedResult::fromArray($rows, $total, $page, $perPage));

// 4. show it
xoops_cp_header();
$GLOBALS['xoopsTpl']->assign('table', $table->toArray());
$GLOBALS['xoopsTpl']->display('db:publisher_item_list.tpl');
xoops_cp_footer();
```

### Sorting Is Safe

The visitor sends the name of the sort column in the address, and it goes into the SQL query. `sort()` accepts only the columns marked with `sortable()` and throws an exception for anything else. That is why the page reads the name back from the table instead of using the request.

### Use Raw Values

`getVar()` with 'n' returns the value as it is stored, and the template escapes it. Don't pass the objects themselves: their values are already escaped, and a title "PHP < 8.4" would appear as `PHP &lt; 8.4`.

### Dates

`formatTimestamp()` uses the time zone and the date format of the visitor. There is also `Column::date()`, but it shows a timestamp in UTC. An article from late in the evening would get the wrong day for many visitors. Use it for dates without a time, such as a birthday stored as '2026-12-24'.

## The Template

File `templates/publisher_item_list.tpl`. Add it to the templates in `xoops_version.php` and update the module:

```smarty
<{if $table.isEmpty}>
    <p><{$table.emptyMessage|escape}></p>
<{else}>
<table class="outer">
    <tr>
        <{foreach item=column from=$table.columns}>
        <th>
            <{if $column.sortUrl}>
                <a href="<{$column.sortUrl|escape}>"><{$column.label|escape}></a><{if $column.active}> <{if $column.direction == 'ASC'}>&#9650;<{else}>&#9660;<{/if}><{/if}>
            <{else}>
                <{$column.label|escape}>
            <{/if}>
        </th>
        <{/foreach}>
        <{if $table.hasActions}><th></th><{/if}>
    </tr>
    <{foreach item=row from=$table.rows}>
    <tr class="<{cycle values='odd,even'}>">
        <{foreach item=cell from=$row.cells}>
        <td>
            <{if $cell.type == 'link'}>
                <a href="<{$cell.url|escape}>"><{$cell.text|escape}></a>
            <{elseif $cell.type == 'status'}>
                <span class="label label-<{$cell.variant|escape}>"><{$cell.text|escape}></span>
            <{else}>
                <{$cell.text|escape}>
            <{/if}>
        </td>
        <{/foreach}>
        <{if $table.hasActions}>
        <td>
            <{foreach item=action from=$row.actions}>
                <a href="<{$action.url|escape}>"><{$action.label|escape}></a>
            <{/foreach}>
        </td>
        <{/if}>
    </tr>
    <{/foreach}>
</table>
<{if $table.pagination.totalPages > 1}>
<{assign var=link value="`$table.baseUrl`?sort=`$table.sort.column`&order=`$table.sort.direction`&page="}>
<p>
    <{if $table.pagination.hasPrevious}><a href="<{$link|escape}><{$table.pagination.page-1}>">&laquo;</a><{/if}>
    <{$table.pagination.page}> / <{$table.pagination.totalPages}>
    <{if $table.pagination.hasNext}><a href="<{$link|escape}><{$table.pagination.page+1}>">&raquo;</a><{/if}>
</p>
<{/if}>
<{/if}>
```

The template knows only three kinds of cells: text, link and status. It works for every table, so one template can serve all lists of your module.

## Actions for Some Rows Only

`when()` shows an action only for the rows that need it:

```php
$publish = Action::custom('publish', 'Publish', 'item.php?op=mod&itemid={id}')
    ->when(static fn (array $row): bool => 1 === (int) $row['status']);
```

This only hides the link. The page behind it must still check the permission.

## Links That Change Something

The actions are ordinary links. A link must not delete or publish anything by itself, because another website could trick an administrator into opening it. In Publisher, `op=del` opens a page that asks for confirmation. Its form contains the security token and does the work.

See the reference sections for [Xmf\Presentation](../reference/presentation.md) and [Xmf\Pagination](../reference/pagination.md).
