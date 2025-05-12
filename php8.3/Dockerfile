FROM node:24-alpine

LABEL maintainer="e.nechehin <e.nechehin@gmail.com>"

WORKDIR /home/node

RUN apk --no-cache add -U \
    php83 \
    php83-dev \
    php83-common \
    php83-apcu \
    php83-bcmath \
    php83-xmlwriter \
    php83-ctype \
    php83-curl \
    php83-exif \
    php83-fileinfo \
    php83-iconv \
    php83-intl \
    php83-json \
    php83-gmp \
    php83-mbstring \
    php83-opcache \
    php83-openssl \
    php83-pcntl \
    php83-mysqlnd \
    php83-pdo \
    php83-pdo_mysql \
    php83-phar \
    php83-posix \
    php83-session \
    php83-xml \
    php83-xmlreader \
    php83-simplexml \
    php83-xsl \
    php83-zip \
    php83-zlib \
    php83-dom \
    php83-redis \
    php83-fpm \
    php83-tidy \
    php83-tokenizer \
    php83-gd \
    php83-pecl-imagick \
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
    && npm install -g npm@latest \
    && npm install nodemon -g \
    && php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');" \
    && php composer-setup.php \
    && php -r "unlink('composer-setup.php');" \
    && mv composer.phar /usr/local/bin/composer \
    && rm -rf /var/cache/* /tmp/*
