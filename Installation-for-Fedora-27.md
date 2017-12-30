## Installing PHP

Includes dependencies for running Composer.

```bash
sudo yum clean all && sudo yum list

sudo yum -y install \
    php72-php-cli \
    php72-php-intl \
    php72-php-json \
    php72-php-mbstring \
    php72-php-opcache \
    php72-php-xml \
;

sudo alternatives --install /bin/php php /bin/php72 100
```

### Installing Composer

```bash
make install-composer

# /usr/local/bin isn't in $PATH by default
sudo alternatives --install /bin/composer composer /usr/local/bin/composer 100
```
