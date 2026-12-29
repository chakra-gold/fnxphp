fnxphp
======

Fnx is a PHP framework similar to zend framework, which is written in c and built as PHP extension

## Recap (2011 to 2014)

- Fnx is an MVC framework written in C and loaded as a PHP extension: application and bootstrap, dispatcher, router (simple, static, map, regex, rewrite and supervar routes), request and response (HTTP and CLI), controllers, actions, views, plugins, config (INI and simple), registry, loader and session.
- The code dates from 2011 and 2012; version 1.8.10 (`package.xml`, release 2012-05-07, state beta) was imported into git on 2014-06-03.
- Status: unmaintained. No code changes since 2014-06-03; the only later commit is a one-line README edit on 2021-02-15. It targets the PHP 5 extension API (`package.xml` asks for PHP 5.2.0 to 5.4.0); it was never updated for PHP 7 or 8. See [`CHANGELOG.md`](CHANGELOG.md).


## Installing on *nix

```bash
$ /path/to/phpize
$ ./configure --with-php-config=/path/to/php-config
$ make && make install
```

## Requirement
- PHP 5.2 to 5.4 (as declared in `package.xml`)

### Apache Rewrite rules

```conf
#.htaccess
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule .* index.php
```

### Nginx
```conf
server {
  listen ****;
  server_name  domain.com;
  root   document_root;
  index  index.php index.html index.htm;

  if (!-e $request_filename) {
    rewrite ^/(.*)  /index.php/$1 last;
  }
}
```

### Lighttpd

```php
$HTTP["host"] =~ "(www.)?domain.com$" {
  url.rewrite = (
     "^/(.+)/?$"  => "/index.php/$1",
  )
}
```

The MIT License (MIT)

Copyright (c) 2011 Dg

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
