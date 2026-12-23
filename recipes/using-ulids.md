# Using ULIDs

A ULID is a unique identifier that you can create without asking the database. Unlike a random UUID, it can be sorted by the time it was created. A ULID looks like this:

> 01ARZ3NDEKTSV4RRFFQ69G5FAV

Think of a ticket from a machine that prints the time in front of a random number: no two tickets are the same, and sorting them shows who came first.

ULIDs are a good choice when

* records from several sites or systems come together in one table,
* you need the identifier before the record is saved,
* a public URL should not show how many records there are.

For everything else, an auto-increment number is smaller and simpler.

**A ULID shows when it was created.** Do not use it for secrets, such as links to reset a password. Use [Xmf\Random](../reference/random.md) for those.

## Generate a ULID

```php
use Xmf\Ulid;

$ulid = Ulid::generate();
```

If you create many at once and their order matters, use `Ulid::generateMonotonic()`. It keeps the order within the same millisecond, too.

## Use a ULID as a Key

The column needs 26 characters. The `ascii` character set keeps the index small:

```sql
CREATE TABLE mymodule_event (
  event_id CHAR(26) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  title VARCHAR(255) NOT NULL DEFAULT '',
  PRIMARY KEY (event_id)
);
```

Insert a record:

```php
use Xmf\Ulid;

$db   = \XoopsDatabaseFactory::getDatabaseConnection();
$ulid = Ulid::generate();
$sql  = sprintf(
    'INSERT INTO %s (event_id, title) VALUES (%s, %s)',
    $db->prefix('mymodule_event'),
    $db->quote($ulid),
    $db->quote('First event')
);
$db->exec($sql);
```

Read the records in the order they were created:

```php
$result = $db->query('SELECT event_id, title FROM ' . $db->prefix('mymodule_event') . ' ORDER BY event_id');
```

## Read a ULID from the Request

Always check what comes from the browser:

```php
use Xmf\Request;
use Xmf\Ulid;

$ulid = strtoupper(Request::getString('id', ''));
if (!Ulid::isValid($ulid)) {
    redirect_header('index.php', 3, 'Unknown event');
}
```

## Show the Time of Creation

```php
$created = Ulid::getDateTime($ulid);
echo formatTimestamp($created->getTimestamp());
```

See the reference section for [all methods of Xmf\Ulid](../reference/ulid.md).
