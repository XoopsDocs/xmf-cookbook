# FileStorage

The `Xmf\Key\FileStorage` class implements [Xmf\Key\StorageInterface](storageinterface.md) using files in _XOOPS\_VAR\_PATH/data/_ directory to persist keys.

## save\(_$name_, _$data_\)

Save key data _$data_ under the name _$name_.

Returns true if successful, otherwise false.

## fetch\(_$name_\)

Fetch key data stored under the name _$name_.

Returns the stored key data if successful, otherwise false.

## exists\(_$name_\)

Check for the existence of a key under the name _$name_.

Returns true if a key named _$name_ exists, otherwise false.

## delete\(_$name_\)

Delete a any key stored under the name _$name_.

Returns true if successful, otherwise false.

## saveIfAbsent\(_$name_, _$data_\)

_Since XMF 1.3.4._ Save key data _$data_ under the name _$name_, unless a key with that name exists. Several requests can try to create the same key at the same moment. The first one stores its key, and the others get false.

Returns true if this call stored the key, otherwise false. After false, fetch the stored key and use that one. If there is none, the key could not be written.

## replaceIfDamaged\(_$name_, _$data_, _$isIntact_\)

_Since XMF 1.3.4._ Replace a stored key that cannot be read, unless another request has already replaced it. The optional callable _$isIntact_ receives the stored key and returns true if the key is intact.

Returns true if this call stored the new key. Returns false if the stored key is intact or the new key could not be written.
