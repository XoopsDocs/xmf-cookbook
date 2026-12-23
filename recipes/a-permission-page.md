# A Permission Page for Your Module

_Needs XMF 1.6 (XOOPS 2.8)._

`Xmf\Permissions\PermissionPage` shows all permissions of a module on one page: groups as columns, items as rows, and one button to save everything. In Publisher, one such page replaced six separate forms. XMF builds the form, checks the security token, and saves only what was changed.

The page works with the group permissions your module already has. If it uses the [permission helper](using-the-permission-helper/README.md), nothing needs to be converted.

The examples come from Publisher, slightly shortened. Publisher has permissions to read a category, to submit articles to it, and to moderate it.

## Build the Page

File `admin/permissions.php`:

```php
<?php

use Xmf\Permissions\CapabilityDefinition;
use Xmf\Permissions\PermissionPage;
use Xmf\Permissions\PermissionSection;

require_once __DIR__ . '/admin_header.php';

$helper   = \Xmf\Module\Helper::getHelper('publisher');
$moduleId = (int) $helper->getModule()->getVar('mid');

// all categories: id => [id of the parent, name]
$db     = $GLOBALS['xoopsDB'];
$result = $db->query('SELECT categoryid, parentid, name FROM ' . $db->prefix('publisher_categories') . ' ORDER BY weight, name');
$nodes  = [];
while ($db->isResultSet($result) && false !== ($row = $db->fetchArray($result))) {
    $nodes[(int) $row['categoryid']] = [(int) $row['parentid'], $row['name']];
}
[$categories, $depths] = PermissionSection::tree($nodes);

$capabilities = [
    new CapabilityDefinition('category_read', 'View'),
    new CapabilityDefinition('item_submit', 'Submit', 'Send articles to this category'),
    new CapabilityDefinition('category_moderation', 'Moderate', 'Approve and edit articles'),
];

$page = new PermissionPage($moduleId, [
    new PermissionSection('categories', 'Categories', $capabilities, $categories, depths: $depths),
]);
$page->handle();

xoops_cp_header();
echo $page->render();
xoops_cp_footer();
```

Three terms are enough to read it:

* A **capability** is a permission name and its label. The name is the one you use to check the permission.
* A **section** is a block of the page: some capabilities for a list of items. Add one for each kind of item. Publisher has four.
* The **items** are an array of ids and names. `PermissionSection::tree()` sorts them so that children follow their parent. For a plain list, pass the array and leave out `depths`.

`handle()` must come before any output. When the form was submitted, it saves and returns to the page with a message. Pass labels as plain text: the page escapes them. The labels are in English here to keep the example short; use your language constants instead.

### Permissions Without Items

A permission such as "may search" does not belong to an item. Give each one an id of its own under a common name, as Publisher does:

```php
$section = new PermissionSection(
    'global',
    'General',
    [new CapabilityDefinition('global', 'General')],
    [1 => 'Search', 2 => 'Rate articles'],
);
```

### Exclude a Group

If guests must never get the permissions of a section, add `excludedGroups: [XOOPS_GROUP_ANONYMOUS]`. The page shows them as not available, and every save removes them.

## Check a Permission

For one item, use the permission helper as before:

```php
$permissionHelper = new \Xmf\Module\Helper\Permission('publisher');

if (!$permissionHelper->checkPermission('category_read', $categoryId)) {
    redirect_header('index.php', 3, _NOPERM);
}
```

For a list, ask once for all items. This needs the same few queries for 5 categories as for 500:

```php
$permissions = \Xmf\Permissions\CapabilityPermissionService::fromXoops();

$visible = $permissions->allowedItemIds($moduleId, 'category_read', $GLOBALS['xoopsUser'] ?: null, $categoryIds);
```

It returns the ids that the visitor may read, in the same order. Pass null for a guest.

## Rights for Single Users

Sometimes one person needs a right that the groups don't give, or must lose one. Name the section whose items get a table for users:

```php
$page = new PermissionPage($moduleId, $sections, userSection: 'categories');
```

For each user and permission, the table offers _Grant_ and _Deny_. Deny wins over every group.

**Then check these permissions only with `CapabilityPermissionService`.** The permission helper reads group permissions and knows nothing about single users. It would let in a user you denied.

```php
$allowed = $permissions->isAllowed($moduleId, 'category_read', $GLOBALS['xoopsUser'] ?: null, $categoryId);
```

## Inherited Rights

With many categories, it is tedious to set each one. With a _scope_, an item without rights of its own uses those of its parent. If no parent has any, it uses the defaults, which are stored for item 0.

Tell XMF how to find the parent, and add the defaults as the first item:

```php
use Xmf\Permissions\PermissionScope;
use Xmf\Permissions\PermissionSection;

$scope = new PermissionScope('category', static fn (int $id): int => $nodes[$id][0] ?? 0);

$section = new PermissionSection(
    'categories',
    'Categories',
    $capabilities,
    [PermissionScope::DEFAULT_ITEM_ID => 'Defaults'] + $categories,
    depths: $depths,
    scope: $scope,
);
```

Each row now has a switch for its own rights. Without them, the row shows what it inherits.

Pass the same scope whenever you check:

```php
$allowed = $permissions->isAllowed($moduleId, 'category_read', $GLOBALS['xoopsUser'] ?: null, $categoryId, $scope);
```

**Adding a scope to an existing module changes who may do what:** at first no item has rights of its own, so all of them use the defaults. During the update of your module, give the existing items their own rights before you use the scope.

## When an Item Is Deleted

Delete its rights too, those of the groups and of single users:

```php
\Xmf\Permissions\PermissionMatrixService::fromXoops()->deleteItem($moduleId, $capabilities, $categoryId);
```

With a scope, pass it as the fourth argument.

## Which Class for What?

| You need | Use |
| --- | --- |
| A page for all permissions | `PermissionPage` |
| A group selection in the form of one item | [Permission helper](using-the-permission-helper/managing-item-permissions.md) |
| A check for groups only | [Permission helper](using-the-permission-helper/checking-permissions.md) |
| A check for a list, for single users or with inherited rights | `CapabilityPermissionService` |

See the reference section for [Xmf\Permissions](../reference/permissions.md).
