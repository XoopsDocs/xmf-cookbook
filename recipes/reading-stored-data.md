# Reading Stored Data Safely

_Needs XMF 1.3 or later (XOOPS 2.7)._

Many modules keep an array in one database column, written with `serialize()`. Reading it with `unserialize()` is risky: the text can contain objects, and PHP brings them to life while reading. Whoever manages to change that text may be able to run code on your site. It is like opening a parcel that can unpack itself.

`Xmf\Security\Serializer` reads the same data, but refuses objects.

## Replace unserialize\(\)

Before:

```php
$settings = unserialize($row['settings']);
```

After:

```php
use Xmf\Security\Serializer;

$settings = Serializer::tryFrom((string) $row['settings'], []);
if (!is_array($settings)) {
    $settings = [];
}
```

`tryFrom()` recognizes the format by itself: JSON, `serialize()`, or `serialize()` with `base64_encode()`. If the text is damaged, empty, or contains an object, it returns your default value, here an empty array.

If an error must not go unnoticed, use `toArray()`. It throws an exception instead:

```php
try {
    $settings = Serializer::toArray((string) $row['settings']);
} catch (\Exception $e) {
    trigger_error('Settings could not be read: ' . $e->getMessage(), E_USER_WARNING);
    $settings = [];
}
```

## Write JSON from Now On

```php
$column = Serializer::toJson($settings);
```

JSON cannot contain PHP objects, so the problem is gone for good. You don't need to convert the existing rows: `tryFrom()` reads both formats, and each row becomes JSON the next time it is saved.

Three things to know about JSON:

* The text must be valid UTF-8. Otherwise `toJson()` throws a `JsonException`.
* An object is written as an array of its public properties and comes back as an array.
* `toJson()` and the methods for reading stop at 5 MB.

## When You Really Need an Object

Name the class. All others are still refused:

```php
use Xmf\Security\Format;

$date = Serializer::tryFrom($text, null, Format::PHP, [\DateTimeImmutable::class]);
```

Do this only for data that no visitor can change. Never read cookies, form fields or addresses this way; use JSON for them.

See the reference section for [Serializer](../reference/serializer.md).
