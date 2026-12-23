# syntax=docker/dockerfile:1@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183

FROM php:8.2-apache@sha256:b984866993ba8189f1df9f4fc4a09be9ad7603fd27b20e42a693c830f751f98d AS base

# renovate: datasource=pypi depName=yt-dlp
ARG YT_DLP_VERSION=2026.10.26

RUN apt-get update && \
    apt-get install -y --no-install-recommends ffmpeg python3 python3-mutagen python3-pip && \
    rm -rf /var/lib/apt/lists/* && \
    python3 -m pip install --no-cache-dir --break-system-packages "yt-dlp==${YT_DLP_VERSION}"

COPY --from=ghcr.io/mlocati/install-php-extensions:0.14@sha256:62387ec48bd0e92fb0f947b62e0132bfa63e3dfc0f5668d976eb22157700a462 \
    /usr/bin/install-php-extensions /usr/local/bin/

WORKDIR /var/www/html

FROM base AS development

RUN install-php-extensions --install-composer zip xdebug && \
    mv "$PHP_INI_DIR/php.ini-development" "$PHP_INI_DIR/php.ini" && \
    printf '%s\n' \
      'xdebug.mode = develop,debug' \
      'xdebug.client_port = 9003' \
      'xdebug.log = /tmp/xdebug.log' \
      'xdebug.start_with_request = yes' \
      'xdebug.client_host = host.docker.internal' \
    > "$PHP_INI_DIR/conf.d/zz-xdebug.ini"

COPY --chown=www-data:www-data . .

FROM base AS production

RUN a2enmod rewrite && \
    a2dissite 000-default.conf && \
    sed -i 's/Listen 80/Listen 8080/g' /etc/apache2/ports.conf && \
    install-php-extensions zip opcache

COPY composer.json composer.lock ./

RUN --mount=type=bind,from=composer:2@sha256:5b2137f112f939a92788ceb5e55f54859d9dbf467a44037cf7760bdda949f365,source=/usr/bin/composer,target=/usr/local/bin/composer \
    --mount=type=cache,target=/tmp/composer-cache \
    COMPOSER_CACHE_DIR=/tmp/composer-cache composer install \
        --no-dev \
        --prefer-dist \
        --no-interaction \
        --no-progress \
        --no-scripts \
        --no-autoloader

COPY docker/configuration/vhost-default.conf /etc/apache2/sites-available/
COPY . .

RUN --mount=type=bind,from=composer:2@sha256:5b2137f112f939a92788ceb5e55f54859d9dbf467a44037cf7760bdda949f365,source=/usr/bin/composer,target=/usr/local/bin/composer \
    composer dump-autoload --no-dev --no-scripts --classmap-authoritative && \
    a2ensite vhost-default.conf && \
    mv "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini" && \
    printf '%s\n' \
      'realpath_cache_ttl = 600' \
      'expose_php = Off' \
      'opcache.validate_timestamps = 0' \
      'opcache.memory_consumption = 256' \
      'opcache.interned_strings_buffer = 16' \
      'opcache.max_accelerated_files = 20000' \
    > "$PHP_INI_DIR/conf.d/zz-custom.ini"
