# ProxyCheck

`Xmf\ProxyCheck` handles proxy detection for `Xmf\IPAddress`

*Note: There is normally no direct use of this class outside of Xmf\IPAddress.*

If your XOOPS system runs behind a proxy such as a load balancer, by default [Xmf\IPAddress](ipaddress.md) will 
return the address of your proxy, not the client address.

To have IPAddress use ProxyCheck to report the client IP, set two keys in *xoops_data/configs/xoopsconfig.php*: 
`proxy_env` and `proxy_trusted`.

### proxy_env

This key names the header. It reflects the header name your proxy is configured to use to indicate 
the IP address of client that initiated the current request. Note that the value expected is the PHP $_SERVER variable 
key set to hold that header, not the actual HTTP header name.

Example for [RFC 7239](https://tools.ietf.org/html/rfc7239):

`'proxy_env' => 'HTTP_FORWARDED',`

Example for the common Client-IP header:

`'proxy_env' => 'HTTP_CLIENT_IP',`

Example for the common X-Forwarded-For header:

`'proxy_env' => 'HTTP_X_FORWARDED_FOR',`

### proxy_trusted

*Since XMF 1.3.3 (1.2.33 for PHP 7.4).* This key lists the addresses of your proxies, or ranges of them:

`'proxy_trusted' => ['10.0.0.1', '192.168.0.0/16'],`

**Without `proxy_trusted`, the header is ignored.** Sites that set only `proxy_env` for an older version must add it.

### How the address is found

The header is used only if the request comes directly from a trusted proxy. Its entries are read from right to left, 
trusted proxies are skipped, and the first other address is the client. If that address is not valid and routable, 
`Xmf\IPAddress` reports the address of the proxy.

**Note:** This class is intended to be used only with a proxy you (or your hosting) control that sets the header you 
specifed. That proxy should also NOT forward to you any proxy related headers it did not set. Relying on the IP address 
in any other context, such as trying to peer behind a client side proxy, raises **serious security concerns**.
