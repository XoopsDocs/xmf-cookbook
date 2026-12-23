# Permissions

_Since XMF 1.6._

The `Xmf\Permissions` namespace contains a page for all permissions of a module and the classes to check them. [A Permission Page for Your Module](../recipes/a-permission-page.md) shows how they work together. For simple checks of group permissions, use the [permission helper](module/helper-1/permission.md).

## PermissionPage

### new PermissionPage\(_$moduleId_, _$sections_, _$labels_, _$userSection_, _$action_, _$userItemId_\)

* _$sections_ is an array of PermissionSection objects.
* _$labels_ replaces texts of the page, such as `['saved' => '%d changes saved.']`.
* _$userSection_ is the key of the section whose items get a table for single users.
* _$action_ is the address of the page. The default is 'permissions.php'.
* _$userItemId_ is the item shown in the table for users. By default, the page takes it from its address.

### handle\(\)

Saves a submitted form and returns to the page with a message. Does nothing for other requests. Call it before any output.

### render\(\)

Returns the page as HTML.

## PermissionSection

### new PermissionSection\(_$key_, _$title_, _$capabilities_, _$items_, _$description_, _$depths_, _$scope_, _$excludedGroups_\)

* _$key_ identifies the section: up to 32 characters of a-z, 0-9 and \_, starting with a letter.
* _$capabilities_ is an array of CapabilityDefinition objects.
* _$items_ is an array of ids and labels.
* _$depths_ is an array of ids and levels, for a tree.
* _$scope_ is a PermissionScope object, if items inherit rights.
* _$excludedGroups_ is an array of groups that can never get these rights.

### PermissionSection::tree\(_$nodes_\)

Sorts a tree. Each entry of _$nodes_ has the form `id => [id of the parent, label]`. Returns an array with the items and their depths.

## CapabilityDefinition

### new CapabilityDefinition\(_$name_, _$label_, _$description_\)

A permission name with its label and an optional description.

## PermissionScope

### new PermissionScope\(_$name_, _$parentOf_\)

Lets items inherit rights. _$parentOf_ is a callable that receives an item id and returns the id of its parent, or 0 for an item at the top.

`PermissionScope::DEFAULT_ITEM_ID` is the item that holds the defaults.

## CapabilityPermissionService

Checks permissions, including those of single users and inherited ones. Administrators of the module always have permission. Rights that cannot be read are not granted.

### CapabilityPermissionService::fromXoops\(\)

Returns the service.

### isAllowed\(_$moduleId_, _$capability_, _$user_, _$itemId_, _$scope_\)

Returns true if the user has the permission. _$user_ is an XoopsUser object, or null for a guest. Without _$itemId_, item 1 is checked.

### allowedItemIds\(_$moduleId_, _$capability_, _$user_, _$itemIds_, _$scope_\)

Returns those of the ids in _$itemIds_ for which the user has the permission.

### forget\(\)

Clears the rights that were read. Call it if you check permissions after changing them in the same request.

## PermissionMatrixService

### PermissionMatrixService::fromXoops\(\)

Returns the service.

### deleteItem\(_$moduleId_, _$capabilities_, _$itemId_, _$scope_\)

Deletes all rights of an item. Returns true if successful, otherwise false.

### setOwnRights\(_$moduleId_, _$scope_, _$capabilities_, _$itemId_, _$own_\)

If _$own_ is true, gives an item its own rights, which start as a copy of those it inherits. If false, the item inherits again. Returns true if successful, otherwise false.

## ItemPermission

### new ItemPermission\(_$moduleDirname_, _$permName_\)

A small class for group permissions of single items.

### accessGranted\(_$permName_, _$itemId_, _$groupId_\)

Returns true if the group has the permission. Without _$groupId_, the groups of the current user are checked.

### savePermissions\(_$itemId_, _$groupIds_, _$permName_\)

Gives the permission to exactly these groups. Returns true if successful, otherwise false.

### deletePermissions\(_$itemId_\)

Deletes the permission _$permName_ of the constructor for this item.
