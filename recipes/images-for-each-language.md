# Images for Each Language

_Needs XMF 1.3 or later (XOOPS 2.7)._

Some images depend on the language: a banner with text, or an arrow that points the other way in Arabic. `ImageResolver` finds the right file by its name, much like a mail sorter who looks for the most exact address first.

## Name the Files

Put the language or the direction of writing before the extension:

| File | Used for |
| --- | --- |
| banner.png | everyone else |
| banner.de.png | German |
| banner.pt-br.png | Portuguese in Brazil |
| arrow.rtl.png | all languages written from right to left |

Write the names in lower case. Add only the variants you need.

## Use Them

Give the path from the root of the site, without a language:

```php
use Xmf\I18n\ImageResolver;

$banner = XOOPS_URL . '/' . ImageResolver::resolve('modules/publisher/assets/images/banner.png');

$GLOBALS['xoopsTpl']->assign('banner', $banner);
```

A visitor who reads the site in German gets `banner.de.png`. For a Brazilian visitor, XMF looks for these files and takes the first one that exists:

1. `banner.pt-br.png`
2. `banner.pt.png`
3. `banner.ltr.png`
4. `banner.rtl.png`
5. `banner.png`

**Always provide the file without a suffix.** With only `arrow.rtl.png`, visitors who read from left to right would get that one, as number 4 shows. When you add `arrow.rtl.png`, add `arrow.ltr.png` as well.

The language is the one of the page. For another one, name it:

```php
$arrow = ImageResolver::resolve('modules/publisher/assets/images/arrow.png', 'ar');
```

## Before You Draw a Second Image

Text in an image cannot be read aloud, searched or translated. Often it is better to put the text above the image with CSS and [translate it](translating-a-module.md) like any other. Then one image is enough for all languages.

See the reference section for [Xmf\I18n](../reference/i18n.md).
