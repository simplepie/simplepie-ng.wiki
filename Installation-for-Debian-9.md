## Installing PHP

Includes dependencies for running Composer.

```bash
sudo apt-get -y install \
    apt-transport-https \
    ca-certificates \
    curl \
    git \
    lsb-release \
    make \
;

sudo wget -O /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg

echo "deb https://packages.sury.org/php/ stretch main" \
    | sudo tee -a /etc/apt/sources.list.d/php.list

sudo apt-get -y update && \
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