# Keeping Versions of Content

_Needs XMF 1.6 (XOOPS 2.8)._

An editor deletes half an article by mistake and saves it. With `Xmf\Versioning`, the module has kept the earlier text and can bring it back. It works like the undo history of a text editor, except that it is still there next month.

A version is a copy of the fields you choose. XMF stores the versions of all modules in one table, but it never saves one by itself: your module decides when.

The examples follow Publisher, which keeps versions of its articles. They are shortened: Publisher has more fields and settings.

## Prepare the Object

The class of your content implements `VersionAwareInterface`. The trait does most of the work:

```php
use Xmf\Versioning\VersionableTrait;
use Xmf\Versioning\VersionAwareInterface;

class Item extends \XoopsObject implements VersionAwareInterface
{
    use VersionableTrait;

    public function __construct()
    {
        parent::__construct();
        $this->initVar('itemid', \XOBJ_DTYPE_INT, 0);
        $this->initVar('title', \XOBJ_DTYPE_TXTBOX, '', true, 255);
        $this->initVar('body', \XOBJ_DTYPE_TXTAREA, '');
        $this->initVar('status', \XOBJ_DTYPE_INT, 0);
    }

    public function getEntityType(): string
    {
        return 'publisher.item';
    }

    public function getVersionableFields(): array
    {
        return ['title', 'body'];
    }
}
```

* `getEntityType()` names the kind of content. Start it with the directory name of your module, because all modules share the table.
* `getVersionableFields()` lists the fields to keep. **Leave out the status, dates and counters.** Otherwise, restoring an old text could publish the article again or reset its counter.
* The trait takes the first integer field as the id. If your id is another field, override `getEntityIdField()`.

## Create the Table

Call this in the install _and_ the update function of your module:

```php
(new \Xmf\Versioning\VersionManager($GLOBALS['xoopsDB']))->createTable();
```

It does nothing if the table already exists. In the uninstall function, delete only the versions of your module:

```php
(new \Xmf\Versioning\VersionManager($GLOBALS['xoopsDB']))->deleteAll('publisher.item');
```

**Don't add the table to `$modversion['tables']`.** The uninstaller deletes the tables listed there, and with this one, the versions of every other module would be lost.

## Save a Version

The handler is the best place, because every save goes through it:

```php
use Xmf\Versioning\VersionManager;

class ItemHandler extends \XoopsPersistableObjectHandler
{
    private const KEEP = 20;

    public function __construct(\XoopsDatabase $db)
    {
        parent::__construct($db, 'publisher_items', Item::class, 'itemid', 'title');
    }

    public function insert(\XoopsObject $object, $force = true)
    {
        $before = $object->isNew() ? null : $this->get($object->getEntityId());

        if (!parent::insert($object, $force)) {
            return false;
        }

        try {
            $this->saveVersion($object, $before);
        } catch (\RuntimeException | \JsonException $e) {
            trigger_error($e->getMessage(), E_USER_WARNING);
        }

        return true;
    }

    private function saveVersion(Item $item, ?Item $before): void
    {
        $versions = new VersionManager($this->db);
        $latest   = $versions->getLatestVersion($item->getEntityType(), $item->getEntityId());

        // an article from before the module kept versions
        if (null === $latest && null !== $before) {
            $latest = $versions->createVersion($before, 'Original');
        }

        foreach ($item->getVersionableFields() as $field) {
            if (null === $latest || $latest->data[$field] !== $item->getVar($field, 'n')) {
                $userId = (int) ($GLOBALS['xoopsUser']?->getVar('uid') ?? 0);
                $versions->createVersion($item, '', $userId);
                $versions->prune($item->getEntityType(), $item->getEntityId(), self::KEEP);
                break;
            }
        }
    }

    public function delete(\XoopsObject $object, $force = false)
    {
        if (!parent::delete($object, $force)) {
            return false;
        }

        return (new VersionManager($this->db))->deleteAll($object->getEntityType(), $object->getEntityId());
    }
}
```

Four details are worth keeping when you adapt it:

* The version is created _after_ the article is saved. A new article has no id before that.
* A problem with the version gives a warning only. The article is already saved at this point.
* An article that was saved without a change gets no new version.
* `prune()` keeps the newest 20 versions and deletes older ones, so the table doesn't grow forever.

## Show and Restore Versions

File `admin/versions.php`, called with the id of an article:

```php
<?php

use Xmf\Request;
use Xmf\Versioning\VersionManager;

require_once __DIR__ . '/admin_header.php';

$handler = \XoopsModules\Publisher\Helper::getInstance()->getHandler('Item');
$item    = $handler->get(Request::getInt('itemid', 0));
if (!is_object($item) || $item->isNew()) {
    redirect_header('item.php', 3, _NOPERM);
}
$itemId   = $item->getEntityId();
$versions = new VersionManager($GLOBALS['xoopsDB']);

if ('POST' === Request::getMethod()) {
    if (!$GLOBALS['xoopsSecurity']->check()) {
        redirect_header("versions.php?itemid={$itemId}", 3, implode('<br>', $GLOBALS['xoopsSecurity']->getErrors()));
    }
    $version = $versions->getVersion(Request::getInt('version', 0, 'POST'));
    try {
        if (null === $version) {
            throw new \InvalidArgumentException('This version does not exist.');
        }
        $versions->restore($version, $item);
    } catch (\InvalidArgumentException $e) {
        redirect_header("versions.php?itemid={$itemId}", 3, 'Nothing was restored.');
    }
    $message = $handler->insert($item) ? 'The version was restored.' : 'The article could not be saved.';
    redirect_header("versions.php?itemid={$itemId}", 3, $message);
}

xoops_cp_header();
echo '<h3>' . $item->getVar('title') . '</h3>';
echo '<form method="post" action="versions.php">';
echo '<input type="hidden" name="itemid" value="' . $itemId . '">' . $GLOBALS['xoopsSecurity']->getTokenHTML();
foreach ($versions->getHistory($item->getEntityType(), $itemId) as $version) {
    echo '<p>' . $version->versionNumber . ': ' . formatTimestamp($version->createdAt)
        . ' ' . \XoopsUser::getUnameFromId($version->createdBy)
        . ' ' . htmlspecialchars($version->label, ENT_QUOTES)
        . ' <button type="submit" name="version" value="' . $version->id . '">Restore</button></p>';
}
echo '</form>';
xoops_cp_footer();
```

`restore()` copies the old values into the object. **Nothing is saved until you call `insert()`.** The handler above then stores the result as a new version, so a restore can be undone like any other change.

`restore()` also refuses a version that belongs to another article. Without this check, a changed form could copy one article over another.

## Compare Two Versions

`diff()` returns the fields that differ between two versions:

```php
[$new, $old] = $versions->getHistory('publisher.item', $itemId, 2);

foreach ($versions->diff($old->id, $new->id)->changes as $field => $change) {
    echo '<h4>' . htmlspecialchars($field, ENT_QUOTES) . '</h4>';
    echo '<del>' . htmlspecialchars((string) $change['old'], ENT_QUOTES) . '</del> ';
    echo '<ins>' . htmlspecialchars((string) $change['new'], ENT_QUOTES) . '</ins>';
}
```

Check first that there are two versions. The values are raw, so escape them as shown. `diff()` compares whole fields and does not mark single words.

## When Something Must Be Gone

Versions keep what an editor removed. That is their purpose, but not if the text contained a private address or had to be deleted for legal reasons. Then delete the older versions too:

```php
$versions->prune('publisher.item', $itemId, 1);
```

This keeps only the newest version, which is the current text.

See the reference section for [Xmf\Versioning](../reference/versioning.md).
