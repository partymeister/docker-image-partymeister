# =============================================================================
# Base images for partymeister-next: what takes long to make, and none of its code
# =============================================================================
# php          -> partymeister-next-php-84-prod     FPM with the extensions; entry point and settings come with the app
# php-dev      -> partymeister-next-php-84-dev      the same with Composer and git, for its tests and its build
# screenshots  -> partymeister-next-screenshots-base   Node with Chromium and the fonts
# The lines (PHP 8.4, Alpine 3.24, Node 24) are fixed; the weekly build brings their updates.
# =============================================================================
FROM mlocati/php-extension-installer:2 AS extension-installer
FROM composer:2 AS composer

FROM php:8.4-fpm-alpine3.24 AS php
COPY --from=extension-installer /usr/bin/install-php-extensions /usr/local/bin/
RUN apk upgrade --no-cache && apk add --no-cache fcgi \
    && install-php-extensions bcmath exif gd intl opcache pcntl pdo_mysql redis-6.3.0 zip

FROM php AS php-dev
RUN apk add --no-cache git
COPY --from=composer /usr/bin/composer /usr/local/bin/composer

FROM node:24-alpine3.24 AS screenshots
RUN apk upgrade --no-cache && apk add --no-cache chromium font-noto font-noto-emoji ttf-freefont
