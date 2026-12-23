# Translating a Module

_Needs XMF 1.6 (XOOPS 2.8)._

A language constant is one fixed text. That works well for a button, but not for a sentence with a name or a number in it, because languages differ in word order and in how they count. The method `trans()` of the module helper handles both. It also reads the constants you already have, so you can convert a module text by text.

The examples come from Publisher, slightly shortened.

## Read an Existing Constant

```php
$helper = \Xmf\Module\Helper::getHelper('publisher');

echo $helper->trans('_MD_PUBLISHER_SUBMIT');
```

This prints "Submit an article", as the constant does. There are three differences:

* You don't need to load the language file. XMF finds it in `language/<language>/main.php`.
* If a translation lacks the constant, the visitor sees the English text. Using a missing constant directly is a fatal error in PHP 8.
* The site owner can replace the text under System > Languages, without editing a file.

The constants of another file need its name, called the _domain_. For the most common ones there are short forms:

```php
echo $helper->trans('_AM_PUBLISHER_COMMENTS', domain: 'admin');
echo $helper->transAdmin('_AM_PUBLISHER_COMMENTS');
```

## Add New Texts

New texts go into a _catalog_, a PHP file that returns an array. Catalogs are in the folder `locale` of the module, in a folder for each language, and the file has the name of the domain.

File `locale/en_US/main.php`:

```php
<?php

return [
    'submitted'     => 'Thank you, {name}. Your article "{title}" has been sent.',
    'comment_count' => ['one' => '{count} comment', 'other' => '{count} comments'],
];
```

Always provide `en_US`. XMF uses it when a translation is missing.

## Insert Values

Names in curly braces are placeholders. Translators can move them to where their language needs them:

```php
echo $helper->trans('submitted', [
    'name'  => htmlspecialchars($name, ENT_QUOTES),
    'title' => htmlspecialchars($title, ENT_QUOTES),
]);
```

`trans()` does not escape the values. When you print them in a page, escape them yourself, as shown here.

## Count Things

Publisher builds the number of comments from three constants:

```php
if ($comments > 0) {
    if (1 == $comments) {
        $text = _MD_PUBLISHER_ONECOMMENT;
    } else {
        $text = $comments . ' ' . _MD_PUBLISHER_COMMENTS;
    }
} else {
    $text = _MD_PUBLISHER_NO_COMMENTS;
}
```

This assumes that every language has one form for 1 and another for all other numbers. Polish has three forms for whole numbers, and French uses the singular for 0. With the catalog above, one line is enough:

```php
$text = $helper->trans('comment_count', count: $comments);
```

XMF picks the form by the rules of the language and fills in `{count}`. Each translation lists the forms its language has.

File `locale/fr/main.php`:

```php
<?php

return [
    'comment_count' => ['one' => '{count} commentaire', 'other' => '{count} commentaires'],
];
```

File `locale/pl/main.php`:

```php
<?php

return [
    'comment_count' => [
        'one'   => '{count} komentarz',
        'few'   => '{count} komentarze',
        'many'  => '{count} komentarzy',
        'other' => '{count} komentarza',
    ],
];
```

The result:

| Comments | English | French | Polish |
| --- | --- | --- | --- |
| 0 | 0 comments | 0 commentaire | 0 komentarzy |
| 1 | 1 comment | 1 commentaire | 1 komentarz |
| 2 | 2 comments | 2 commentaires | 2 komentarze |
| 5 | 5 comments | 5 commentaires | 5 komentarzy |

A short form for two forms is `'{count} comment|{count} comments'`. For this reason, do not use the character `|` in a text that you call with a count.

If you prefer "No comments" for 0, keep a separate text for it and check for 0 first.

The folder `fr` serves all French-speaking countries. Add `fr_CA` only for texts that differ in Canada.

## Use Translations in Templates

In a page of your module:

```smarty
<{xoTrans key="comment_count" count=$comments}>
<{xoTrans key="submitted" name=$name title=$title}>
```

The tag escapes the values, but not the text of the catalog, which may contain HTML.

A block can appear on the page of any module, so name yours:

```smarty
<{xoTrans key="comment_count" count=$comments dirname="publisher"}>
```

## Where XMF Looks for a Text

XMF takes the first text it finds:

1. the replacement that the site owner entered
2. the catalog of the visitor's language, such as `fr_CA`, then `fr`
3. the catalog `en_US`
4. the language constant, first in the visitor's language, then in English
5. the texts of the XOOPS core

If there is none, `trans()` returns the key. A page never fails because of a missing text.

To see where a text comes from, ask for the steps:

```php
$steps = \Xmf\I18n\Translation::getInstance()->explain('publisher', 'submitted');

echo $steps->source->name . ' ' . $steps->locale;
```

## Things to Know

* **Give new texts new keys.** Do not use the name of a constant as a key in a catalog. The English catalog comes before the constants, so French visitors would see the English text instead of the French constant.
* **Another language for one call**, such as `trans('submitted', $values, locale: 'fr_FR')`, works for catalogs only. PHP cannot change a constant, so constants keep the language in which they were loaded.
* **Modules that also run on XOOPS 2.7** cannot use `trans()` there, because XMF 1.5 does not have it. Keep the constants in such a module.

See the reference section for [Xmf\I18n\Translation](../reference/i18n.md) and the [module helper](../reference/module/helper.md).
