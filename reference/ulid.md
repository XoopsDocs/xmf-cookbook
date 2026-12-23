# Ulid

_Since XMF 1.2.28. Methods marked with \* since XMF 1.3._

`Xmf\Ulid` generates ULIDs \(Universally Unique Lexicographically Sortable Identifiers\).

A [ULID](https://github.com/ulid/spec) is a string of 26 characters. The first 10 characters are the time of its creation in milliseconds, the other 16 are random. Sorting ULIDs as text therefore sorts them by time. See [Using ULIDs](../recipes/using-ulids.md) for examples.

## Generating

### Ulid::generate\(_$upperCase_\)

Returns a new ULID. Pass false for lower case letters. ULIDs created within the same millisecond are in random order.

### Ulid::generateMonotonic\(_$upperCase_\) \*

Returns a new ULID that sorts after the previous one created by this method in the same request, also within the same millisecond.

### Ulid::resetMonotonicState\(\) \*

Forgets the previous ULID of generateMonotonic\(\). Useful in tests.

## Checking and comparing

### Ulid::isValid\(_$ulid_\)

Returns true if _$ulid_ is a valid ULID, in upper or lower case, otherwise false.

### Ulid::compare\(_$ulid1_, _$ulid2_\) \*

Returns -1, 0 or 1 if _$ulid1_ is before, equal to or after _$ulid2_. Upper and lower case are treated as equal.

## Reading

These methods throw an `\InvalidArgumentException` if _$ulid_ is not valid.

### Ulid::getDateTime\(_$ulid_\) \*

Returns the time of creation as a `DateTimeImmutable` object in UTC.

### Ulid::decode\(_$ulid_\)

Returns an array with the keys 'time' \(milliseconds\) and 'rand' \(the 16 random characters\).

### Ulid::decodeTime\(_$ulid_\)

Returns the time of creation in milliseconds since January 1, 1970.

### Ulid::decodeRandomness\(_$ulid_\)

Returns the 16 random characters. Early versions returned an integer.

## Converting

These methods need the PHP extension BCMath and throw a `\RuntimeException` without it.

### Ulid::toUuid\(_$ulid_\) \*, Ulid::fromUuid\(_$uuid_\) \*

Convert between a ULID and the same value written as a UUID.

### Ulid::toBinary\(_$ulid_\) \*, Ulid::fromBinary\(_$binary_\) \*

Convert between a ULID and a binary string of 16 bytes, a compact form for database storage.

## Deprecated

Ulid::microtimeToUlidTime\(\) is deprecated. Use Ulid::currentTimeMillis\(\).
