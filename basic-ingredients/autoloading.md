# Autoloading

You never need to use XoopsLoad or manually load a class file to use XMF. All XMF classes load automatically whenever you refer to them.

For example, consider the familiar XoopsRequest class.

```php
XoopsLoad('xoopsrequest');
$cleanInput = XoopsRequest::getString('input', '');
```

With XMF, the same code needs no loading step:

```php
$input = Xmf\Request::getString('input', '');
```

You can combine this with the tips under [namespaces](namespaces.md), and expand to a few more input fields for a look at a more typical use case:

```php
use Xmf\Request;

// ...

$input = Request::getString('input', '');
$id = Request::getInt('id', '');
$op = Request::getCmd('op', 'display');
```

Autoloading for the `Xmf` namespace is managed by a [PSR-4](https://www.php-fig.org/psr/psr-4/) autoloader. It is the Composer autoloader of XOOPS, which also loads the libraries that XMF depends on.

