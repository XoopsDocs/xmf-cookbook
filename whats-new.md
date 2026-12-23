# What's New in XMF

Earlier editions of this book described XMF 1.2.26. This page lists what module developers can use since then, and what has changed.

XOOPS 2.7.5 includes XMF 1.5, and XOOPS 2.8.0 includes XMF 1.6. XMF 1.3 and later need PHP 8.2.

## New Features

| Since | Feature |
| --- | --- |
| 1.6 | [Translations](recipes/translating-a-module.md) with a fallback to the existing language constants, and `trans()` in the [module helper](reference/module/helper.md) |
| 1.6 | [One page for all permissions of a module](recipes/a-permission-page.md), with rights for single users and inherited rights |
| 1.6 | [Versions of your content](recipes/keeping-versions-of-content.md): keep, compare and restore them |
| 1.6 | [Import and export](recipes/import-and-export.md) of CSV and JSON files |
| 1.6 | `Xmf\Presentation` and `Xmf\Pagination`: data tables and paged results |
| 1.4 | [Request::getStrictInt\(\)](reference/request.md), [Highlighter::applyPlainText\(\)](reference/highlighter.md), [checkPermissionForGroups\(\)](reference/module/helper-1/permission.md) |
| 1.3.4 | `saveIfAbsent()` and `replaceIfDamaged()` for [stored keys](reference/key/filestorage.md) |
| 1.3 | [relativeUrl\(\)](reference/module/helper.md), [setMultilingualNormalizer\(\)](reference/metagen/extracting-data.md) |
| 1.2.28 | [ULIDs](recipes/using-ulids.md) |

## Changes to Check in Your Module or Site

* **Sites behind a proxy** must set `proxy_trusted` in addition to `proxy_env` since XMF 1.3.3. See [ProxyCheck](reference/proxycheck.md).
* **Request** returns the default if an array is posted where a single value is expected \(1.4\). Before, `getInt()` returned 0 and `getString()` returned 'Array'.
* **Migrate** throws a `\RuntimeException` when it cannot read a table \(1.3.3\), instead of continuing with a wrong definition.
* **Permissions**: the permission helper returns false for a blank permission name or a negative item id \(1.5\).
* **Keys**: `saveIfAbsent()` needs a working file lock to create a key \(1.5\). Check what it returns.
* **Ulid::decodeRandomness\(\)** returns a string instead of an integer.

The complete list is in the [releases of XMF](https://github.com/XOOPS/xmf/releases).
