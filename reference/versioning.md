# Versioning

_Since XMF 1.6. Needs XOOPS 2.7 or later._

The `Xmf\Versioning` namespace keeps earlier versions of your content. [Keeping Versions of Content](../recipes/keeping-versions-of-content.md) shows how the classes work together.

## VersionManager

### new VersionManager\(_$db_\)

_$db_ is the XOOPS database connection.

### createTable\(\)

Creates the table for the versions if it doesn't exist. All modules share this table. Returns false if that fails.

### createVersion\(_$entity_, _$label_, _$createdBy_\)

Stores the current values of _$entity_ and returns them as a VersionSnapshot. _$label_ is an optional text of up to 100 characters, and _$createdBy_ is a user id.

Throws an InvalidArgumentException if the entity has no id yet, a RuntimeException if the version cannot be stored, and a JsonException if a value is not valid UTF-8.

### getVersion\(_$versionId_\)

Returns one version by its id, or null.

### getLatestVersion\(_$entityType_, _$entityId_\)

Returns the newest version of an entity, or null.

### getHistory\(_$entityType_, _$entityId_, _$limit_\)

Returns an array of versions, newest first. The default limit is 50.

### getVersionCount\(_$entityType_, _$entityId_\)

Returns the number of versions of an entity.

### diff\(_$versionId1_, _$versionId2_\)

Compares two versions and returns a VersionDiff. Throws an InvalidArgumentException if one of them doesn't exist.

### restore\(_$snapshot_, _$entity_\)

Copies the values of a version into _$entity_. It does not save the entity. Throws an InvalidArgumentException if the version belongs to another entity.

### prune\(_$entityType_, _$entityId_, _$keepLast_\)

Deletes the oldest versions and keeps the newest _$keepLast_. The default is 10. Returns the number of deleted versions.

### deleteAll\(_$entityType_, _$entityId_\)

Deletes all versions of one entity. Without _$entityId_, deletes those of the whole entity type.

## VersionSnapshot

A stored version. Its properties are read-only:

* _id_: the id of the version
* _entityType_ and _entityId_: what it belongs to
* _versionNumber_: counts up from 1 for each entity
* _label_
* _data_: an array of field names and values
* _createdBy_: a user id
* _createdAt_: a timestamp

## VersionDiff

* `$diff->changes` is an array with the changed fields, in the form `'title' => ['old' => ..., 'new' => ...]`.
* `$diff->hasChanges()` returns true if there is a difference.
* `$diff->changedFields()` returns the names of the changed fields.

## VersionAwareInterface

Implement it in the class of your content. A XoopsObject already has `getVar()` and `setVar()`. The other methods are:

* `getEntityType()` returns a name for the kind of content that no other module uses, such as 'publisher.item'.
* `getEntityId()` returns the id.
* `getVersionableFields()` returns the names of the fields to keep.

## VersionableTrait

Implements these three methods for a XoopsObject. By default, the type is the name of the class, the id is the first integer field, and all fields are kept. Override `getEntityIdField()` if another field holds the id.

`initVersionFields()` adds the fields _version\_id_, _version\_parent\_id_ and _version\_label_ to the object. The other classes don't need them.
