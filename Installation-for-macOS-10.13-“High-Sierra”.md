## Prerequisites

If you’re already using [Fink](http://www.finkproject.org) or [MacPorts](https://www.macports.org) (because you’re as old as I am), you need to stop, go have a drink, then come back and completely replace your installation with [Homebrew](http://brew.sh). You cannot run them side-by-side without breaking your system.

This is **step zero**. Nothing else happens until you do this. Throw off the shackles of _Generation-X_, and embrace the shackles of _Millennials_.

## Installing PHP

Includes dependencies for running Composer.

```bash
brew tap homebrew/php

brew install
    homebrew/php/php72 \
    homebrew/php/php72-intl \
    homebrew/php/php72-opcache \
    homebrew/php/php72-xdebug \
;
```

### Installing Composer

```bash
make install-composer
```
