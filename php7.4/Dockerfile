FROM node:16-alpine3.17

LABEL maintainer "e.nechehin <e.nechehin@gmail.com>"

WORKDIR /home/node

RUN apk --no-cache add -U \
    php74 \
    php74-dev \
    php74-common \
    php74-apcu \
    php74-bcmath \
    php74-xmlwriter \
    php74-ctype \
    php74-curl \
    php74-exif \
    php74-fileinfo \
    php74-iconv \
    php74-intl \
    php74-json \
    php74-gmp \
    php74-mbstring \
    php74-opcache \
    php74-openssl \
    php74-pcntl \
    php74-mysqlnd \
    php74-pdo \
    php74-pdo_mysql \
    php74-phar \
    php74-posix \
    php74-session \
    php74-xml \
    php74-simplexml \
    php74-xsl \
    php74-zip \
    php74-zlib \
    php74-dom \
    php74-redis \
    php74-fpm \
    php74-tidy \
    php74-tokenizer \
    php74-gd \
    php74-pecl-imagick \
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
