# Serializer

_Since XMF 1.3._

`Xmf\Security\Serializer` stores and reads data without the risks of `unserialize()`. [Reading Stored Data Safely](../recipes/reading-stored-data.md) shows how to use it. All methods are static.

## Writing

### toJson\(_$data_\)

Returns _$data_ as JSON. Throws a JsonException if that is not possible, and a RuntimeException if the result is larger than 5 MB.

### toPhp\(_$data_\)

Returns _$data_ in the format of PHP's `serialize()`. Prefer `toJson()`.

## Reading

Objects are refused, unless _$allowedClasses_ names their class. The methods throw an exception if the text cannot be read; `tryFrom()` and `jsonOnly()` don't.

| Method | Reads |
| --- | --- |
| from\(_$payload_, _$allowedClasses_\) | any supported format |
| fromJson\(_$json_\) | JSON |
| fromPhp\(_$payload_, _$allowedClasses_\) | the format of `serialize()` |
| fromLegacy\(_$payload_, _$allowedClasses_\) | `serialize()` with `base64_encode()` |
| tryFrom\(_$payload_, _$default_, _$format_, _$allowedClasses_\) | any format; returns _$default_ on failure |
| jsonOnly\(_$payload_\) | JSON; returns null on failure |
| toArray\(_$payload_, _$format_\) | any format; the result must be an array |
| scalarsOnly\(_$payload_, _$format_\) | any format; the result must be a single value or null |
| toObject\(_$payload_, _$className_, _$format_\) | an object of this class |

## detect\(_$payload_\)

Returns the format of a text without reading it: `Format::JSON`, `Format::PHP`, `Format::LEGACY`, or `Format::AUTO` if it is not clear. The class `Format` is in the same namespace.
