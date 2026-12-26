FROM php:8.1-cli-alpine

RUN apk add --no-cache postgresql-dev oniguruma-dev \
    && docker-php-ext-install pdo pdo_pgsql mbstring

    WORKDIR /var/www/html

    COPY . .

    CMD ["sh", "-c", "php bin/setup.php && php -S 0.0.0.0:${PORT:-10000} -t public public/router.php"]