## Installing PHP

Installing only the bare-minumum requirements for SimplePie NG, as a `Dockerfile`. You will probably also want to include cURL and other dependencies for the rest of your application.

```dockerfile
FROM php:7.2.1-cli-alpine3.7

ENV BUILD_DEPS alpine-sdk curl-dev icu-dev libxml2-dev
ENV PERSISTENT_DEPS curl icu
ENV INSTALL_EXTENSIONS curl intl json opcache mbstring xml zip

# Install Packages
RUN apk upgrade --update && \
    apk add --no-cache --virtual .build-deps $BUILD_DEPS && \
    apk add --no-cache --virtual .persistent-deps $PERSISTENT_DEPS && \
    docker-php-ext-install $INSTALL_EXTENSIONS && \
    apk del .build-deps
```
