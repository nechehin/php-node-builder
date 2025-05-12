FROM node:16-alpine3.17

LABEL maintainer "e.nechehin <e.nechehin@gmail.com>"

WORKDIR /home/node

RUN apk --no-cache add -U \
    php81 \
    php81-dev \
    php81-common \
    php81-apcu \
    php81-bcmath \
    php81-xmlwriter \
    php81-ctype \
    php81-curl \
    php81-exif \
    php81-fileinfo \
    php81-iconv \
    php81-intl \
    php81-json \
    php81-gmp \
    php81-mbstring \
    php81-opcache \
    php81-openssl \
    php81-pcntl \
    php81-mysqlnd \
    php81-pdo \
    php81-pdo_mysql \
    php81-phar \
    php81-posix \
    php81-session \
    php81-xml \
    php81-simplexml \
    php81-xsl \
    php81-zip \
    php81-zlib \
    php81-dom \
    php81-redis \
    php81-fpm \
    php81-tidy \
    php81-tokenizer \
    php81-gd \
    php81-pecl-imagick \
    bash \
    openssh \
    curl \
    wget \
    git \
    rsync \
    sshpass \
    g++ \
    make \
    gifsicle \
    libpng-dev \
    optipng \
    && npm install nodemon -g \
    && php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');" \
    && php composer-setup.php \
    && php -r "unlink('composer-setup.php');" \
    && mv composer.phar /usr/local/bin/composer \
    && rm -rf /var/cache/* /tmp/*
