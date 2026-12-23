# Hide and Seek with Icons

The place of the system icons can change between XOOPS versions. There are static methods in [Xmf\Module\Admin](../../reference/module/admin.md) to help you win the game of hide and seek once and for all.

## Where are the icons?

You might have had some code that looks like this:

```php
$dirname         = basename(dirname(__DIR__));
$module_handler  = xoops_gethandler('module');
$module          = $module_handler->getByDirname($dirname);
$pathIcon16      = $module->getInfo('icons16');
$img_src         = $pathIcon16 . '/delete.png';
```

Here is an XMF version that accomplishes the same thing:

```php
$img_src = \Xmf\Module\Admin::iconUrl('delete.png', 16);
```

You can also specify 32 for the size to get the larger size. And you don't have to worry about where the system icon library is hiding this time, as you will get back a full URL.

## menu.php

Administration area menus are one place where icon location changes cause problems.

Here is an example of an old menu.php:

```php
$dirname = basename(dirname(__DIR__));
$module_handler = xoops_gethandler('module');
$module = $module_handler->getByDirname($dirname);
$pathIcon32 = $module->getInfo('icons32');

$adminmenu=[];
// Index
$adminmenu[] = [
    'title'    => _MI_DEMO_ADMIN_INDEX ,
    'link'    => 'admin/index.php' ,
    'icon'    => '../../' . $pathIcon32 . '/home.png'
] ;
// About
$adminmenu[] = [
    'title'    => _MI_DEMO_ADMIN_ABOUT ,
    'link'    => 'admin/about.php' ,
    'icon'    => '../../' . $pathIcon32 . '/about.png'
] ;
```

Here is a sample of how we can rewrite menu.php with XMF.

```php
// get path to icons
$pathIcon32 = \Xmf\Module\Admin::menuIconPath('');

$adminmenu=[];
// Index
$adminmenu[] = [
    'title'    => _MI_DEMO_ADMIN_INDEX ,
    'link'    => 'admin/index.php' ,
    'icon'    => $pathIcon32.'home.png'
] ;
// About
$adminmenu[] = [
    'title'    => _MI_DEMO_ADMIN_ABOUT ,
    'link'    => 'admin/about.php' ,
    'icon'    => $pathIcon32.'about.png'
] ;
```

