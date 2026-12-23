# Manage Metadata

The [Xmf\Metagen](../reference/metagen/README.md) class provides methods to extract and summarize content.

While metadata may be best when manually entered, some helpful suggestions through automation could make that process a little smoother.

## SEO Slugs

Using a human meaningful phrase instead of raw id variables in a URL is a common SEO strategy. Most content has a title, and `Xmf\Metagen` has an easy way to turn that title into a slug:

```php
$title = 'xmf - the XOOPS Module Framework';
echo Metagen::generateSeoTitle($title);
```

The output:

> xmf-XOOPS-Module-Framework

## Generate Keyword Lists

Given a block of text, `Metagen::generateKeywords()` can extract the most commonly used significant words. The examples on this page use this text, stored in the file bread.txt:

> Good bread needs time. Mix flour, water, salt and yeast, then let the dough rest overnight. Shape the dough the next morning and let it rise again. Heat the oven well before you bake, and put the bread in when the oven is hot. After forty minutes the bread sounds hollow when you knock on it. Let the bread cool before you cut it.

Here we ask for a list of four words.

```php
$data = file_get_contents('bread.txt');
$keywords = \Xmf\Metagen::generateKeywords($data, 4);
echo implode(', ', $keywords);
```

The output:

> bread, dough, oven, good

## Generate a Teaser

Grabbing the lead sentences from a block of text for use as a description is easy. Call `Xmf\Metagen::generateDescription()` with your text and the number of words you want:

```php
$data = file_get_contents('bread.txt');
$description = \Xmf\Metagen::generateDescription($data, 15);
echo $description;
```

The output:

> Good bread needs time. Mix flour, water, salt and yeast, then let the dough

## Generate a Search Summary

When displaying search results, it is convenient for the user to see a short bit of context that surrounds where the search terms were found in the content. Examining this context helps guide the user to the most relevant results.

Here, we request a summary of about 40 characters, centered around our chosen keyword\(s\), in this case _'oven'_. The text breaks on natural boundaries.

```php
$data = file_get_contents('bread.txt');
$summary = \Xmf\Metagen::getSearchSummary($data, 'oven', 40);
echo $summary;
```

The output:

> ...again. Heat the oven well before you...

