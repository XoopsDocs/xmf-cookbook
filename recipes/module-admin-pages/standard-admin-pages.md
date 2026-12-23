# Standard Admin Pages

[Xmf\Module\Admin](../../reference/module/admin.md) replaces direct use of the `ModuleAdmin` class.

Here are examples of the standard index and about pages.

## index.php

An example index page that uses `ModuleAdmin` directly:

```php
$indexAdmin = new ModuleAdmin();

echo $indexAdmin->addNavigation('index.php');
echo $indexAdmin->renderIndex();
```

The same page using XMF:

```php
$indexAdmin = \Xmf\Module\Admin::getInstance();

$indexAdmin->displayNavigation('index.php');
$indexAdmin->displayIndex();
```

## about.php

An example about page that uses `ModuleAdmin` directly:

```php
$aboutAdmin = new ModuleAdmin();

echo $aboutAdmin->addNavigation('about.php');
echo $aboutAdmin->renderAbout('6XYZRW5DR3VTJ', false);
```

The same page using XMF:

```php
$aboutAdmin = \Xmf\Module\Admin::getInstance();

$aboutAdmin->displayNavigation('about.php');
\Xmf\Module\Admin::setPaypal('6XYZRW5DR3VTJ');
$aboutAdmin->displayAbout(false);
```

Note the setPaypal\(\) call: the PayPal id is no longer a parameter of the about page, but set before it is displayed.

Use these examples and apply the concepts to any other administration scripts your module uses to convert them, too.

