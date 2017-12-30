## Installing PHP

Includes dependencies for running Composer.

```bash
sudo add-apt-repository ppa:ondrej/php && sudo apt-get update

sudo apt-get -y install \
    php7.2-cli \
    php7.2-curl \
    php7.2-intl \
    php7.2-opcache \
    php7.2-mbstring \
    php7.2-xml \
    php7.2-zip \
;
```

### Installing Composer

```bash
make install-composer
```